The easiest way to run a fleet is **official firmware**: a ready-made image for a board, with gokrazy, the kernel and ramekind, and no project of its own. Anyone can flash it. Devices learn your project when you claim them, and keep following the board's firmware channel for OS updates.

| Board | Repository |
|---|---|
| FriendlyElec NanoPi R76S | [firmware.r76s](https://github.com/ascension-association/firmware.r76s) |

Point your project at it in `ramekin.yaml`:

```yaml
firmware:
  github: ascension-association/firmware.r76s
  board: r76s
```

Flash a device with the image from the firmware's latest release, boot it, and claim it with the pairing code shown on its screen:

```sh
ramekin device claim kitchen-01 192.168.1.40 --health-http http://127.0.0.1/
```

The claim gives the device your project's signing key, app channel and app settings, which it keeps on `/perm`. It then installs your app from your channel.
- **Changing settings:** `ramekin device set kitchen-01 …` changes them over the device's API, signed with the project key.
- **Handing a device over:** `ramekin device release kitchen-01` factory-resets it, for another project or a fresh claim. It erases the device's identity, settings, apps and app data, keeps its firmware, and restarts unclaimed.

**Storage.** Flashed cards start small and fill themselves: the image's `/perm` partition is 164 MB, and on first boot the device grows it, and its file system, to the end of the card. `ramekin status` lists the device's disks (`disks`), including any eMMC or NVMe.

**Processes.** `ramekin ps <device>` lists what runs on a device in two groups: the device's own (gokrazy's services, ramekind and gk-lockscreen), then the app's, which run in its container from its SIF. Add `--kernel` for kernel threads, or `--json` for the device's signed answer. Like status, the answer is signed and answers a fresh nonce.

**Installing to eMMC or NVMe.** `ramekin device install kitchen-01 --to emmc` (or `--to nvme`, or a disk name such as `mmcblk0`) moves a device that boots from an SD card onto its internal storage:

1. **Write the image:** the device downloads its firmware's disk image, checks it against the firmware's signed manifest, and writes it to the disk.
2. **Give the disk its own partition IDs:** every card flashed from the image shares them, and the kernel finds its root partition by them.
3. **Copy the data:** it copies its identity, settings, apps and app data, then powers off. Remove the card and power on: it boots from the internal disk and grows `/perm` to fill it.

The command asks you to confirm, and the request is signed with the project key. It refuses a disk that already has partitions, such as a preinstalled OS, unless you add `--overwrite`. The card itself is left unchanged, as a fallback. On the R76S, the board boots from an SD card when one is inserted, so the card must come out. Booting from NVMe depends on the board's bootloader, so check that your board can before installing there.

**Two kinds of trust:**
- **Firmware:** official firmware is signed with the firmware repository's key (`keys/firmware-sign.pub`). It isn't encrypted, because it contains no secrets.
- **Apps:** they're signed with your project's key. The device takes that key from the claim, and the pairing code shows the claim comes from someone with the device in hand.
- **No gokrazy password:** official images have none, so gokrazy's web interface is reachable only from the device itself. A password in a public image would be public. The fleet dashboard's **GK** button still opens it, through ramekind and the device token, once the device's firmware includes ramekin 0.3.5 or later. So `ramekin device update` doesn't apply to these devices: their OS comes from the firmware channel.

**Moving devices built for your project over:** a device on your own fleet image trusts only your project's key for firmware. Point `ramekin.yaml` at the official firmware, then push one image built from your fleet image (`ramekin firmware push <device>`). That image follows the official channel and trusts its key, and the device moves to the official firmware on its own.

**Publishing official firmware** (for maintainers of a board's firmware repository, in its checkout):

```sh
ramekin firmware init --board r76s --github ascension-association/firmware.r76s --from <gokrazy instance for the board>
ramekin firmware publish --version 1.0.0
```

`init` writes `firmware.yaml`, creates the firmware signing key, and sets up the gokrazy instance (`~/gokrazy/firmware.r76s`). Before publishing, try a build on one of your own claimed devices: from that device's project, run `ramekin firmware push <device> --version 1.0.1-rc1 --firmware-dir ~/firmware.r76s`. It's signed with the firmware key but not published, so other devices don't see it. Commit `firmware.yaml` and `keys/firmware-sign.pub`. Keep `keys/firmware-sign.key` secret and backed up: without it, no more firmware can be published for those devices.
