## Back Up and Restore

A drive or partition to a compressed .img.zst file with a checksum, checked before anything is restored. Clonezilla
images restore too, and E01 evidence images are written with a case report.

## Clone Drive

Copies a drive onto another, skips empty space and can grow the last partition. **Give New IDs** lets a copy and its
original be plugged in at once.

## Try Starting It

Starts a drive or disk image in a virtual machine to see that it boots. Nothing on it changes. It needs
`qemu-desktop` and `edk2-ovmf` on Arch, and it can't work in the Flatpak.

## Disk Usage, Disk Cleanup and Optimize Drives

See what's taking the space, clean up caches and temporary files, and TRIM now or every week.

## Wipe Disk

Overwrites every byte and gives you a certificate of erasure. It works through USB and needs no unlocking. For a hard
drive it's all you need.

## Secure Erase

Has the drive erase itself, SATA or NVMe, including the spare areas a normal wipe can't reach. That matters most for
SSDs. It usually needs the drive connected inside the PC, not through USB, and often needs an unplug-and-replug to
unfreeze the drive. There's a full [Secure Erase Guide](Secure-Erase-Guide) with pictures.

## Which one?

- **Hard drive**: Wipe Disk
- **SSD**: Secure Erase
- **Really sensitive data on an old or dying drive**: take it apart or drill through the platters
