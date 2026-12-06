Hub CTL writes state as YAML into `hub.yaml.state` file compressed (by default) and encrypted (when writing to remote object storage).

S3, GCS, and Azure Storage are supported. A static password (PBKDF2-derived key), AWS KMS key, Azure Key Vault key, or GCP KMS key could be used to encrypt the state. The encryption is AES-256-GCM. **Encryption applies to every state target**, local files included, whenever a password or KMS key is configured (`--encrypted=if-key-set`, the default). Tools that read a local `hub.yaml.state` directly (`yq`, scripts) now need the key - use `hubctl explain` / `hubctl state ...` instead, or pass `--encrypted=false`. Reads accept plain, gzip and encrypted files.

## Object keys in S3, GCS and Azure

- **S3:** `s3://bucket/dir/hub.state` is stored under the object key `dir/hub.state` (the lock is `dir/hub.state.lock`), so plain `aws s3 ls s3://bucket/dir/` shows it. Older `hub`/`hubctl` stored the key with a leading slash (`/dir/hub.state`, shown by the AWS CLI as `s3://bucket//dir/hub.state`); hubctl still reads that legacy object when no normalized one exists (with a warning); the next write moves it to the normalized key and deletes the legacy object. See [Upgrading from hub](Upgrading-from-hub#object-keys-in-s3).
- **GCS:** the leading slash is stripped (`gs://bucket/dir/hub.state` is object `dir/hub.state`).
- **Azure:** `az://account/container/blob/path` - the container and the blob path are split on the first two slashes; no leading slash.

## State format v2

State `version: 2` stores outputs strictly in component scope: `components.<name>.capturedOutputs` holds only the outputs emitted by that component. The top-level `capturedOutputs` pool of version 1 is gone. When a component is deployed, undeployed, rendered, or invoked, outputs of all upstream components (per `lifecycle.order`) are replayed in a deterministic order:

1. all upstream components in `lifecycle.order` (later overrides earlier for unqualified names);
2. upstream providers of the component's `requires:` capabilities;
3. components listed in the component's `depends:` (first listed wins).

Qualified references like `${component:output}` are always exact. A synthetic `depends:` is no longer needed to propagate fresh outputs after a single-component redeploy (`-c`).

`hubctl deploy` / `undeploy` refuse to write over a v1 state; convert it first with `hubctl state migrate`, or pass `--migrate-state`. Read-only commands such as `explain` convert v1 in memory and warn.

**Compatibility:** v2 was introduced by the `hubctl` rewrite of state handling. Old `hub` and earlier `hubctl` builds reject a v2 file with `State file version = `2` but it must be `1`; update Hub CTL` (some older builds end with `update Hub CLI`). See [Upgrading from hub](Upgrading-from-hub#state-v1-to-v2).

## `hubctl state`

```shell
hubctl state migrate [hub.yaml.elaborate] hub.yaml.state   # v1 -> v2; --dry-run, --backup, -o
hubctl state edit hub.yaml.state                           # edit decrypted YAML in $EDITOR
hubctl state param ls -m hub.yaml.elaborate --obsolete hub.yaml.state
hubctl state param set key=value hub.yaml.state            # key="" clears
hubctl state param rm 'name-or-glob' hub.yaml.state        # -c comp, --all-components
hubctl state param prune -m hub.yaml.elaborate hub.yaml.state
hubctl state output ls|rm ... hub.yaml.state
hubctl state component ls|rm ... hub.yaml.state
```

`hubctl deploy --prune-state-parameters` skips stack parameters from state that are not declared in the manifests. `--reset-parameters` ignores listed parameters from state; each entry is an exact name (`db.password`), `name|component` for a component-scoped parameter, or a name with a trailing `*` glob (`db.*`). It is no longer a prefix match.

`hubctl state param rm` and `state output rm` operate on v2 data only and do not touch the top-level `capturedOutputs` of a v1 file - run `hubctl state migrate` first.

Running `hubctl state migrate` on a file that is already v2 is a no-op, and an existing `.v1.bak` is never overwritten. Attribution of ambiguous outputs (several components emit the same name) is deterministic: lifecycle order first, then name.

Failed state writes are retried on the next write tick and again when the command exits, rather than dropped.

Migration with `hub.yaml.elaborate` also prunes outputs of removed components, undeclared outputs, and attributes legacy unqualified outputs to components. Use `--keep-orphans`, `--keep-undeclared`, `--keep-unmatched` to retain them, and `--dry-run` to preview.

## Component selection

`-c` accepts ranges: `a...b`, `...b`, `a...`.

## Upgrading from v1

See [[Upgrading from hub|Upgrading-from-hub]] for the v1 to v2 differences, the migration procedure and its caveats (v2 files are not readable by tools that only know v1).
