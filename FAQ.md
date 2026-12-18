**Is it free?**  
Yes, and it's staying free. It's GPL-3.0-or-later. If it helped you, you can say thanks on
[Ko-fi](https://ko-fi.com/K0C528JI83).

**Does it run as root?**  
Not on Linux. It runs as you, and anything that needs root goes through UDisks or systemd, so your system's own
password prompt (polkit) asks; DiskAnvil never sees that password. On Windows it needs admin rights, because Windows
only lets admins work with drives directly. DiskAnvil Live runs as root, since it's its own system on a stick.

**Can I format my system drive by accident?**  
No. The drive your system runs from is locked.

**Does it go online?**  
Only when you open Check for Updates. It doesn't listen for other programs either: no network port, no socket, no
D-Bus service of its own.

**Does Recover a Forgotten Passphrase send anything anywhere?**  
No. The drive is only read and nothing leaves the computer. It's for your own drives, and it finds weak or
half-remembered passphrases, not strong ones.

**Why isn't it on Flathub?**  
A disk manager needs more access than Flathub allows. The Flatpak is on the
[Releases page](https://github.com/DannyS124/diskanvil/releases) instead.

**Why does Windows warn me about the installer?**  
It isn't signed yet. Check it against the SHA256SUMS file from the release if you want to be sure it's the real one.

**What happened to DiskForge?**  
Same program, new name, from 0.5.2 (too many other things are called DiskForge). Settings, add-ons and the virus list
move over by themselves, and DiskForge Live sticks can be updated with Make a DiskAnvil Live USB.

**Is there a list of add-ons to download?**  
Not yet. To share one, send its `addon.json`; the other person adds it with Tools → Add-ons → Install from File. See
[Add-ons and Themes](Add%E2%80%90ons-and-Themes).

**Can I translate it?**  
Yes, see [Building from Source](Building-from-Source#translating).

**Where's the changelog?**  
[CHANGELOG.md](https://github.com/DannyS124/diskanvil/blob/main/CHANGELOG.md), and each release's notes on the
[Releases page](https://github.com/DannyS124/diskanvil/releases).
