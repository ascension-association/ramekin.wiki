If `~/gokrazy/<device>` already exists, `ramekin device init <device>` adds ramekind to it instead of creating a new instance. Your other settings are kept, and a backup is saved as `config.json.bak`.

**Ramekin devices run one gokrazy package, plus one optional one:** `github.com/ascension-association/ramekin/cmd/ramekind`, and optionally `github.com/ascension-association/gk-lockscreen` (`device init --lockscreen` adds it to a new instance). Devices you develop with and push to locally may also run gokrazy's development tools: `github.com/gokrazy/breakglass`, `fbstatus`, `hello` and `serial-busybox`. The fleet image may not. The kernel comes from `KernelPackage`, which must be a repository named `kernel` or `kernel.<name>` (gok's default, `github.com/gokrazy/kernel.rpi`, if unset). `device init` and every `device update` enforce this, and so do `firmware init` and every firmware build. They remove any other package from `Packages`, such as a kernel listed there or, in the fleet image, a development tool, together with its `PackageConfig`. They add ramekind if it's missing, keep gk-lockscreen if it's there, and print what changed. Kernel repositories are removed from `Packages` too: gok takes the kernel only from `KernelPackage`. gokrazy's own system services (DHCP, NTP and so on) are configured separately and aren't affected.

```sh
gok -i hello add github.com/ascension-association/ramekin/cmd/ramekind   # or a local checkout's cmd/ramekind
ramekin device init hello --no-updates --health-http http://127.0.0.1/
ramekin device update hello                                                # instead of `gok overwrite`
```

**Moving an existing instance:** if `device init` adds ramekind to an existing instance whose dashboard is still on port 80, it switches the config to 8181. The device keeps listening on 80 until its next update, so a plain `gok update` would try 8181 and fail. `ramekin device update` detects this and bridges the one transitional update: gok connects to `localhost:8181`, which is forwarded to the device's port 80. Once the device reboots onto 8181, every later update connects there directly.

An instance that already uses a non-default port keeps it.
