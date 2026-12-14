# xmake for an app on revenant

Reference for `app-project`, `app-build` and `app-package`. Rules cited here are in `../../../rules/`.

## Where xmake keeps things

- `xmake.lua` is the project; `build/<plat>/<arch>/<mode>/` holds the output; `.xmake/` holds the configuration. Neither is source.
- Packages install into a folder shared by every project on the machine. Do not move it (BUILD-6 (../../../rules/build.md)).
- `xmake -P <dir>` from another folder writes `build/` into the folder you are in. Run xmake from the project folder. A project nested in another xmake project needs `xmake -P .` from its own folder.

## Targets

- A target that runs on the device carries a revenant rule: `revenant::app` (an application), `revenant::daemon` (a command-line program, installed under `/private/var/revenant/libexec`), `revenant::tweak` (a MobileSubstrate dylib), `revenant::library` (a shared library the application bundles), `revenant::check`.
- Do not also call `set_kind`. A plain binary target has no revenant toolchain and fails on the Command Line Tools' SDK.
- `set_default(false)` keeps a target out of a bare `xmake`; build it by name: `xmake build -y -v <target>`.
- `add_deps("<target>")` builds and links another target of the project.

## Rule values

| Value | Read by | Meaning |
| --- | --- | --- |
| `app.plist-file` | `revenant::app` | the `Info.plist` path |
| `app.resources` | `revenant::app` | folders copied flat into the bundle, or files |
| `app.frameworks` | `revenant::app` | shared-library packages copied into `Frameworks/` |
| `app.url-scheme` | `revenant::app` | one URL scheme, replacing the plist's URL types |
| `apple.architectures` | any | the slices of a universal app (`add_values`) |
| `apple.compat` | any | calls renamed to the `apple-compat` shims (`add_values`) |
| `revenant.control` | any | the Debian control file of the package |
| `revenant.version` | any | the package version when it differs from `set_version` |
| `revenant.entitlements` | any | the entitlements plist that `ldid` signs in |
| `revenant.restart` | any | process names the package's post-install restarts |
| `revenant.waive.<check>` | any | waives one named check with a reason (IOS-7, IOS-8 (../../../rules/ios.md)) |
| `revenant.guarded_selectors` | any | selectors that are sent only behind a guard, so the import check stays quiet about them |
| `swift.module`, `swift.flags` | `revenant::swift` | the module name and compiler flags |
| `emulate.network`, `emulate.timing` | `xmake emulate` | network mode and time strictness of emulated runs |

Set the values with `set_values` (one), or `add_values` (several).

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

- `add_requires("revenant@<name>", {alias = "<name>"})` names each package the project uses. With `set_policy("package.requires_lock", true)`, the resolved packages are written to `xmake-requires.lock`.
- `xmake where <package>` prints the folder a package is installed in.
- `xmake show -t <target>` prints a target's rules, flags and files. Use it to check a target before building.

## Scripts

- `xmake l -P . <script>.lua` runs a Lua script in the project. A script that calls xmake passes the task first: `xmake where -P DIR <package>`.
- `import("revenant.<module>")` imports a toolchain module. Modules are not for app code.
- Use `os.iorunv` or `os.execv` for a program, and check exit statuses; a silent failure is a refusal (REVIEW-3 (../../../rules/review.md)).

## Options

Options stand before the action and before the target names: `xmake build -y -v App`, not `xmake build App -y`. An option after a positional argument is read as one more name.
