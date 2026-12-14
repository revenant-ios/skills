# Swift on old iOS

The rules of the `app-swift` skill (SWIFT-1 to SWIFT-8). Read them with its `SKILL.md`, before the steps they govern.

### SWIFT-1 — One standard library

A Swift target MUST require exactly one of `swift-runtime` (the whole language) or `swift-embedded` (Embedded Swift), and MUST NOT require both or neither. The `swift` rule refuses the other two cases.

### SWIFT-2 — libc++ with the runtime

A Swift target built against `swift-runtime` MUST also require `libcxx`, and name both packages beside its own target.

### SWIFT-3 — The runtime is installed, not carried

The app MUST NOT carry the Swift runtime or libc++ in its bundle or its package. They are system libraries of the device that the Debian packages `swift-runtime` and `libcxx` install, and the app's package MUST depend on them, as the build writes it (PKG-2).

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
