`ghcr.io/arkadijs/hubctl` is the container image published by this project.

## What is inside

- `hubctl` (static musl binary) at `/usr/local/bin/hubctl`, entrypoint `hubctl`, and a `hub` symlink for old scripts;
- `hubctl-extensions` pre-installed in `/usr/local/share/hubctl` (found by the extension lookup; `hubctl doctor` prints the extensions version);
- the tools the extensions need: `bash`, `curl`, `jq`, `yq` (Go `yq` v4 - the extensions need v4.16 or newer, not the Python `yq` 3.x), `make`, `ssh`, the `aws` CLI and `kubectl`, plus the version control client used by `hubctl pull`. The exact list is in the repository `Dockerfile`.

Tools such as `terraform`, `helm`, `az` or `gcloud` are not included - build your own image `FROM ghcr.io/arkadijs/hubctl` and add what your components need.

## Platforms and tags

`linux/amd64` and `linux/arm64`.

| Tag | Meaning |
| --- | --- |
| `vX.Y.Z`, `X.Y`, `latest` | releases (`X.Y` and `latest` skip pre-releases) |
| `edge`, `sha-<short>` | builds of `main` |

## Usage

```shell
docker run --rm ghcr.io/arkadijs/hubctl version
docker run --rm ghcr.io/arkadijs/hubctl doctor
docker run --rm -v "$PWD":/work -w /work ghcr.io/arkadijs/hubctl elaborate hub.yaml params.yaml -o hub.yaml.elaborate
```

Pass cloud credentials through environment variables (`AWS_*`, `HUB_CRYPTO_*`, ...) or mounted files. In CI systems that run script steps inside an image (for example Bitbucket Pipelines), use the image directly - see [[Bitbucket Pipelines]].

## Verifying and building

Images are signed with keyless [cosign](https://docs.sigstore.dev/cosign/overview/) and carry SBOM and provenance attestations; the `cosign verify` command is in the repository README. To build locally: `make image` (needs Docker; `EXTENSIONS_REF=<branch|tag>` selects the extensions version baked into the image).

Static binaries without the image are attached to each release: `hubctl-linux-<arch>-musl` and the UPX-compressed `-musl-upx`; see [[Upgrading from hub]].
