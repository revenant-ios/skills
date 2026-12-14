---
name: app-review
description: Use when an app step is about to be handed to the user or its evidence recorded in PROJECT.md, to review the step's own changes for crutches such as stubs, disabled checks, silenced errors, private APIs and copied Apple files, and to decide what goes under Limits.
---

# Self-review before handing over

Review every step before its evidence goes into `PROJECT.md`. A finding is fixed, not explained. The requirements are in `../../rules/review.md` and the iOS limits in `../../rules/ios.md`; this skill is the procedure.

## 1. Collect what the step changed

- The project's files: sources, `xmake.lua`, `Info.plist`, resources, packaging files. If the project is a git repository, read `git diff` against the commit the step began with. Otherwise read every file the step touched.
- Anything outside the project that the result depends on: a script run by hand, a file copied in.
- The evidence to record: the log, the verdict line, the `.deb` path.

Review the whole step, not only the last edit: a crutch added early survives otherwise (REVIEW-1 (../../rules/review.md)).

## 2. Scan

A grep finds the usual markers. It is a start, not the review:

```
grep -rnE 'TODO|FIXME|XXX|HACK|not implemented|disable-availability-checking|waive|\|\| true|2>/dev/null|method_exchangeImplementations|object_getIvar|valueForKey:@"_' \
  --exclude-dir=build --exclude-dir=.xmake --exclude-dir=.logs .
```

Every hit is read in context and judged.

## 3. Judge each change

For each change, ask: is this the native, correct way, or a way to make it look done? The table lists what counts as a crutch.

| Look for | A crutch when | Native when |
| --- | --- | --- |
| literal values (sizes, offsets, colours, versions) | they stand in for something the system provides or the app can measure | a design decision, or read at run time |
| `nil`, `NO`, `0`, an empty body | they replace behaviour the app was asked to have | they are the true answer for that case |
| a branch on one device, one release or one test input | it makes one case pass | the behaviour really differs, and a runtime test decides it (IOS-6 (../../rules/ios.md)) |
| private classes, selectors, ivars, swizzling | a public API or a backport does the job | no public way exists, the user agreed, and it is under Limits (REVIEW-4 (../../rules/review.md)) |
| a waiver of a check | it was added to make a build green | IOS-7 and IOS-8 (../../rules/ios.md) hold, with the reason written |
| `-w`, `-Wno-`, `|| true`, an empty `catch`, an ignored error | always | never (REVIEW-3 (../../rules/review.md)) |
| `-fobjc-arc` on compile but not on link | always (OBJC-1 (../../rules/objc.md)) | both flags present |
| a file copied in place of a build step | always | the build produces it |
| code or files taken from these skills or from another app | always: write this app's own | a single line a skill gives for a step, used as written |
| evidence that no command in this step produced | always (REVIEW-6 (../../rules/review.md)) | the recorded line is in the output of a command you ran |
| anything of Apple's in the project | always (IOS-9 (../../rules/ios.md)) | never |

## 4. Fix, re-run, record

1. Fix each finding natively. Then run again everything the step needs: the build (`app-build`), the check on the release (`app-test`), the package (`app-package`). A fix that was not re-run is not a fix (REVIEW-5 (../../rules/review.md)).
2. Only when the stack truly cannot do it natively, stop: say what is missing, on which release or device, what was measured, and what would remove the limit. Write the same under `## Limits` in `PROJECT.md`. Do not ship the workaround without the user's decision. Difficulty is not a reason.
3. Copy the evidence lines from the output of the commands you ran, never from memory (REVIEW-6 (../../rules/review.md)).

## 5. Report

Say one of two things:

- `Self-review: clean`, with each finding fixed listed in one line; or
- `Self-review: limits left`, with each entry under `## Limits` first (REVIEW-8 (../../rules/review.md)).

## Traps

- Reviewing only the last edit.
- A green build taken as proof of the behaviour: it proves linking against the release. Only a check on the release proves the behaviour (TEST-2 (../../rules/test.md)).
- Recording a log line from memory.
