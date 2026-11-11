`device init` builds an OS image for one board, with that device's name, API token and keys inside it. For a fleet, build one **fleet image** instead. Each device keeps its own identity on its data partition (`/perm`), so the same image, and the same firmware updates, serve every device of a kind.

```sh
ramekin firmware init --from hello            # or --target rpi|amd64; creates ~/gokrazy/<app>-fleet
gok --parent_dir ~/gokrazy -i hello-web-fleet overwrite --full /dev/sdX
ramekin device claim kitchen-01 192.168.1.40  # asks for the pairing code shown on the device
```

**Claiming.**
- **First boot:** a device from the fleet image starts **unclaimed**. It creates its own signing key and age key on `/perm`, runs no app and accepts no updates. It shows a 6-digit pairing code on its console and in its gokrazy log.
- **`device claim`:** with the right code, the workstation signs an identity record with the project key. The record binds the device's name to its public keys and to the board's hardware serial (from the device tree on the Pi and Rockchip boards, or DMI on PCs). The device stores the record, an API token and its own gokrazy password, then restarts as that device.
- **Encryption:** the device's age key is added to `keys/recipients.txt`, so later releases are encrypted to it.
- **Boards built with `device init`:** claim them with their existing token, and no code is needed. They keep their token and gokrazy password.
- **Official firmware:** see [Official firmware for your board](Official-firmware-for-your-board). Claiming works the same way, and the claim also carries the project's settings.

**Identity checks.**
- **On the device:** ramekind checks its identity record at every start against the project key, its own keys and the hardware serial. An edited record, or one copied from another device or onto another board, is refused, and the device is treated as unclaimed.
- **On the workstation:** a claimed device signs every answer with its key. `status`, `ps`, `push`, `rollback`, firmware pushes and the dashboard accept only answers signed with the key recorded at claim time, and status requests carry a fresh nonce so an old answer can't be replayed. Status reports to `--status-url` are signed too, in the `Ramekin-Signature` header.
- **What it doesn't stop:** someone with the device in hand can still copy its keys from the card, or replace the image. Stopping that needs secure boot and hardware key storage (TPM or secure element), which Ramekin doesn't use yet.

**Firmware updates.** Firmware is the fleet image itself: the kernel, gokrazy and ramekind.

```sh
ramekin firmware push kitchen-01 --version 0.9.0    # try it on one claimed device over the network
ramekin firmware publish --version 1.0.0           # release it; every claimed device installs it
```

`publish` encrypts the boot and root partition images to every recipient, signs a firmware manifest, and creates the GitHub release `<app>-firmware-<version>`. Set `releases.firmware: owner/repo` in `ramekin.yaml` to publish firmware to a repository of its own. Devices check the firmware channel along with the app channel, and they install new firmware with a **test boot**:

1. ramekind writes the new root to the spare root partition and the new boot partition in place, then asks gokrazy to boot the new root **once**.
2. It reads the boot partition back first. If gokrazy didn't mark the test boot correctly, it puts the boot partition back and cancels the install instead of rebooting.
3. On the test boot, the new image must start its app, pass the app's health check and reach its firmware channel. Then ramekind makes the image permanent and restarts once more, so gokrazy treats the new root as the active one.
4. If the check fails, ramekind reboots into the previous image. A test boot that hangs also returns to the previous image, at the next reboot or when the hardware watchdog fires. The failed version is recorded and never installed again from the channel.

**A firmware update restarts the device more than once,** and the app stops each time:
- **Into the new image:** for its test boot.
- **Once it's confirmed:** so gokrazy treats the new image's partition as the active one.
- **If it's rejected:** back into the previous image.

Each restart takes about half a minute, so plan for a minute or two in which the app comes and goes. Publish firmware when that's acceptable for your devices.

During a test boot, a failing app isn't rolled back: the firmware is what's on trial. `ramekin status` shows the firmware version, any pending install and failed versions, and so does the dashboard's Details.

**The kernel has no second copy.** It lives on the single boot partition with the device tree and bootloader files. A fallback runs the old root with the new kernel, and a kernel that doesn't boot needs the card rewritten by hand. Try new kernels with `firmware push` on a test device before you publish them.

**Test boots need a fixed gokrazy.** gokrazy releases up to now put the test-boot flag in the wrong place ([gokrazy#395](https://github.com/gokrazy/gokrazy/issues/395)). On boards that boot through systemd-boot (PCs, many EFI arm64 boards), that leaves the device unbootable. On a Raspberry Pi the test boot quietly does nothing. Until the fix ([gokrazy#396](https://github.com/gokrazy/gokrazy/pull/396)) is released, build images with it by adding a `replace` to the gokrazy module in the instance's build directory, then install it once with a normal `ramekin device update`:

```sh
cd ~/gokrazy/<instance>/builddir/github.com/gokrazy/gokrazy
go mod edit -replace github.com/gokrazy/gokrazy=github.com/ben-auo/gokrazy@fix-testboot-cmdline
```

Ramekin's read-back check (step 2) protects devices that don't have the fix yet. It also keeps the hardware watchdog alive on a test boot, when gokrazy's init can't.
