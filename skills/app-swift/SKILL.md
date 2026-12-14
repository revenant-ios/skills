---
name: app-swift
description: Use when writing an app's Swift for an old iOS release with revenant, choosing the whole-language runtime or Embedded Swift, adding Combine, or asking whether SwiftUI works outside the revenant checkout. Trigger: Swift, swift-runtime, Embedded Swift, Combine, SwiftUI, #available
---

# Swift for an old release

Supplements [`docs/guides/toolchain/swift-cxx-interop.md`](https://github.com/revenant-ios/revenant/blob/main/docs/guides/toolchain/swift-cxx-interop.md), which is authoritative; where they disagree, that doc is right and this skill is a bug.

Swift needs the toolchain's Swift packages. The Objective-C rules (app-objc) also apply to any Objective-C in the same target.

## 1. Choose the standard library

| Need | Packages | Rule |
| --- | --- | --- |
| the whole language, with Foundation and the runtime | `swift-runtime` and `libcxx` | SWIFT-1, SWIFT-2 |
| the language core only, no runtime library | `swift-embedded` | SWIFT-1 |

Recommend the whole-language runtime unless the app has no need of Foundation or of the runtime's types. Name exactly one of the two sets (SWIFT-1). The app's `apple_minimum` is 6.0 or later for a Swift app (SWIFT-4); if the purpose needs a lower release, say so and recommend Objective-C.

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

The Debian packages `swift-runtime` and `libcxx` (libc++ 21.1.6) install the runtime and libc++ as system libraries of the device, from revenant's .deb. The app's package depends on them at their exact versions, and the app does not carry them in its bundle (SWIFT-3 (app-swift), PKG-2 (app-package)). Every package loaded into one process must link the same runtime; `xmake device runtimes` lists which one each installed package links.

## 4. Availability

Guard every newer API with `#available`:

```swift
if #available(iOS 7.0, *) {
    // the newer API
} else {
    // the release's own API
}
```

Do not pass `-disable-availability-checking` (SWIFT-5). The import check still reports a weak import of the availability check; a waiver for it needs the user's agreement and a reason (IOS-7 (app-build)).

## 5. Combine

Combine is the package `revenant@combine`. A target that imports `Combine` names it beside the runtime and libcxx (SWIFT-6):

```lua
add_requires("revenant@combine", {alias = "combine"})
target("App")
    add_packages("combine", "swift-runtime", "libcxx")
```

Use Combine only when the data flow needs it, and say first what it lacks: it is OpenCombine with the patches the toolchain carries.

## 6. SwiftUI

SwiftUI is built in the revenant checkout, and an app outside it cannot take it: the route is not verified for iOS (SWIFT-7). Tell the user, recommend UIKit in code, and record the decision in `PROJECT.md`, `## Code`.

## 7. Check the code

The Swift code is built by `app-build` and checked on the release by `app-test`. A host test of pure Swift logic proves the logic only (TEST-1 (app-test)).

## Traps

- Naming neither package, or both (SWIFT-1).
- `-disable-availability-checking` for a green build (SWIFT-5).
- Carrying the runtime in the bundle (SWIFT-3).
- An Objective-C class compiled with `-fobjc-arc` only on compile: link it too (OBJC-1 (app-objc)).

## Rules

### SWIFT-1 — One standard library

A Swift target MUST require exactly one of `swift-runtime` (the whole language) or `swift-embedded` (Embedded Swift), and MUST NOT require both or neither. The `swift` rule refuses the other two cases.

### SWIFT-2 — libc++ with the runtime

A Swift target built against `swift-runtime` MUST also require `libcxx`, and name both packages beside its own target.

### SWIFT-3 — The runtime is installed, not carried

The app MUST NOT carry the Swift runtime or libc++ in its bundle or its package. They are system libraries of the device that the Debian packages `swift-runtime` and `libcxx` install, and the app's package MUST depend on them, as the build writes it (PKG-2 (app-package)).

### SWIFT-4 — The floor

A Swift app MUST set `apple_minimum` to 6.0 or later. Why: the runtime registers its classes with the Objective-C runtime of iOS 6.0, which does not work on earlier releases.

### SWIFT-5 — Availability

Swift code MUST guard a newer API with `#available`, and MUST NOT use `-disable-availability-checking`: that flag makes every `#available` true, so the code calls the API on a release that lacks it.

### SWIFT-6 — Combine

Combine MUST come from `revenant@combine`, and a target that imports Combine MUST name `combine`, `swift-runtime` and `libcxx` together.

### SWIFT-7 — SwiftUI

The app MUST NOT claim SwiftUI for a target outside the revenant checkout: that route is not verified for iOS.

### SWIFT-8 — One runtime per process

Every package loaded into one process MUST link the same Swift runtime. Two runtimes in one process stop the app at launch.
