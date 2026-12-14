# The user's device

The rules of the `app-device` skill (DEV-1 to DEV-11). Read them with its `SKILL.md`, before the steps they govern.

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
