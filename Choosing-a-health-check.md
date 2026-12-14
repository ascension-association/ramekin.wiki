A health check is how a device decides that a new version works. If you don't configure one, the container just has to stay up for 15 seconds. Pick the strongest check your app supports:

- **Serves HTTP** (like the Web Page Example): `--health-http http://127.0.0.1/` checks that a page returns 2xx.
- **No ports at all** (a sensor poller, an MQTT publisher): no probe. The container only has to survive the grace period.
- **Listens on a port** (a database, a broker): `--health-tcp 127.0.0.1:5432` checks that the port accepts connections.
- **Has a readiness tool:** `--health-exec` checks that the app actually works. The command runs with the container's own binaries, files, mounts and Unix sockets, using the container's environment and `PATH`. Exit status 0 means healthy; each attempt may take up to 30s.
- **No port, but writes state:** a script fits, e.g. `--health-exec "sh -c 'find /data/heartbeat -mmin -1 | grep -q .'"`.

The command doesn't join the container's process namespace, so anything that lists processes sees the device's processes, not just the container's. Socket-based readiness tools aren't affected.

If you set more than one check, all of them must pass.

## While the app runs

A check isn't only for new versions. From Ramekin 0.4.4 the device runs it again every 30 seconds while the app runs, because an app can hang without exiting: a deadlock or a stuck network call leaves the container up but doing nothing. If 3 checks in a row fail, the device restarts the app, as if it had exited.

A restart doesn't help when something outside the app is stuck, such as a driver or the network stack. `--health-reboot-after 3` reboots the device once the app has been restarted 3 times in a row for failing its checks. The device reboots for this at most once an hour, so a fault that a reboot doesn't fix can't keep it rebooting.

```sh
ramekin device set kitchen-01 --health-interval 30s --health-failures 3 --health-reboot-after 3 --apply
```

- `--health-interval`: how often to check while the app runs (default 30s; negative turns it off).
- `--health-failures`: how many failed checks in a row restart the app (default 3).
- `--health-reboot-after`: how many of those restarts in a row reboot the device (default 0: never).

This only works if the check looks at what matters. A page that always returns 200 passes even while the app's real work is stuck, like a watchdog reset from a timer that keeps firing while the main loop hangs. Have the health URL check the app's main loops and answer 503 when one has stalled.

With no probe set (only the grace period), there's nothing to run, so a running app is only restarted when it exits.
