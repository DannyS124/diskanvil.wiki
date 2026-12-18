DiskAnvil runs on 64-bit Windows 10 and 11. Most of it works the same as on Linux. See [Installing](Installing) for the
downloads and the SmartScreen warning.

DiskAnvil asks for admin rights each time it starts, because Windows only lets admins work with drives directly.

## What's different

**Linux only**
- LUKS encryption, LVM and RAID, Btrfs snapshots
- Mount at startup, add-ons, Quick Fixes
- Drive settings and the firmware check

**Not from a running Windows**
- Formatting as ext4, Btrfs or XFS
- A drive's own Secure Erase

For those, DiskAnvil points you to [DiskAnvil Live](DiskAnvil-Live) (or Wipe Disk).

**Windows only**
- Change BitLocker Password
- Remove Encryption for BitLocker (through Windows' own manage-bde, with how far along it is)
- Make Room for Windows Recovery (update error 0x80070643)
- Optimize Drives with Windows' weekly task
- Disk Cleanup of Windows' temporary files, the Recycle Bin, error reports and update files

**Handled differently**
- FAT32 over 32 GB uses DiskAnvil's own formatter (Windows refuses)
- Scan for Viruses uses Microsoft Defender when ClamAV isn't installed
- The daily health check is a scheduled task instead of a systemd timer
- Recover a Forgotten Passphrase uses DiskAnvil's own built-in engine (no cryptsetup), for LUKS (Argon2 included),
  BitLocker and VeraCrypt (AES)

**Left to DiskAnvil Live**
- Write-Protect Every Drive
- Let Someone Help (Windows has Quick Assist)
- Start Other PCs from This One
- Repair Linux Boot
- The sector size switch
- NAS and RAID drives
- Unlocking VeraCrypt volumes

A Linux file system that Windows can't open says DiskAnvil Live can.
