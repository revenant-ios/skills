# Reading each failure

Supplements [`docs/reference/toolchain/commands.md`](https://github.com/revenant-ios/revenant/blob/main/docs/reference/toolchain/commands.md), which is authoritative; where they disagree, that doc is right and this skill is a bug.

Each entry gives the message's meaning, the fix, and the rule. Each rule is cited by id.

## An import the release does not export

Printed as `these imports are not exported by the device's iOS:` followed by the image and the symbol. The code calls a symbol the SDK declares but the checked release does not export, bound strongly: the app would fail to load there. Fix the code by choosing an API the release has, a backport, or a guard (IOS-3, IOS-5, IOS-6 (app-build)). The minimum is the user's decision (IOS-1 (app-build)).

If the message names a whole library that nothing in the build supplies, a shared-library target is not bundled with `app.frameworks`, or the backport library is not added by `add_packages`.

## A weak import

Printed as a warning: an image weakly imports symbols the checked release does not export, each of which is NULL there. The compiler weak-linked a newer API because its declaration carries an availability mark. Every use must sit behind a guard (IOS-6 (app-build)). `xmake deb` refuses the image unless the target waives the check with a reason (IOS-7 (app-build)). Symbols the compiler emits itself (ARC entry points, the block runtime, emulated thread-local storage, wide atomics) are refused in every case; a missing `-fobjc-arc` on the link is the usual cause (OBJC-1 (app-objc)).

To see the packaging verdict without packaging, build as a release: `REVENANT_RELEASE=1 xmake -r -y -v`.

## A selector no class implements

Printed as a warning, not a refusal, that the image sends a selector no class of the release implements. Guard the send with `respondsToSelector:` on the receiver (IOS-6.2 (app-build)), or implement it. `xmake -v` lists them all when there are more than twelve. A selector that the app declares as guarded is silent in its binary: `revenant.guarded_selectors`.

## Firmware libraries are missing

The import check stops and says there are no libraries of the release at a path. Configure again (`xmake f -y`) so the iphoneos-firmware package installs; `xmake firmware` takes `classes` and `extract` only. If configure does not install the firmware, the release has no pin: see IOS-2 (app-build).

## The minimum was raised

Printed when an object records a later release than the target builds for: the linker raised the minimum, which it does when a startup object is missing. Every piece must be a target of this project, built with the toolchain's rules (BUILD-8 (app-build)).

## `Bad system call: 12`

A process dies with this before its own code runs. The binary was not built by the toolchain's rules. Rebuild it as a target with `revenant::app` or `revenant::daemon`, with the same flags as the app (BUILD-8 (app-build)).

## The toolchain in use is not the pinned one

The checkout commit or `xmake-addons.lock` names another toolchain than `PROJECT.md` records. Stop and tell the user; the lock stays as it is (BUILD-5 (app-build)).

## A toolchain package has no install folder

Printed by configure when a package's install folder is missing or empty, or its binary is gone: the shared package folder holds a stale or half-written install, usually from an interrupted install. Install the requirement again with `xmake require -y <pkg>`, then configure again. Never copy files into the folder by hand (REVIEW-9 (app-review), BUILD-6 (app-build)).

## A prompt waits for an answer

A run without `-y` stops at a confirmation and waits. Run it again with `-y` (BUILD-1 (app-build)).

## Package lock

`package(<name>) is being accessed by other processes, please wait!` means another install holds the package. It clears when that install ends. If it does not, find the xmake process with `pgrep -fl xmake`, and stop only one you started. The shared package folder is left alone (BUILD-6 (app-build)).

## Other refusals

- A package added under a name its `add_requires` does not carry: use the `alias` given to `add_requires`.
- `CFBundleExecutable` in `Info.plist` differs from the target name: match them or remove the key (BUILD-9 (app-build)).
- A resource named in `app.resources` that does not exist: fix the path.
- A project nested in another xmake project: run `xmake -P .` from the nested folder.
