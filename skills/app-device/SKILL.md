---
name: app-device
description: Use when installing, running, debugging or removing an app or probe on the user's own jailbroken iPhone, iPad or iPod touch over USB or SSH, reading its log or crash report, or changing files on that device. Trigger: jailbroken device, device.env, dpkg install, device logs, mobile folder, remove app
---

# The app on the user's device

Supplements [`docs/reference/toolchain/commands.md`](https://github.com/revenant-ios/revenant/blob/main/docs/reference/toolchain/commands.md), which is authoritative; where they disagree, that doc is right and this skill is a bug.

Rules: `rules.md` next to this file, ids DEV-1 to DEV-11. Read it before the steps it governs.

The device holds the user's data. Read nothing that is not the app's (DEV-7 (rules.md)). Do not touch the device until the user says it is connected and that you may use it (DEV-1 (rules.md)). Rules cited below are in `rules.md` here or in the linked skill's `rules.md`.

Read `PROJECT.md` first: the model identifier, the release, the bundle identifier and the package name, and the evidence from `app-test` and `app-package`.

## 1. The user prepares the device

The user does these steps on the device; the agent asks and does not guess:

1. The device is jailbroken and Cydia opens.
2. In Cydia, the user installs OpenSSH. It serves SSH on port 22.
3. The user sets the root and `mobile` passwords in a terminal of their own, or uses key login (DEV-11 (rules.md)).

## 2. Name the device: device.env

`xmake device` reads `device.env` in the project root, or `device.NAME.env` with `-d NAME`:

```
DEVICE_UDID=<UDID from xmake device list>
DEVICE_PASSWORD=<root password>
```

`DEVICE_HOST` defaults to `127.0.0.1` and `DEVICE_PORT` to `2222`, which is the USB tunnel. Over Wi-Fi the user gives the address and port 22 (DEV-3 (rules.md)). Keep the file private (DEV-2 (rules.md)). Without it, every command stops with a refusal.

```
xmake device list                        # attached devices: UDID, model, release, tunnel
xmake device where                       # the phone the file names, no connection
xmake device run "uname -m"              # the model identifier; it must be the one PROJECT.md names
```

Over USB the toolchain starts the tunnel itself when `iproxy` (from Homebrew's `libimobiledevice`) is installed. Compare the model and the release against `PROJECT.md` before anything is installed.

## 3. Install

```
xmake device -y -v install > .logs/device-install.log 2>&1; echo "exit $?"
```

The install writes every package the project declares, dependencies included, then runs `dpkg -i` on each and refreshes SpringBoard. Check the log for one `installed <package>_<version>_iphoneos-arm.deb` line per package. Then:

```
xmake device run "dpkg -s <package>"    # Status: install ok installed, and the built Version
```

If the install refuses an application already on the device, find its owner with `xmake device run "dpkg -S /Applications/<Name>.app"`. Remove your own package, or ask the user before removing anything else. Do not install over it (PKG-6 (../app-package/rules.md)).

The toolchain installs the packages in the order the app's `Depends` names them.

## 4. Launch: the user taps the icon

The toolchain has no launch command for the device, and iOS offers no public way to open an app from a shell. Tell the user which icon to tap and what they should see, and ask what they see (DEV-10 (rules.md)). Do not use a private launcher. When the app vanishes at launch without a crash report, start its executable once as the `mobile` user, for a few seconds, to read dyld's message. This is a diagnosis; the app does not get the screen:

```
xmake device run "su mobile -c '/Applications/<Name>.app/<Name> & sleep 5; kill \$!'"
```

## 5. Read what the app says

- The app writes its own report to a file under `/var/mobile` (see `app-test`, section 5). Read it with `xmake device run "cat <path>" > .logs/<name>-<release>.log`.
- `xmake device -s 30 log <TEXT>` streams the system log for 30 seconds. Always give `TEXT`, the app's executable name: the unfiltered log holds other apps' lines.
- A `run` command that never ends blocks the session: end it yourself, for example with `& sleep N; kill \$!`.

## 6. Crash reports

```
xmake device run "ls -t /var/mobile/Library/Logs/CrashReporter/ | grep '^<Name>_' | head -3"
xmake device run "cat /var/mobile/Library/Logs/CrashReporter/<newest file>" > .logs/crash-<date>.txt
```

Read only the app's own reports. Confirm that the report is newer than the last install, because a rebuild after a crash gives wrong symbol names. Symbolicate against the binary that was installed at the time of the crash, with `atos -arch armv7 -o <binary> -l <load address> <address>`.

## 7. Replace or remove

- Replace an app by installing a package with a higher version (PKG-4 (../app-package/rules.md), DEV-4 (rules.md)).
- Stop a running app with SIGTERM, and compare its process id before and after: a new id means SpringBoard restarted it. Escalate only as DEV-5 (rules.md) allows.
- Remove a package with `xmake device uninstall <package>` (DEV-6 (rules.md)). `--keep` removes only the named packages.
- Remove your probes and test apps when their checks are done (DEV-8 (rules.md)).

## 8. Folders the app writes

The app runs as `mobile` and SSH runs as `root`. A folder created over SSH belongs to `root`, so the app cannot write into it. Create it as `mobile` and check:

```
xmake device run "su mobile -c 'mkdir -p <dir> && touch <dir>/probe && rm <dir>/probe' && echo writable"
```

Packages put their heavy files under `/private/var/revenant/`, and the small system paths under `/` stay small. Keep app data in the app's own folder.

## 9. Runtimes

`xmake device runtimes` lists which Swift runtime each installed package links, so that every package in one process links the same one (SWIFT-8 (../app-swift/rules.md)).

## 10. Record

In `PROJECT.md`, `## Progress`, the `device` line: the package and version installed, the model and release (no UDID, no address, no password), how the app was launched, and the log file or the user's own description of the screen. Then `app-package` for publishing, if the app is published.

## Traps

- Guessing the address or the port without `device.env`: a tunnel on that port may serve another phone.
- `device.env` committed: it holds the password.
- Expecting `xmake device` to launch or tap: it cannot.
- Wi-Fi on a network the user does not control: the host key is not verified (DEV-3 (rules.md)).
- An option after the action (`xmake device log -s 30 TEXT`): options come first.
