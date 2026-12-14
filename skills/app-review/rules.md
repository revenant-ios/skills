# Self-review: no crutches

The rules of the `app-review` skill (REVIEW-1 to REVIEW-9). Read them with its `SKILL.md`, before the steps they govern.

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

The review MUST check that no firmware, SDK header, framework or Apple artwork is in the project, as IOS-9 says.

### REVIEW-9 — No copies in place of a build

A file the build produces MUST NOT be copied into the project in its place, such as a prebuilt binary, a library from another project or a plist from elsewhere. Code or files taken from these skills or from another app MUST NOT be pasted into the project; the project is written for this app.

### REVIEW-8 — Report the result

The agent MUST report a step as either clean, with each finding fixed listed in one line, or with the limits listed first.
