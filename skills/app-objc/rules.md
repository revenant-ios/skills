# Objective-C on old iOS

The rules of the `app-objc` skill (OBJC-1 to OBJC-7). Read them with its `SKILL.md`, before the steps they govern.

### OBJC-1 — ARC on compile and on link

Every Objective-C target MUST pass `-fobjc-arc` both to the compiler (`add_mflags`, and `add_mxflags` for `.mm`) and to the linker (`add_ldflags`; `add_shflags` for a shared-library target). Why: the link flag is what makes the toolchain load the ARC runtime that older releases lack, and without it the build is green on 6.0 and fails only when the minimum moves down.

### OBJC-2 — Weak references below iOS 5

Below iOS 5.0 the app MUST NOT make a weak reference to an object whose class replaces `release`: the concrete classes of toll-free bridged types, `NSOperation`, and the concrete classes of `UIColor` and `UIFont`. Such a reference is held `strong` or `copy`. Why: the runtime aborts at the assignment, and no build step sees it.

### OBJC-3 — The interface is code

The app MUST build its interface in code. A nib, a storyboard or an asset catalog is not compiled by the toolchain.

### OBJC-4 — Layout by release

The app MUST lay out with frames and `autoresizingMask` on a release before 6.0, and MAY use Auto Layout only from 6.0 on.

### OBJC-5 — Dispatch below iOS 8

The app MUST NOT pass a quality-of-service class to `dispatch_get_global_queue` on a release before 8.0, unless it links `apple-compat` with `apple.compat` naming that call, which maps the class to a priority.

### OBJC-6 — No synchronous wait on the current queue

The app MUST NOT call `dispatch_sync` to the queue that the calling code runs on. Why: the call deadlocks on every release.

### OBJC-7 — C shims

A C call that a release lacks MUST be taken from `apple-compat` through `apple.compat`, and the call MUST be named by the target that makes it.
