`ghcr.io/arkadijs/hubctl` is the container image published by this project: Hub CTL together with its extensions and the command line tools they use, so a CI job or a laptop without a local installation can run `hubctl` right away.

## What is inside

The image is based on Alpine Linux. The [Dockerfile](https://github.com/arkadijs/hubctl/blob/main/Dockerfile) has the exact list.

- `hubctl` (static musl binary) at `/usr/local/bin/hubctl`, the image entrypoint, and a `hub` symlink for old scripts and Makefiles;
- `hubctl-extensions` pre-installed in `/usr/local/share/hubctl` (found by the extension lookup; `hubctl doctor` prints the extensions version);
- the tools the extensions need: `bash`, `curl`, `jq`, `yq` (Go `yq` v4 - the extensions need v4.16 or newer, not the Python `yq` 3.x), `make`, `ssh`, `git`, the `aws` CLI and `kubectl`, plus Node.js and NPM for `hubctl pull`;
- `/work` as the working directory.

Tools such as `terraform`, `helm`, `az` or `gcloud` are not included - build your own image `FROM ghcr.io/arkadijs/hubctl` and add what your components need.

## Platforms and tags

`linux/amd64` and `linux/arm64`; Docker picks the right one automatically.

| Tag | Meaning |
| --- | --- |
| `vX.Y.Z` | One specific release. Never moves. |
| `X.Y` | The newest release of that minor version (patch releases move it). |
| `latest` | The newest release. Pre-releases are skipped by `X.Y` and `latest`. Moves only when a release is made. |
| `edge` | The newest build of the `main` branch - unreleased and may change at any time. Rebuilt when Go code, `go.mod`, the `Makefile` or the workflows change; documentation-only commits do not rebuild it. |
| `sha-<short>` | A build tagged with a commit id. It is meant for pinning during development; it can be re-pointed when a release is cut from the same commit, so use `vX.Y.Z` or an image digest (`ghcr.io/arkadijs/hubctl@sha256:...`) when you need exactly the same bytes. |

Production pipelines should pin a `vX.Y.Z` tag (or a digest) and upgrade deliberately; use `latest` for trying things out and `edge` only to test unreleased fixes.

Every build bakes in `hubctl-extensions` pinned to a commit (`ARG EXTENSIONS_REF` in the `Dockerfile`), so builds of one Hub CTL version carry the same extensions. The pin is advanced deliberately (`make bump-extensions`) and the image is built in CI before a release is tagged. To get newer extensions in a running container or in your own image, run `hubctl extensions update /usr/local/share/hubctl` (it does a `git pull`; a pinned commit is a detached checkout, so install a branch instead with `hubctl extensions install --channel main <dir>`); to bake in another branch, tag or commit, build the image yourself with `make image EXTENSIONS_REF=<branch|tag|commit>` (see below).

## Toolbox image

`ghcr.io/arkadijs/hubctl-toolbox` is the same image with the tools a component may need when a stack is deployed from a container or a Kubernetes pod: helm, terraform 1.5.x, the Azure CLI, the Google Cloud CLI and vim (the AWS CLI, kubectl, jq, yq and git are in both images). It has the same tags as `ghcr.io/arkadijs/hubctl`, is built for linux/amd64 and linux/arm64 and is about 1.6 GB.

Unlike the runner image it has no entrypoint: the default command is `bash`, and a pod can run `sleep infinity` while `hubctl` is started with `kubectl exec`. The extensions use it by default for the `docker` and `kubernetes` deploy profiles and for `hubctl toolbox`; the default tag is `edge` until a release is tagged, then `latest`. Use another image with `HUBCTL_TOOLBOX_IMAGE` in `.env` (the old name `HUB_TOOLBOX_IMAGE` is still read) or the `--image` option, for example to pin a version: `HUBCTL_TOOLBOX_IMAGE=ghcr.io/arkadijs/hubctl-toolbox:v2.1.0`.

Tool versions are fixed in the `Dockerfile` (`TERRAFORM_VERSION`, `AZURE_CLI_VERSION`, `GOOGLE_CLOUD_CLI_VERSION`); build your own image with `docker build --target toolbox .` (after `make build-musl`) to change them.

## Usage

```shell
docker run --rm ghcr.io/arkadijs/hubctl version
docker run --rm ghcr.io/arkadijs/hubctl doctor
docker run --rm -v "$PWD":/work -w /work ghcr.io/arkadijs/hubctl elaborate hub.yaml params.yaml -o hub.yaml.elaborate
```

Pass cloud credentials through environment variables (`AWS_*`, `HUB_CRYPTO_*`, ...) or mounted files. In CI systems that run script steps inside an image (for example Bitbucket Pipelines), use the image directly - see [[Bitbucket Pipelines]].

## Verifying and building

Images are signed with keyless [cosign](https://docs.sigstore.dev/cosign/signing/overview/) (the signing identity is the GitHub Actions workflow of this project) and carry SBOM and provenance attestations. To verify an image:

```shell
cosign verify ghcr.io/arkadijs/hubctl:latest \
  --certificate-identity-regexp '^https://github.com/arkadijs/hubctl/\.github/workflows/.+@refs/(tags/v.+|heads/main)$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

The toolbox image `ghcr.io/arkadijs/hubctl-toolbox` is signed and attested the same way (the signature is on the multi-arch index; each architecture image carries its own SBOM and provenance), so the same command works with that image name.

Verification of release archives and static binaries is described in [[Installation]].

To build the image locally: `make image` (needs Docker; `EXTENSIONS_REF=<branch|tag|commit>` selects the extensions version baked into the image). The toolbox: `make build-musl`, then `docker build --target toolbox -t hubctl-toolbox .`.

Static binaries without the image are attached to each release: `hubctl-linux-<arch>-musl` and the UPX-compressed `-musl-upx`; see [[Installation]] and [[Upgrading from hub|Upgrading-from-hub]].
