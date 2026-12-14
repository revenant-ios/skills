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

Each skill is a procedure. The requirements it follows are in [`rules/`](rules/README.md), and each skill cites them by id.

## Rules

`rules/` holds the requirements, one file per area, each article with an id such as `IOS-2`. The skills cite these ids and link the files.

To apply the rules in your own project, copy `rules/` into the project's `.claude/rules/`:

```
mkdir -p .claude/rules && cp -r <plugin folder>/rules/* .claude/rules/
```

Claude Code loads each rule file from `.claude/rules/` on its own. A file without `paths:` front matter is loaded at the start of every session, with the same priority as `CLAUDE.md`. A file with `paths:` is loaded when Claude reads a file that matches one of its patterns. The objective-C rules and the Swift rules have `paths:` and load only for their sources. The plugin itself does not load `rules/`: a plugin has no rules component, so the copy is the way the rules reach a project.

## Requirements of the platform

- A Mac for building. The emulator runs on macOS arm64 only.
- The toolchain's first configure downloads the toolchain's packages and the firmware of each pinned release from Apple's servers. Nothing of Apple's is stored in a project.
- A real jailbroken device is needed for anything the emulator does not cover: keyboard, camera, location, radio, audio.

## Licence

MIT, see `LICENSE`. Material derived from other projects keeps its own licence; see [`THIRD-PARTY.md`](THIRD-PARTY.md).
