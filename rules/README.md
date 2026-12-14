# Rules

The requirements of building apps for old iOS with revenant. Each rule has an id, `AREA-n`, and skills cite the id and link the file. A skill gives the procedure; the rule gives the requirement.

Keywords follow RFC 2119: MUST and MUST NOT are absolute requirements; SHOULD and SHOULD NOT are strong advice that a reason can override; MAY is optional.

Format of an article: `### AREA-n — title`, then one to three sentences. A title with several requirements is split into parts `AREA-n.1`, `AREA-n.2`. A `Why:` line is added only when the reason is not obvious. Numbers are never reused: a removed article leaves a gap.

| File | Prefix | Covers | Search hints |
| --- | --- | --- | --- |
| `ios.md` | IOS | the releases, devices and architectures the toolchain can check; what the release has; backports; guards and waivers | `apple_minimum`, `armv7`, `backports`, `weak`, `waive`, `firmware`, `selector` |
| `objc.md` | OBJC | Objective-C code on old releases: ARC, weak references, the interface, dispatch (path-scoped to `*.m`, `*.mm`, `*.h`) | `-fobjc-arc`, `weak`, `dispatch_`, `apple.compat`, `nib` |
| `swift.md` | SWIFT | Swift targets: the runtime or Embedded Swift, libc++, the iOS 6 floor, Combine, SwiftUI (path-scoped to `*.swift`) | `swift-runtime`, `swift-embedded`, `libcxx`, `combine`, `SwiftUI`, `#available` |
| `build.md` | BUILD | the build loop, the pinned toolchain, the logs, the machine | `-y`, `build ok`, `imports:`, `add_addons`, `xmake.lua`, `CFBundleIdentifier` |
| `test.md` | TEST | checks on the release: probes, host tests, the emulator, screenshots | `probe`, `negative control`, `emulate`, `verdict`, `xmake test` |
| `device.md` | DEV | the user's jailbroken device: access, files, processes, data | `device.env`, `dpkg`, `mobile`, `root`, `SIGTERM`, `uninstall` |
| `package.md` | PKG | the Debian package, its control file, its dependencies, a Cydia repository | `control`, `Version`, `Depends`, `dpkg-deb`, `dpkg-scanpackages` |
| `review.md` | REVIEW | self-review: crutches, evidence, limits, Apple's material | `TODO`, `stub`, `waive`, `private API`, `evidence`, `Limits` |
