**Hello World on a NanoPi R76S.** Take a [NanoPi R76S](https://www.friendlyelec.com/index.php?route=product/product&product_id=303) out of the box, flash it, run your first app on it, change the app, then install it all onto the R76S's eMMC so it runs without the SD card. It takes about 15 minutes.

**You need:**
- the R76S, with eMMC storage, connected to your network and with a screen on its HDMI port;
- a microSD card of 2 GB or more;
- on your Linux computer: [Go](https://go.dev/dl/) and [Apptainer](https://apptainer.org/docs/admin/main/installation.html#install-from-pre-built-packages).

**1. Install the CLI and the vulnerability scanners.** [`syft`](https://github.com/anchore/syft) lists what's in each image and [`grype`](https://github.com/anchore/grype) checks it for known vulnerabilities. Ramekin scans every build with them. `go install` puts all three in `~/go/bin`, which needs to be on your `PATH`.

```sh
go install github.com/ascension-association/ramekin/cmd/ramekin@latest
go install github.com/anchore/syft/cmd/syft@latest
go install github.com/anchore/grype/cmd/grype@latest
```

`ramekin build` and `ramekin push` stop with an error if either scanner is missing. `--no-scan` skips the scan, but don't use it for anything you ship: the scan is what keeps known vulnerabilities off your devices.

**2. Flash the firmware.** Download the [official R76S firmware](https://github.com/ascension-association/firmware.r76s) and write it to the card. Replace `/dev/sdX` with your card; this erases it.

```sh
curl -LO https://github.com/ascension-association/firmware.r76s/releases/latest/download/r76s.img.gz
gunzip -c r76s.img.gz | sudo dd of=/dev/sdX bs=4M conv=fsync status=progress
```

Put the card in the R76S and power it on. After about a minute, its screen shows a pairing code. Leave it running while you create the project.

**3. Create a project on your Linux computer.** Run this and the remaining steps there, not on the R76S: the device only runs what you push to it. `ramekin init` starts you with a placeholder app, `app.sh`: every 10 seconds it prints "Hello" in large letters with [figlet](http://www.figlet.org/), then the device's name. Replace it with any app, in any language, new or existing: the [Web Page](Web-Page-Example), [Advanced](Advanced-Example) and [Persistent Overlay](Persistent-Overlay-Example) examples serve a web page with nginx, run a Go web app with a database, and build an app interactively. `example.def` packages the app into a container: it starts from [Wolfi](https://github.com/wolfi-dev), adds the `figlet` package, and comes to about 6 MiB with no known vulnerabilities.

```sh
ramekin init example && cd example
ramekin keys generate
```

**4. Claim the device.** Its screen now shows **Pairing code 123456**. This command finds the R76S on your network and asks for that code: type the 6 digits. Or pass it directly: `ramekin device claim example --code 123456`. The code proves you have the device in hand, and once claimed, the device trusts only your project's key. The device picks a new code each time it starts, so use the one on the screen now.

```sh
ramekin device claim example
```

**5. Build the app and push it to the device.**

```sh
ramekin build
ramekin push example
ramekin logs example -f
```

```
 _   _      _ _
| | | | ___| | | ___
| |_| |/ _ \ | |/ _ \
|  _  |  __/ | | (_) |
|_| |_|\___|_|_|\___/

from example
```

**6. Change it and push again.**

```sh
sed -i 's/figlet "Hello"/figlet "Hello World"/' app.sh
ramekin build && ramekin push example
ramekin logs example -f
```

```
 _   _      _ _        __        __         _     _
| | | | ___| | | ___   \ \      / /__  _ __| | __| |
| |_| |/ _ \ | |/ _ \   \ \ /\ / / _ \| '__| |/ _` |
|  _  |  __/ | | (_) |   \ V  V / (_) | |  | | (_| |
|_| |_|\___|_|_|\___/     \_/\_/ \___/|_|  |_|\__,_|

from example
```

This project is in [ramekin-app-example](https://github.com/ascension-association/ramekin-app-example).

**7. Install onto the eMMC.** So far the R76S runs from the SD card. Install it onto its built-in eMMC storage so it no longer needs the card. It keeps its identity, settings and app. Type the device's name when asked to confirm.

```sh
ramekin device install example --to emmc
```

If the eMMC already holds an operating system, the command stops and says it needs `--overwrite`. Run it again with `--overwrite` to erase that system and install. Writing takes a few minutes. Then the device powers off: remove the SD card and power it on again. It starts from the eMMC, and your app runs as before. Keep the card as a fallback.

The device keeps its firmware up to date from the official firmware's channel. A firmware update restarts the device more than once, so expect your app to be briefly unavailable a few times while it installs. A new app version runs only after it starts cleanly; otherwise the device goes back to the previous one.

**Next:**
- **Get alerts for new vulnerabilities:** see [Vulnerability scanning and alerts](Vulnerability-scanning-and-alerts).
- **Ship to a fleet:** publish releases that every device installs itself (see [Ship to a fleet of devices](Ship-to-a-fleet-of-devices)).
- **Watch devices:** `ramekin --dashboard` shows every device (see [Fleet dashboard](https://github.com/ascension-association/ramekin#fleet-dashboard) in the README).
- **Other boards and techniques:** see the [wiki home page](Home).
