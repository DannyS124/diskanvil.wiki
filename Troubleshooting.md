## Every change fails with "Not authorized"

Your desktop isn't running a polkit agent. KDE and GNOME have one; on tiling window managers you start one yourself
(polkit-kde-agent, polkit-gnome or hyprpolkitagent).

## It says a feature needs a package

Install that package (see [Extra packages](Installing#extra-packages), or Tools → Optional Components) and try again.

## A drive is missing

Press F5. Empty card readers are hidden on purpose.

## A Windows drive opens read-only, or won't mount ("wrong fs type, bad option, bad superblock")

Windows didn't shut down fully: Fast Startup (on by default), a crash or a power cut. DiskAnvil opens it read-only so
its files can be copied off. To make it writable, start Windows and shut it down while holding Shift.

## Windows says "Windows protected your PC" when I run the setup

The installer isn't signed yet. Click **More info**, then **Run anyway**.

## Something in the Flatpak doesn't work

Some tools need one extra permission in the Flatpak; Help → Problems explains it. Try Starting It can't work there.
See [Other distros](Installing#other-distros).

## Secure Erase says the drive is frozen

That's normal. See the [Secure Erase Guide](Secure-Erase-Guide).

## Reporting a bug

Open an [issue](https://github.com/DannyS124/diskanvil/issues).

- If it's about a particular drive, include the output of `diskanvil --dump`.
- If it went wrong while DiskAnvil was doing something, run `diskanvil --log ~/diskanvil.log`, do it again and attach
  the log. It lists what DiskAnvil asked the system to do and what came back, never passwords.
- On DiskAnvil Live, the `logs/` folder on the stick has all of that already (see
  [DiskAnvil Live](DiskAnvil-Live#logs)). They contain serial numbers, so look before posting them.

## Security problems

If you find a way DiskAnvil could wipe or change something it shouldn't, or a way for another program, a drive or a
file to make it do something, please report it privately (Security tab → Report a vulnerability) instead of opening a
public issue.
