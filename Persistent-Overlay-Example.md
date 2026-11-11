Build a small Go program into a container by hand, publish it as version 1, and watch a device install it. Then change the program, publish version 2, and the device updates itself.

**Prerequisites on the workstation:**
- Go
- `apptainer`
- [`gok`](https://gokrazy.org/quickstart/) to flash the device
- A public GitHub repository for the releases, and [`gh`](https://cli.github.com) logged in (or a token in `GITHUB_TOKEN`)
- [`syft`](https://github.com/anchore/syft) and [`grype`](https://github.com/anchore/grype), which scan every release for known vulnerabilities

The examples assume an arm64 board, which is the default `platform`. For a PC or VM, use `ramekin init --platform linux/amd64`, `GOARCH=amd64` and `device init --target amd64`.

**1. Install the CLI and create a project.** This one uses a [persistent overlay](https://apptainer.org/docs/user/main/persistent_overlays.html): you change the container from a shell, and the changes are kept in `overlay.img`. The overlay is here for demonstration, because it shows each step by hand. For real projects, prefer a definition file, which describes the container as code that you can review, version and rebuild from scratch. See [Building with a definition file or a persistent overlay](Building-with-a-definition-file-or-a-persistent-overlay); the [Web Page](Web-Page-Example) and [Advanced](Advanced-Example) examples use one.

```sh
go install github.com/ascension-association/ramekin/cmd/ramekin@latest
go install github.com/anchore/syft/cmd/syft@latest
go install github.com/anchore/grype/cmd/grype@latest
ramekin init hello-world --mode overlay && cd hello-world
ramekin keys generate
ramekin overlay init                          # pulls wolfi-base, creates overlay.img
```

In `ramekin.yaml`, set the command the container runs and the repository to publish to:

```yaml
source:
  runscript: /usr/bin/hello
releases:
  github: you/your-repo                       # public; turn on immutable releases in its settings
  branch: main
```

**2. Write the program.** Create `main.go`:

```go
// hello prints a greeting, then waits until the device stops it.
package main

import (
	"fmt"
	"os"
	"os/signal"
	"syscall"
)

func main() {
	fmt.Println("Hello")
	// Keep running: the device restarts an app that exits.
	stop := make(chan os.Signal, 1)
	signal.Notify(stop, syscall.SIGTERM, os.Interrupt)
	<-stop
}
```

Compile it for the device, then copy it into the container from `ramekin shell`. The shell sees your project directory, and whatever you change in it persists:

```sh
go mod init hello-world
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -o hello .
ramekin shell
```
```
Apptainer> cp hello /usr/bin/hello
Apptainer> hello                              # Hello (Ctrl-C to stop)
Apptainer> exit
```

**3. Build.** `ramekin build` combines the base image and your overlay into one 7 MiB image and scans it. Expect zero findings.

```sh
ramekin build
```

**4. Create and flash a device.** It follows your repository's `stable` channel:

```sh
ramekin device init hello
gok -i hello overwrite --full /dev/sdX        # use your SD card or disk; this erases it
```

**5. Publish version 1.** This signs and encrypts the image, creates the GitHub release `hello-world-1`, and points the `stable` channel at it.

```sh
ramekin publish --version 1
ramekin logs hello -f                         # Hello
```

The device checks for updates every 5 minutes, and GitHub's CDN can take another 5 to show the change, so allow up to 10 minutes.

**6. Change it and publish version 2.**

```sh
sed -i 's/"Hello"/"Hello World"/' main.go
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -o hello .
echo 'cp hello /usr/bin/hello' | ramekin shell
ramekin build && ramekin publish --version 2
ramekin logs hello -f                         # Hello World, within about 10 minutes
ramekin status hello                          # current: 2, previous: 1
```

If a new version fails to start, the device rolls back to the previous one on its own.

This project is in [ramekin-hello-world-example](https://github.com/ascension-association/ramekin-hello-world-example), along with its [two releases](https://github.com/ascension-association/ramekin-hello-world-example/releases). To try changes on a device without publishing, see the [Web Page Example](Web-Page-Example), which pushes to a development device.
