**An existing image** needs only two lines. Apptainer turns the image's `ENTRYPOINT`, `CMD` and `ENV` into the container's runscript and environment:

```singularity
Bootstrap: docker
From: ghcr.io/you/your-app:1.2.3
```

Images that exist only on your workstation can be read with `Bootstrap: docker-daemon` (from a running Docker), or saved first with `docker save -o app.tar your-app` and read with `Bootstrap: docker-archive` and `From: app.tar` (`oci-archive` works the same way). Make sure the image matches the device's architecture: Ramekin only selects the platform automatically for registry images (`Bootstrap: docker`).

**A Dockerfile** maps onto definition file sections like this:

| Dockerfile | Definition file |
|---|---|
| `FROM image` | `Bootstrap: docker` and `From: image` |
| `FROM image AS build` | a stage with `Stage: build` |
| `COPY --from=build /a /b` | `%files from build` with the line `/a /b` |
| `RUN cmd` | `%post` (one shell script that stops at the first failing command) |
| `COPY src dst` | `%files` with the line `src dst` |
| `ADD url` or an archive | `%post`: `curl -fsSLo ...` / `tar -xf ...` |
| `ENV KEY=value` | `%environment` with `export KEY=value` (also `export` it in `%post` if the build needs it) |
| `ARG NAME=default` | `%arguments` with `NAME=default`, used as `{{ NAME }}` |
| `WORKDIR /dir` | `cd /dir` in `%post` and `%runscript` |
| `CMD` / `ENTRYPOINT` | `%runscript` with `exec your-app "$@"` |
| `LABEL key=value` | `%labels` with `key value` |
| `FROM --platform=$BUILDPLATFORM` | not needed: build stages already run natively; use `{{ TARGETOS }}`/`{{ TARGETARCH }}` |
| `RUN --mount=type=cache,...` | write caches under `/cache` |
| `EXPOSE`, `VOLUME`, `USER`, `HEALTHCHECK` | no `.def` equivalent; see below |

The last row covers settings that live on the device instead:
- **Ports:** the container shares the device's network, so the app's own listen address decides the port; there is nothing to `EXPOSE`.
- **Persistent data:** `/data` persists across updates. Add more with `ramekin device set --bind`.
- **User:** the app runs as root on the device. Drop privileges in the app if it needs to.
- **Health checks:** use `ramekin device set --health-http`, `--health-tcp` or `--health-exec`.

**Images without a shell.** Distroless and `scratch`-based images, such as Chainguard's `static` or `nginx:latest`, work too, and an attacker who breaks into the app then finds no shell to use. When an image has no `/bin/sh`, ramekind does the shell's work itself: it applies the image's environment (`%environment` and the image's `ENV`) and runs its command directly, either a single-command `%runscript` or the image's `ENTRYPOINT` and `CMD`. For example:

```singularity
Bootstrap: docker
From: cgr.dev/chainguard/static:latest

%files
    hello /usr/bin/hello

%environment
    export GREETING="Hello World"

%runscript
    exec /usr/bin/hello "$@"
```

It accepts what sh would do with one command line: quoting, `$VAR` and `${VAR:-default}`, and `exec`. A runscript that needs more of a shell (`&&`, pipes, `$(…)`, globs, several commands) can't run without one, and `ramekin build` says so. Keep the image's shell, move that logic into the app, or set the command with `ramekin device set --command "/usr/bin/your-app --flag"`. `%post` runs inside the image at build time, so it needs a shell too: in a shell-free image, add files with `%files`, or build them in an earlier stage.
