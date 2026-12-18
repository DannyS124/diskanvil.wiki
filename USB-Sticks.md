## Write Image to USB

.iso and .img files, compressed ones too (.xz, .gz, .bz2, .lzma, .zst, .zip), checked afterwards against the checksum
(MD5, SHA-1, SHA-256, SHA-512, or a SHA256SUMS file).

A Linux ISO can be copied as files instead, so the stick stays usable for files, with persistence (keeping changes
between starts) for Ubuntu and Debian.

## Make a Windows USB

File → Make a Windows USB. A Windows 10 or 11 install stick from Microsoft's ISO that starts with Secure Boot on.
Options to skip Windows 11's hardware checks, the Microsoft account and automatic BitLocker. Most Windows 11 ISOs need
`wimlib` on Linux.

## Check a USB Stick

Finds bad spots and fake sticks that claim more space than they have. It says how much a fake one really holds and
can make it safe to use. Quick takes minutes, Full checks every byte.

## Write-Protected Drive

Finds out why a stick or card won't let you save and fixes it where a program can. See [Fixing a PC](Fixing-a-PC#write-protected-drive).

## Make a DiskAnvil Live USB

File → Make a DiskAnvil Live USB, or **Put DiskAnvil Live on This PC** for when there's no stick to hand. See
[DiskAnvil Live](DiskAnvil-Live).

## A stick that still shows an old ISO's partitions

Right-click it → Wipe Disk, then New Partition Table and one new partition.
