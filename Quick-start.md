**Hello World** on a [NanoPi R76S](https://www.friendlyelec.com/index.php?route=product/product&product_id=308) (takes about 10 minutes).

**You need:**
- the R76S, connected to your network, with a screen on its HDMI port;
- a microSD card of 2 GB or more;
- on your Linux computer: [Go](https://go.dev/dl/) and [Apptainer](https://apptainer.org/docs/admin/main/installation.html#install-from-pre-built-packages).

**1. Install the Ramekin CLI and the vulnerability scanners.** [`syft`](https://github.com/anchore/syft) lists what's in each image and [`grype`](https://github.com/anchore/grype) checks it for known vulnerabilities. Ramekin scans every build with them. `go install` puts all three in `~/go/bin`, which needs to be on your `PATH`.

```sh
go install github.com/ascension-association/ramekin/cmd/ramekin@latest
go install github.com/anchore/syft/cmd/syft@latest
go install github.com/anchore/grype/cmd/grype@latest
```

`ramekin build` and `ramekin push` stop with an error if either scanner is missing. `--no-scan` skips the scan, but don't use it for anything you ship: the scan is what keeps known vulnerabilities off your devices.

To update Ramekin later, run `ramekin update`. `ramekin version` shows which version you have, and other commands mention it when a newer release is out.

**2. Flash the firmware.** Download the [official R76S firmware](https://github.com/ascension-association/firmware.r76s) and write it to the card. Replace `/dev/sdX` with your card; this erases it.

```sh
curl -LO https://github.com/ascension-association/firmware.r76s/releases/latest/download/r76s.img.gz
gunzip -c r76s.img.gz | sudo dd of=/dev/sdX bs=4M conv=fsync status=progress
```

Put the card in the R76S and power it on. During system boot, its screen shows "Locked". After about a minute, its screen shows a pairing code. Leave it running while you create the project.

**3. Create a project on your Linux computer.** Run this and the remaining steps there, not on the R76S: the device only runs what you push to it. `ramekin init example` starts you with a placeholder app, `app.sh`: every 10 seconds it prints "Hello" in large letters with [figlet](http://www.figlet.org/), then the device's name. Replace it with any app, in any language, new or existing: the [Web Page](Web-Page-Example), [Advanced](Advanced-Example) and [Persistent Overlay](Persistent-Overlay-Example) examples serve a web page with nginx, run a Go web app with a database, and build an app interactively. `example.def` packages the app into a container: it starts from [Wolfi](https://github.com/wolfi-dev), adds the `figlet` package, and comes to about 6 MiB with no known vulnerabilities.

```sh
ramekin init example && cd example
ramekin keys generate
```

**4. Claim the device.** In this example, assume the screen shows **Pairing code 123456**. Either use the code below to find the R76S on your network and type the 6 digits or pass it directly: `ramekin device claim example --code 123456`. The code proves you have the device in hand, and once claimed, the device trusts only your project's key. The device picks a new code each time it starts, so use the one on the screen now.

```sh
ramekin device claim example
```

**5. Build the app and push it to the device.**

```sh
ramekin build
ramekin push example
```

**6. Watch it in the dashboard.** The fleet dashboard shows your device's health, the releases it keeps, its CPU, memory and disk use, and its logs. Start it in a second terminal, in the `example` directory. It opens in your browser and runs until you press Ctrl-C.

```sh
ramekin --dashboard                         # http://127.0.0.1:8099/
```

The `example` card shows *Healthy* and the release you just pushed. Click **Logs** on the card. A panel opens at the bottom of the page and follows the device's logs: your app's output, mixed with ramekind's own messages. Every 10 seconds, the app prints:

```
 _   _      _ _
| | | | ___| | | ___
| |_| |/ _ \ | |/ _ \
|  _  |  __/ | | (_) |
|_| |_|\___|_|_|\___/

from example
```

**7. Change it and push again.** Back in the first terminal, keeping the dashboard open:

```sh
sed -i 's/figlet "Hello"/figlet "Hello World"/' app.sh
ramekin build && ramekin push example
```

When the push finishes, the new version is running, and the **Logs** panel shows its output. It keeps following across pushes:

```
 _   _      _ _        __        __         _     _
| | | | ___| | | ___   \ \      / /__  _ __| | __| |
| |_| |/ _ \ | |/ _ \   \ \ /\ / / _ \| '__| |/ _` |
|  _  |  __/ | | (_) |   \ V  V / (_) | |  | | (_| |
|_| |_|\___|_|_|\___/     \_/\_/ \___/|_|  |_|\__,_|

from example
```

The card now lists this release as running, with the one from step 5 below it. Click **Switch** next to the step 5 release to put "Hello" back on the device, and watch the output change again. For everything the dashboard shows, see [Fleet dashboard](Ship-to-a-fleet-of-devices#fleet-dashboard).

This project is in [ramekin-app-example](https://github.com/ascension-association/ramekin-app-example).

The device keeps its firmware up to date from the official firmware's channel. A firmware update restarts the device more than once, so expect your app to be briefly unavailable a few times while it installs. A new app version runs only after it starts cleanly; otherwise the device goes back to the previous one.

**8. Optional: run without the SD card.** If your R76S has eMMC storage, install onto it. The device keeps its identity and app, then powers off; remove the card and power it on.

```sh
ramekin device install example --to emmc      # add --overwrite to erase an OS already on the eMMC
```

**Next:**
- **Get alerts for new vulnerabilities:** see [Vulnerability scanning and alerts](Vulnerability-scanning-and-alerts).
- **Ship to a fleet:** publish releases that every device installs itself (see [Ship to a fleet of devices](Ship-to-a-fleet-of-devices)).
- **Other boards and techniques:** see the [wiki home page](Home).
