Releases are published to [GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases): free, served from GitHub's CDN, and with no account to create beyond GitHub.

1. **Pick a repository** for releases and put it in `ramekin.yaml` as `releases.github: owner/repo`. Devices download from it anonymously, so make it public. Images are encrypted, but release names, versions and sizes are visible. A dedicated repository (for example `you/your-app-releases`) keeps the release list tidy.
2. **Turn on [immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases)** in that repository (**Settings > General > Releases**). A published release's files and tag can then never be changed or deleted.
3. **Give `ramekin` a token** that can write the repository's contents and releases: `gh auth login`, or a fine-grained token with **Contents: read and write** in `GITHUB_TOKEN`.

```sh
ramekin publish --version 1.0.0           # gate on CVEs, sign, encrypt, create the release, point "stable" at it
ramekin releases
ramekin promote 0.9.0 --channel stable    # roll the whole fleet back
```

What gets published:

| Where | What |
|---|---|
| Release `<app>-<version>` | `<app>.sif.age` (the signed, encrypted image), `sbom.json`, and `manifest.json` (signed) |
| Branch `ramekin-channels`, file `<app>/<channel>.json` | The signed channel pointer devices poll, at `https://raw.githubusercontent.com/<owner>/<repo>/ramekin-channels/<app>/<channel>.json` |

The channel pointer has to change with every publish and promote, so it can't live in an immutable release. `publish` creates the `ramekin-channels` branch on first use, with no history from your other branches. In a repository used only for releases, you can keep the pointers on the default branch instead: set `releases.branch: main` in `ramekin.yaml` (the [advanced example](https://github.com/ascension-association/ramekin-advanced-example) does this).

`publish` refuses to ship if findings reach `scan.fail_on` (default `high`). Accepted risks go in `scan.ignore`; `--allow-vulns` overrides the gate once. It also refuses to reuse a version that has already been published.

**Provision fleet devices:**

```sh
ramekin device init sensor-01 --health-http http://127.0.0.1/
gok --parent_dir ~/gokrazy -i sensor-01 overwrite --full /dev/sdX
```

Each device polls its channel every 5 minutes, with jitter. When it finds a newer serial, it downloads, decrypts, verifies and installs the release. GitHub's CDN caches the channel file for up to 5 minutes, so a publish reaches every device within about 10 minutes.

**Devices need no credentials for updates.** They only download over HTTPS, and everything they download is checked: the channel pointer and manifest are signed by your project key, and the image must match the manifest's SHA-256 and carry a valid signature. So any static host or CDN could serve the same files; set `update.url` in device.json to point a device elsewhere.

**Fleet status:** run `ramekin device set <device> --status-url https://…` to have a device POST a JSON report after every check (its version, previous version, last error and so on) to a webhook or small service of your choice. `ramekin status <device>` shows the same report for a device you can reach directly, and `ramekin --dashboard` shows every device at once (see [Fleet dashboard](#fleet-dashboard) below).

## Fleet dashboard

`ramekin --dashboard` opens a web page showing every device in the project's `.ramekin/devices` (see [Fleet dashboard](https://github.com/ascension-association/ramekin#fleet-dashboard) in the README for a screenshot). For each device it shows:

- **Health:** *Healthy*, *Warning* (update checks failing, or the app has restarted), *Updating* (a release is being health-checked), *Unhealthy* (the app isn't running), *Offline*, or *No release*.
- **Releases:** what's running and the earlier releases the device keeps, each with where it came from (a channel or a push) and when it was installed.
- **Resource use:** CPU, memory, and disk on the data partition (`/perm`). Each meter turns amber at 80% and red at 95%.
- **Details:** uptime, last update check, app restarts and last exit, rejected releases, and the device's permanent UUID and short ID, with **Show QR code** for its label (see [Device UUIDs and labels](Device-UUIDs-and-labels)).

**Live logs.** **Logs** on a device's card opens a panel at the bottom of the page that follows the device's logs, like `ramekin logs -f`: its recent lines first, then new ones as they arrive. It shows one device at a time and keeps the last 2,000 lines. While you're scrolled up it stops jumping to new lines. **Reconnect** appears if the stream drops, and **Close** or Esc stops it.

**gokrazy dashboard.** **GK**, to the right of **Logs**, opens the device's gokrazy dashboard in a new tab, already logged in. The dashboard serves each device's gokrazy on a loopback port of its own and adds the login itself, so no password or token reaches the browser. It gets there one of two ways:

- **Through ramekind** (ramekin 0.3.5 or later on the device): ramekind serves gokrazy's web interface over the device API, with the device token. This works on any device, including official firmware, whose gokrazy has no network password and only answers inside the device.
- **Directly**, for devices with an older ramekind: to `http://<device>:8181/` (see [Ports, the gokrazy dashboard, and finding your device](Ports-the-gokrazy-dashboard-and-finding-your-device)) with the gokrazy password from the device's record (`gokrazy_password`) or its gokrazy instance config (`Update.HTTPPassword`), if something answers there.

When neither works, the card has no **GK**, and its **Details** say why: usually that the device needs firmware with a newer ramekind. If you reach the dashboard through `ssh -L`, **GK** only works in a browser on the machine running the dashboard, since each device's gokrazy has its own port.

**Switching versions.** Each device keeps its three most recent releases that passed their health check there: the one it's running and two earlier ones. The dashboard lists all three, and **Switch** moves the device to either earlier one, after a confirmation. From the terminal, `ramekin rollback <device>` switches to the previous release, and `ramekin rollback <device> <version>` to any kept one. The device runs the chosen release on trial with its usual health check. If that passes, it becomes current and the release it replaced goes to the top of the list, so you can switch back. If it fails, the device keeps the current release and drops the failed one from the list. A device that follows a channel stays on the version you chose until the channel publishes something newer. To roll back the whole fleet, use `ramekin promote` instead.

The dashboard is read-only apart from switching versions: showing logs changes nothing on the device. It has no remote shell or other device controls. **GK** leaves the dashboard for gokrazy's own interface, which has its own controls behind its password.

**Security.** There's no login, so the dashboard only listens on a loopback address (`--listen 127.0.0.1:PORT`). To use it from another machine, forward the port with `ssh -L 8099:127.0.0.1:8099 workstation`. Device tokens stay in the `ramekin` process and never reach the browser, and neither do gokrazy passwords. **GK** opens a session with a one-time key from the dashboard's page, which becomes a session cookie that only that loopback port accepts, so other web pages and programs can't use it. Logs come through the dashboard, which adds the device token, and the page shows them as plain text only, so a device can't inject anything into it. The page accepts requests only from itself: it checks the `Host` header and requires a key that changes every time the dashboard starts.

The dashboard reaches devices over the local network, the same way `ramekin status` does. If a device's address changes and its MAC is known, the dashboard searches for it at most every 2 minutes. Devices need a ramekind that reports health and resource use. For an older one, the dashboard shows a warning and you should run `ramekin device update <device>`. Devices you can't reach directly can still report to a webhook with `--status-url`, and the report includes the same health and resource data.
