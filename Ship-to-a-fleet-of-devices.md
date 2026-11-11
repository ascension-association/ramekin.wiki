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

**Fleet status:** run `ramekin device set <device> --status-url https://…` to have a device POST a JSON report after every check (its version, previous version, last error and so on) to a webhook or small service of your choice. `ramekin status <device>` shows the same report for a device you can reach directly, and `ramekin --dashboard` shows every device at once (see [Fleet dashboard](https://github.com/ascension-association/ramekin#fleet-dashboard) in the README).
