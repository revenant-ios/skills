---
name: app-test
description: Use when proving that an app's code works on the old iOS releases it claims, by writing probes or a test app, running them in the revenant emulator or on the user's device, or running host tests and judging screenshots. Trigger: probe, check on the release, emulator, screenshot, negative control, host test
---

# Checks on the release

Supplements [`docs/guides/toolchain/checks.md`](https://github.com/revenant-ios/revenant/blob/main/docs/guides/toolchain/checks.md), which is authoritative; where they disagree, that doc is right and this skill is a bug.

A build that links proves the imports resolve. It does not prove the code works on the release. A check does: a small program that exercises one piece of the app on the chosen release, prints one line per expectation, and exits with the number of failures. 

Read `PROJECT.md` first: the releases to check, the devices, the backports, and the probes already recorded.

## 1. Kinds of check

| Kind | What it is | Where it runs | Rule |
| --- | --- | --- | --- |
| host test | logic in C or Foundation-only code | the Mac, with `xmake test` | TEST-1 |
| probe | a command-line program (`revenant::daemon`), no UIKit | emulator or device | TEST-2, TEST-3 |
| test app | a second, small application (`revenant::app`) for views and gestures | emulator (launched) or device | TEST-2 |

A probe needs no running application: use it for Foundation, data, parsing, networking code, backports of non-UI APIs and availability guards. A test app is needed for anything that needs a running `UIApplication`.

Each check exercises the app's own code, compiled from the same sources or linked from the same static library (TEST-10).

## 2. Decide the expectations first

Before running anything, write each expectation down: each newer API and how it is reached (backport, guard, or the older API), the answer each backport must give, and the persistence, formatting and parsing of what a server sends. The expected value comes from outside the code: the documentation, another release, or a recorded server answer (TEST-5).

## 3. The probe target

Add one target per probe beside the app's target:

```lua
target("probe-parse")
    add_rules("revenant::daemon")
    add_files("probes/parse.m", "src/Model.m")
    add_mflags("-fobjc-arc")
    add_ldflags("-fobjc-arc")
    add_frameworks("Foundation")
    set_values("revenant.control", "packaging/probe-parse-control")
```

The control file names the probe as its own package, so `xmake deb` of the app never includes it; its fields follow PKG-1 (app-package).

Write the program so that it prints `ok <name>` or `FAIL <name>: <what was seen>` on standard output, flushed after each line; prints `skip <name>: <reason>` where the environment cannot answer; installs an uncaught-exception handler that prints a `FAIL` line and flushes; and ends with `checks=<N> failures=<M>` as its last line, returning `M` (TEST-3).

Expect `build ok` and an `imports:` line in the probe's build log (`app-build`).

## 4. Run it in the emulator

The emulator is the package `emulator`, and it runs on macOS arm64 only. Configure the release to boot with the firmware it needs:

```
xmake f -p iphoneos -a armv7 --emulate_firmware=6.1.3+iPhone4.1 -y > .logs/configure-6.1.3.log 2>&1
xmake emulate install > .logs/emulate-install.log 2>&1
xmake emulate run /private/var/revenant/libexec/probe-parse > .logs/probe-6.1.3.log 2>&1; echo "exit $?"
```

`--emulate_firmware` takes `release+device`. Without it the firmware pinned for the architecture and `apple_minimum` is booted. The project includes the emulator with `includes("@addon/toolchain/emulate")` after the apple-ios include. The verdict is the last line of the run:

| Verdict | Meaning |
| --- | --- |
| `pass` | exit 0: no failure. The only verdict that counts as a pass |
| `fail(exit N)` | N checks failed; read the `FAIL` lines |
| `timeout` | the run exceeded `-s`: a deadlock or a wait with no timeout |
| `crash(signal N)` | read the frames: `xmake emulate debug /private/var/revenant/libexec/<probe>` |
| `boot-blocked(...)` | the emulated system never ran the probe; not the probe's failure |

The releases the emulator boots are the pinned armv7 firmware of IOS-2 (app-build); any other release needs a device.

Run each probe on every release the app claims that the emulator boots. Record the verdict line copied from the log (REVIEW-6 (app-review)).

## 5. The test app

A test app is a second target with `revenant::app`, its own bundle identifier (the app's plus `.test`) and its own control file. Its `NSLog` lines reach the device log only while a USB log is streamed, so write the report to a file: at start, `freopen(path, "w", stdout)` and `setvbuf(stdout, NULL, _IOLBF, 0)` with the path under `/var/mobile`; print with `printf` and `fflush`; end with `checks=<N> failures=<M>` and a line `done`. A file without `done` means the app stopped early.

Launch it in the emulator with the bundle identifier, and read its output:

```
xmake emulate launch com.example.app.test tap 160 240 until-exit > .logs/launch.log 2>&1
xmake emulate log FAIL                    # the run's output, filtered
xmake emulate shot .logs/launch.png       # the last frame
```

`launch` installs the app and has SpringBoard start it. Steps are in points: `tap X Y`, `drag X1 Y1 X2 Y2`, `home`, `until-exit`. The emulator cannot show the keyboard, the camera, location, the cellular radio or audio; those need the device (DEV-10 (app-device)).

## 6. The negative control

For each probe, run once with one expectation made wrong, for example through an argument that flips one check. That run must print `FAIL` for that expectation, end with `failures=1`, and the verdict must be `fail(exit 1)` (TEST-4). For an availability guard, the control is the lowest release itself: the guarded API must be absent there and the guard's `else` branch must run.

## 7. Waiting

Waiting follows OBJC-6 (app-objc) and TEST-6 (app-test): wait off the main thread on a semaphore with a timeout, and count a timeout as `FAIL`.

## 8. Host tests

Logic that needs no iOS framework can be tested on the Mac. The host target is built for the Mac, so it sets its own platform and carries no revenant rule:

```lua
target("logic-host-test")
    set_kind("binary")
    set_plat("macosx")
    set_arch("arm64")
    set_default(false)
    add_files("tests/logic_test.c", "src/logic.c")
    add_tests("default")
```

`xmake test -y -v logic-host-test/default > .logs/test.log 2>&1` runs it. Report the result as host-only (TEST-1). Do not declare `add_tests` on a device target: `xmake test` would try to run it on the Mac.

## 9. Screenshots

A screenshot is not a check by itself. Say what was judged by eye, and enlarge it as TEST-8 (app-test) says. Look at the text clipping, the overlap of views and the fill colours.

## 10. Record

In `PROJECT.md`, `## Progress`: each probe's verdict per release, the negative control's verdict, and the test app's result, all copied from the logs. Then `app-device` for the device run, or `app-package`.

## Traps

- A green host test reported as proof of the release (TEST-1).
- A probe built with the Mac's `clang` (BUILD-8 (app-build)).
- An expectation copied from the first run's output (TEST-5).
- A `boot-blocked` verdict counted as a failed probe.

## Rules

### TEST-1 — Host tests prove logic only

A test run on the Mac MUST be reported as proof of the logic only. Why: the Mac's Foundation and compiler are not the release's libraries.

### TEST-2 — Release code is checked on the release

Code that calls UIKit, Foundation or another system library MUST be checked by a probe run on each release the app claims, on an emulator or a device. A build that links is not such a check.

### TEST-3 — Probe shape

A probe MUST print one line per expectation, flush after each line, and end with a count of failures that it returns as its exit status. A crash MUST count as a failure. Where the environment cannot answer, the check MUST print `skip` with the reason, never `ok`.

### TEST-4 — Negative control

Each probe MUST be run once with one expectation made wrong, and that run MUST fail. A check that has never failed is not evidence.

### TEST-5 — Expected values

An expected value MUST come from outside the code under test: the documentation, the behaviour of another release, or a recorded server answer. A value copied from the first run is not an expectation.

### TEST-6 — Waiting

Code MUST NOT wait on the main queue from the main thread, and MUST NOT spin a run loop on a thread without sources. A wait off the main thread MUST have a timeout, and a timeout MUST count as a failure.

### TEST-7 — Emulator verdicts

A run on the emulator MUST be reported with its verdict, and only `pass` (exit status 0) counts as a pass. A `boot-blocked` verdict MUST NOT be counted against the probe, and the release MUST be one whose firmware the project requires.

### TEST-8 — Screenshots

A screenshot MUST NOT be the only evidence of a visual result: the agent MUST describe what it checked and say which part was judged by eye. An image MUST be enlarged with nearest-neighbour scaling only.

### TEST-9 — Test code is removed

A probe or test app MUST be uninstalled from the device and its data removed when its check is done, as DEV-8 (app-device) says.

### TEST-10 — Checks call the app's code

A check MUST exercise the app's own code: it is compiled from the same sources, or linked from the same static library. Its code MUST NOT be a copy of the code under test.
