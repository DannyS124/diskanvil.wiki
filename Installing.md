Everything is on the [Releases page](https://github.com/DannyS124/diskanvil/releases/latest).

| For | Get | Notes |
|---|---|---|
| Arch | the PKGBUILD in the repository | see [Arch](#arch) |
| Other Linux | `DiskAnvil-x86_64.AppImage` or `DiskAnvil-x86_64.flatpak` | a .deb can be built too, see [Other distros](#other-distros) |
| Windows 10 and 11 | `diskanvilsetup-<version>.exe` | or the .zip, which runs without installing. See [Windows](#windows) |
| A PC that won't start | `diskanvil-live-<version>.iso` | the rescue stick, see [DiskAnvil Live](DiskAnvil-Live) |

Releases come with a SHA256SUMS file. Only download DiskAnvil from
[github.com/DannyS124/diskanvil](https://github.com/DannyS124/diskanvil).

## Arch

This installs the latest release:

```
git clone https://github.com/DannyS124/diskanvil.git
cd diskanvil/packaging/arch
makepkg -si
```

The PKGBUILD checks the release's sha256 and won't build if it doesn't match.

## Other distros

Every release has an AppImage and a Flatpak on the [Releases page](https://github.com/DannyS124/diskanvil/releases).
For Debian and Ubuntu, `packaging/deb/build.sh` builds a .deb (it uses podman and builds in a Debian container).

They aren't on Flathub, because a disk manager needs more access than Flathub allows. In the Flatpak:

- Disk Usage only sees your home folder and mounted drives
- add-ons and the tools that run your system's own programs (smartctl, mdadm, efibootmgr...) need one extra
  permission (Help → Problems explains it)
- Try Starting It can't work

## Extra packages

DiskAnvil never installs anything behind your back. When a feature needs something, it tells you which package.
On Linux, **Tools → Optional Components** lists every feature that leans on another program and whether it's
installed; tick the ones you want and it installs them through your package manager (pacman, apt, dnf or zypper),
with the usual password prompt.

![Optional Components](https://raw.githubusercontent.com/DannyS124/diskanvil/main/docs/shots/optional-components.png)

These are the packages it can use (Arch names):

| For | Install |
|---|---|
| exFAT, NTFS, XFS | `exfatprogs`, `ntfs-3g`, `xfsprogs` |
| Btrfs scrubs, and Btrfs files deleted since an older copy | `btrfs-progs` |
| Disk Cleanup's package cache, the snapshot list | `pacman-contrib`, `snapper` |
| Firmware check | `fwupd` |
| LVM | `udisks2-lvm2`, `lvm2` |
| RAID and NAS drives | `mdadm` |
| Windows dynamic disks | `ldmtool` (AUR; DiskAnvil Live has it) |
| Make a Windows USB (most Windows 11 ISOs) | `wimlib` |
| Scan for Viruses | `clamav` |
| Previews in a sandbox, look-only add-ons | `bubblewrap` |
| More picture kinds in previews, a frame from films | `qt6-imageformats`, `ffmpeg` |
| Playing films and songs in the viewer | `qt6-multimedia`, `qt6-multimedia-ffmpeg` |
| Seagate FARM hours, more health details | `smartmontools` |
| Repairing SQLite files, Firefox bookmarks in Save My Files | `sqlite` |
| Try Starting It | `qemu-desktop`, `edk2-ovmf` |
| Recover a Forgotten Passphrase with John the Ripper or hashcat (GPU) | `john`, `hashcat` |

## Windows

DiskAnvil runs on 64-bit Windows 10 and 11 (I test it on 11). Each release has two downloads:

- `diskanvilsetup-<version>.exe` installs it like any other program, with a Start menu entry and an optional
  desktop shortcut. It has a Components page, so you tick which optional parts to install, and you can run it again
  later to add or remove them. Settings → Apps removes it, and a newer setup replaces an older one.
- `DiskAnvil-<version>-windows.zip` runs without installing: unpack it anywhere and start `diskanvil.exe`.

The installer isn't signed yet, so Windows warns you: SmartScreen says "Windows protected your PC" (click
**More info**, then **Run anyway**), and the admin prompt says the publisher is unknown. DiskAnvil asks for admin
rights each time it starts, because Windows only lets admins work with drives directly.

See [Windows Version](Windows-Version) for what works differently there.

## Updating

Help → Check for Updates tells you when there's a new version.

On Arch you don't need to uninstall anything first:

```
cd diskanvil && git pull
cd packaging/arch && makepkg -si
```

On Windows, run the new setup.exe. It replaces the old version and keeps your settings.

DiskAnvil was called DiskForge up to version 0.5.1. Same program, new name; your settings, add-ons and virus list
move over by themselves the first time it starts.
