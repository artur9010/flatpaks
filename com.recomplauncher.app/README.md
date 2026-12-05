# RecompLauncher

## Folders

Games go to `~/Games/Recomp Library` by default. The app can also use Downloads, Desktop, `~/Pictures/RecompLauncher` and Steam's folders.

You can choose any other folder with the system picker, and the app keeps access to it after a restart. The host sees that folder through a `/run/user/…/doc/` path that only exists inside the sandbox, so desktop shortcuts and Steam entries for games installed there won't start. To use a folder with its real path instead, allow it:

```
flatpak override --user --filesystem=/path/to/folder com.recomplauncher.app
```

## Host access through `flatpak`

Some recomps are released as `.flatpak` bundles. To install and start them, the app can talk to the host's Flatpak (`--talk-name=org.freedesktop.Flatpak`). Its `flatpak` command is a wrapper around `flatpak-spawn --host flatpak`.

That permission gets around the sandbox. Through it, the app can run any command on the host as you, not only `flatpak`.

To turn it off, run this. Recomps released as `.flatpak` bundles then can't be installed or started from the launcher, and other recomps aren't affected:

```
flatpak override --user --no-talk-name=org.freedesktop.Flatpak com.recomplauncher.app
```

Undo it with:

```
flatpak override --user --reset com.recomplauncher.app
```

`--reset` clears all of your overrides for this app, not only this one.

## Recomp-specific issues

### MK8-online

Install it into a folder the app has real access to, like `~/Games/Recomp Library`. In a folder chosen through the system picker, its setup stops with "lock acquisition failed due to I/O error", because `/run/user/…/doc/` paths don't support file locks.

**Linux build:** setup stops at "Espaço insuficiente para extrair o RomFS e preservar a reserva de 4 GiB" even with enough free space. The import tool checks the free space of `/` instead of the output folder, and `/` inside the sandbox is a small in-memory filesystem. Waiting for upstream: [Vnnc1/MK8-online#293](https://github.com/Vnnc1/MK8-online/issues/293).

**Windows build (through Proton):** setup stops with code 1 right after "ntsync: up and running" and leaves an empty `portable/preparando-*` folder. The launcher unpacks its files with `C:\Windows\System32\tar.exe`, which Windows 10 and 11 have and Wine doesn't. Put a Windows build of bsdtar there as `tar.exe`:

```
cp bsdtar.exe ~/.var/app/com.recomplauncher.app/data/com.recomplauncher.app/proton/pfx/drive_c/windows/system32/tar.exe
```

Either of these works as `bsdtar.exe`:

- `C:\Windows\System32\tar.exe` from a Windows 10 or 11 install, which is bsdtar.
- `libarchive/bin/bsdtar.exe` from [libarchive-v3.5.3-win64.zip](https://github.com/libarchive/libarchive/releases/download/v3.5.3/libarchive-v3.5.3-win64.zip), the last Windows build libarchive released (2022). It has zlib built in, so it reads the launcher's zip, but it hasn't been tried with MK8-online yet.
