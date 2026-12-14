# Tests and checks on the release

The rules of the `app-test` skill (TEST-1 to TEST-10). Read them with its `SKILL.md`, before the steps they govern.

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

A probe or test app MUST be uninstalled from the device and its data removed when its check is done, as DEV-8 says.

### TEST-10 — Checks call the app's code

A check MUST exercise the app's own code: it is compiled from the same sources, or linked from the same static library. Its code MUST NOT be a copy of the code under test.
