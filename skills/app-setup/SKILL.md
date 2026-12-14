---
name: app-setup
description: Use when preparing a Mac to build an app for old iOS with revenant, before the first configure, or when asked what the first build downloads, how long it takes, or whether the toolchain is already built. Trigger: Mac setup, xmake install, first configure, toolchain download, firmware download
---

# Set up the Mac and the first configure

Supplements [`docs/guides/getting-started.md`](https://github.com/revenant-ios/revenant/blob/main/docs/guides/getting-started.md), which is authoritative; where they disagree, that doc is right and this skill is a bug.

Rules: the ids cited here are in `../app-build/rules.md`. Read it before the steps it governs.

Prerequisites: the project has an `xmake.lua` with the pin from `app-project`. Create `.logs/` in the project; every long command writes there.

## 1. Check the host

```
uname -sm                  # Darwin arm64 for the emulator; any Mac builds
xcode-select -p            # a path, else run: xcode-select --install (the user finishes the dialog)
brew --version             # else the user installs Homebrew from https://brew.sh first
df -h ~                    # the first build takes several GB
```

Xcode is not needed. The emulator (`app-test`) runs on macOS arm64 only.

## 2. Install the tools

```
brew install xmake llvm dpkg
xmake --version | head -1  # revenant's own xmake.lua names 3.1.3 (set_xmakever): use 3.1.3 or later
dpkg-deb --version | head -1
```

`llvm` is the linker's helper; the compiler is the toolchain's own LLVM 21.1.6, downloaded prebuilt. `dpkg` gives `dpkg-deb` and `dpkg-scanpackages` for `app-package`.

## 3. Tell the user what the first configure downloads

Before the configure, say what it fetches and wait for a yes: the toolchain packages, the iPhoneOS SDK 26.2, and the firmware of each pinned release. The firmware is an Apple IPSW from Apple's servers, checked by its sha256, under Apple's firmware licence. The project keeps none of it (IOS-9 (../app-build/rules.md)).

## 4. Configure

```
xmake f -p iphoneos -a armv7 -y > .logs/configure.log 2>&1; echo "exit $?"
```

Use the architecture from `PROJECT.md`. The first run builds its packages, some from source; it can take hours. Run it with the longest timeout available and wait. Do not start a second `xmake` in the project meanwhile; they lock each other.

```
tail -5 .logs/configure.log                  # exit 0, no error: line
grep -n 'firmware' .logs/configure.log | tail -3
```

`checking for Xcode SDK ... no` is expected: no Xcode is used.

## 5. Read which firmware is required

The import check reads the release's libraries from the firmware package that configure installed. The armv7 pins are iOS 6.0 and 6.1.3 (IOS-2 (../app-build/rules.md)). A minimum above 6.1.3 for armv7 has no pinned firmware, so the import check cannot run. Tell the user; the decision is theirs (IOS-2 (../app-build/rules.md)).

## 6. Record

In `PROJECT.md` under `## Progress`: the xmake version, the addon version the pin names, the configure exit status and the firmware line. Then follow `app-project` for the code, or `app-build` if code exists.

## Traps

- `xmake` without `-y` in a script waits forever (BUILD-1 (../app-build/rules.md)).
- Stopping the first configure because the log is quiet: check `pgrep -fl 'clang|ninja|cmake'` first (BUILD-7 (../app-build/rules.md)).
- `xmake require --force`, deleting packages, or a private `XMAKE_GLOBALDIR`: never (BUILD-6 (../app-build/rules.md)).
- Homebrew's `clang` or `cc` for a device binary (BUILD-8 (../app-build/rules.md)).
