---
name: app-swift
description: Use when writing an app's Swift for an old iOS release with revenant, choosing the whole-language runtime or Embedded Swift, adding Combine, or asking whether SwiftUI works outside the revenant checkout.
---

# Swift for an old release

Swift needs the toolchain's Swift packages. Rules cited below are in `../../rules/`; the Objective-C rules in `../../rules/objc.md` also apply to any Objective-C in the same target.

## 1. Choose the standard library

| Need | Packages | Rule |
| --- | --- | --- |
| the whole language, with Foundation and the runtime | `swift-runtime` and `libcxx` | SWIFT-1, SWIFT-2 |
| the language core only, no runtime library | `swift-embedded` | SWIFT-1 |

Recommend the whole-language runtime unless the app has no need of Foundation or of the runtime's types. Never name both packages, and never name neither: the `swift` rule refuses both cases.

The app's `apple_minimum` MUST be 6.0 or later for a Swift app (SWIFT-4 (../../rules/swift.md)). If the purpose needs a lower release, say so and recommend Objective-C.

## 2. Add the packages and the target

```lua
add_requires("revenant@swift-runtime", {alias = "swift-runtime"})
add_requires("revenant@libcxx", {alias = "libcxx"})

target("App")
    add_rules("revenant::app")
    add_rules("revenant::swift")
    add_packages("swift-runtime", "libcxx")
    add_files("src/*.swift")
    set_values("swift.module", "App")
```

For Embedded Swift, replace the two requires with `add_requires("revenant@swift-embedded", {alias = "swift-embedded"})` and name `swift-embedded` in `add_packages`. An Embedded program has no Objective-C interoperation, reflection, `Codable` or `async`, and a C caller reaches it through `@_cdecl` functions.

`swift.module` names the module, and defaults to the target's name. `swift.flags` adds compiler flags. `swift.application_floor` (a version such as `15`) makes a reference to a declaration outside the system modules check against that version; system declarations are still checked against `apple_minimum`.

## 3. Runtime packages on the device

The runtime and libc++ are system libraries of the device. The Debian packages `swift-runtime` and `libcxx` install them, and the app's package depends on them at their exact versions (SWIFT-3 (../../rules/swift.md), PKG-2 (../../rules/package.md)). The app does not carry them in its bundle. Every package loaded into one process must link the same runtime; `xmake device runtimes` lists which runtime each installed package links.

## 4. Availability

Guard every newer API with `#available`:

```swift
if #available(iOS 7.0, *) {
    // the newer API
} else {
    // the release's own API
}
```

Never use `-disable-availability-checking`: it makes every `#available` true, so the newer branch runs on a release that lacks the API (SWIFT-5 (../../rules/swift.md)). The import check still reports a weak import of the availability check; a waiver for it needs the user's agreement and a reason (IOS-7 (../../rules/ios.md)).

## 5. Combine

Combine is the package `revenant@combine`. A target that imports `Combine` names it beside the runtime and libcxx (SWIFT-6 (../../rules/swift.md)):

```lua
add_requires("revenant@combine", {alias = "combine"})
target("App")
    add_packages("combine", "swift-runtime", "libcxx")
```

Use Combine only when the data flow needs it, and say first what it lacks: it is OpenCombine with the patches the toolchain carries.

## 6. SwiftUI

SwiftUI is built in the revenant checkout. An app outside the checkout cannot take it: the route is not verified for iOS (SWIFT-7 (../../rules/swift.md)). Tell the user, and recommend UIKit in code for an app outside the checkout. Record the decision in `PROJECT.md`, `## Code`.

## 7. Check the code

The Swift code is built by `app-build` and checked on the release by `app-test`. A host test of pure Swift logic is allowed, and it proves the logic only (TEST-1 (../../rules/test.md)).

## Traps

- A `swift` target that names neither package: the build refuses it.
- `-disable-availability-checking` for a green build: never (SWIFT-5 (../../rules/swift.md)).
- Carrying the runtime in the bundle: never (SWIFT-3 (../../rules/swift.md)).
- An Objective-C class compiled with `-fobjc-arc` only on compile: link it too (OBJC-1 (../../rules/objc.md)).
