---
name: app-package
description: Use when turning a green, checked app into a Debian package for a jailbroken device with xmake deb, writing or changing its control file, inspecting the .deb with dpkg-deb, or publishing it in the user's own Cydia repository. Trigger: xmake deb, control file, .deb, dpkg-deb, Cydia repository
---

# The Debian package

Supplements [`docs/reference/toolchain/packages.md`](https://github.com/revenant-ios/revenant/blob/main/docs/reference/toolchain/packages.md), which is authoritative; where they disagree, that doc is right and this skill is a bug.

`xmake deb` builds the project, strips and signs the binaries, checks every import as a release build, and writes one `.deb` per control file. For an app that links backports or a Swift runtime, it also writes each dependency's `.deb` beside it and adds the exact dependency to the app's `Depends`. The Cydia steps are in `references/cydia-repo.md`.

Read `PROJECT.md` first: `## Identity` gives the package name, version and maintainer; `## Publishing` says where the package goes. Package only after a green build (`app-build`) and the checks that the app claims (`app-test`).

## 1. Write the control file

Write it by hand for this app, at a path in the project, for example `packaging/control`, and name it on the target:

```lua
set_values("revenant.control", "packaging/control")
```

```
Package: <lower-case package name from PROJECT.md>
Architecture: iphoneos-arm
Name: <display name>
Maintainer: <Name> <email>
Section: Utilities
Description: <one line>
Depends: firmware (>= 6.0)
```

- `Package` and `Architecture` are required. `Architecture` is `iphoneos-arm` (PKG-3).
- `Depends` names what the app itself needs; the build adds the backports and the Swift runtime (PKG-2).
- Leave out `Version` and `Installed-Size` (PKG-1): the version is `set_version` in `xmake.lua`, or `revenant.version` on the target.

Other values, only when the app needs them: `revenant.maintainer-scripts` (a folder with `preinst`, `postinst`, `prerm`, `postrm`), `revenant.restart` (process names to restart), `revenant.licenses` (files copied to `/usr/share/doc/<Package>/`), `revenant.entitlements`.

## 2. Build the packages

```
mkdir -p .logs
xmake deb -y -v > .logs/deb.log 2>&1; echo "exit $?"
```

Read the log: one line `deb build/<Package>_<Version>_iphoneos-arm.deb` for the app, and one for each dependency the build wrote beside it, for example `org.revenant.backports_<release>+<hash>_iphoneos-arm.deb`. No `error:` line. A refusal names the file or the import; fix the cause (`app-build`, `references/failures.md`). A weak-import refusal is decided under IOS-7 (app-build).

## 3. Inspect each package

```
dpkg-deb -I build/<Package>_<Version>_iphoneos-arm.deb > .logs/deb-info.log
dpkg-deb -c build/<Package>_<Version>_iphoneos-arm.deb > .logs/deb-contents.log
```

Check in `-I`: `Package`, `Name`, `Architecture: iphoneos-arm`, `Maintainer` as `PROJECT.md` says; `Version` equal to the project version; `Installed-Size` present; `Depends` holding your entries and, for an app with backports, the exact `org.revenant.backports` version written beside it (PKG-2).

Check in `-c`: `./private/var/revenant/Applications/<Name>.app/` with the executable, `Info.plist` and the resources; `./Applications/<Name>.app` as a link to that folder; no source, no build output, and nothing of Apple's (IOS-9 (app-build)).

Record in `PROJECT.md`, `## Progress`: the `.deb` paths and the `Package`, `Version`, `Architecture` and `Depends` lines as `dpkg-deb -I` printed them.

## 4. Keep the packages together

An app's package does not install alone when it depends on another: the device refuses it until the dependency is there. Ship and install every `.deb` the step wrote for that version, together, in dependency order (`app-device` section 3, `references/cydia-repo.md`).

## 5. Versions

Raise the version for every package a device or a repository already holds: a changed package with the same version is taken for the same package (PKG-4). Keep the bundle identifier and package name fixed after the first install (PKG-6).

## 6. Publish in a Cydia repository

Only when `PROJECT.md` says so, and only after the user agrees to publishing (PKG-9). Follow `references/cydia-repo.md`: the Cydia fields, the directory, the index made with `dpkg-scanpackages -m`, the `Release` file, the local check, and the source added on a device. Every `.deb` of the version goes into the repository, dependencies included (PKG-8). Generate the index and release files; do not edit them (PKG-7).

## Traps

- `Version` in the control file: the build refuses it (PKG-1).
- `Depends: org.revenant.backports` written by hand: it goes stale; the build writes the exact version (PKG-2).
- Shipping only the app's `.deb`: ship every `.deb` the step wrote.
- `Architecture: armv7` or `iphoneos-armv7`: the package managers install only `iphoneos-arm`.
- Repacking a `.deb` with the host's `dpkg-deb -b` (PKG-10).
- A `.deb` published whose version is already on a device with other contents: raise the version (PKG-4).

## Rules

### PKG-1 — No version in the control file

The control file MUST NOT carry `Version` or `Installed-Size`; the build writes both, and refuses a control file that carries either. The version MUST come from `set_version` or from the target's `revenant.version`.

### PKG-2 — Dependencies come from the build

The control file MUST NOT name the backports or the Swift runtime in `Depends`. The build adds them at the exact version of the packages it writes beside the app, and every one of those `.deb` files MUST be shipped with the app.

### PKG-3 — Architecture

The control file MUST set `Architecture: iphoneos-arm`. The CPU architecture is in the binary, not in the control file.

### PKG-4 — A changed package is a new version

A package that a device or a repository already holds MUST get a higher version before it is shipped again. A changed package under the same version is taken for the same package.

### PKG-5 — Inspect before shipping

Before a package is installed or published, the agent MUST inspect it with `dpkg-deb -I` and `dpkg-deb -c`, and MUST check that `Package`, `Version`, `Architecture` and `Depends` are the values the project declares.

### PKG-6 — Identity is fixed

The bundle identifier and the package name MUST NOT change after the app is installed on a device, because the install refuses an app over one with another identifier.

### PKG-7 — Repository index

A Cydia repository MUST be indexed with `dpkg-scanpackages -m`, and its `Packages` and `Release` files MUST be generated, never edited by hand.

### PKG-8 — Repository contents

A repository MUST hold every `.deb` the build wrote for the version it publishes, the dependencies included, because no public repository carries the revenant packages. Each `.deb` MUST be copied by the name the build printed, never with a wildcard, because the build directory also holds older versions. A published `.deb` MUST NOT be deleted.

### PKG-10 — The build's own packages

A `.deb` shipped or published MUST be the file the build wrote. It MUST NOT be repacked with another tool, because the host's default compression is not the one the packages use.

### PKG-9 — Publishing needs the user

The agent MUST NOT publish a repository, push it or upload it without the user's yes.
