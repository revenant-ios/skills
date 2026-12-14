---
name: app-package
description: Use when turning a green, checked app into a Debian package for a jailbroken device with xmake deb, writing or changing its control file, inspecting the .deb with dpkg-deb, or publishing it in the user's own Cydia repository. Trigger: xmake deb, control file, .deb, dpkg-deb, Cydia repository
---

# The Debian package

Supplements [`docs/reference/toolchain/packages.md`](https://github.com/revenant-ios/revenant/blob/main/docs/reference/toolchain/packages.md), which is authoritative; where they disagree, that doc is right and this skill is a bug.

Rules: `rules.md` next to this file, ids PKG-1 to PKG-10. Read it before the steps it governs.

`xmake deb` builds the project, strips and signs the binaries, checks every import as a release build, and writes one `.deb` per control file. For an app that links backports or a Swift runtime, it also writes each dependency's `.deb` beside it and adds the exact dependency to the app's `Depends`. Rules cited below are in `rules.md` here or in the linked skill's `rules.md`. The Cydia steps are in `references/cydia-repo.md`.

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

- `Package` and `Architecture` are required. `Architecture` is `iphoneos-arm` (PKG-3 (rules.md)).
- `Depends` names what the app itself needs; the build adds the backports and the Swift runtime (PKG-2 (rules.md)).
- Leave out `Version` and `Installed-Size` (PKG-1 (rules.md)): the version is `set_version` in `xmake.lua`, or `revenant.version` on the target.

Other values, only when the app needs them: `revenant.maintainer-scripts` (a folder with `preinst`, `postinst`, `prerm`, `postrm`), `revenant.restart` (process names to restart), `revenant.licenses` (files copied to `/usr/share/doc/<Package>/`), `revenant.entitlements`.

## 2. Build the packages

```
mkdir -p .logs
xmake deb -y -v > .logs/deb.log 2>&1; echo "exit $?"
```

Read the log: one line `deb build/<Package>_<Version>_iphoneos-arm.deb` for the app, and one for each dependency the build wrote beside it, for example `org.revenant.backports_<release>+<hash>_iphoneos-arm.deb`. No `error:` line. A refusal names the file or the import; fix the cause (`app-build`, `references/failures.md`). A weak-import refusal is decided under IOS-7 (../app-build/rules.md).

## 3. Inspect each package

```
dpkg-deb -I build/<Package>_<Version>_iphoneos-arm.deb > .logs/deb-info.log
dpkg-deb -c build/<Package>_<Version>_iphoneos-arm.deb > .logs/deb-contents.log
```

Check in `-I`: `Package`, `Name`, `Architecture: iphoneos-arm`, `Maintainer` as `PROJECT.md` says; `Version` equal to the project version; `Installed-Size` present; `Depends` holding your entries and, for an app with backports, the exact `org.revenant.backports` version written beside it (PKG-2).

Check in `-c`: `./private/var/revenant/Applications/<Name>.app/` with the executable, `Info.plist` and the resources; `./Applications/<Name>.app` as a link to that folder; no source, no build output, and nothing of Apple's (IOS-9 (../app-build/rules.md)).

Record in `PROJECT.md`, `## Progress`: the `.deb` paths and the `Package`, `Version`, `Architecture` and `Depends` lines as `dpkg-deb -I` printed them.

## 4. Keep the packages together

An app's package does not install alone when it depends on another: the device refuses it until the dependency is there. Ship and install every `.deb` the step wrote for that version, together, in dependency order (`app-device` section 3, `references/cydia-repo.md`).

## 5. Versions

Raise the version for every package a device or a repository already holds: a changed package with the same version is taken for the same package (PKG-4 (rules.md)). Keep the bundle identifier and package name fixed after the first install (PKG-6 (rules.md)).

## 6. Publish in a Cydia repository

Only when `PROJECT.md` says so, and only after the user agrees to publishing (PKG-9 (rules.md)). Follow `references/cydia-repo.md`: the Cydia fields, the directory, the index made with `dpkg-scanpackages -m`, the `Release` file, the local check, and the source added on a device. Every `.deb` of the version goes into the repository, dependencies included (PKG-8 (rules.md)). Generate the index and release files; do not edit them (PKG-7 (rules.md)).

## Traps

- `Version` in the control file: the build refuses it (PKG-1).
- `Depends: org.revenant.backports` written by hand: it goes stale; the build writes the exact version (PKG-2).
- Shipping only the app's `.deb`: ship every `.deb` the step wrote.
- `Architecture: armv7` or `iphoneos-armv7`: the package managers install only `iphoneos-arm`.
- Repacking a `.deb` with the host's `dpkg-deb -b` (PKG-10 (rules.md)).
- A `.deb` published whose version is already on a device with other contents: raise the version (PKG-4).
