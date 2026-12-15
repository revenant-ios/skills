# revenant skills

Claude Code skills for building apps for old iOS devices with [revenant](https://github.com/revenant-ios/revenant): the iPhone 3GS to 4S, the iPad 1 and 2, the iPod touch, on armv7. The toolchain builds the app with xmake, checks it against the device's own libraries, and packages a `.deb` for a jailbroken device or a Cydia repository.

## Install

In Claude Code:

```
/plugin marketplace add revenant-ios/skills
/plugin install revenant@revenant-ios
```

Then start in an empty directory and describe the app. The first step is an interview: the skills create nothing until the decisions are confirmed.

## The skills, by step

| Step | Skill | Ends with |
| --- | --- | --- |
| 1. Interview and project | `app-project` | `PROJECT.md`, `xmake.lua`, `Info.plist` |
| 2. Mac and first configure | `app-setup` | the tools installed and a configure that exits 0 |
| 3. Code | `app-objc`, `app-swift` | the sources, written for the chosen releases |
| 4. Build | `app-build` | a log with `build ok` and the `imports:` line |
| 5. Check on the release | `app-test` | probe verdicts and a negative control per release |
| 6. Package | `app-package` | a `.deb` whose fields were inspected |
| 7. Deliver | `app-device`, `app-package` | installed on the user's device, or published in their repository |
| Any time before a step is recorded | `app-review` | self-review: clean, or limits written down |

Each skill is a procedure. Its requirements are in a `## Rules` section at the end of its `SKILL.md`, and the procedure cites them by id.

## Rules

Each article has an id, `AREA-n`. A skill cites its own rules by bare id, and a citation of another skill's rule names that skill, for example `BUILD-4 (app-build)`. The rules travel with the plugin: installing it is enough, nothing is copied.

Keywords follow RFC 2119. Ids are never reused.

| Prefix | Skill |
| --- | --- |
| `IOS`, `BUILD` | `app-build` |
| `OBJC` | `app-objc` |
| `SWIFT` | `app-swift` |
| `TEST` | `app-test` |
| `DEV` | `app-device` |
| `PKG` | `app-package` |
| `REVIEW` | `app-review` |

## Requirements of the platform

- A Mac for building. The emulator runs on macOS arm64 only.
- A project takes the toolchain as an xmake addon pinned by commit from `revenant-ios/toolchain`, with the packages of the toolchain and of revenant named by the locks the build writes.
- The toolchain's first configure downloads the toolchain's packages and the firmware of each pinned release from Apple's servers. Nothing of Apple's is kept in a project.
- A real jailbroken device is needed for anything the emulator does not cover: keyboard, camera, location, radio, audio.

## Licence

MIT, see `LICENSE`. Material derived from other projects keeps its own licence; see [`THIRD-PARTY.md`](THIRD-PARTY.md).
