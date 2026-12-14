---
name: app-review
description: Use when an app step is about to be handed to the user or its evidence recorded in PROJECT.md, to review the step's own changes for crutches such as stubs, disabled checks, silenced errors, private APIs and copied Apple files, and to decide what goes under Limits. Trigger: review, crutch, stub, silenced error, evidence, limits
---

# Self-review before handing over

Supplements [`docs/guides/toolchain/checks.md`](https://github.com/revenant-ios/revenant/blob/main/docs/guides/toolchain/checks.md), which is authoritative; where they disagree, that doc is right and this skill is a bug.

Review every step before its evidence goes into `PROJECT.md`. A finding is fixed, not explained. The requirements are in the Rules section below; this skill is the procedure.

## 1. Collect what the step changed

Read the project's files (sources, `xmake.lua`, `Info.plist`, resources, packaging files): `git diff` against the commit the step began with if the project is a git repository, else every file the step touched. Include anything outside the project the result depends on, such as a script run by hand or a file copied in, and the evidence to record: the log, the verdict line, the `.deb` path. Review the whole step, not only the last edit (REVIEW-1).

## 2. Scan

A grep finds the usual markers. It is a start, not the review:

```
grep -rnE 'TODO|FIXME|XXX|HACK|not implemented|disable-availability-checking|waive|\|\| true|2>/dev/null|method_exchangeImplementations|object_getIvar|valueForKey:@"_' \
  --exclude-dir=build --exclude-dir=.xmake --exclude-dir=.logs .
```

Read every hit in its context and judge it.

## 3. Judge each change

For each change, ask whether it is the native way or a way to make it look done. Check for each of these, and fix what matches:

- stand-ins for behaviour, hard-coded answers, empty bodies, branches for one case: REVIEW-2 (app-review);
- silenced warnings, errors or checks: REVIEW-3 (app-review);
- private API where a public one or a backport exists: REVIEW-4 (app-review);
- a waiver added to turn a build green: IOS-7 (app-build) and IOS-8 (app-build);
- `-fobjc-arc` on the compile without the link: OBJC-1 (app-objc);
- a file copied in, or code taken from these skills or another app: REVIEW-9 (app-review);
- anything of Apple's in the project: IOS-9 (app-build).

## 4. Fix, re-run, record

1. Fix each finding natively, then run again what the step needs: the build (`app-build`), the check on the release (`app-test`), the package (`app-package`) (REVIEW-5).
2. Only when the stack truly cannot do it natively, stop and say what is missing, on which release or device, what was measured, and what would remove the limit. Write the same under `## Limits` in `PROJECT.md`. Do not ship a workaround without the user's decision.
3. Copy the evidence lines from the output of the commands you ran (REVIEW-6).

## 5. Report

Say either `Self-review: clean`, with each finding fixed listed in one line, or `Self-review: limits left`, with each entry under `## Limits` first (REVIEW-8).

## Traps

- A green build taken as proof of the behaviour: it proves linking against the release. Only a check on the release proves the behaviour (TEST-2 (app-test)).

## Rules

### REVIEW-1 — Review the whole step

Before a step's evidence is recorded, the agent MUST review everything the step changed, not only the last edit.

### REVIEW-2 — No stand-ins for behaviour

Code MUST NOT stand in for behaviour with a stub, a fixed or hard-coded answer, an empty body, or a `TODO`, `FIXME` or "not implemented" marker. A branch MUST NOT exist to make one device, release or test input pass.

### REVIEW-3 — No silenced errors

The app MUST NOT switch off a warning or a check that reports a real problem: no `-w`, no `-Wno-` over a real warning, no `|| true` on a step whose failure matters, no empty `catch`, no ignored `NSError`.

### REVIEW-4 — Public API only

The app MUST use public API or a toolchain backport. A private class, selector or instance variable MAY be used only when the release has no public way, the user agreed, and the use is recorded as a limit.

### REVIEW-5 — Native fix first

A finding MUST be fixed natively, and the build, the check and the package MUST be run again after the fix. A limit MUST be reported to the user, with what is missing, on which release or device, and what removes the limit, and recorded under `Limits` in `PROJECT.md`.

### REVIEW-6 — Evidence is copied

Evidence recorded in `PROJECT.md` MUST be copied from the output of a command run in this step. A line that was not produced by such a command MUST NOT be recorded.

### REVIEW-7 — Apple's material stays outside

The review MUST check that no firmware, SDK header, framework or Apple artwork is in the project, as IOS-9 (app-build) says.

### REVIEW-9 — No copies in place of a build

A file the build produces MUST NOT be copied into the project in its place, such as a prebuilt binary, a library from another project or a plist from elsewhere. Code or files taken from these skills or from another app MUST NOT be pasted into the project; the project is written for this app.

### REVIEW-8 — Report the result

The agent MUST report a step as either clean, with each finding fixed listed in one line, or with the limits listed first.
