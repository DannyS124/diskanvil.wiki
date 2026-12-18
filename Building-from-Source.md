## Building on Linux

You need CMake, Qt 6.8 or newer (base, svg and tools), udisks2, OpenSSL, zstd, zlib, libarchive and libblkid, plus
poppler-qt6 for PDF pages in previews (it builds without it). On Arch:

```
pacman -S cmake qt6-base qt6-svg qt6-tools udisks2 openssl zstd zlib libarchive util-linux-libs poppler-qt6
cmake -S . -B build
cmake --build build
./build/diskanvil
```

## Testing

`sudo ./build/diskanvil-selftest` runs every operation on a throwaway disk image, so you can test changes without
touching a real drive. `packaging/release.sh` lists the other test suites.

If you change anything in `src/drives/udisks.cpp`, run the self-test first:

```
sudo ./build/diskanvil-selftest
./build/diskanvil-selftest --guard
```

If you change code that reads files or anything from a drive (add-ons, backups, rescue maps, partition tables, names),
run the crash tests too: `./build/diskanvil-selftest --fuzz`.

## Building for Windows

The Windows version is built on Linux too: `packaging/windows/build.sh` cross-compiles it with MinGW-w64, using Qt and
the other libraries from MSYS2.

## Building DiskAnvil Live

```
rescue/build.sh
```

It needs podman and about 10 GB free. No root: it all happens in a rootless container, and nothing gets installed on
your PC. The first build downloads about 1.5 GB of Debian packages and keeps them in `~/.cache/diskanvil-live`. The ISO
ends up in `rescue/out/`. `rescue/build.sh --no-app` reuses the DiskAnvil .deb from the last build, when only the
rescue files changed.

[docs/DISKANVIL-LIVE.md](https://github.com/DannyS124/diskanvil/blob/main/docs/DISKANVIL-LIVE.md) has what's where in
`rescue/`, and how to test the ISO in QEMU with Secure Boot on.

## Contributing

PRs are welcome. A few rules:

- Don't open block devices directly or run anything as root. Everything goes through udisks2.
- DiskAnvil never listens for other programs (no sockets, no D-Bus service of its own); the release script stops if
  that changes.
- Want to add something without touching the code? Make an add-on instead: see [Add-ons and Themes](Add%E2%80%90ons-and-Themes).

Contributions are GPL-3.0-or-later like the rest of the project.

## Translating

1. Add your language to the `qt_standard_project_setup` line in `CMakeLists.txt`, e.g.
   `qt_standard_project_setup(I18N_SOURCE_LANGUAGE en I18N_TRANSLATED_LANGUAGES de)`.
2. Run `cmake --build build --target update_translations`. This creates `i18n/diskanvil_de.ts`.
3. Translate it with Qt Linguist (`linguist6 i18n/diskanvil_de.ts`) and send a pull request.
