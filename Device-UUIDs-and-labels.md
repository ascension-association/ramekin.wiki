Every Ramekin device has a permanent UUID, so you can label the physical board and always tell which device it is.

**Where it comes from.** The UUID is derived from the board's hardware ID: its serial number (Raspberry Pi and most Rockchip boards, such as the NanoPi R76S), or the DMI UUID of a PC or VM. Ramekin computes a UUIDv5 from it, so nothing is stored and nothing can drift. The UUID stays the same through:

- firmware updates;
- reflashing the device, or installing it onto eMMC;
- releasing and re-claiming it, or moving it to another project.

A board with no hardware ID, which is rare (`ramekin device claim` warns about it), gets a random UUID kept on its data partition (`/perm`). That one survives firmware updates, but not a reflash.

**Seeing it.**

```sh
ramekin device list
```

```
example              b8eafc38-a150-5c76-a06e-93a1fe3cccde  http://192.168.31.104:8095
```

`ramekin status <device>` includes it as `uuid`, and the [fleet dashboard](Ship-to-a-fleet-of-devices#fleet-dashboard) shows it in each card's **Details**.

**Printing a label.**

```sh
ramekin device label example                  # writes example-label.svg
ramekin device label example -size 40 -o labels/example.svg
```

The label is an SVG: a QR code containing just the UUID, with the device name and the UUID printed under it. It's 30 mm wide by default; `-size` sets the width in millimetres. Any QR scanner or inventory app reads the UUID directly. The code uses error correction level Q, so it still scans with a quarter of it scratched off.

On the dashboard, **Show QR code** in a card's **Details** displays the same label, with a link to download it.

**Older devices.** Devices running firmware from before ramekin 0.3.6 don't report their UUID, but Ramekin derives the same one from the hardware ID it recorded when you claimed the device, so their labels work too.
