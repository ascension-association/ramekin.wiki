A health check is how a device decides that a new version works. If you don't configure one, the container just has to stay up for 15 seconds. Pick the strongest check your app supports:

- **Serves HTTP** (like the Web Page Example): `--health-http http://127.0.0.1/` checks that a page returns 2xx.
- **No ports at all** (a sensor poller, an MQTT publisher): no probe. The container only has to survive the grace period.
- **Listens on a port** (a database, a broker): `--health-tcp 127.0.0.1:5432` checks that the port accepts connections.
- **Has a readiness tool:** `--health-exec` checks that the app actually works. The command runs with the container's own binaries, files, mounts and Unix sockets, using the container's environment and `PATH`. Exit status 0 means healthy; each attempt may take up to 30s.
- **No port, but writes state:** a script fits, e.g. `--health-exec "sh -c 'find /data/heartbeat -mmin -1 | grep -q .'"`.

The command doesn't join the container's process namespace, so anything that lists processes sees the device's processes, not just the container's. Socket-based readiness tools aren't affected.

If you set more than one check, all of them must pass.
