---
name: app-device
description: Use when installing, running, debugging or removing an app or probe on the user's own jailbroken iPhone, iPad or iPod touch over USB or SSH, reading its log or crash report, or changing files on that device. Trigger: jailbroken device, device.env, dpkg install, device logs, mobile folder, remove app
---

# The app on the user's device

Supplements [`docs/reference/toolchain/commands.md`](https://github.com/revenant-ios/revenant/blob/main/docs/reference/toolchain/commands.md), which is authoritative; where they disagree, that doc is right and this skill is a bug.

The device holds the user's data. Read nothing that is not the app's (DEV-7). Do not touch the device until the user says it is connected and that you may use it (DEV-1). 

Read `PROJECT.md` first: the model identifier, the release, the bundle identifier and the package name, and the evidence from `app-test` and `app-package`.

## 1. The user prepares the device

The user does these steps on the device; the agent asks and does not guess:

1. The device is jailbroken and Cydia opens.
2. In Cydia, the user installs OpenSSH. It serves SSH on port 22.
3. The user sets the root and `mobile` passwords in a terminal of their own, or uses key login (DEV-11).

## 2. Name the device: device.env

`xmake device` reads `device.env` in the project root, or `device.NAME.env` with `-d NAME`:

```
DEVICE_UDID=<UDID from xmake device list>
DEVICE_PASSWORD=<root password>
```

`DEVICE_HOST` defaults to `127.0.0.1` and `DEVICE_PORT` to `2222`, which is the USB tunnel. Over Wi-Fi the user gives the address and port 22 (DEV-3). Keep the file private (DEV-2). Without it, every command stops with a refusal.

```
xmake device list                        # attached devices: UDID, model, release, tunnel
xmake device where                       # the phone the file names, no connection
xmake device run "uname -m"              # the model identifier; it must be the one PROJECT.md names
```

Over USB the toolchain starts the tunnel itself when `iproxy` (from Homebrew's `libimobiledevice`) is installed. Compare the model and the release against `PROJECT.md` before anything is installed.

`xmake device` takes install, uninstall, runtimes, log, run, where or list. There is no claim or release action: the device is not reserved, and nothing is handed back.

## 3. Install

```
xmake device -y -v install > .logs/device-install.log 2>&1; echo "exit $?"
```

The install writes every package the project declares, dependencies included, then runs `dpkg -i` on each and refreshes SpringBoard. Check the log for one `installed <package>_<version>_iphoneos-arm.deb` line per package. Then:

```
xmake device run "dpkg -s <package>"    # Status: install ok installed, and the built Version
```

If the install refuses an application already on the device, find its owner with `xmake device run "dpkg -S /Applications/<Name>.app"`. Remove your own package, or ask the user before removing anything else. Do not install over it (PKG-6 (app-package)).

The toolchain installs the packages in the order the app's `Depends` names them.

## 4. Launch: the user taps the icon

The toolchain has no launch command for the device, and iOS offers no public way to open an app from a shell. Tell the user which icon to tap and what they should see, and ask what they see (DEV-10). Do not use a private launcher. When the app vanishes at launch without a crash report, start its executable once as the `mobile` user, for a few seconds, to read dyld's message. This is a diagnosis; the app does not get the screen:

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

- Replace an app by installing a package with a higher version (PKG-4 (app-package), DEV-4 (app-device)).
- Stop a running app with SIGTERM, and compare its process id before and after: a new id means SpringBoard restarted it. Escalate only as DEV-5 (app-device) allows.
- Remove a package with `xmake device uninstall <package>` (DEV-6). `--keep` removes only the named packages.
- Remove your probes and test apps when their checks are done (DEV-8).

## 8. Folders the app writes

The app runs as `mobile` and SSH runs as `root`. A folder created over SSH belongs to `root`, so the app cannot write into it. Create it as `mobile` and check:

```
xmake device run "su mobile -c 'mkdir -p <dir> && touch <dir>/probe && rm <dir>/probe' && echo writable"
```

Packages put their heavy files under `/private/var/revenant/`, and the small system paths under `/` stay small. Keep app data in the app's own folder.

## 9. Runtimes

`xmake device runtimes` lists which Swift runtime each installed package links, so that every package in one process links the same one (SWIFT-8 (app-swift)).

## 10. Record

In `PROJECT.md`, `## Progress`, the `device` line: the package and version installed, the model and release (no UDID, no address, no password), how the app was launched, and the log file or the user's own description of the screen. Then `app-package` for publishing, if the app is published.

## Traps

- Guessing the address or the port without `device.env`: a tunnel on that port may serve another phone.
- `device.env` committed: it holds the password.
- Expecting `xmake device` to launch or tap: it cannot.
- Wi-Fi on a network the user does not control: the host key is not verified (DEV-3).
- An option after the action (`xmake device log -s 30 TEXT`): options come first.

## Rules

### DEV-1 — Only when the user says so

The agent MUST NOT connect to a device, or change anything on it, before the user says the device is connected and that the agent may use it.

### DEV-2 — The device file is private

The device address, the UDID and the password MUST live only in `device.env` (or `device.NAME.env`), which MUST be listed in `.gitignore` and MUST be readable by its owner only. They MUST NOT be printed, copied into a log, a commit or a message.

### DEV-3 — USB first

The agent MUST reach the device through the USB tunnel. A Wi-Fi address MUST be used only on a network the user controls, because `xmake device` does not verify the device's host key.

### DEV-4 — Install through the package manager

An app or probe MUST be installed as a package with `xmake device install`, which uses `dpkg`. The agent MUST NOT copy a file over a binary that is installed, and MUST NOT edit an installed bundle by hand. Why: the kernel caches a signature against the file's inode, so an overwrite can keep an old signature.

### DEV-5 — Stop with SIGTERM first

A running app MUST be stopped with SIGTERM, and the agent MUST compare the process id before and after: a new id means SpringBoard restarted the app. A process MUST NOT be killed with SIGKILL unless it is the same process, still running 30 seconds after SIGTERM. Why: the app can write its state on exit, and SIGKILL stops that write.

### DEV-6 — The bundle is not deleted by hand

The agent MUST NOT delete an installed application bundle by hand. A package is removed with `xmake device uninstall`, which uses `dpkg -r`.

### DEV-7 — Only the app's data

The agent MUST read, copy and log only the app's own files, its own log and its own crash reports. It MUST NOT open messages, mail, contacts, photos, accounts, keychains or other apps' data, even when a command could.

### DEV-8 — Remove what you installed

The agent MUST uninstall each probe, test app and package that it installed once its check is done, and MUST remove the probe's data. It MUST ask the user before it removes anything it did not install.

### DEV-9 — Writable folders belong to mobile

A folder the app writes MUST be created by the `mobile` user, because the app runs as `mobile` and SSH runs as `root`. A folder created over SSH belongs to `root`, and the app cannot write into it.

### DEV-10 — The user launches the app

The toolchain has no launch command for the device. The app MUST be opened by the user from its icon, and the agent MUST say what the user should see.

### DEV-11 — The user sets the passwords

The agent MUST NOT choose or type the root or `mobile` password of the device. The user sets them on the device, and the agent uses only the value the user placed in `device.env`.
