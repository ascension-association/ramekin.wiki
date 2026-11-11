Serve a web page from a device with [nginx](https://nginx.org), described in an Apptainer definition file. Then change it and push the update straight to a development device, without publishing a release. Each build takes a few seconds.

It needs Go, Apptainer, [`syft`](https://github.com/anchore/syft) and [`grype`](https://github.com/anchore/grype) (see step 1 of the [Quick start](Quick-start)), and [`gok`](https://gokrazy.org/quickstart/), which builds and flashes an OS image for this one device.

**1. Create a project.**

```sh
ramekin init hello-web && cd hello-web && rm app.sh
ramekin keys generate
```

**2. Write the page.** Create `index.html`:

```html
<!doctype html>
<title>Ramekin</title>
<h1>Hello</h1>
```

Replace the generated `example.def` with this [definition file](https://apptainer.org/docs/user/main/definition_files.html). It starts from Chainguard's nginx image, adds the page, and serves it on port 80:

```singularity
# A static web page served by nginx, from Chainguard's minimal image, which
# is rebuilt often to stay free of known vulnerabilities. The -dev variant
# includes a shell, which %post needs to write the config. (To ship without
# one, use nginx:latest and copy the config in with %files instead.)
Bootstrap: docker
From: cgr.dev/chainguard/nginx:latest-dev

%files
    index.html /usr/share/nginx/html/index.html

%post
    # Serve on port 80, which Ramekin keeps free by moving gokrazy's
    # dashboard to 8181.
    cat > /etc/nginx/conf.d/nginx.default.conf <<'CONF'
server {
    listen 80;
    root /usr/share/nginx/html;
}
CONF
```

**3. Build.** This produces a 23 MiB SIF and scans it. Expect zero findings.

```sh
ramekin build
```

**4. Create and flash a development device.**

```sh
ramekin device init web --no-updates --health-http http://127.0.0.1/
gok -i web overwrite --full /dev/sdX        # use your SD card or disk; this erases it
```

- `--no-updates` makes this a dev device: it accepts `ramekin push` and ignores release channels.
- `--health-http` makes the device accept a new version only after the page returns 200.

**5. Push it and open the page.**

```sh
ramekin push web                            # OK: web is running dev-…
curl http://web/                            # <h1>Hello</h1>
```

**6. Change it and push again.**

```sh
sed -i 's|<h1>Hello</h1>|<h1>Hello World</h1>|' index.html
ramekin build && ramekin push web --version web-2
curl http://web/                            # <h1>Hello World</h1>
ramekin status web                          # current: web-2, previous: the first push
ramekin logs web -f
```

If a new version fails its health check, the device keeps running the old one, and `push` reports `ROLLED BACK`.

This project is in [ramekin-simple-example](https://github.com/ascension-association/ramekin-simple-example), along with [published releases](https://github.com/ascension-association/ramekin-simple-example/releases) of it.
