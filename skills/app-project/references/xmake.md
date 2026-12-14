# xmake for an app on revenant

Supplements [`docs/guides/getting-started.md`](https://github.com/revenant-ios/revenant/blob/main/docs/guides/getting-started.md), which is authoritative; where they disagree, that doc is right and this skill is a bug.

Reference for `app-project`, `app-build` and `app-package`. Rule values and their meanings are in [the rules reference](https://github.com/revenant-ios/revenant/blob/main/docs/reference/toolchain/rules.md), which is not repeated here.

## Where xmake keeps things

- `xmake.lua` is the project; `build/<plat>/<arch>/<mode>/` holds the output; `.xmake/` holds the configuration. Neither is source.
- Packages install into a folder shared by every project on the machine. Do not move it (BUILD-6 (app-build)).
- `xmake -P <dir>` from another folder writes `build/` into the folder you are in. Run xmake from the project folder. A project nested in another xmake project needs `xmake -P .` from its own folder.

## Targets

- Each device target carries its rule (`revenant::app`, `revenant::daemon`, `revenant::tweak`, `revenant::library`, `revenant::check`); the rule table is in the rules reference.
- Do not also call `set_kind`. A plain binary target has no revenant toolchain and fails on the Command Line Tools' SDK.
- `set_default(false)` keeps a target out of a bare `xmake`; build it by name: `xmake build -y -v <target>`.
- `add_deps("<target>")` builds and links another target of the project.

## Values

Set the values with `set_values` (one), or `add_values` (several). Their meanings are in the rules reference, with one exception:

- `app.url-scheme`: one URL scheme, replacing the plist's URL types.

## Architectures and releases

| Architecture | Lowest release | Devices |
| --- | --- | --- |
| armv6 | 2.0 to 4.2.1 | original iPhone, 3G, first iPod touch generations |
| armv7 | 3.0 and later | 3GS, 4, 4S, iPad 1 and 2, iPod touch 3 and 4 |
| armv7s | 6.0 and later | iPhone 5, 5c, iPad 4 |
| arm64 | 7.0 and later | 64-bit devices |

- A pair that no device runs is refused, and the refusal names the architectures that run it.
- Universal app: `add_values("apple.architectures", "armv7", "arm64")`. `xmake deb` builds each slice for its own first release, merges them and checks the merged binaries. Set `MinimumOSVersion` in the plist. This path is not verified end to end; read its first package log closely.

## Packages

- Require a package by name and alias, and add it to the target:

  ```lua
  add_requires("revenant@backports", {configs = {libraries = "UIKitBackports"}})
  target("App")
      add_packages("backports")
  ```

- Backports and SwiftUI take their SDK from `add_requireconfs("<name>", {configs = {apple_sdk = "26.2"}})`, which the project writes itself, as the root xmake.lua does for its wrappers.
- `add_requires("revenant@<name>", {alias = "<name>"})` names each package the project uses. With `set_policy("package.requires_lock", true)`, the resolved packages are written to `xmake-requires.lock`.
- `xmake where <package>` prints the folder a package is installed in.
- `xmake show -t <target>` prints a target's rules, flags and files. Use it to check a target before building.

## Scripts

- `xmake l -P . <script>.lua` runs a Lua script in the project. A script that calls xmake passes the task first: `xmake where -P DIR <package>`.
- `import("revenant.<module>")` imports a toolchain module. Modules are not for app code.
- Use `os.iorunv` or `os.execv` for a program, and check exit statuses; a silent failure is a refusal (REVIEW-3 (app-review)).

## Options

Options stand before the action and before the target names: `xmake build -y -v App`, not `xmake build App -y`. An option after a positional argument is read as one more name.
