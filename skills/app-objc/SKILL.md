---
name: app-objc
description: Use when writing or reviewing an app's Objective-C for an old iOS release, choosing between an API the release has, a backport or a guard, or wiring backport libraries into the project's xmake.lua. Trigger: Objective-C, ARC, weak, respondsToSelector, backports, guards, dispatch
---

# Objective-C for an old release

Supplements [`docs/explanation/platform.md`](https://github.com/revenant-ios/revenant/blob/main/docs/explanation/platform.md), which is authoritative; where they disagree, that doc is right and this skill is a bug.

Write the app's code from `PROJECT.md`, against the lowest release it names. The SDK the compiler uses is newer than every release here: it accepts calls the release lacks. The release's own libraries decide what the device can run, and the build checks them (`app-build`). 

## 1. Target flags

Every Objective-C target sets ARC on compile and on link (OBJC-1):

```lua
add_mflags("-fobjc-arc")
add_mxflags("-fobjc-arc")   -- for .mm files
add_ldflags("-fobjc-arc")
```

A shared-library target takes `add_shflags("-fobjc-arc")` for its link.

## 2. Which API the release has

Read the release's own classes, not the SDK's availability marks (IOS-4 (app-build)). The toolchain writes the inventory of a pinned release into the build folder:

```
xmake firmware --arch=armv7 classes 6.0 > .logs/classes-6.0.log 2>&1
```

It prints the path of the JSON file it wrote: each Objective-C class with its `superclass`, `instance` and `class` methods. Methods are inherited: walk `superclass` until the selector is found or the chain ends. Check each release the app claims, before writing the call, and record the answer in `PROJECT.md` beside the API.

A class or method listed below the release where the SDK marks it is a private predecessor there. Call an API only where the inventory has it and the SDK declares it publicly. An API the inventory has but the SDK no longer declares needs the release's public alternative, or a decision by the user recorded under `## Limits`.

## 3. Newer API: choose, in order

For each API newer than `apple_minimum`, choose one option and record the choice in `PROJECT.md` (IOS-5 (app-build)):

1. **Backport.** The app calls the modern API and links the library that implements it (section 5).
2. **The release's older API.** For example `UIAlertView` where `UIAlertController` is newer, `NSURLConnection` where `NSURLSession` is newer, frames where Auto Layout is newer.
3. **A guard.** The newer API is used only where it exists (IOS-6 (app-build)):
   - a class: `Class c = NSClassFromString(@"NSURLSession"); if (c) { ... }`;
   - a method: `if ([view respondsToSelector:@selector(setTintColor:)]) { ... }`, asked of the receiver;
   - a C function or constant: compare the weak symbol with NULL before use.

A guard the import check cannot see is waived only with the user's agreement, and the reason is recorded (IOS-7 (app-build)):

```lua
set_values("revenant.waive.weak-imports", "<the reason every use is guarded>")
```

The waiver covers the whole target: read and guard each new weak symbol.

## 4. C calls the release lacks

`apple-compat` carries shims for C calls that a later release added or changed, for example `clock_gettime`, `openat`, `fstatat`, `unlinkat`, `arc4random_buf`, `memset_s`, `aligned_alloc`, and the `dispatch_` calls that take a class of service. A target names the calls it takes:

```lua
add_requires("revenant@apple-compat", {alias = "apple-compat"})
target("App")
    add_packages("apple-compat")
    add_values("apple.compat", "clock_gettime", "dispatch_get_global_queue")
```

Without `alias`, configure fails with a message that the package is not named. The name list is in `toolchain:modules/revenant/apple/compat.lua` (revenant-ios/toolchain, at the pinned commit); a name it does not list is an error.

## 5. Backports

Name only the libraries the app links, in the package's `libraries` config (IOS-5.1 (app-build)):

```lua
add_requires("revenant@backports", {configs = {libraries = "UIKitBackports,UserNotificationsBackports"}})
target("App")
    add_packages("backports")
```

Library names, by framework:

| Framework | Library |
| --- | --- |
| UIKit, QuartzCore constants | `UIKitBackports` (brings `GraphicsBackports`, `CoreGraphicsBackports`, `FoundationBackports`) |
| Foundation | `FoundationBackports` (the default; linked unless the app names others) |
| UserNotifications | `UserNotificationsBackports` |
| UserNotificationsUI | `UserNotificationsUIBackports` |
| CloudKit | `CloudKitBackports` |

The toolchain attaches no Backports on its own: the app requires them and binds them, and sets their SDK as the root xmake.lua does for its wrappers, with `add_requireconfs("backports", {configs = {apple_sdk = "26.2"}})`. A library brings the libraries it uses. `add_packages("backports")` binds the app at link. The package that installs the libraries on the device is written by `xmake deb` and is a `Depends` of the app's package (PKG-2 (app-package)). IOS-10 (app-build) applies: the device must load the library.

A selector that no class of the release implements is reported by the import check. A call to it stays safe only behind a guard (IOS-6 (app-build)).

## 6. Interface and runtime

- Build the interface in code: no nib, storyboard or asset catalog (OBJC-3).
- Use the release's own controls: `UINavigationController`, `UITabBarController`, `UITableView`, `UISwitch`, `UIAlertView`. Structure follows the release's conventions.
- Size views from the screen and the view's bounds; use frames and `autoresizingMask` before 6.0 (OBJC-4).
- Rotation before 6.0 uses `shouldAutorotateToInterfaceOrientation:`; from 6.0, `supportedInterfaceOrientations` and `shouldAutorotate`.
- Networking: `NSURLConnection` works on every release here; use `NSURLSession` only through a guard.

## 7. Weak references and dispatch

Below iOS 5.0, hold bridged and delegate-replacing classes `strong` or `copy`, not `weak` (OBJC-2). Dispatch calls below iOS 8.0 and the current-queue `dispatch_sync` are governed by OBJC-5 and OBJC-6 (app-objc).

## 8. Record

In `PROJECT.md`, `## Code`: each newer API with its choice (backport, older API, or guard) and the inventory line that proves it. Then `app-build`.

## Traps

- Believing the SDK's `API_AVAILABLE` mark: read the inventory (IOS-4 (app-build)).
- `respondsToSelector:` asked of the wrong object: it answers only for that object.
- `if (@available(...))` in Objective-C links a weak import of the availability check; the import check reports it, so a waiver needs a reason.
- A build without `-v` read as clean: warnings are hidden (BUILD-2 (app-build)).

## Rules

### OBJC-1 — ARC on compile and on link

Every Objective-C target MUST pass `-fobjc-arc` both to the compiler (`add_mflags`, and `add_mxflags` for `.mm`) and to the linker (`add_ldflags`; `add_shflags` for a shared-library target). Why: the link flag is what makes the toolchain load the ARC runtime that older releases lack, and without it the build is green on 6.0 and fails only when the minimum moves down.

### OBJC-2 — Weak references below iOS 5

Below iOS 5.0 the app MUST NOT make a weak reference to an object whose class replaces `release`: the concrete classes of toll-free bridged types, `NSOperation`, and the concrete classes of `UIColor` and `UIFont`. Such a reference is held `strong` or `copy`. Why: the runtime aborts at the assignment, and no build step sees it.

### OBJC-3 — The interface is code

The app MUST build its interface in code. A nib, a storyboard or an asset catalog is not compiled by the toolchain.

### OBJC-4 — Layout by release

The app MUST lay out with frames and `autoresizingMask` on a release before 6.0, and MAY use Auto Layout only from 6.0 on.

### OBJC-5 — Dispatch below iOS 8

The app MUST NOT pass a quality-of-service class to `dispatch_get_global_queue` on a release before 8.0, unless it links `apple-compat` with `apple.compat` naming that call, which maps the class to a priority.

### OBJC-6 — No synchronous wait on the current queue

The app MUST NOT call `dispatch_sync` to the queue that the calling code runs on. Why: the call deadlocks on every release.

### OBJC-7 — C shims

A C call that a release lacks MUST be taken from `apple-compat` through `apple.compat`, and the call MUST be named by the target that makes it.
