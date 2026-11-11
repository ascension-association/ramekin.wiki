The device keeps the images of its three most recent successful releases in `/perm/ramekin/images`: **current**, **previous** and one before that. A new image is installed like this:

1. It is downloaded to `/perm`, age-decrypted, checked against the manifest's SHA-256, and its SIF signature is verified against the project public key baked into the device.
2. It is recorded as **on trial**. The old container stops and the new one starts.
3. It must stay up for `health.grace` (default 15s) and, if configured, pass `health.http`, `health.tcp` and `health.exec` within `health.timeout`.
4. If it passes, it becomes current and the old image becomes previous. If it fails, the old container is restarted and the image is marked bad on that device, so it is never retried automatically.

It also survives power loss and boot failures:

- **Power loss mid-trial:** the trial is retried on the next boot, up to 3 boots, then abandoned.
- **Current release fails at boot:** if it no longer passes its health check, the device falls back to the previous release.
- **Crashes after commit:** the container is restarted with exponential backoff (up to 5 minutes).

Fleet rollback is `ramekin promote <older-version>`. It re-points the channel with a new, higher serial. To roll back a single device, use `ramekin rollback <device> [version]` or the fleet dashboard. The device keeps its three most recent successful releases (the current one and two earlier ones), and health-checks the one you pick before switching to it.

gokrazy's own A/B root partitions cover OS and agent updates. For one device on your network, `ramekin device update <device>` wraps `gok update`. For a fleet, publish firmware over the air (see the next section).
