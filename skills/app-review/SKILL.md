---
name: app-review
description: Use when an app step is about to be handed to the user or its evidence recorded in PROJECT.md, to review the step's own changes for crutches such as stubs, disabled checks, silenced errors, private APIs and copied Apple files, and to decide what goes under Limits. Trigger: review, crutch, stub, silenced error, evidence, limits
---

# Self-review before handing over

Supplements [`docs/guides/toolchain/checks.md`](https://github.com/revenant-ios/revenant/blob/main/docs/guides/toolchain/checks.md), which is authoritative; where they disagree, that doc is right and this skill is a bug.

Rules: `rules.md` next to this file, ids REVIEW-1 to REVIEW-9. Read it before the steps it governs.

Review every step before its evidence goes into `PROJECT.md`. A finding is fixed, not explained. The requirements are in `rules.md` here and in `../app-build/rules.md`; this skill is the procedure.

## 1. Collect what the step changed

Read the project's files (sources, `xmake.lua`, `Info.plist`, resources, packaging files): `git diff` against the commit the step began with if the project is a git repository, else every file the step touched. Include anything outside the project the result depends on, such as a script run by hand or a file copied in, and the evidence to record: the log, the verdict line, the `.deb` path. Review the whole step, not only the last edit (REVIEW-1 (rules.md)).

## 2. Scan

A grep finds the usual markers. It is a start, not the review:

```
grep -rnE 'TODO|FIXME|XXX|HACK|not implemented|disable-availability-checking|waive|\|\| true|2>/dev/null|method_exchangeImplementations|object_getIvar|valueForKey:@"_' \
  --exclude-dir=build --exclude-dir=.xmake --exclude-dir=.logs .
```

Read every hit in its context and judge it.

## 3. Judge each change

For each change, ask whether it is the native way or a way to make it look done. Check for each of these, and fix what matches:

- stand-ins for behaviour, hard-coded answers, empty bodies, branches for one case: REVIEW-2 (rules.md);
- silenced warnings, errors or checks: REVIEW-3 (rules.md);
- private API where a public one or a backport exists: REVIEW-4 (rules.md);
- a waiver added to turn a build green: IOS-7 and IOS-8 (../app-build/rules.md);
- `-fobjc-arc` on the compile without the link: OBJC-1 (../app-objc/rules.md);
- a file copied in, or code taken from these skills or another app: REVIEW-9 (rules.md);
- anything of Apple's in the project: IOS-9 (../app-build/rules.md).

## 4. Fix, re-run, record

1. Fix each finding natively, then run again what the step needs: the build (`app-build`), the check on the release (`app-test`), the package (`app-package`) (REVIEW-5 (rules.md)).
2. Only when the stack truly cannot do it natively, stop and say what is missing, on which release or device, what was measured, and what would remove the limit. Write the same under `## Limits` in `PROJECT.md`. Do not ship a workaround without the user's decision.
3. Copy the evidence lines from the output of the commands you ran (REVIEW-6 (rules.md)).

## 5. Report

Say either `Self-review: clean`, with each finding fixed listed in one line, or `Self-review: limits left`, with each entry under `## Limits` first (REVIEW-8 (rules.md)).

## Traps

- A green build taken as proof of the behaviour: it proves linking against the release. Only a check on the release proves the behaviour (TEST-2 (../app-test/rules.md)).
