The first rule: **save what you get back to a different drive**, never the one you're recovering from. And if the
drive is failing (clicking, very slow, Disk Health says so), make a [Rescue Copy](#rescue-copy) first and work on the
copy.

## What Happened?

Starts from what went wrong (deleted, formatted, won't open, clicking, ransomware...) and gives honest odds, what not
to do, and which tools to use, in order. If you're not sure where to start, start here.

## Find Lost Files

Action → Find Lost Files, pick the drive, tick the files you want and save them to a different drive. It only ever
reads the drive it looks through.

- Brings deleted files back **with their names and folders** from FAT, exFAT, NTFS and ext4 (the Recycle Bin too),
  and from Windows' earlier versions of a drive
- After a quick format it still finds the old folders and file records and gives files their names back
- On ext4 it reads the journal for the names of deleted files
- When a drive won't open, it finds files **by what's inside them**, and puts films and photos that were stored in
  pieces back together
- Each file is listed once, with a dot for how whole it looks (green likely intact, amber partial, red damaged)
- It reads virtual machine disks and backups too

Files found by what's in them get names made up from their contents. These kinds are recognised:

| Kind | Types |
|---|---|
| Pictures | JPEG, PNG, GIF, BMP, WebP, HEIC, AVIF, TIFF, PSD, SVG, icons, JPEG 2000, camera raw (CR2, CR3, NEF, ARW, DNG, ORF, RW2...) |
| Documents | PDF, Word, Excel, PowerPoint (the old 97 kinds too), OpenDocument, EPUB, RTF, web pages, plain text, JSON |
| Video | MP4, MOV, 3GP, AVI, MKV, WebM, WMV, Ogg video, FLV, MPEG, MPEG-TS, RealMedia, Flash |
| Music | MP3, WAV, M4A, AAC, FLAC, Ogg, Opus, AIFF, AMR, AC-3, WavPack, Core Audio, MIDI |
| Archives | ZIP, 7-Zip, RAR, gzip, xz, bzip2, Zstandard, tar, cabinet, JAR, APK |
| Mail and more | emails (.eml), mailboxes, Outlook files and mail stores (PST), calendars, contacts, SQLite databases, fonts, Windows and Linux programs |

### Look before you save

- A viewer for pictures, PDFs, films, songs and documents
- Each file's dates and photo details
- The damage marked inside a file
- **Repair a Copy** for PNG, JPEG, Office, PDF, SQLite, and films without their index
- Search by words you remember, Windows' thumbnail caches, and a timeline

## Rescue Copy

Copies a failing drive to an image file or another drive, easy parts first.

- It can stop and carry on later, and its map works with GNU ddrescue
- It can go easy on a hot or struggling drive
- It notices a dying head's stripes and leaves them for last, so the other heads' data comes off first
- Afterwards, **Which Files Were Hit?** lists which files the bad spots hit (FAT, exFAT and NTFS), so a map of bad
  spots becomes "these files are damaged, the rest are fine"

## Are My Files Still OK?

Keeps a fingerprint (SHA-256) of every file in a folder and checks them again later, so you know which photos went bad
over the years while a good copy still exists. The fingerprints are kept in the folder as
`DiskAnvil fingerprints.sha256`, which `sha256sum -c` reads too.

## Recover Partitions

Puts a lost partition table back from GPT's backup copy, from a layout DiskAnvil saw before (it keeps the last 10), or
by scanning the drive. It can be undone.

[DiskAnvil Live](DiskAnvil-Live) also has TestDisk and PhotoRec.
