Most of these work best from [DiskAnvil Live](DiskAnvil-Live), where the PC's own Windows isn't running.

![Windows Won't Start](https://raw.githubusercontent.com/DannyS124/diskanvil/main/docs/shots/windows-wont-start.png)

## Windows Won't Start

Fixes two common reasons from outside Windows:

- **An update it's stuck on** ("Undoing changes" or "Working on updates" forever) is undone, the way DISM's
  /RevertPendingActions does
- **A damaged registry file** is put back from an earlier day, from RegBack or System Restore's copies

Whatever is changed is kept next to itself, renamed.

## Why Did It Crash?

Explains a Windows that keeps blue-screening, freezing or restarting, from its own event log, crash dumps and error
reports, without starting it: each stop in plain words, the driver it was in, and what they have in common. Then what
to do.

## Save My Files

Everyone's folders and browser bookmarks copied off a PC before it's reinstalled.

## Startup repairs

- **Boot Menu Entries**
- **Repair Linux Boot**
- **Windows Drivers and Services**: switch a bad driver off
- **The Windows product key**
- **Make Room for Windows Recovery**: for update error 0x80070643

A Windows drive that Windows didn't close properly can be opened for fixing: the tools say why it won't open and offer
to clear the mark first. One left hibernated by Fast Startup still needs Windows shut down fully first.

## Scan for Viruses

With ClamAV (or Microsoft Defender on Windows), plus everything that starts with Windows, its boot files and Secure
Boot. It spots files dressed up as others (`invoice.pdf.exe`) and deletes nothing until you've seen the list.

Scanning from DiskAnvil Live is better: Windows isn't running, so nothing on it can hide. The first time, it offers to
download ClamAV's list of known malware (about 250 MB), and keeps it on the stick for next time.

## What This PC Did

What a Windows, Linux or Mac drive was used for, from its own records, without starting it: USB drives, programs run,
files opened, websites, networks, sign-ins.

## Look Closer

Enhances pictures and films the way forensic video tools do: sharpening, blur taken out, a spot made bigger, a number
plate straightened, frames stacked to even out grain, any speed a frame at a time. Every step is written into what's
saved, and nothing is made up.

## Write-Protected Drive

Finds out why a stick, card or drive won't let you save (a lock switch, a worn-out stick, a read-only flag, a Windows
setting) and fixes it where a program can. A card's lock switch and a stick that's worn out are said plainly, with no
pretend fix.
