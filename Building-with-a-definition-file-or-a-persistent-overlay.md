Set `source.mode` in `ramekin.yaml`.

**Definition file mode (infrastructure as code)** is the default, and what the Web Page and Advanced examples use. `ramekin build` runs `apptainer build` on your definition file (`source.def` in `ramekin.yaml`; `ramekin init` creates `example.def`, and you can name it anything) with a few additions for devices:

- **Build stages run natively; the final stage is built for the device.** Apptainer's own `--arch` applies to every stage, which would run compilers under emulation. Instead, Ramekin builds on the workstation's architecture and pins only the final stage's base image to the device's platform. It resolves that image at every build, so `latest` keeps receiving fixes. This is the same pattern as Docker's `FROM --platform=$BUILDPLATFORM`.
- **Build arguments:** `{{ TARGETOS }}` and `{{ TARGETARCH }}` (the device, e.g. `linux`/`arm64`) and `{{ BUILDARCH }}` (the workstation), for cross-compiling in a build stage.
- **A persistent build cache at `/cache`** in every stage's `%post`. It lives in `build/cache`. Point tool caches at it (`GOCACHE`, `PIP_CACHE_DIR`, `npm_config_cache`, ...) to make rebuilds fast.
- **Emulation where needed:** `%post` in the final stage runs as the device's architecture, under qemu binfmt when that differs from the workstation's, so keep heavy work in build stages.

Relative `%files` paths resolve from the definition file's directory, and the definition Ramekin actually builds is saved as `build/.ramekin.def`.

**Overlay mode (persistent overlay):**
1. Run `ramekin overlay init` to pull the base image and create `overlay.img`.
2. `ramekin shell` opens a shell in which `apk add`, file edits and everything else persist in `overlay.img`.
3. Set `source.runscript` to your app's command.
4. `ramekin build` flattens base plus overlay into one SIF, including deletions.

The Persistent Overlay Example uses this mode. The shell runs as the device's architecture (under qemu binfmt on a different workstation), so compile programs on the workstation for the device and copy them in, as that example does, rather than installing a compiler in the overlay. Anything installed there ends up in the image.

A device trusts exactly one signing key: the project's `keys/ramekin-sign.pub`, which `device init` bakes in. To push a different project to the same device, copy over its `keys/` and `.ramekin/` directories, or run `device init` again.
