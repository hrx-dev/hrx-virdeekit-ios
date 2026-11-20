# Changelog

Versions are git tags; SwiftPM resolves by tag. See README for the release procedure.

## 0.8.1

Dependency maintenance only. No API change, no Virdee SDK change.

- `nanoid` 3.3.16 → 3.3.20, reached through `@react-navigation/native`. Closes the
  advisory on `< 3.3.18`. The fix is inside the `^3.3.11` range react-navigation
  declares, so nothing breaks. `sdk-core`'s own `nanoid` 5.1.16 is outside the affected
  range and was left alone. react-navigation imports only `nanoid/non-secure`, which is
  byte-identical between the two versions — the advisory is in `index.js`, which never
  reached the bundle. `main.jsbundle` is therefore unchanged by this release.
- `@react-native-community/cli` and `@react-native-community/cli-platform-ios`:
  `"latest"` → `20.2.0`. Both already resolved to 20.2.0, so no resolved version changed
  — this only removes the floating spec, the same trap the exact SDK pins closed in
  0.8.0.

`nanoid` is the only version that moved in `yarn.lock`.

The remaining open advisories on `Example/yarn.lock` are build tooling that never
reaches the bundle. The one exception, `decode-uri-component` 0.2.2, does ship but
cannot be upgraded within the `^0.2.2` that `query-string@7.1.3` declares.

Not verified: the key flow needs a physical device. Checked here is that both slices
build clean and stamp 0.8.1, and that a consumer compiles against every public type.

## 0.8.0

### Virdee SDK 4.3.2 and SEOS 1.1.2

sdk-core 4.2.0 → 4.3.2, sdk-mobile-key-seos 1.1.1 → 1.1.2. sdk-idv-clear stays at
1.2.0. React Native stays at 0.79.4. The plugin requires core `>=4.3.2`, so the two
move together.

The headline is PRD-11966, "Phone keeps a revoked ASSA key after a room move": the
plugin now drops a key the property revoked instead of holding it, terminating the
endpoint to do so, and refuses to re-provision the same dead key id twice in a
session. That is the room-change case, and it was never fixed by the backend alone.

What the upgrade does *not* touch is the part that matters for a host: the
`useMobileKey` contract, `MobileKeyStatus`, `useAccessGrant`, `VirdeeSDK` and
`IDVerification` are unchanged — their declarations are identical between the two
releases. The vendored `SeosMobileKeysSDK.xcframework` is also byte-for-byte the same
10.0.2 binary, so that target is unchanged in this release.

Dependencies are now pinned exactly rather than by caret. The JS bundle is baked into
the framework at build time, so a floating range meant a later rebuild could pick up a
different SDK without anything recording it.

### `VirdeeCredentialIssue`

```swift
if let credential = state.credential {   // .revoked | .expired
    // "Try Again" cannot help — the access grant is gone.
}
```

SEOS 1.1.2 reports a revoked key as `CREDENTIAL_CANCELLED` where 1.1.1 reported the
generic `PLUGIN_INIT_FAILED`. Together with `CREDENTIAL_EXPIRED` from the live expiry
event, these are the only two failures `retry()` cannot recover: provisioning would run
again against the same dead access grant and fail identically.

The code already reached hosts through `errorCode`, so this adds no information — it
stops every host from having to know which raw strings are terminal, the way
`VirdeeBluetoothIssue` already does for the Bluetooth codes. `retry()` is left callable
in that state rather than silently ignored: the kit reports, the screen decides.

`VirdeeMobileKeyState` gains one field, and the enum is new. Nothing is removed.

### Also

`verify-package.sh` now exercises the mobile key controller as well. The 0.7.0 API was
never in the consumer it compiles, so a break in `makeMobileKeyController`,
`VirdeeMobileKeyController` or `VirdeeMobileKeyState` would have reached a tag.

### Upgrading

Additive. Existing code compiles unchanged. Hosts drawing their own key screen should
check `state.credential` before offering a retry, and will want copy for the revoked
case — a guest whose room moved gets a key that cannot be recovered on the phone.

### Not verified

The key flow still has not been run end to end: it needs a physical device for BLE and
live credentials. Checked here is that the package compiles, that a consumer reaches
every public type, and that the new mapping covers both credential codes the plugin can
emit — `CREDENTIAL_CANCELLED` and `CREDENTIAL_EXPIRED`, confirmed by reading the
plugin's sources rather than its release notes.

## 0.7.0

### A headless mobile key, alongside the existing one

`presentMobileKey()` is unchanged. For a host that draws the key screen itself there is
now a controller that runs the same SDK with none of Virdee's UI:

```swift
let key = virdee.makeMobileKeyController(unlockTimeout: 10)
key.state.sink { … }
key.start()                       // or start(autoActivate: false) + openLock()
```

It publishes `VirdeeMobileKeyState` — phase, recovery flag, Bluetooth issue, error code
and message, consecutive error count, the SDK's status line, the unlock countdown and
progress, and the room — and takes `openLock()`, `cancelUnlock()`, `retry()`,
`dismissError()`, `stop()`.

`autoActivate` defaults to true, matching a design with no unlock button: the screen
goes straight to "hold your phone near the reader" once the key is ready.

**Bluetooth is typed, not a string.** `VirdeeBluetoothIssue` separates `.off` from
`.permissionDenied` because they are different screens — one offers Settings, the other
has nothing to tap. Mapped from the SDK's `BLE_OFF`, `BLE_PERMISSION_DENIED`,
`BLE_UNAUTHORIZED`, `BLE_NOT_SUPPORTED`, `BLE_RESETTING`, `BLE_CONNECTION_LOST` and
`BLE_FAILURE`.

`floor` is in the state but always `nil` for now — the backend does not return it and
has given no mapping. Carried anyway so the contract survives the day it does.

**The two flows cannot run at once.** Virdee require a single `useMobileKey` consumer per
access grant, so whichever starts second is refused and logged rather than quietly
producing two.

Internally this is a fourth RN surface, `VirdeeMobileKeyHeadless`, mounted hidden like
the controller: state goes out through a new `mobileKeyState:` bridge selector, commands
come back on a new `VirdeeMobileKeyCommand` emitter event.

### Not verified

None of it has been run: the digital key needs a physical device for BLE and live
credentials. What is checked is that it compiles, that the JS and native selector names
match, and that the state mapping covers every `MobileKeyStatus` the plugin defines.

## 0.6.0

### The JS runtime is never released

0.5.0 made `stop()` release `RCTReactNativeFactory` after a short delay instead of
immediately. That stopped the crash at teardown and moved it to the next entry into the
flow. Two signatures in production (1.0.3/124):

```
nitro::install → HybridObjectPrototype::createPrototype
               → HermesRuntimeImpl::createFunctionFromHostFunction

-[RCTNetworking prioritizedHandlers] → +[NSArray arrayWithObjects:count:]   (nil handler)
  concurrently with -[RCTInstance invalidate] → ~HermesRuntimeImpl on the JS thread
```

`react-native-nitro-modules` keeps process-global static caches keyed by the raw
`jsi::Runtime*` — `PropNameIDCache`, `CommonGlobals`, `Prototype` — and clears none of
them, so a runtime allocated at a recycled address inherits references into a freed one.
The second crash is plainer: in-flight requests outlive `invalidate`.

Both have one cause: destroying and recreating the runtime in a live process. Virdee
confirmed (Oct 2026) that the SDK is meant to live for the whole app, that rebooting the
runtime is expensive and discouraged, and that there is no separate "end session" API.

So `VirdeeRuntime` has no `shutdown()` any more. `stop()` keeps the ordering introduced
in 0.5.0 — detach the bridge, unmount every surface, clear state — and leaves the runtime
running. A later `start(session:)` mounts a fresh controller; `index.js` then runs
`if (isInitialized()) await reset()` before `init()` with the new credentials, which is
the sequence Virdee prescribe for re-entry (the `reset()` touches async storage, hence
the await).

This is **not** a return to 0.4.0: that crash was caused by releasing the factory, and
there is no release left to make.

### `startTimeout`

```swift
VirdeeConfiguration(logLevel: .error, startTimeout: 20)   // 0 disables
```

`start(session:)` arms a watchdog; the first `.requirementsLoaded` or `.failedToStart`
disarms it. If neither arrives, the kit publishes `.failedToStart` itself.

Re-entry now re-initialises inside a warm runtime, and a `reset()` that never returns
throws nothing — the host would sit on a spinner with no event at all. This turns that
into one it already handles. The new parameter sits between the two existing ones, so
calls written against 0.5.x keep compiling.

### Upgrading

No API removed, no event added. Hosts that already pair `start`/`stop` need no change.
Worth re-checking: nothing may assume `stop()` frees memory or resets JS state, and
`.failedToStart` can now arrive from the timeout — later, and without an SDK error
behind it.

### Not verified

Re-entering a flow twice with different reservations — the case that crashes today — has
not been run against this build. It needs live credentials, and the mobile key needs a
physical device for BLE.

## 0.5.1

Fixes a TestFlight upload rejection. `VirdeeKit.framework`'s `Info.plist` had no
`CFBundleShortVersionString`, and App Store Connect validates every embedded framework:

```
ERROR 90057: The bundle 'Payload/Hard Rock.app/Frameworks/VirdeeKit.framework'
is missing plist key ... CFBundleShortVersionString
```

`GENERATE_INFOPLIST_FILE` only emits that key when `MARKETING_VERSION` is set, and it
was never set on the framework target — only on the example app. `CFBundleVersion` was
present, which is why nothing looked wrong locally.

Nothing in a build or an archive fails on this; it surfaces only at upload, after the
whole pipeline has run. `release.sh` now refuses to tag unless both keys are present in
both slices and `CFBundleShortVersionString` matches the tag.

No API change. All three shipped frameworks were checked: `SeosMobileKeysSDK` (10.0.2)
and `hermes` (0.12.0) already carried both keys.

## 0.5.0

### `stop()` is safe to call from an event handler

Calling `stop()` shortly after a flow ended crashed the host:

```
*** -[__NSPlaceholderArray initWithObjects:count:]: attempt to insert nil object
    from objects[3]
Scheduler::~Scheduler() / UIManagerBinding::~UIManagerBinding() / UIManager::~UIManager()
```

Reproducible after a successful ID verification, after a mobile-key error, and after
closing the mobile-key screen. Deferring the call with `DispatchQueue.main.async` did
not help: React Native keeps unmounting its tree across several run-loop turns, and
`stop()` released `RCTReactNativeFactory` in the middle of it.

`stop()` now runs in three ordered phases:

1. Detach the `VirdeeFlowBridge` sinks, so nothing further arrives while state is
   being cleared — this is what makes a call from inside an event handler safe.
2. Unmount the surfaces. Dropping the root views is what *starts* React Native's
   teardown, so it has to precede the runtime going away.
3. Release the runtime after React Native has drained its unmount work.

It is now idempotent: a second `stop()`, or one without a preceding `start(session:)`,
does nothing. `start(session:)` called before the runtime has been released cancels the
release and reuses the warm runtime, which also makes a repeat flow start faster.

The bridge sinks are static, so the service that wired last owns them; only that owner
detaches. Previously they were wired in `init`, which let a second service silently
unhook the first — they are now wired in `start(session:)`.

**No events are published as a result of `stop()`.**

### Two new `VirdeeEvent` cases

```swift
case idVerificationDismissed
case mobileKeyDismissed
```

Both are sent **after** the overlay window has been hidden and released, and mean
"nothing further will arrive for this flow". `idVerificationDismissed` always follows
an `.idVerification(_)` outcome describing how it ended; the dismissal only reports
that the screen is down.

`mobileKeyDismissed` closes a real gap: ID verification was implicitly followed by
`.mobileKeyAvailable`, but the mobile key flow had no terminal signal at all, so a host
could not tell when the kit was finished with it.

`VirdeeEvent` is a non-frozen enum in a binary module and hosts switch over it with a
`default`, so existing code keeps compiling. Hosts that want the new signals must add
the cases.

### Upgrading

No API removed. A host that calls `stop()` late, to work around the crash, can move the
call back to the terminal event — typically `mobileKeyDismissed` or
`idVerificationDismissed`.

### Not verified

Neither flow has been run end to end against these changes: the last live credentials
expired, and the mobile key needs a physical device for BLE. The reported
`PLUGIN_INIT_FAILED` / "Endpoint setup timed out" is untouched by this release — it is a
separate issue, though it is a good test case for `stop()` on the error path.

## 0.4.0

Virdee SDK bumped: sdk-core 4.0.1 → 4.2.0, sdk-idv-clear 1.0.1 → 1.2.0,
sdk-mobile-key-seos 1.0.1 → 1.1.1. React Native stayed at 0.79.4.

## 0.3.1

Fixed a `Package.swift` no consumer could import: the wrapper target re-exported a
module name that does not exist (`VirdeeKitBinary` is a SwiftPM label, while the module
inside the xcframework is `VirdeeKit`). Every consumer got "Cannot find
'VirdeeConfiguration' in scope". `Scripts/verify-package.sh` now builds a throwaway
consumer, and `release.sh` runs it before tagging.

## 0.3.0

Ships three binary targets instead of one: `VirdeeKit` links `SeosMobileKeysSDK` and
`hermes` dynamically but contains neither, so an app built against the previous release
aborted at launch with "Library not loaded".

## 0.2.0

Configurable logging (`VirdeeLogLevel`, `VirdeeConfiguration`, optional `logHandler`),
with the SDK's own JavaScript console forwarded to the Xcode console and JWTs redacted.

## 0.1.0

First proof of concept: React Native, `node_modules`, CocoaPods and the JS bundle
isolated inside a prebuilt `VirdeeKit.xcframework` behind the `VirdeeService` facade.
