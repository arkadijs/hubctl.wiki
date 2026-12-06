There are three ways to use Hub CTL on Windows. Pick by what you need to do:

| | Native `hubctl.exe` | WSL | Docker Desktop |
| --- | --- | --- | --- |
| Inspect and edit manifests and state (`elaborate`, `explain`, `state`, `render`, `doctor`) | expected to work (not tested on Windows) | yes | yes |
| Deploy components (their `deploy` scripts, `make`, Terraform, Helm, ...) and use [[hubctl-extensions|Deployment extensions]] | no - these are POSIX shell scripts | yes | yes |
| Tools such as `aws`, `kubectl`, `jq`, `yq` included | no | no, install them | yes (see [[Docker image]]) |

## Native hubctl.exe

This is the easiest option in case you just want to call Hub CTL from command-line to look at stacks and state.

Download [latest release](https://github.com/arkadijs/hubctl/releases/latest/download/hubctl_Windows_x86_64.zip), unzip it, put `hubctl.exe` in `PATH`, and you're done with the install. The archive contains `hubctl.exe`, the license and a README; it is built for 64-bit Intel/AMD (`x86_64`) Windows only.

The Windows build is cross-compiled and is not covered by the project's automated tests, which run on Linux and macOS. Component implementations and `hubctl-extensions` are shell scripts, `make` files and Linux tools, so to deploy stacks use WSL or the container image below. Release downloads can be verified as described in the README of the repository.

## Windows Subsystem for Linux

The [Windows Subsystem for Linux] lets developers run a GNU/Linux environment - including most command-line tools, utilities, and applications - directly on Windows, unmodified. This is the recommended way to run deployments from a Windows machine. Use WSL 2, which is the default for new installs: run `wsl --install` in an administrator PowerShell (see the [installation guide](https://docs.microsoft.com/en-us/windows/wsl/install-win10)). The examples below are given for the Ubuntu Linux distribution.

After Linux distribution is installed and initial user is configured, download and install `hubctl`:

```shell
case "$(uname -m)" in
  x86_64)        arch=x86_64 ;;
  aarch64|arm64) arch=arm64 ;;
esac
curl -LJ "https://github.com/arkadijs/hubctl/releases/latest/download/hubctl_$(uname -s)_${arch}.tar.gz" | tar xz -C /tmp
sudo mv /tmp/hubctl /usr/local/bin
```

Note, that this only gives you `hubctl`, yet actual software provisioning from local machine requires quite a bit of additional provisioning tools - such as [Terraform], kubectl, [Helm], etc., that you must install separately. Run `hubctl doctor` to see which tools are missing.

Inside WSL `C:\` is mounted under `/mnt/c` so it is straightforward to share files between Linux and Windows. For better performance keep the stack's working copy in the Linux file system (for example under `~`), not under `/mnt/c`.

### Hub CTL extensions

Hub CTL is extendable via scripts. There is a number of well-known extensions, such as `hubctl pull`, `hubctl ls`, etc. hosted in [hubctl-extensions](https://github.com/arkadijs/hubctl-extensions). They need `bash`, `jq`, `kubectl` and the Go [yq](https://github.com/mikefarah/yq) v4.16 or newer.

To install:

```shell
hubctl extensions install
```

## Container with Docker Desktop

The image `ghcr.io/arkadijs/hubctl` published by this project runs `hubctl` together with the extensions and the tools they need, without installing anything else on Windows. See [[Docker image]] for the contents.

[Install](https://hub.docker.com/editions/community/docker-ce-desktop-windows) [Docker Desktop], then run the container from PowerShell in the directory with your stack:

```PowerShell
docker run --rm -v "${PWD}:/work" -w /work ghcr.io/arkadijs/hubctl version
docker run --rm -v "${PWD}:/work" -w /work ghcr.io/arkadijs/hubctl elaborate hub.yaml params.yaml -o hub.yaml.elaborate
```

In `cmd.exe` use `%cd%` instead of `${PWD}`. For an interactive shell, with your AWS credentials available inside the container (the container user is `root`, so its home is `/root`):

```PowerShell
docker run --rm -it -v "${PWD}:/work" -w /work -v "${HOME}\.aws:/root/.aws:ro" --entrypoint bash ghcr.io/arkadijs/hubctl
```

The image does not include `terraform`, `helm`, `az` or `gcloud`; derive your own image `FROM ghcr.io/arkadijs/hubctl` if your components need them. Pin a release tag such as `ghcr.io/arkadijs/hubctl:v2.0.0` for repeatable runs.

We recommend to also install [Windows Terminal] from Microsoft Store for better terminal experience - tabs, [etc](https://github.com/microsoft/terminal).

[Windows Subsystem for Linux]: https://docs.microsoft.com/en-us/windows/wsl/about
[Docker Desktop]: https://docs.docker.com/desktop/
[Windows Terminal]: https://aka.ms/windowsterminal
[Terraform]: https://www.terraform.io/
[Helm]: https://helm.sh/
