The everyday jobs. Right-click a drive or partition in the main window for most of these.

## Format

Format as exFAT, FAT32, NTFS, ext4, Btrfs or XFS, with LUKS encryption if you want it.

**Format as an SD Card** uses the SD Association's own layout for the card's size, which cameras expect.

| File system | Format | Check and repair | Resize |
|---|:---:|:---:|---|
| ext4 | ✓ | ✓ | grow and shrink (grows while mounted) |
| Btrfs | ✓ | ✓ | grow and shrink, while mounted |
| NTFS | ✓ | basic fixes (chkdsk in Windows for real damage) | grow and shrink, unmounted |
| FAT32 | ✓ | ✓ | grow and shrink, unmounted |
| exFAT | ✓ | ✓ | ✗ |
| XFS | ✓ | ✓ | grow only |

## Partitions

Create, delete, resize and rename them, set their type and flags, and make new GPT or MBR tables.

**Change Partition Table** turns MBR into GPT or GPT into MBR in place: every partition keeps its place and what's
in it. The window says first what changes and refuses what can't be done (more than four partitions or past 2 TiB
on MBR, for example). The old table is kept, and Undo puts it back.

**Inspect Partition Table** shows the MBR and both GPT copies, read-only. If a table is lost, see
[Recover Partitions](Getting-Files-Back#recover-partitions).

## Mount, unmount and safely remove

Or have a drive mount every time the PC starts (Linux).

If a drive won't unmount because it's busy, **Who's Using It?** shows the programs with something open on it, with
Close It, Stop It and Try Again.

A Windows drive that Windows didn't shut down fully (Fast Startup, a crash or a power cut) is opened read-only so
its files can still be copied off. To make it writable, shut Windows down while holding Shift.

## Encryption

Unlock and lock LUKS, BitLocker and VeraCrypt (PIM, keyfiles, hidden and system volumes), change a LUKS passphrase
or BitLocker password, and keep a backup of a LUKS header in case it gets damaged.

### Recover a Forgotten Passphrase

![Recover a Forgotten Passphrase](https://raw.githubusercontent.com/DannyS124/diskanvil/main/docs/shots/recover-passphrase.png)

For when you're shut out of **your own** drive. Right-click the locked drive → Recover a Forgotten Passphrase, tick
that it's yours, then try:

- **Guesses you half-remember**, with near-misses of each: capitals, a digit or symbol on the end, the usual
  letter-for-symbol swaps
- **A word list**: your own, or the built-in common one (rockyou, shipped with DiskAnvil, so there's nothing to
  download)
- **A pattern**

It works on LUKS (LUKS2's Argon2 included), VeraCrypt/TrueCrypt and BitLocker, on Windows, Linux and DiskAnvil Live.
The drive is only ever read, never written, and nothing leaves the computer.

Be realistic about it: it can find a weak or half-remembered passphrase, not break a strong one.

- A slider picks how hard it works the processor (one core, half, or all)
- **Stop** ends the whole run at once, so the fans settle instead of grinding on in the background
- On Linux and DiskAnvil Live a run can also go through cryptsetup, or crack the header's hash with John the Ripper
  or hashcat (GPU). On Windows DiskAnvil does the work itself when run as administrator
- **Show the hash** copies the drive's hash out, so a faster machine with your own tools can take over

### Remove Encryption

![Remove Encryption](https://raw.githubusercontent.com/DannyS124/diskanvil/main/docs/shots/remove-encryption.png)

Turns a drive of yours back into a plain, unencrypted one while keeping your files. On Linux it decrypts a LUKS drive
in place (cryptsetup reencrypt); on Windows it turns BitLocker off with Windows' own manage-bde, showing how far
along it is. It rewrites the whole drive, so it's slow, and it asks you to confirm you have a backup first.

## Disk images

Open .iso and .img files like a drive.

## NAS drives, RAID, LVM and Windows dynamic disks

Shown with their status, and opened read-only so their files can be copied off. See [Extra packages](Installing#extra-packages)
for the packages each needs.

## Btrfs

Your snapper snapshots, error counts, and a scrub now or every month.

## Check and Repair

Runs each file system's own checker. **Try the Repair First** shows what a repair would do before the drive
changes.
