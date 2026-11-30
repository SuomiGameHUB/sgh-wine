# sgh-wine

Wine builds that the SGH Arkku game launcher downloads to run Windows games on Linux.

Both builds are Kron4ek's portable builds of Wine 11.22 (https://github.com/Kron4ek/Wine-Builds, release 11.22), with only the files Wine needs at run time (`bin/wine`, `bin/wineserver`, `lib/` without static libraries, `share/wine/`). Nothing in Wine itself is changed.

## Files (release `wine-11.22`)

- `sgh-wine-11.22-wow64-1.zip`: from `wine-11.22-amd64-wow64.tar.xz`. Runs 32-bit and 64-bit Windows programs and needs no 32-bit libraries on the system.
- `sgh-wine-11.22-full-1.zip`: from `wine-11.22-amd64.tar.xz`, which has Wine's 16-bit loader, plus `lib32/`: the 32-bit shared libraries the loader needs, taken unchanged from Debian 12 (bookworm) i386 packages. `lib32/SOURCES.txt` names every package, version and SHA-256, and each package's copyright file sits beside it as `copyright-<package>`. The launcher writes the path of `lib32/ld-linux.so.2` into the loader's interpreter field when it unpacks the build.
- `wine-11.22-source.tar.xz`: the complete source of Wine 11.22, as published by WineHQ.

## Licences and source

- Wine is under the GNU Lesser General Public License 2.1 or later. Its source is `wine-11.22-source.tar.xz` in the same release, and at https://dl.winehq.org/wine/source/11.x/.
- The Debian libraries are under their own free licences, given in each `copyright-<package>` file. The source of every package version named in `lib32/SOURCES.txt` is available from the Debian snapshot archive, https://snapshot.debian.org/package/<source package>/<version>/.

A published file is never replaced. A new build gets a new file name.
