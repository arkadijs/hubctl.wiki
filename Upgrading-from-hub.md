This page is for users of the old `hub` CLI (Agile Stacks / EPAM `hub`, state format v1) moving to `hubctl`. Read the [State v1 to v2](#state-v1-to-v2) section before touching a shared state file.

## What changed at a glance

Breaking changes first:

- **Removed:** `hub api ...`, `hub login`, `util metrics`, usage metrics, the `-tags api` build, and the deploy/undeploy/backup flags `--hub-environment`, `--hub-stack-instance`, `--hub-application`, `--hub-sync`, `--hub-sync-skip-parameters-and-oplog`, `--hub-save-stack-instance-outputs`. The SuperHub SaaS is gone; there is no replacement ([details](#removed-features)).
- **State v2:** `hubctl` writes state `version: 2`. Old `hub` and hubctl builds from before the state v2 change **cannot read it** and stop with an error ([details](#state-v1-to-v2)). `deploy` / `undeploy` refuse to overwrite a v1 file unless you migrate it (`hubctl state migrate`), or pass `--migrate-state` / `--force`.
- **Extensions renamed:** `hub-extensions` is now `hubctl-extensions`, scripts are `hubctl-*` (`hub-*` symlinks remain), and the working directory is `.hubctl/` (an existing `.hub/` is still honoured).
- **Local state encryption:** local `hub.yaml.state` files are now encrypted whenever a key or password is configured (previously remote targets only). Scripts that read the file directly need the key ([details](#local-state-is-now-encrypted-when-a-key-is-set)).
- **`fromStack` paths** are resolved from the directory of the manifest that declares them, not the current directory (the old form still works with a deprecation warning).
- **`--force`** on `deploy` / `undeploy` now migrates a v1 state automatically, after saving `<file>.v1.bak` and printing a warning.
- **`-c` with `-o` / `-l`:** the selections are combined as a union, and a `-c` component that already lies inside the `-o` / `-l` window is rejected as a usage error before any work starts.
- **Built-in well-known parameters** (`hub-well-known-parameters.yaml`) were removed; they never applied anything.
- **Bubble DNS removed:** the hosted DNS service is gone, and so are `--dns-update`, `--bubbles-secret-key` and `--parent-domain` in the `configure` extensions. Provide your own DNS domain - see [[Bubble DNS]].
- **`--cache`** is removed; passing it is now an `unknown flag` error - drop it from scripts.

Improvements:

- `-c` partial redeploys replay upstream outputs deterministically (`requires:`-aware), so stale or random output propagation is gone.
- New: `hubctl state validate`, `hubctl state param|output|component|edit`, `hubctl doctor`, native `a...c` component ranges, dependency-cycle errors with the path, `--prune-state-parameters` / `--reset-parameters`.
- Static musl binaries, a multi-arch container image (`ghcr.io/arkadijs/hubctl`) and signed releases with SBOMs ([Docker image](Docker-image)).

## TL;DR checklist

1. Install `hubctl` ([[Installation]]). Keep old `hub` around until every operator of a shared stack has upgraded.
2. **Back up your state files** (`hubctl state migrate --backup`, or copy them yourself).
3. Run `hubctl state migrate hub.yaml.elaborate hub.yaml.state --dry-run`, review the report, then run it without `--dry-run`.
4. Update scripts and CI: `hub` -> `hubctl`, drop removed commands and flags (see [Removed features](#removed-features)).
5. Install `hubctl-extensions` (`hubctl extensions install`) or keep using your existing `~/.hub` checkout (still searched).

## Binary, packages and Docker image

- The binary is now `hubctl`. The Docker image (`ghcr.io/arkadijs/hubctl`, built from this repository's `Dockerfile`) contains `/usr/local/bin/hubctl` and a `hub` symlink to it, with `hubctl` as the entrypoint.
- Release archives are named `hubctl_<Os>_<arch>` - for example `hubctl_Linux_x86_64.tar.gz`, `hubctl_Linux_arm64.tar.gz`, `hubctl_Darwin_x86_64.tar.gz`, `hubctl_Darwin_arm64.tar.gz`, `hubctl_Windows_x86_64.zip` (Windows ARM64 is not built). The archive contains the `hubctl` executable. See [[Installation]] for downloading and verifying them.
- **Static musl builds** are attached to each GitHub Release for portable Linux binaries that run on Alpine and on glibc distributions alike:
  - `hubctl-linux-amd64-musl`, `hubctl-linux-arm64-musl` - static, stripped (about 60 MB);
  - `hubctl-linux-amd64-musl-upx`, `hubctl-linux-arm64-musl-upx` - the same, UPX-compressed (roughly 5x smaller, 11-13 MB; they unpack themselves at start, so startup is slightly slower);
  - checksums in `checksums-musl-<arch>.txt`.
  - To build one yourself (requires Docker): `make build-musl` (`GOARCH=arm64`, `UPX=1` are supported); the output lands in `bin/linux-musl/`.
  - The regular `hubctl` binaries are also built with `CGO_ENABLED=0`, so they are static too; the musl artifacts are built inside Alpine and verified on Alpine and Debian by CI.
- Building from source requires Go 1.26 (`go.mod`). Dependencies (AWS SDK v2, Azure SDK, GCP SDK, cel-go, yaml.v3) were upgraded.

## Extensions

The extensions repository was renamed `hub-extensions` -> `hubctl-extensions`. Install or update with:

```shell
hubctl extensions install        # clones hubctl-extensions into ~/.hubctl (or ~/.hub if that already exists)
hubctl extensions update
hubctl extensions install --repo <git-url> --channel <branch-or-tag> [dir]
```

Extension lookup (`hubctl <ext> ...`, `hubctl ext <ext> ...`) is backward compatible. For each directory in this order, `hubctl-<ext>` is tried before `hub-<ext>`, then `$PATH` is searched:

1. `./.hubctl`, `./.hub`
2. `$HUBCTL_EXTENSIONS`, `$HUB_EXTENSIONS`
3. `~/.hubctl`, `~/.hub`
4. `/usr/local/share/hubctl`, `/usr/local/share/hub`, `/usr/share/hubctl`, `/usr/share/hub`

**Requirements of `hubctl-extensions`:** `jq` and the Go `yq` **v4.16 or newer** (mikefarah/yq, `yq e ...` syntax). The Python `yq` 3.x package (a jq wrapper that `pip install yq` and some older distro packages provide) is a different tool with an incompatible command line and will break the extensions. `hubctl doctor` lists the tools it finds on `PATH`, and the `check-tools` post-install step of `hubctl extensions install` warns about a missing or outdated `yq`.

Extensions are started with `HUBCTL` and `HUB` set to the path of the running `hubctl` executable, so scripts can call back into the CLI. The scripts in `hubctl-extensions` are now named `hubctl-*`; `hub-<name>` symlinks to them remain for old `hub` binaries. `hubctl-extensions.yaml` at the repository root carries `version` and `minHubctl`; `hubctl extensions install|update` and `hubctl doctor` print the extensions version and warn (never fail) when hubctl is older than `minHubctl`.

## Environment variables and files

- All `HUB_*` variables keep working (`HUB_STATE`, `HUB_ELABORATE`, `HUB_COMPONENTS_BASEDIR`, `HUB_AWS_REGION`, `HUB_CRYPTO_PASSWORD`, `HUB_DEBUG`, ...). `HUBCTL_*` aliases are accepted for `HUBCTL_DEBUG`, `HUBCTL_TRACE`, `HUBCTL_FORCE`, `HUBCTL_TTY`, `HUBCTL_CRYPTO_PASSWORD`, `HUBCTL_CRYPTO_AWS_KMS_KEY_ARN`, `HUBCTL_CRYPTO_AZURE_KEYVAULT_KEY_ID`, `HUBCTL_CRYPTO_GCP_KMS_KEY_NAME`, `HUBCTL_AWS_REGION` and `HUBCTL_EXTENSIONS`.
- Components and hooks still see `HUB_*` variables (`HUB_COMPONENT`, `HUB_COMPONENT_DIR`, `HUB_RANDOM`, `HUB_PROVIDES`, ...), and nested CLI calls get both `HUB` and `HUBCTL` pointing at the executable.
- Config file: `~/.hubctl-config.{yaml,json}`; `~/.hub-config.{yaml,json}` is used if the new name is absent.
- Hooks run with the component directory as the working directory.
- The working directory used by `hubctl stack` / `configure` extensions is now `.hubctl/` for new workdirs. An existing `.hub/` keeps being used (with a one-time notice) while no `.hubctl/` exists; to switch run `mv .hub .hubctl`. If both exist, `.hubctl/` wins.

## Behaviour changes in elaborate and backup

- `fromStack` paths are relative to the **directory of the manifest that declares them** (nested chains: each declaring manifest), so `hubctl elaborate other/hub.yaml` works from any directory. Old stacks that relied on cwd-relative paths still work: if the manifest-relative path has no `hub.yaml` but the cwd-relative one does, it is used with a deprecation warning. Absolute paths are unchanged; parent components are rebased onto the parent directory, and lifecycle order merges parent-first around shared components (`[a,b,c]` + `[x,b,y]` -> `a x b c y`).
- Dependency cycles of any length are reported as errors with the path (`cycle a -> b -> c -> a`).
- `lifecycle.requires.optional` accepts `:component` to erase earlier tuning for a component.
- `hubctl backup unbundle --rename old:new` works, and unbundle output is sorted by component.

## Removed features

The hosted SuperHub / Agile Stacks SaaS no longer exists, and everything that talked to it was removed:

| Removed | What to do instead |
| --- | --- |
| `hub api ...` (instances, environments, templates, secrets, clusters, ...) and `hub login` | Nothing - no replacement. Remove from scripts. |
| `-tags api` build, `make build-with-api` | Single build: `make build`. |
| `deploy` / `undeploy` / `backup` flags `--hub-environment`, `--hub-stack-instance`, `--hub-application`, `--hub-sync`, `--hub-sync-skip-parameters-and-oplog`, `--hub-save-stack-instance-outputs` | Pass parameters via `params.yaml`, `-e NAME=value`, `HUB_*` environment, or `hubctl state param set`. |
| `hub util metrics`, usage metrics, `~/.hub-cache.yaml` `metrics:` section, `DD_CLIENT_API_KEY` | `hubctl` sends no telemetry at all. The cache file is no longer read; the `--cache` flag was removed (see below). |
| `hubctl deploy -g` / `--load-global-state` | Deprecated no-op: v2 state always replays upstream outputs (see below). |
| Extensions `hub-api-instance-*`, `hub-kubeconfig`, `hub-show-secret` | `hubctl kubeconfig <state>` replaces the kubeconfig extension; `hub-ls` only lists local platform configurations. |

### What `--cache` was

`--cache <file>` (default `~/.hub-cache.yaml`) selected the file where the SuperHub API client cached access and refresh tokens and where usage metrics stored their anonymous host id. Both features are gone and the flag was removed completely: `hubctl --cache ...` now fails with `unknown flag: --cache`. Drop it from your scripts and delete `~/.hub-cache.yaml` if it exists.

## State v1 to v2

### Why

State v1 kept a single, cumulative pool of captured outputs at the top level (`capturedOutputs`) in addition to per-component data. That caused:

- stale outputs propagating after partial runs - redeploying one component with `-c` made downstream components see whichever copy of an output was last written to the global pool;
- non-deterministic resolution of unqualified output names that several components emit, because the pool was iterated in map order;
- "stuck" parameters (see below).

### File format differences

| | v1 | v2 |
| --- | --- | --- |
| `version` | `1` | `2` |
| top-level `capturedOutputs` | cumulative pool of all outputs | **gone** |
| `components.<name>.capturedOutputs` | snapshot of the pool at that point in the run | **only** the outputs emitted by `<name>` |
| `stackOutputs` | refreshed at the end of a full run | recomputed from all deployed components on every component update, so a `-c` redeploy updates it immediately |
| undeployed component | its outputs lingered | its outputs are cleared |

`stackParameters`, `provides`, `operations`, `lifecycle.order` and the rest are unchanged. Compression (gzip) and encryption are unchanged (see the local-state encryption note below): PBKDF2 + AES-256-GCM with a password, or AWS KMS / Azure Key Vault / GCP KMS keys, and local / `s3://` / `gs://` / `az://` locations - v1 files decrypt as before.

### Behaviour of commands on a v1 file

- Read-only commands (`explain`, `kubeconfig`, `state param ls`, ...) convert v1 to v2 **in memory** and print a warning suggesting `hubctl state migrate`.
- `deploy` and `undeploy` **refuse** to write over a v1 file and exit with `State file ... is in legacy v1 format; run hubctl state migrate ... first (or pass --migrate-state)`. Pass `--migrate-state` to convert on the fly (`--force` converts too), or migrate beforehand.
- The converted state is written as v2. **Old `hub`, and any `hubctl` build from before the state v2 change, cannot read a v2 file.** They check the `version` field right after parsing and exit with `Unable to load state: State file version = `2` but it must be `1`; update Hub CTL` (some older builds end with `update Hub CLI`); they never misread the file silently. Nothing is lost - a v2 file simply cannot be used by those binaries - but a CI job or colleague still on `hub` is locked out until they upgrade. Treat the migration as one-way: keep a backup, and for state in S3 / GCS / Azure Blob shared between operators or CI pipelines, upgrade everybody to `hubctl` before migrating (or migrate only after the last `hub` user is gone).

### `--force` and `--migrate-state`

When `deploy` or `undeploy` meets a v1 state and `--force` or `--migrate-state` is given, hubctl migrates it automatically: each local state file is first copied byte-for-byte to `<file>.v1.bak` (an existing `.v1.bak` is never overwritten; if the backup cannot be written the run aborts), then a warning explains that the file is now v2 and that the legacy `hub` binary can no longer read it. For remote state (S3 / GCS / Azure) only the warning is printed - keep your own copy. Without either flag v1 state is still refused. Check the result with `hubctl state validate` or preview with `hubctl state migrate --dry-run`.

### `hubctl state migrate`

```shell
hubctl state migrate [hub.yaml.elaborate] hub.yaml.state[,s3://bucket/hub.yaml.state]   # aliases: convert, upgrade
  -m hub.yaml.elaborate   same as the optional first argument
  --dry-run          print the report, write nothing
  --backup           save hub.yaml.state.v1.bak next to a local file before overwriting
  -o out.state       write to another file instead of in place (use this for remote state to keep the v1 file)
  --keep-unmatched   keep outputs that cannot be attributed to a component
  --keep-undeclared  keep outputs not declared in the component manifest
  --keep-orphans     keep components that are not in hub.yaml.elaborate
```

Always supply `hub.yaml.elaborate` (as the first argument or `-m`; produced by `hubctl elaborate`) when you can: it lets the converter attribute legacy unqualified outputs by the outputs each component declares, drop outputs of components removed from the stack, and recompute `stackOutputs`. Without it, the converter falls back to heuristics (output origin metadata, raw outputs, name prefixes, first appearance in `lifecycle.order`).

The report lists what was kept per component and every pruned output with a reason, among them:

- `orphan-component` - output of a component that no longer exists in the elaborated manifest;
- `undeployed-component` - output of a component whose status is `undeployed`;
- `not-in-component-manifest` - output not declared by the component's manifest;
- `missing-component-state` - output attributed to a component that has no state entry;
- `unmatched-unattributed` - output that could not be attributed to any component.

Review the pruned list on a `--dry-run` first; use the `--keep-*` flags to retain anything you still need.

### Partial deploys (`-c`, `-o`, `-l`) now behave deterministically

Selection rule: `-c` alone selects the listed components (ranges `a...c`, `...b`, `a...` allowed); `-o`/`-l` alone select the window from offset (default first) to limit (default last), inclusive; together they select the union, and a `-c` component inside the window is an error (see the exact message under *Other behaviour changes*).

When `hubctl` evaluates parameters, templates and ready conditions for component `C`, it replays outputs of components upstream of `C` (per `lifecycle.order`) in this priority (lowest to highest):

1. upstream components in lifecycle order (later overrides earlier for unqualified names);
2. upstream providers of the capabilities `C` lists in `requires:`;
3. components in `C`'s `depends:` (first listed wins).

Qualified references (`${producer:output.name}`, `param|C`) are always exact. Workarounds such as a synthetic `depends:` or `-g` just to get fresh outputs after `-c` are no longer needed. Component ranges are supported: `-c a...c`, `-c ...b`, `-c a...`.

### Stack parameters in state

The collaborative behaviour is **kept**: stack parameters stored in state that are absent from the current manifests are still merged into `deploy`, so several operators can deploy different parts without wiping each other's inputs. The flip side - parameters you removed from `hub.yaml` still "stick" - now has explicit tools:

```shell
hubctl state param ls -m hub.yaml.elaborate --obsolete hub.yaml.state
hubctl state param get NAME hub.yaml.state
hubctl state param set NAME=value hub.yaml.state          # NAME= stores an empty value (use rm to delete); -c <component> to scope
hubctl state param rm NAME hub.yaml.state                 # -c <component>, --all-components
hubctl state param prune -m hub.yaml.elaborate hub.yaml.state   # --include-components, --dry-run
hubctl state output ls|rm ... hub.yaml.state
hubctl state component ls|rm ... hub.yaml.state
hubctl state edit hub.yaml.state                          # edit decrypted YAML in $VISUAL / $EDITOR, validated on save
hubctl deploy --prune-state-parameters ...                # one-off: ignore state parameters not declared in manifests
hubctl deploy --reset-parameters a,b,db.*,x|comp ...      # ignore listed state parameters: exact name, name|component, or trailing * glob (no longer a prefix match)
```

All mutating `state` subcommands accept `--dry-run`. `state param rm` / `state output rm` do not touch the top-level `capturedOutputs` of a v1 file, so migrate first. Re-running `state migrate` on a v2 file is a no-op and never overwrites an existing `.v1.bak`. Attribution of ambiguous outputs during migration is deterministic (lifecycle order, then name). Failed state writes are retried on the next tick and at exit.

## Verifying the upgrade

```shell
hubctl version
hubctl explain hub.yaml.state                                      # no v1 warning after migration
hubctl elaborate hub.yaml params.yaml -o hub.yaml.elaborate
hubctl deploy hub.yaml.elaborate -s hub.yaml.state --dry           # runs deploy-test verbs only
```

## Other behaviour changes in hubctl

- **Extensions** run via `hubctl <ext>` always get `HUBCTL` and `HUB` (path to the running binary); `HUB_AWS_REGION` / `HUBCTL_AWS_REGION` are set when a region is configured. Values already in the environment are never overridden.
- **`hubctl extensions install`** defaults to the `main` branch of `hubctl-extensions` and, on a fresh machine, installs into `~/.hubctl`. An existing `~/.hub` is still used.
- **`--cache`** was removed (the metrics/API file cache is gone).
- **Failed optional components** no longer wait for their `readyConditions`; failed mandatory components leave state `incomplete` and the message lists the mandatory components.
- **Templates:** a failing in-place template keeps its source file; Go/Mustache bindings with conflicting names (`a` vs `a.b`) now resolve identically on every run.
- **Kubeconfig:** client keys/certs are written with mode `0600`; the EKS exec credential uses `client.authentication.k8s.io/v1beta1` (kubectl 1.24+).
- **Secret masking:** bare names such as `password`, `token`, `key`, `cert`, `secret` are masked in non-trace output, like `db.password` already was.
- **`-c` together with `-o`/`-l`** selects the union of both selections. A `-c` component that already lies inside the `-o`/`-l` range is rejected before any work or state change (exit code 1): ``Error: component `c2` given with -c is already inside the -o/-l range `c2`..`c3`; -c adds components outside the range - drop -c or narrow the range``. Open-ended windows count (only `-o` means offset..last, only `-l` means first..limit).

## Object keys in S3

Old `hub` (and earlier `hubctl`) stored `s3://bucket/dir/hub.state` under the key **`/dir/hub.state`** - with a leading slash - which the AWS console shows below a folder with an empty name and the `aws` CLI addresses as `s3://bucket//dir/hub.state`. `hubctl` now uses the normal key `dir/hub.state` (and `dir/hub.state.lock`), matching what `aws s3 ls s3://bucket/dir/` shows.

Existing stacks keep working without any action:

- **Read:** the normalized key is tried first; if it does not exist, the legacy key is read and a warning is printed once.
- **Write:** the normalized key is written first; only if that succeeds is the legacy object deleted, and a warning says so. The state is *moved*: an old `hub` or `hubctl` that still looks for the legacy key will no longer find it (it would start a fresh, empty state), so upgrade every operator and CI job of a stack together. Keep your own backup first if in doubt: `aws s3 cp "s3://bucket//dir/hub.state" ./hub.state.backup`.
- **Lock files:** `<state>.lock` is honored under either key. Locks created with `aws s3 cp - s3://bucket/dir/hub.state.lock` were invisible to earlier versions and are now respected.
- **Failed delete:** without `s3:DeleteObject` permission the run continues and a warning prints the manual command (`aws s3 rm "s3://bucket//dir/hub.state"`); the normalized object wins on read, so the leftover is harmless apart from the repeated warning.

A legacy lock object (`/dir/hub.state.lock`) is only read, never deleted by hubctl. A bare `s3://bucket` or `s3://bucket/` without a key is now rejected. GCS (`gs://`) and Azure (`az://`) were never affected. See [State reference](State-reference#object-keys-in-s3-gcs-and-azure).

## Local state is now encrypted when a key is set

Previously encryption applied to remote state only; local `hub.yaml.state` files were gzip-only even with `HUB_CRYPTO_PASSWORD` or a KMS key configured. Now local state files are encrypted exactly like remote ones when a key is configured (default `--encrypted=if-key-set`). Consequences:

- Scripts, CI jobs or `yq` calls that read a local `hub.yaml.state` directly now need the key; use `hubctl explain` / `hubctl state ...` (they decrypt), or pass `--encrypted=false` to keep writing plain files.
- Plain and gzip-only local files written by older versions are still read, and are rewritten encrypted on the next write.
- Local `hub.yaml.elaborate`, backup bundles and restore parameters stay unencrypted (extensions read them directly).
- With `--encrypted=true` and no key configured the write fails and no plaintext file is left behind.
- A wrong or missing password fails with a clear error instead of corrupt data. Keep the key: there is no recovery.

## New commands

- **`hubctl doctor [--json] [-s state]`** - checks hubctl version, tools on `PATH` (missing `git` or `bash` is a FAIL, others WARN), extension directories and naming (`hubctl-*` vs `hub-*`), extensions compatibility, cloud credential presence (never printed), encryption variables set (names only), conflicting `HUBCTL_*` / `HUB_*` aliases, and the version of `./hub.yaml.state` (v1 gets a hint to migrate). No network calls; exit code 1 only on FAIL.
- **`hubctl state validate [hub.yaml.elaborate] <state>`** (alias `check`, `--json`) - errors (duplicate lifecycle order entries, `provides` pointing to missing components, outputs under the wrong component, inconsistent stack status) exit 1; warnings (v1 format, components not in the manifest, stale stack outputs, operation still `in-progress`) do not. Without a manifest the manifest cross-checks are skipped.

## Other behaviour changes (continued)

- Stack-level `requires:` without a built-in check (for example `ingress`) are assumed set up with a warning, instead of aborting.
- `deploy -c <component>` warns about missing stack outputs when the run ends at the last component and every downstream component is already deployed (the previous "final" flag was never true on partial runs).
- Operation start timestamps are preserved across status updates; a failed state write is retried and a fatal error flushes pending state before exit.
- `${...}` expansion stops at the first detected loop instead of expanding exponentially; nested `${}` in stack outputs warns and drops the output instead of aborting.
- Failures are reported consistently: commands print `Error: ...` once and exit with code 1 (this includes `elaborate`, `init`, `backup unbundle` and `kubeconfig`), and pending state writes are flushed on every error path.
- **Extensions find their helpers:** the `bin/` directory of the extension directory a script was found in (and of the other discovered extension directories) is prepended to `PATH` for the extension process, so scripts can call helpers such as `hubdir`, `dotenv` or `color` without any `PATH` setup. `hubctl ls` also no longer aborts when `kubectl` is not installed.

## Built-in well-known parameters removed

`hub-well-known-parameters.yaml` (`dns.*`, `cloud.*`, `azure.*` briefs and a few defaults such as `dns.baseDomain: stacks.delivery`) is no longer embedded. Because of a lookup bug it never applied any default or description, so no stack changes behaviour. If you relied on the briefs, add `brief:` to your own parameters; put shared defaults in a parent stack used via `fromStack`.

## Container image and signatures

`ghcr.io/arkadijs/hubctl` is published for `linux/amd64` and `linux/arm64` (Alpine, musl binary, `hub` symlink, extensions pre-installed in `/usr/local/share/hubctl`): `edge` from `main`; `vX.Y.Z`, `X.Y`, `latest` from release tags. Release checksums and the image are signed with keyless cosign and ship with SBOMs; the `cosign verify` commands are in [[Installation]] and [[Docker image|Docker-image]].
