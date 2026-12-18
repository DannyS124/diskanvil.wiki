## Disk Health

Right-click a drive → Disk Health. It reads the drive's own health data (SATA and NVMe) and gives a plain verdict
with every reason behind it, based on the numbers [Backblaze's drive stats](https://www.backblaze.com/cloud-storage/resources/hard-drive-test-data)
tie to failures. A bar at the top of the main window warns you when a drive starts to go.

**History** keeps a point a day for each drive (temperature, replaced, waiting and unreadable sectors, cable errors,
wear, media errors, data written) and draws them as graphs. An optional daily check, off until you tick it there,
runs from a systemd user timer on Linux or a scheduled task on Windows and tells you when a drive got worse.

It also shows what the maker knows:

- Seagate's FARM hours next to SMART's, so a wiped history shows
- eMMC wear, SMR drives, known firmware bugs, badly aligned partitions
- Backblaze's failure rate for the model
- What's That Noise?

## Scan for Bad Sectors

Reads every sector and draws a map. A bad patch doesn't hold it up: it jumps ahead, reaches the end, then comes back
for what it skipped, so every sector is still read once. **Repair** rewrites the unreadable blocks so the drive swaps
in spares, and keeps everything around them.

## Self-tests and firmware

The drive's own short, long and conveyance tests and their history, SMART switched back on, and firmware updates
through fwupd (Linux).

## Burn In a New Drive

![Burn In a New Drive](https://raw.githubusercontent.com/DannyS124/diskanvil/main/docs/shots/burn-in.png)

Tools → Burn In a New Drive. Worth doing before your files go on a new, shucked or second-hand drive:

1. its own short self-test
2. every byte written and read back (a fake drive is caught too)
3. its long self-test
4. its health counters compared before and after

Then a verdict and a PDF report. **It erases the drive**, so do it before you copy anything on.

## Write Speed Over Time

![Write Speed Over Time](https://raw.githubusercontent.com/DannyS124/diskanvil/main/docs/shots/write-speed.png)

Draws the speed while a lot is written, so you see how big an SSD's or stick's fast cache is and how slow it gets
after it. Cheap and fake drives give themselves away here.

## Benchmark

Read speed on any drive, plus an optional write test.

## Self-Encrypting Drive

Shows whether a drive encrypts in hardware (TCG Opal and friends) and whether it's locked, read-only. A locked
second-hand one can be reset with the PSID printed on its label. That erases it for good, after you type the PSID and
the drive's name.

## Drive settings

Power saving, write cache and read-ahead for every SATA drive; spin-down, seek noise and Sleep Now for hard drives
(Linux). DiskAnvil Live also finds a hidden area (HPA) at the end of a drive and gives the space back.

## Hardware Check

![Hardware Check](https://raw.githubusercontent.com/DannyS124/diskanvil/main/docs/shots/hardware-check.png)

The rest of the PC: what's in it, heat and speed under full load, battery wear, every key on the keyboard, dead pixels
and the camera, with a report.
