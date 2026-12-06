Hub CTL writes state as YAML into the `hub.yaml.state` file, gzip-compressed by default (`--compressed=false` writes plain YAML) and encrypted whenever an encryption key is configured.

The state file can live on the local file system or in S3 (`s3://`), GCS (`gs://`) or Azure Storage (`az://`); several locations can be given, comma-separated (`-s hub.yaml.state,s3://bucket/hub.yaml.state`): they are all written, and the most recently modified one is read. A static password (PBKDF2-derived key), AWS KMS key, Azure Key Vault key, or GCP KMS key could be used to encrypt the state, see [[Encryption]]. The encryption is AES-256-GCM. **Encryption applies to every state target**, local files included, whenever a password or KMS key is configured (`--encrypted=if-key-set`, the default). Tools that read a local `hub.yaml.state` directly (`yq`, scripts) need the key - use `hubctl explain` / `hubctl state ...` instead, or pass `--encrypted=false`. Reads accept plain, gzip and encrypted files.

If a `<state>.lock` file or object exists next to the state file (create it yourself, for example with `touch` or `aws s3 cp`), operations that write the state stop with `Lock file <state>.lock present - delete to proceed`. hubctl only checks for the lock; it never creates or removes one.

## Object keys in S3, GCS and Azure

- **S3:** `s3://bucket/dir/hub.state` is stored under the object key `dir/hub.state` (the lock is `dir/hub.state.lock`), so plain `aws s3 ls s3://bucket/dir/` shows it. Older `hub`/`hubctl` stored the key with a leading slash (`/dir/hub.state`, shown by the AWS CLI as `s3://bucket//dir/hub.state`); hubctl still reads that legacy object when no normalized one exists (with a warning); the next write moves it to the normalized key and deletes the legacy object. See [Upgrading from hub](Upgrading-from-hub#object-keys-in-s3).
- **GCS:** the leading slash is stripped (`gs://bucket/dir/hub.state` is object `dir/hub.state`).
- **Azure:** `az://account/container/blob/path` - the container and the blob path are split on the first two slashes; no leading slash.

## What is in a state file

A state file is a YAML document (decrypt and view it with `hubctl state edit`, or use `hubctl explain`) with these top-level keys:

| Key | Content |
| --- | --- |
| `version`, `kind`, `timestamp` | Format version (`2`), `state`, last write time. |
| `status`, `message` | Stack status: `deployed` (all mandatory components deployed), `undeployed` (all undeployed) or `incomplete` (anything else; `message` lists the mandatory components' states). |
| `meta` | Stack `kind` and `name`. |
| `lifecycle.order` | Component order the stack was deployed with. |
| `stackParameters` | Locked stack-level parameters. |
| `stackOutputs` | Stack outputs, recomputed from the deployed components. |
| `provides` | Capability name to the list of components that provide it. |
| `components.<name>` | Per component: `status` (`deployed`, `undeployed`, `error`, ...), `timestamp`, `message`, `meta`, `parameters`, `rawOutputs` and `capturedOutputs` (the outputs the component declared). |
| `operations` | Log of deploy, undeploy and backup runs: `id`, `operation`, `timestamp`, `status`, `phases` (per component), `logs`. `hubctl explain --op-log` prints it. |

## State format v2

State `version: 2` stores outputs strictly in component scope: `components.<name>.capturedOutputs` holds only the outputs emitted by that component. The top-level `capturedOutputs` pool of version 1 is gone. When a component is deployed, undeployed, rendered, or invoked, outputs of all upstream components (per `lifecycle.order`) are replayed in a deterministic order:

1. all upstream components in `lifecycle.order` (later overrides earlier for unqualified names);
2. upstream providers of the component's `requires:` capabilities;
3. components listed in the component's `depends:` (first listed wins).

Qualified references like `${component:output}` are always exact. A synthetic `depends:` is no longer needed to propagate fresh outputs after a single-component redeploy (`-c`).

`hubctl deploy` / `undeploy` refuse to write over a v1 state; convert it first with `hubctl state migrate`, or pass `--migrate-state` (or `--force`), which convert it on the fly after saving a `<state>.v1.bak` copy of a local file. Read-only commands such as `explain` convert v1 in memory and warn.

**Compatibility:** v2 was introduced by the `hubctl` rewrite of state handling. Old `hub` and earlier `hubctl` builds reject a v2 file with `State file version = `2` but it must be `1`; update Hub CTL` (some older builds end with `update Hub CLI`). See [Upgrading from hub](Upgrading-from-hub#state-v1-to-v2).

## `hubctl state`

Every command takes the state location as its last argument (a local path, an `s3://` / `gs://` / `az://` URL, or several of them separated by commas). The elaborate file is optional where shown; it lets hubctl tell declared outputs and parameters from obsolete ones.

```shell
hubctl state validate [hub.yaml.elaborate] hub.yaml.state   # consistency check, --json; alias: check
hubctl state migrate [hub.yaml.elaborate] hub.yaml.state    # v1 -> v2; --dry-run, --backup, -o out.state
hubctl state edit hub.yaml.state                            # edit the decrypted YAML in $VISUAL / $EDITOR / vi
hubctl state param ls -m hub.yaml.elaborate --obsolete hub.yaml.state   # -c comp, --json, --yaml
hubctl state param get name hub.yaml.state                  # -c comp
hubctl state param set name=value hub.yaml.state            # -c comp, --env VAR, --dry-run
hubctl state param rm 'name-or-glob' hub.yaml.state         # -c comp, --all-components, --dry-run
hubctl state param prune -m hub.yaml.elaborate hub.yaml.state   # --include-components, --dry-run
hubctl state output ls hub.yaml.state                       # -c comp, --json, --yaml
hubctl state output rm 'component:name' hub.yaml.state      # or a name / glob with -c comp, --dry-run
hubctl state component ls hub.yaml.state
hubctl state component rm name hub.yaml.state               # --dry-run
```

- `state edit` decrypts the file, opens your editor, validates the result and re-saves it (encrypted again when a key is configured). `--editor 'cmd'` overrides the editor. If you make no changes, nothing is written.
- `state param set name=` stores an empty value; it does not delete the parameter (use `state param rm`). `-c <component>` addresses a component-scoped parameter.
- `state param rm` accepts exact names and globs with a trailing `*` (`db.*`). Without `-c` it only touches stack-level parameters; `--all-components` also removes the matches from every component.
- `state validate` reports errors (duplicate or unknown `lifecycle.order` entries, `provides` pointing to missing components, outputs stored under the wrong component, a stack status inconsistent with the component statuses), warnings (v1 format, components in the state but not in the manifest, stale stack outputs, an operation still `in-progress`) and notes. It exits with 1 only when it found errors. With the elaborate file it also compares the state with the manifest.
- `state param rm` and `state output rm` operate on v2 data only and do not touch the top-level `capturedOutputs` of a v1 file - run `hubctl state migrate` first.

`hubctl deploy --prune-state-parameters` skips stack parameters from state that are not declared in the manifests (`hub.*` parameters are kept). `--reset-parameters` ignores listed parameters from state; each entry is a parameter name (`db.password`), `name|component` for a component-scoped parameter, or a name with a trailing `*` glob (`db.*`). It is not a plain prefix match: without the `*`, `db` does not match `dbPassword`.

### Migrating v1 to v2

`hubctl state migrate` converts a v1 file to v2 and writes it back (or to the `-o` file). With the elaborate file it also drops outputs of components that were removed from the stack, outputs the component manifests do not declare, and attributes legacy unqualified outputs to the component that declares them. Use `--keep-orphans`, `--keep-undeclared` and `--keep-unmatched` to retain those, and `--dry-run` to preview the report. `--backup` first copies a local file to `<state>.v1.bak`. Attribution of ambiguous outputs (several components emit the same name) is deterministic: lifecycle order first, then name.

Running `hubctl state migrate` on a file that is already v2 does not rewrite it (it only prints the report) and never touches an existing `.v1.bak`.

Failed state writes are retried on the next write tick and again when the command exits, rather than dropped.

## Component selection

`deploy` and `undeploy` select components with `-c a,b`, ranges `a...c`, `...b`, `a...`, and the `-o` / `-l` window described in [[Lifecycle]].

## Upgrading from v1

See [[Upgrading from hub|Upgrading-from-hub]] for the v1 to v2 differences, the migration procedure and its caveats (v2 files are not readable by tools that only know v1).
