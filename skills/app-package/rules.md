# The Debian package and the Cydia repository

The rules of the `app-package` skill (PKG-1 to PKG-10). Read them with its `SKILL.md`, before the steps they govern.

### PKG-1 — No version in the control file

The control file MUST NOT carry `Version` or `Installed-Size`; the build writes both, and refuses a control file that carries either. The version MUST come from `set_version` or from the target's `revenant.version`.

### PKG-2 — Dependencies come from the build

The control file MUST NOT name the backports or the Swift runtime in `Depends`. The build adds them at the exact version of the packages it writes beside the app, and every one of those `.deb` files MUST be shipped with the app.

### PKG-3 — Architecture

The control file MUST set `Architecture: iphoneos-arm`. The CPU architecture is in the binary, not in the control file.

### PKG-4 — A changed package is a new version

A package that a device or a repository already holds MUST get a higher version before it is shipped again. A changed package under the same version is taken for the same package.

### PKG-5 — Inspect before shipping

Before a package is installed or published, the agent MUST inspect it with `dpkg-deb -I` and `dpkg-deb -c`, and MUST check that `Package`, `Version`, `Architecture` and `Depends` are the values the project declares.

### PKG-6 — Identity is fixed

The bundle identifier and the package name MUST NOT change after the app is installed on a device, because the install refuses an app over one with another identifier.

### PKG-7 — Repository index

A Cydia repository MUST be indexed with `dpkg-scanpackages -m`, and its `Packages` and `Release` files MUST be generated, never edited by hand.

### PKG-8 — Repository contents

A repository MUST hold every `.deb` the build wrote for the version it publishes, the dependencies included, because no public repository carries the revenant packages. Each `.deb` MUST be copied by the name the build printed, never with a wildcard, because the build directory also holds older versions. A published `.deb` MUST NOT be deleted.

### PKG-10 — The build's own packages

A `.deb` shipped or published MUST be the file the build wrote. It MUST NOT be repacked with another tool, because the host's default compression is not the one the packages use.

### PKG-9 — Publishing needs the user

The agent MUST NOT publish a repository, push it or upload it without the user's yes.
