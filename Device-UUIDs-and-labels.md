Every Ramekin device has a permanent UUID, and a 10-character **short ID** made from it for labels, so you can label the physical board and always tell which device it is.

**Where it comes from.** The UUID is derived from the board's hardware ID: its serial number (Raspberry Pi and most Rockchip boards, such as the NanoPi R76S), or the DMI UUID of a PC or VM. Ramekin computes a UUIDv5 from it, so nothing is stored and nothing can drift. The UUID stays the same through:

- firmware updates;
- reflashing the device, or installing it onto eMMC;
- releasing and re-claiming it, or moving it to another project.

A board with no hardware ID, which is rare (`ramekin device claim` warns about it), gets a random UUID kept on its data partition (`/perm`). That one survives firmware updates, but not a reflash.

**The short ID.** A UUID is too long to print legibly on a small sticker, so labels carry a short ID instead, such as `Q3NFR-E51A1`. It's 50 bits of the UUID in [Crockford base32](https://www.crockford.com/base32.html), which uses only digits and capitals and leaves out I, L, O and U, so it's hard to misread. It's as permanent as the UUID. Two devices sharing one is very unlikely (about 1 in 2 million for a 50,000-device fleet), and `ramekin device list` and `ramekin device label` warn if it happens in a project.

**Seeing them.**

```sh
ramekin device list
```

```
example              Q3NFR-E51A1  b8eafc38-a150-5c76-a06e-93a1fe3cccde  http://192.168.31.104:8095
```

`ramekin status <device>` includes them as `uuid` and `short_id` (for devices whose firmware includes ramekin 0.3.7 or later), and the [fleet dashboard](Ship-to-a-fleet-of-devices#fleet-dashboard) shows both in each card's **Details**.

**Printing a label.**

```sh
ramekin device label example                          # example-label.svg, 1.5 x 0.75 in at 300 dpi
ramekin device label example -dpi 203                 # for a 203 dpi thermal printer
ramekin device label example -size 38x19mm -o labels/example.svg
```

The label is an SVG: a QR code containing just the short ID, with the short ID printed in large type. The device name isn't on it, since names can change.

- **Size:** 1.5 × 0.75 in by default, the most common IT asset sticker. `-size` takes width × height in `in` or `mm`. On a wide label the ID is to the right of the code, on two lines (`Q3NFR-` / `E51A1`); on a square or tall one it's under the code.
- **Printer resolution:** `-dpi` sets it, 300 by default; many thermal label printers are 203. The label is laid out in printer dots, and the QR code's modules are whole dots (7 at the default size, about 0.6 mm), so it prints sharp. Print it at 100% scale, not "fit to page".
- **Scanning:** the short ID fits the smallest QR code (21 × 21 modules), and any QR scanner or inventory app reads the ID directly. The code uses error correction level Q, so it still scans with a quarter of it scratched off.

Labels made with ramekin 0.3.6 carry the full UUID instead. Reprint them to get the short ID.

On the dashboard, **Show QR code** in a card's **Details** displays the same label, with a link to download it.

**Older devices.** Devices running firmware from before ramekin 0.3.6 don't report their UUID, but Ramekin derives the same UUID and short ID from the hardware ID it recorded when you claimed the device, so their labels work too.
