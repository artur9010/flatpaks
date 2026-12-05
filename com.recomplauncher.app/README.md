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

**Low frame rate on AMD integrated graphics.** Races run at 10–20 fps, and the menu at 60. MK8-online shares the first 1 GB of the game's memory with the GPU (a host memory import). With AMD's Linux driver, that memory is a userptr buffer, and the kernel invalidates it whenever its page protections change. Each time, the driver waits for the GPU and sets the buffer up again. Turning the import off makes the game copy vertex data instead, which an integrated GPU handles easily, since it uses system memory anyway:

```
flatpak override --user --env=LARECOMP_VK_NO_GMEM=1 com.recomplauncher.app
```

This took races from 10–20 fps to 45–60 fps. Remove it with `flatpak override --user --unset-env=LARECOMP_VK_NO_GMEM com.recomplauncher.app`. Raising or removing the import cap (`MK8_GMEM_MB=1280` or `0`) didn't help: `0` brought races down to 1–6 fps.

Tested with MK8-online 0.7.0 on:

- Framework Laptop 13, AMD Ryzen 5 7640U with Radeon 760M (RADV PHOENIX), 27 GiB of RAM available to the system
- NixOS 26.11, Linux 7.3.4, KDE Plasma on Wayland
- Flatpak 1.18.4, Mesa 26.2.8 (`org.freedesktop.Platform.GL.default` 26.08)
- Fullscreen at 2112x1188, rendered at 1920x1080 and upscaled with FSR 1
