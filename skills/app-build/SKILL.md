---
name: app-build
description: Use when an app's sources, xmake.lua or Info.plist have changed, or a build fails, hangs or prints warnings, to run the build, read its log, and check the bundle against the release. Trigger: xmake build, build log, build ok, imports, warnings, bundle check, build failures
---

# Build and read what the build says

Supplements [`docs/reference/toolchain/commands.md`](https://github.com/revenant-ios/revenant/blob/main/docs/reference/toolchain/commands.md), which is authoritative; where they disagree, that doc is right and this skill is a bug.

Rules: `rules.md` next to this file, ids BUILD-1 to BUILD-9 and IOS-1 to IOS-10. Read it before the steps it governs.

A green build proves more than a link: every binary is checked where it links (minimum release, Thumb interworking, system calls, `__PAGEZERO`), and the finished bundle is checked against the release's own libraries. The SDK's headers say nothing about an old release; the import check is the truth. Rules cited below are in `rules.md` here or in the linked skill's `rules.md`.

Read `PROJECT.md` first. The configure from `app-setup` must have succeeded.

## 1. Build

```
mkdir -p .logs
xmake -y -v > .logs/build.log 2>&1; echo "exit $?"
```

- Always `-y` and `-v`, and a log file, read in full (BUILD-1, BUILD-2 (rules.md)). The first build after configure is quick. A build that adds a package can build it from source first.
- `xmake -r -y -v` rebuilds every file of the project. `xmake f -c -y` re-resolves the configuration after a change to `add_requires` or to a package's configs.
- A build that is not green is not evidence. Do not record it.

## 2. Read the log

```
grep -n 'build ok' .logs/build.log
grep -n '^.*imports: ' .logs/build.log
grep -n 'warning: ' .logs/build.log
grep -n 'error' .logs/build.log
```

Green means all three hold (BUILD-2 (rules.md)):

- a line `build ok`;
- a line `imports: every non-weak import of the armv7 slices of N binaries resolves against M exports`. Its absence means the import check did not run;
- no `warning:` that you have not read. Weak-import and selector warnings print after `build ok`.

## 3. Check the bundle

The bundle is `build/iphoneos/armv7/release/<Name>.app`:

```
plutil -lint build/iphoneos/armv7/release/<Name>.app/Info.plist
plutil -p build/iphoneos/armv7/release/<Name>.app/Info.plist | grep -E 'CFBundleIdentifier|MinimumOSVersion'
otool -l build/iphoneos/armv7/release/<Name>.app/<Name> | grep -A3 LC_VERSION_MIN_IPHONEOS
```

The `otool` line must show the `apple_minimum` the project sets. The resources and PNG files must be present.

Record in `PROJECT.md`, `## Progress`: the log path, the `build ok` line and the `imports:` line, copied from the log.

## 4. Failures

Read `references/failures.md` for each message. In brief:

- An import the release does not export is a refusal. Fix the code: use the release's API, a backport, or a guard (IOS-3, IOS-5, IOS-6 (rules.md)). The minimum and any waiver are the user's decision (IOS-1, IOS-8 (rules.md)).
- A weak import is a warning now and a refusal at packaging. Guard each use (IOS-7 (rules.md)).
- A selector no class implements is a warning: guard the send.
- A missing firmware library stops the import check: configure again so the package installs (`app-setup`). A build that stops at a prompt: run it again with `-y`.

## 5. Waiting and locks

A build that makes no progress for a long time may be waiting for another `xmake` on the same project. Check with `pgrep -fl xmake`, and stop only the process you started (BUILD-7 (rules.md)). A compiler build prints little for long stretches: check `pgrep -fl 'clang|ninja|cmake'` before stopping anything.

## 6. Worktrees

An app in a git worktree builds with `xmake -P .` from the worktree, which has its own `xmake.lua` and `build/`. Remove a worktree only after its work is merged and its build is gone.

## 7. Record

Put the build line in `PROJECT.md`, `## Progress`, then follow `app-test`.

## Traps

- Reading only the last line: the warnings come after `build ok`.
- A waiver or a raised minimum to get green: fix the call (REVIEW-2, REVIEW-3 (../app-review/rules.md)).
- `xmake require --force` or a deleted package to fix a build: never (BUILD-6 (rules.md)).
- A second `xmake` in the same project to check progress: the two lock each other.
