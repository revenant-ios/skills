---
name: app-project
description: Use when starting an app for old iOS in an empty directory or adding its xmake.lua and Info.plist: interview the user about the app and its releases, record the decisions in PROJECT.md, then write the toolchain pin, the app target, Info.plist and icons. Trigger: new app, interview, PROJECT.md, xmake.lua, Info.plist, icons
---

# Interview, then the project

Supplements [`docs/reference/toolchain/rules.md`](https://github.com/revenant-ios/revenant/blob/main/docs/reference/toolchain/rules.md), which is authoritative; where they disagree, that doc is right and this skill is a bug.

Nothing is created before the interview ends. Its output is `PROJECT.md`, which every later step reads. xmake basics, packages and scripts: `references/xmake.md`.

## 1. Look before asking

- If `PROJECT.md` exists, this is a resumed interview: read it and ask only what it leaves open. If `answers.md` exists, read it in full and match each answer to a question below.
- Facts are looked up, not asked: the host (`uname -sm`, `sw_vers`, `xcode-select -p`, `brew`), free disk (`df -h ~`), and what the toolchain supports (IOS-1 (app-build), IOS-2 (app-build)). The user answers decisions only.

## 2. Rounds

Ask every question whose prerequisites are settled in one round. Number them Q1, Q2 and so on across the whole interview. Each question states what depends on it, lists the options, and gives a recommended answer with a one-line reason. Recompute the open questions after each round and ask again until none is open.

## 3. The questions

1. **Purpose.** What the app does in one sentence; each screen in one line; the data it keeps; whether it uses the network. Recommend the smallest first version that is still the app asked for.
2. **Lowest release** (`apple_minimum`). Recommend the lowest release the purpose needs. A Swift app needs 6.0 or later (SWIFT-4 (app-swift)).
3. **Releases to check.** Say which releases the emulator boots and which need a device. Promise only the checks the toolchain can run (IOS-2 (app-build)).
4. **Devices.** By model identifier: iPhone 3GS `iPhone2,1`, 4 `iPhone3,1`, 4S `iPhone4,1`, iPad 2 `iPad2,1`, iPod touch 4 `iPod4,1`. Ask whether the user has a jailbroken device and which.
5. **Architecture.** armv7 covers every device from the 3GS on. Ask for armv6 or armv7s only when a device needs it (see `references/xmake.md`).
6. **Language.** Objective-C, or Swift for a minimum of 6.0 or later. Swift choices, SwiftUI and Combine are in `app-swift`.
7. **Frameworks and APIs.** For each API newer than the lowest release, decide a backport, the release's older API, or a guard (IOS-5 (app-build)).
8. **Identity.** Display name; bundle identifier (reverse DNS, in the user's own domain); version; the package name, which is usually the bundle identifier; the maintainer as `Name <email>`; the icon, which is the user's PNG or one drawn for this app, never Apple's.
9. **Publishing.** The `.deb` only, installed on the user's device, or the user's own Cydia repository, and where it is hosted.

When the list is complete, show it as one list and ask the user to confirm. Corrections reopen the questions that depend on them.

## 4. Write PROJECT.md

Write it at the project root, in the user's words:

- `## App`: purpose, screens, data, network.
- `## Target`: `apple_minimum`, releases to check, devices, architectures.
- `## Code`: language, interface, frameworks, backports (each with the API that needs it).
- `## Identity`: name, bundle identifier, version, package name, maintainer, icon.
- `## Publishing`.
- `## Progress`: one line per step, filled with evidence by each later skill.
- `## Limits`: empty at first; every step writes what the toolchain cannot do here (REVIEW-5 (app-review)).

If nobody can answer, write the open questions with your recommendations under `## Open questions` and create nothing else.

## 5. Write xmake.lua

Write the file yourself, one decision per line, in this order:

```lua
set_project("<package name>")
set_version("1.0.0")
set_policy("package.requires_lock", true)

local REVENANT_PATH = "<absolute path of the revenant checkout, recorded in PROJECT.md>"
add_repositories("revenant " .. REVENANT_PATH)
set_config("apple_minimum", "<lowest release from PROJECT.md>")
includes(path.join(REVENANT_PATH, "toolchain"))
includes(path.join(REVENANT_PATH, "toolchain", "includes", "apple-ios"))
on_config(function () import("revenant.binding", {anonymous = true}).check() end)

set_defaultplat("iphoneos")
set_defaultarchs("iphoneos|<architecture>")
```

The toolchain comes from a revenant checkout today, and the checkout's commit goes into `PROJECT.md` (BUILD-3 (app-build)). The released addon does not install the current toolchain: the `v0.8.x` addons in `addons/r/revenant/xmake.lua` of the repository are not used. Set `apple_minimum` before the includes. Commit the two locks the build writes (BUILD-4 (app-build)).

The planned pin, once the toolchain repository has a tag, replaces the checkout with `add_repositories("revenant https://github.com/revenant-ios/toolchain.git toolchain-repo-<X>")`, `add_addons("revenant v<X>")` and `includes("@addon/revenant/revenant", "@addon/revenant/apple-ios")`. No such tag exists yet.

## 6. Write the app target

```lua
target("<Name>")
    add_rules("revenant::app")
    add_files("src/*.m")
    add_frameworks("UIKit", "Foundation", "CoreGraphics")
    add_mflags("-fobjc-arc")
    add_ldflags("-fobjc-arc")
    set_values("app.plist-file", "Info.plist")
    set_values("app.resources", "resources")
```

The ARC flags on compile and link are both required (OBJC-1 (app-objc)). The target name is the executable's and the bundle's name. `apple.architectures` only for a universal app, then check each slice's release (`references/xmake.md`).

## 7. Write Info.plist

Write it by hand as an XML property list:

- `CFBundleIdentifier`: required. The toolchain does not derive it (BUILD-9 (app-build)).
- `CFBundlePackageType` = `APPL`; `UIDeviceFamily` with `1` for iPhone and `2` for iPad; `UIRequiredDeviceCapabilities` with `armv7`.
- `CFBundleDisplayName` if it differs from the target name; the icon and launch-image names; the orientations.
- Leave `MinimumOSVersion`, the version keys and the executable name to the toolchain, unless the target is universal.

`plutil -lint Info.plist` must print `OK`.

## 8. Icons and launch images

There is no asset catalog compiler: icons and launch images are PNG files in `resources/`. Sizes: `Icon.png` 57x57, `Icon@2x.png` 114x114, `Icon-72.png` 72x72, `Icon-72@2x.png` 144x144, `Default.png` 320x480, `Default@2x.png` 640x960, `Default-568h@2x.png` 640x1136. Resize with `sips -z <h> <w> <in> --out <out>`, and check with `file resources/*.png`.

## 9. Check the configure

```
xmake f -y > .logs/configure.log 2>&1 && xmake show -t <Name> > .logs/show.log
```

`xmake show` must list `revenant::app` among the rules and `-fobjc-arc` under both flag lists. Refusals at this step name the missing `apple_minimum`, the missing include, or a release and architecture pair that no device runs; fix the file or return to the interview.

## 10. Record

In `PROJECT.md` under `## Progress`: the target, the releases and architectures, `plutil -lint`, the `xmake show` line. Then `app-objc` or `app-swift` for the code.

## Traps

- `-fobjc-arc` on compile without the link (OBJC-1 (app-objc)).
- A storyboard, nib or `.xcassets` in the project: nothing compiles them.
- An Xcode `Info.plist` with `$(PRODUCT_BUNDLE_IDENTIFIER)`: write literal values.
- An interview answer that the stack cannot meet: ask again, do not pick another pair silently.

The interview approach is adapted from the grilling and grill-me skills of mattpocock/skills (MIT); see THIRD-PARTY.md.
