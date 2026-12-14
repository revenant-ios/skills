---
name: app-objc
description: Use when writing or reviewing an app's Objective-C for an old iOS release, choosing between an API the release has, a backport or a guard, or wiring backport libraries into the project's xmake.lua.
---

# Objective-C for an old release

Write the app's code from `PROJECT.md`, against the lowest release it names. The SDK the compiler uses is newer than every release here: it accepts calls the release lacks. The release's own libraries decide what the device can run, and the build checks them (`app-build`). Rules cited below are in `../../rules/`.

## 1. Target flags

Every Objective-C target sets ARC on compile and on link (OBJC-1 (../../rules/objc.md)):

```lua
add_mflags("-fobjc-arc")
add_mxflags("-fobjc-arc")   -- for .mm files
add_ldflags("-fobjc-arc")
```

A shared-library target takes `add_shflags("-fobjc-arc")` for its link.

## 2. Which API the release has

Read the release's own classes, not the SDK's availability marks (IOS-4 (../../rules/ios.md)). The toolchain writes the inventory of a pinned release into the build folder:

```
xmake firmware --arch=armv7 classes 6.0 > .logs/classes-6.0.log 2>&1
```

It prints the path of the JSON file it wrote: each Objective-C class with its `superclass`, `instance` and `class` methods. Methods are inherited: walk `superclass` until the selector is found or the chain ends. Check each release the app claims, before writing the call, and record the answer in `PROJECT.md` beside the API.

A class or method listed below the release where the SDK marks it is a private predecessor there. Call an API only where the inventory has it and the SDK declares it publicly. An API the inventory has but the SDK no longer declares needs the release's public alternative, or a decision by the user recorded under `## Limits`.

## 3. Newer API: choose, in order

For each API newer than `apple_minimum`, choose one option and record the choice in `PROJECT.md` (IOS-5 (../../rules/ios.md)):

1. **Backport.** The app calls the modern API and links the library that implements it (section 5).
2. **The release's older API.** For example `UIAlertView` where `UIAlertController` is newer, `NSURLConnection` where `NSURLSession` is newer, frames where Auto Layout is newer.
3. **A guard.** The newer API is used only where it exists (IOS-6 (../../rules/ios.md)):
   - a class: `Class c = NSClassFromString(@"NSURLSession"); if (c) { ... }`;
   - a method: `if ([view respondsToSelector:@selector(setTintColor:)]) { ... }`, asked of the receiver;
   - a C function or constant: compare the weak symbol with NULL before use.

A guard that the import check cannot see must be declared. Only with the user's agreement, record the reason:

```lua
set_values("revenant.waive.weak-imports", "<the reason every use is guarded>")
```

The waiver covers the whole target, so a new weak symbol must be read and guarded each time (IOS-7 (../../rules/ios.md)).

## 4. C calls the release lacks

`apple-compat` carries shims for C calls that a later release added or changed, for example `clock_gettime`, `openat`, `fstatat`, `unlinkat`, `arc4random_buf`, `memset_s`, `aligned_alloc`, and the `dispatch_` calls that take a class of service. A target names the calls it takes:

```lua
add_requires("revenant@apple-compat", {alias = "apple-compat"})
target("App")
    add_packages("apple-compat")
    add_values("apple.compat", "clock_gettime", "dispatch_get_global_queue")
```

Without `alias`, configure fails with a message that the package is not named. The name list is in `toolchain/modules/revenant/apple/compat.lua` of the checkout; a name it does not list is an error.

## 5. Backports

Name only the libraries the app links, in the package's `libraries` config (IOS-5.1 (../../rules/ios.md)):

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

A library brings the libraries it uses. `add_packages("backports")` binds the app at link. The package that installs the libraries on the device is written by `xmake deb` and is a `Depends` of the app's package (PKG-2 (../../rules/package.md)). IOS-10 (../../rules/ios.md) applies: the device must load the library.

A selector that no class of the release implements is reported by the import check. A call to it stays safe only behind a guard (IOS-6 (../../rules/ios.md)).

## 6. Interface and runtime

- Build the interface in code: no nib, storyboard or asset catalog (OBJC-3 (../../rules/objc.md)).
- Use the release's own controls: `UINavigationController`, `UITabBarController`, `UITableView`, `UISwitch`, `UIAlertView`. Structure follows the release's conventions.
- Size views from the screen and the view's bounds; use frames and `autoresizingMask` before 6.0 (OBJC-4 (../../rules/objc.md)).
- Rotation before 6.0 uses `shouldAutorotateToInterfaceOrientation:`; from 6.0, `supportedInterfaceOrientations` and `shouldAutorotate`.
- Networking: `NSURLConnection` works on every release here; use `NSURLSession` only through a guard.

## 7. Weak references and dispatch

- Below iOS 5.0, `weak` MUST NOT point to bridged or delegate-replacing classes (OBJC-2 (../../rules/objc.md)); hold them `strong` or `copy`.
- `dispatch_get_global_queue` takes a priority below 8.0. Pass a class of service only with `apple.compat` (OBJC-5 (../../rules/objc.md)).
- Never `dispatch_sync` to the current queue (OBJC-6 (../../rules/objc.md)).

## 8. Record

In `PROJECT.md`, `## Code`: each newer API with its choice (backport, older API, or guard) and the inventory line that proves it. Then `app-build`.

## Traps

- Believing the SDK's `API_AVAILABLE` mark: read the inventory (IOS-4).
- `respondsToSelector:` asked of the wrong object: it answers only for that object.
- `if (@available(...))` in Objective-C links a weak import of the availability check; the import check reports it, so a waiver needs a reason.
- A build without `-v` read as clean: warnings are hidden (BUILD-2 (../../rules/build.md)).
