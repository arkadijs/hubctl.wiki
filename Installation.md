Hub CTL is a single binary, `hubctl`, with no runtime dependencies besides the tools your components use. It collects no usage metrics and talks only to the cloud, storage and Git endpoints you configure.

Pick one of:

- a **release archive** for Linux, macOS or Windows;
- a **static musl binary** for Linux - one file that runs on Alpine and glibc distributions alike;
- the **container image** `ghcr.io/arkadijs/hubctl` with the extensions and common tools included, see [[Docker image|Docker-image]];
- a **build from source**.

Coming from the old `hub`? Read [[Upgrading from hub|Upgrading-from-hub]] first.

## Release archives and static binaries

Everything is attached to the [GitHub Releases](https://github.com/arkadijs/hubctl/releases) page of the project.

| Platform | Archive |
| --- | --- |
| Linux x86-64 / arm64 | `hubctl_Linux_x86_64.tar.gz`, `hubctl_Linux_arm64.tar.gz` |
| macOS Intel / Apple silicon | `hubctl_Darwin_x86_64.tar.gz`, `hubctl_Darwin_arm64.tar.gz` |
| Windows x86-64 | `hubctl_Windows_x86_64.zip` (see also [[Hub CTL on Windows|Hub-CTL-on-Windows]]) |

```shell
curl -fsSLO https://github.com/arkadijs/hubctl/releases/latest/download/hubctl_Linux_x86_64.tar.gz
tar xzf hubctl_Linux_x86_64.tar.gz hubctl
sudo install hubctl /usr/local/bin/
hubctl version
```

The static Linux binaries `hubctl-linux-amd64-musl` and `hubctl-linux-arm64-musl` are single executables of about 60 MB; the `-musl-upx` variants are UPX-compressed (11-13 MB) and unpack themselves at start. Download one, `chmod +x` it and rename it to `hubctl`.

### Verifying downloads

Release checksums are signed with keyless [cosign](https://docs.sigstore.dev/cosign/signing/overview/) signing (the identity is the GitHub Actions release workflow of this project) and every archive ships an SBOM (`<archive>.sbom.json`). To verify an archive, download `hubctl_checksums.txt` together with its `.sig` and `.pem` files, then:

```shell
cosign verify-blob \
  --certificate-identity-regexp '^https://github.com/arkadijs/hubctl/\.github/workflows/.+@refs/tags/v.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --signature hubctl_checksums.txt.sig --certificate hubctl_checksums.txt.pem \
  hubctl_checksums.txt
sha256sum --ignore-missing -c hubctl_checksums.txt
```

The static musl binaries are covered by `checksums-musl-<arch>.txt` (`amd64` or `arm64`) with its `.sig` and `.pem` files - same commands. Verifying the container image is described on the [[Docker image|Docker-image]] page.

## Check the environment

```shell
hubctl doctor
```

`hubctl doctor` works offline and never prints secret values. It checks the hubctl version, the tools found on `PATH` (a missing `git` or `bash` is a failure, other missing tools are warnings), the extension directories and their compatibility with this hubctl, which cloud credentials are present, which encryption variables are set, and the version of `./hub.yaml.state` (use `-s <file>` for another local state file). Its exit code is 1 only when a check fails.

## Extensions

The [Hub CTL extensions](https://github.com/arkadijs/hubctl-extensions) add the `stack`, `configure`, `pull`, `show`, `ls` commands, the Helm / Kustomize / Terraform deployment drivers, and more. They are optional for plain `elaborate` / `deploy` of stacks whose components bring their own scripts, but required for the [[Deployment extensions]].

```shell
hubctl extensions install        # clones the `main` branch into ~/.hubctl (or ~/.hub if you already have it); --channel takes a branch, tag or commit hash
hubctl extensions update         # git pull + refresh dependencies
```

`hubctl extensions install --repo <git-url> --channel <branch-or-tag> [dir]` installs from another repository or a specific version.

The extensions are shell scripts and need `bash`, `jq`, `git` and the **Go `yq` v4.16 or newer** ([mikefarah/yq](https://github.com/mikefarah/yq), `yq e ...` syntax) on `PATH`; the Python `yq` 3.x package is a different tool with an incompatible command line and will not work. Install `kubectl`, `aws`, `az`, `gcloud`, `helm`, `terraform` and so on as your components require; Node.js and NPM are needed for `hubctl pull`. The post-install step of `hubctl extensions install` checks the required tools and tells you what is missing.

Where hubctl looks for extensions (first match wins, `hubctl-<name>` before the legacy `hub-<name>`):

1. `./.hubctl`, then `./.hub`
2. `$HUBCTL_EXTENSIONS`, then `$HUB_EXTENSIONS`
3. `~/.hubctl`, then `~/.hub`
4. `/usr/local/share/hubctl`, `/usr/local/share/hub`, `/usr/share/hubctl`, `/usr/share/hub`
5. `$PATH`

## Build from source

Requires Go 1.26 or newer and `git`:

```shell
git clone https://github.com/arkadijs/hubctl.git
cd hubctl
make                                  # builds bin/<os>/hubctl
# or
go build -o bin/$(go env GOOS)/hubctl ./cmd/hubctl
```

`make build-musl` (needs Docker) produces the static musl binary in `bin/linux-musl/` (`GOARCH=arm64` for arm64, `UPX=1` to compress); `make image` builds the container image.

## Shell completion

```shell
hubctl completion bash   # also: zsh, fish, powershell
```

Follow `hubctl completion <shell> --help` for how to load the output in your shell.

## First steps

```shell
hubctl elaborate hub.yaml params.yaml -o hub.yaml.elaborate
hubctl deploy hub.yaml.elaborate -e NAME=stage
hubctl explain hub.yaml.state
hubctl help
```

Continue with [[Lifecycle]], [[Manifest]] and [[Component]], and see the [[CTL reference|CTL-reference]] for every command.
