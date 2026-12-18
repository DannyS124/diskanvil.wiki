<img src="https://raw.githubusercontent.com/DannyS124/diskanvil/main/rescue/art/diskanvil-live-icon.svg" width="64" align="right" alt="">

DiskAnvil Live is a small Linux system on a USB stick, with DiskAnvil and a few other repair tools. It starts any PC,
new or old, even one whose own system won't start. I made it for when the PC's own system won't start, when a drive
is dying and you don't want to boot from it, or when it's someone's Windows PC and you'd rather not install anything on
it.

![Everything on DiskAnvil Live](https://raw.githubusercontent.com/DannyS124/diskanvil/main/docs/shots/diskanvil-live.png)

It opens on a home screen with big tiles for the usual jobs: drives and partitions, getting deleted files back,
scanning for viruses, TestDisk for lost partitions, and the USB stick tools. The everyday programs are under them
(files, browser, terminal, task manager, text editor), and a strip at the top says if Secure Boot is on, if there's
internet and how many drives it found. PhotoRec is in the start menu, and the boot menu has memtest86+.

It's the same DiskAnvil as the normal one, built from the same source for every release, and it's built from Debian.
On a normal PC the same tiles are in Tools → Quick Fixes.

It doesn't touch the PC unless you tell it to: it doesn't mount the PC's drives on its own, doesn't use its swap,
doesn't TRIM anything, and closing a laptop lid won't put it to sleep in the middle of a copy.

## Making the stick

1. Download `diskanvil-live-<version>.iso` from the [Releases page](https://github.com/DannyS124/diskanvil/releases/latest).
2. In DiskAnvil, go to **File → Make a DiskAnvil Live USB**, pick the ISO and the stick, and type the stick's name to
   confirm.
3. Plug the stick into the PC you want to fix, turn it on, press its boot menu key (usually F12, F11, F9 or Esc) and
   pick the stick.

Made this way, the stick gets one FAT32 partition with the ISO's files copied on and checked, so it still works as a
normal stick everywhere (Windows too) and keeps a log of every start.

When you make the stick you can also tick:

- **Keep my changes between starts**: settings, downloads and programs you add are still there next time
- **A drive for my files**: the rest of the stick as an exFAT drive any computer reads. ISO files copied into its
  ISOs folder start from the boot menu too (Other ISOs on this stick, with Secure Boot off)
- **Also start old PCs without UEFI**: on by default. It writes GRUB's boot code in front of the partition, so on a
  normal PC it asks for your password

A stick made like that can be updated to a new version without wiping it.

Rufus, balenaEtcher, dd or Write Image to USB work too, and start UEFI and BIOS PCs, but then the stick is read-only:
no logs, and the virus list has to be downloaded again every time.

From inside DiskAnvil Live, **Copy This Stick** copies the stick it's running from onto another one.

## Secure Boot

Secure Boot can stay on. The first steps are Debian's signed files as Debian ships them: shim (signed by Microsoft),
then GRUB and the kernel (signed by Debian).

Two things don't work with Secure Boot on: memtest86+ isn't signed, so the menu tells you to turn Secure Boot off for
it; and Debian's signed GRUB won't load fonts, so the menu is plain text instead of the picture.

## The boot menu

Besides starting DiskAnvil Live, it can:

- start the PC's own system as if the stick weren't there
- start with large text and high contrast
- check every file on the stick first, then copy it to memory
- write-protect every drive
- run memtest86+

## Settings on the stick

`DiskAnvil Live settings.txt` at the top of the stick is read at every start and can be edited on any computer:
keyboard layout, time zone, a Wi-Fi network, a tool to open straight away, write-protection and large text. Each
setting is checked, and nothing in it is ever run as a command.

## Only on DiskAnvil Live

- **Write-Protect Every Drive** (also in the boot menu): every drive but the stick is read-only, for evidence or a
  drive that mustn't change. One can be let through to save to
- **Let Someone Help**: someone you trust on the same network sees the screen or gets a terminal, with passwords made
  up each time
- **Start Other PCs from This One**: other PCs on the same network start DiskAnvil Live from this one over a cable,
  with nothing installed on them

DiskAnvil Live runs as root, so recovery and other tools that read a drive directly need no extra step. It also
carries the tools [Optional Components](Installing#extra-packages) would install on a PC (John the Ripper, hashcat,
the rockyou word list and the rest).

The few DiskAnvil features that change the running system (Mount at Startup, Disk Cleanup, Btrfs snapshots, the
schedules) are switched off, since the stick starts fresh every time. They say so when you point at them.

## Logs

Every start leaves a folder in `logs/` on the stick, named by date, time and the PC's model:

| File | What's in it |
|---|---|
| `summary.txt` | start here: the PC, UEFI or BIOS, Secure Boot on or off, graphics, network, drives, failed services, error count |
| `journal.txt` | everything the system logged since it started |
| `errors.txt` | just the warnings and errors |
| `kernel.txt` | the kernel's own messages |
| `hardware.txt` | dmidecode, lscpu, lspci, lsusb, UEFI boot entries |
| `disks.txt` | lsblk, blkid, smartctl for every drive |
| `udisks.txt` | what UDisks sees (what DiskAnvil works from) |
| `network.txt` | NetworkManager and addresses |
| `desktop.log`, `Xorg.0.log` | the desktop starting up, or why it didn't |
| `diskanvil.log` | what DiskAnvil did |
| `virus-scan.log` | what Scan for Viruses deleted, switched off or put back |

They're saved a couple of minutes after starting, every 3 minutes after that, when shutting down, and when you click
Save Logs. The 30 newest are kept.

**The logs have the PC's and the drives' serial numbers in them. Look before posting them somewhere public.**

## Running it in a virtual machine

When the ISO runs as a VM's CD it can't write to itself. Either plug in a stick made from the same ISO (the logs go to
that stick), or pick "Detailed messages" in the boot menu and give the VM a serial port that writes to a file.

In VMware: a new VM for "Other Linux 6.x kernel 64-bit", then VM Settings → Options → Advanced → Firmware type UEFI,
with Secure Boot ticked. Give it at least 2 GB of memory (4 is better) and the ISO as its CD.

Building the ISO yourself and testing it in QEMU is covered in [docs/DISKANVIL-LIVE.md](https://github.com/DannyS124/diskanvil/blob/main/docs/DISKANVIL-LIVE.md).
