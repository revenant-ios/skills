# Build: the pinned toolchain, the loop and the machine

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
