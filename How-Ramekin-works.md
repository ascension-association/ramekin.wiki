Your workstation builds the app into a single file (an [Apptainer](https://apptainer.org) SIF image). It scans the image for vulnerabilities, then either pushes it straight to a test device or publishes it as a GitHub release that your fleet watches.

```mermaid
flowchart LR
  subgraph Workstation
    A[definition file<br/>or overlay.img] -->|ramekin build| B[app.sif]
    B -->|syft + grype| C{CVE policy}
    B -->|ramekin push| D
    C -->|ramekin publish<br/>sign + age-encrypt| GH
  end
  GH[(GitHub Releases<br/>+ channel branch)]
  subgraph Fleet["Device(s): gokrazy + ramekind"]
    D[ramekind] --> E[A/B install<br/>health check<br/>rollback]
  end
  GH -->|HTTPS: poll signed channel manifest| D
  GH -->|ramekin watch<br/>daily rescan of SBOMs| W[webhook alert]
```

The device runs gokrazy's Go init plus one Ramekin program, `ramekind`. There is no shell, no apptainer binary and no package manager in the device's OS. The app's container has only what its image contains: a shell if the app needs one (the quick start's app is a shell script), or none at all (see "Images without a shell"). `ramekind` mounts and runs the image itself, and it handles signature checks, decryption, channel polling, health-gated installs and rollback in-process. Images default to the minimal `cgr.dev/chainguard/wolfi-base`. Ramekin is inspired by CoreOS, RancherOS and Talos.
