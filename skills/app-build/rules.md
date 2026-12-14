# Build and the iOS releases

The rules of the `app-build` skill (BUILD-1 to BUILD-9 and IOS-1 to IOS-10). Read them with its `SKILL.md`, before the steps they govern.

### BUILD-1 — Unattended runs

Every `xmake` command run by an agent or a script MUST pass `-y` and read stdin from `/dev/null`, and MUST write its output to a log under `.logs/` that is read in full.

### BUILD-2 — What green means

A build is green only when its log holds the xmake line `build ok` and the line `imports:` that the import check prints. The log MUST be read with `-v`, because xmake shows only the first warning without it.

### BUILD-3 — Pin a released version

The project MUST pin the toolchain to a released version of the addon (`add_addons("revenant vX")`) and to the repository commit that version names. The project MUST NOT pin `main` or `latest`. Why: a branch is resolved once against xmake's own clone and is not pulled again.

### BUILD-4 — Lock files

The project MUST commit `xmake.lua`, `xmake-requires.lock` and `xmake-addons.lock`, and MUST keep `build/` and `.xmake/` out of git.

### BUILD-5 — The addon in use

Before a build, the project MUST check that the addon xmake uses is the one `xmake-addons.lock` names. If the lock names another version, the build does not use the pinned toolchain: the agent MUST stop and tell the user, and MUST NOT edit the lock by hand.

### BUILD-6 — No second package cache

The agent MUST NOT run `xmake require --force`, MUST NOT delete anything under the shared package folder, and MUST NOT set a private `XMAKE_GLOBALDIR`. Why: the first build of each package is a source build, and a private folder repeats all of them.

### BUILD-7 — Long first builds

A first configure or build MUST run to its end: the compiler of the toolchain is built from source once, and the agent MUST NOT stop it because the log is quiet. Before stopping any build, the agent MUST check the compiler processes with `pgrep`, and stop only the processes it started.

### BUILD-8 — Device binaries

Every binary that runs on the device MUST be built by a target that names a revenant rule. A binary built with the Mac's `clang` or `cc` dies on the device before its own code runs.

### BUILD-9 — Bundle identity

`Info.plist` MUST carry `CFBundleIdentifier` and `CFBundleExecutable` equal to the target's name, or no `CFBundleExecutable`. The toolchain does not require the identifier, and refuses a mismatched executable name.

### IOS-1 — The lowest release

The app MUST set `apple_minimum` to the lowest release it runs on, before the include of the toolchain. The toolchain refuses an architecture and release pair that no device runs: armv6 runs up to 4.2.1, armv7 from 3.0, armv7s from 6.0, arm64 from 7.0. The app MUST NOT raise `apple_minimum` to make a check pass without the user's decision.

### IOS-2 — The releases that are checked

The app MUST claim a release as verified only when a run on that release, on an emulator or a device, produced evidence. The import check reads the libraries of a pinned firmware, and for armv7 the pins are 6.0 (`iPod4.1`) and 6.1.3 (`iPhone4.1`). A minimum below 6.0 is checked against the 6.0 libraries, and a minimum above 6.1.3 has no pinned armv7 firmware, so the import check cannot run.

### IOS-3 — Imports

The app MUST NOT import a symbol that the checked release does not export, unless the import sits behind a guard that IOS-6 describes. Why: the SDK declares the newer symbols, so the compiler accepts them and only the release's libraries show the failure.

### IOS-4 — Which API exists

The app MUST decide whether an Objective-C class or method exists in a release from that release's own classes, not from the SDK's availability marks. The SDK marks a symbol with the release it was declared in, which can differ from the release it appeared in, and some old API is no longer declared by the SDK.

### IOS-5 — Newer API

For each API newer than `apple_minimum`, the app MUST choose one of these, in order, and record the choice: a backport (IOS-5.1), the release's own older API (IOS-5.2), or a guard (IOS-6).

### IOS-5.1 — Backport libraries

The app MUST name only the backport libraries it links, in the configuration of `revenant@backports`, and MUST add the package to each target that calls them.

### IOS-5.2 — The release's own API

The older API MUST be one the checked release really has (IOS-4), and the app MUST record which API it chose and why.

### IOS-6 — Guards

A guard MUST test the thing it protects, and MUST sit in front of every call to the newer API.

### IOS-6.1 — Classes

A class MUST be looked up by name (`NSClassFromString`) before use.

### IOS-6.2 — Methods

A method MUST be tested with `respondsToSelector:` on the object that receives the message, not on a class or a sibling object.

### IOS-6.3 — C symbols

A C function or constant of a later release MUST be compared with NULL before use.

### IOS-7 — Waivers

The app MUST NOT add `revenant.waive.weak-imports` unless every use of every symbol it covers sits behind a guard from IOS-6, the user agreed to the waiver, and the waiver is recorded as a limit. A waiver never covers a symbol the compiler emits itself, such as the ARC entry points or the block runtime; those are refused whatever the waiver says.

### IOS-8 — Other waivers

The app MUST NOT add any other `revenant.waive.<check>` value to turn a refused build green. A check is waived only when a measurement shows it does not apply to the target, the reason is written in the value, and the user agreed.

### IOS-9 — Apple's material

The project MUST NOT contain firmware, a dyld shared cache, an SDK header, a framework copied from Apple, or Apple artwork. The build reads the libraries from the packages the toolchain installs.

### IOS-10 — Backports need the device's libraries

The app that uses a backport library MUST ensure that the device loads the library: the package of the backports carries it, and the package of the app depends on that package at its exact version (PKG-2).
