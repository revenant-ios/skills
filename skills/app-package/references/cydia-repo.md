# The user's own Cydia repository

Supplements [`docs/reference/toolchain/packages.md`](https://github.com/revenant-ios/revenant/blob/main/docs/reference/toolchain/packages.md), which is authoritative; where they disagree, that doc is right and this skill is a bug.

A Cydia repository is a directory served over HTTP: the `.deb` files, an index (`Packages`, compressed twice), a `Release` file with the index's checksums, and optional pages and icons. Nothing runs on the server. Build the directory on the user's machine; publish it only as PKG-9 (../rules.md) allows.

Ask the user for the base URL the repository is served from, if `PROJECT.md` does not name it: the control file's links depend on it.

## 1. Fields in the control file

Besides `Package`, `Architecture`, `Maintainer`, `Description` and `Depends`:

```
Name: <display name>
Author: <Name> <email>
Section: Utilities
Depiction: <base URL>depictions/<package>.html
Icon: <base URL>icons/<package>.png
```

Leave out `Version` and `Installed-Size` (PKG-1 (../rules.md)). Write the package again with `xmake deb -y -v <app target>`, and check the fields with `dpkg-deb -f build/<Package>_<Version>_iphoneos-arm.deb Name Depiction Icon Depends`.

## 2. The directory

Keep the repository in its own directory, outside the project. Record its path in `PROJECT.md`.

```
<repo>/
  Release  Packages  Packages.gz  Packages.bz2
  CydiaIcon.png            the source's icon
  debs/                    every .deb, every version
  depictions/<package>.html
  icons/<package>.png
```

## 3. Copy every package of the version

Copy into `debs/` each `.deb` the build named for this version: the app's and every dependency's. Copy by the names the log printed (PKG-8 (../rules.md)).

```
cp build/<Package>_<Version>_iphoneos-arm.deb build/org.revenant.backports_<version>_iphoneos-arm.deb <repo>/debs/
```

Keep every published `.deb`: devices that installed it may still ask for it (PKG-8 (../rules.md)).

## 4. The index

From the repository root, so that the paths in the index are relative to it:

```
dpkg-scanpackages -m debs /dev/null > Packages 2> .logs/scanpackages.log
gzip -9nkf Packages
bzip2 -9kf Packages
```

`-m` keeps every version of a package. Without it, only the newest is listed and the older files are unreachable. The warning about a missing override file is expected. Check:

```
grep -c '^Package:' Packages              # one entry per .deb in debs/
grep '^Filename:' Packages                # every line starts with debs/
gzip -dc Packages.gz | cmp - Packages && bzip2 -dc Packages.bz2 | cmp - Packages && echo same
```

A dependency that no package in the index provides is a missing `.deb`. Only names the device provides may remain, such as `firmware`.

## 5. The Release file

Write the header once, in `Release.head`:

```
Origin: <source name>
Label: <source name>
Suite: stable
Version: 1.0
Codename: ios
Architectures: iphoneos-arm
Components: main
Description: <one line>
```

Then regenerate `Release` after every change to the index. Debian's `apt-ftparchive` has no macOS build, so the checksums are written with `openssl`:

```
{ cat Release.head
  for sum in MD5Sum:md5 SHA1:sha1 SHA256:sha256; do
    echo "${sum%%:*}:"
    for f in Packages Packages.gz Packages.bz2; do
      echo " $(openssl dgst -"${sum##*:}" -r "$f" | cut -d' ' -f1) $(wc -c < "$f" | tr -d ' ') $f"
    done
  done; } > Release
```

Regenerate `Packages`, then `Release` (PKG-7 (../rules.md)).

## 6. Depiction and icons

- `depictions/<package>.html` at the URL the `Depiction` field names: plain HTML with its styles inside, so an old web view renders it. Say what the app does, the releases and devices it was checked on (from the evidence in `PROJECT.md`), and what changed in each version.
- `icons/<package>.png` at the URL the `Icon` field names: the app's icon.
- `CydiaIcon.png` at the root: the source's icon. Use the user's artwork or one drawn for this purpose, never Apple's.

## 7. Check it locally

```
cd <repo> && python3 -m http.server 8000 --bind 127.0.0.1 > /dev/null 2>&1 &
for f in Release Packages Packages.gz Packages.bz2 CydiaIcon.png $(grep '^Filename:' Packages | cut -d' ' -f2) depictions/<package>.html icons/<package>.png; do
  curl -s -o /dev/null -w "%{http_code} $f\n" "http://127.0.0.1:8000/$f"
done
```

Every line must print `200`. Stop the server afterwards: stop the process you started (BUILD-7 (../../app-build/rules.md)).

## 8. Host it

Any static host serves the directory unchanged. For GitHub Pages, publish the directory as the site root and add an empty `.nojekyll` file so that every file is served as it is. Ask the user before each upload (PKG-9 (../rules.md)).

Whether the device accepts the host's certificate cannot be checked from the Mac. Confirm on a device: add the source in Cydia, and ask the user what Cydia shows. If HTTPS is refused, tell the user which host failed.

## 9. Add the source on a device

The user, in Cydia: Sources, Edit, Add, then the base URL. The app appears under its section and installs with its dependencies. This is the repository's real check (`app-device`).

## 10. A new version

Raise `set_version`, rebuild with `xmake deb`, copy the new `.deb` files, regenerate `Packages` and `Release`, run the local check, and publish once the user agrees. Record in `PROJECT.md`, `## Progress`, the base URL, the number of packages in the index, the `SHA256` line of `Packages.bz2` from `Release`, and whether a device has added the source.
