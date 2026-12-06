Hub CTL organizes stack backup as a new verb - `backup`, and restore from backup is performed as an integral part of new stack deployment. I.e. there is no separate `restore` verb on a deployed stack, but there is a `backup` verb. Alternatively, `invoke` could be used to re-apply a snapshot in-place.

Actual backup and restore implementation is delegated to components. Component `backup` verb emits _outputs_ that are arbitrary `name = value` strings. Outputs are passed to the component as parameters during `deploy`, then component decides - due to presence of a non-empty parameter(s) that a restore must be performed.

The output / parameter could be an RDS snapshot name, S3 object URL, small base64 encoded file, etc.

Backups are managed by command `backup`. There are 2 sub-commands:

- `create`
- `unbundle` - transform _backup bundle(s)_ into parameters file (`params.yaml`)

## Create

Result of the backup is a _backup bundle_.

```text
hubctl backup create hub.yaml.elaborate -s hub.yaml.state[,s3://...] \
    [-o bundle.yaml,s3://...] \
    [--json] \
    [-c component1,component2] \
    [--allow-partial] \
    [-y / --dry]
```

| Flag | Meaning |
| --- | --- |
| `-s`, `--state` | State file(s) of the stack; the stack parameters and component outputs come from it. |
| `-o`, `--output` | Bundle file(s), comma-separated; local paths or `s3://` / `gs://` / `az://` URLs. Printed to stdout if omitted. |
| `-c`, `--components` | Back up only the listed components (comma-separated, run in the given order). |
| `--allow-partial` | Succeed even if some components fail; see the bundle `status` below. |
| `-y`, `--dry` | Invoke the `backup-test` verb instead of `backup`. |
| `--json` | JSON output. |
| `-b`, `--base-dir` | Component sources base directory (defaults to the manifest directory). |
| `--clouds` | Enabled clouds, `aws,azure,gcp` (autodetected from the environment by default). |
| `--os-environment` | Environment passed to component processes: `everything`, `no-tfvars` (default) or `strict`. |
| `--switch-kube-context` | Switch the current Kubeconfig context to the stack's context. |

Each stack component that supports `backup` verb is invoked. Outputs are captured:

```text
Outputs:

component.postgresql.rds.snapshot = friday
kind = postgresql-rds
timestamp = 2018-03-15T14:00:39.556948+02:00
```

`kind` and `timestamp` are optional. `kind` defaults to component name (in the stack). Thus, for example, in case there are two PostgreSQL component in the stack named `pg1` and `pg2` it is crucial to output `kind` so that later the backup could be matched to the true kind of the component (ie. component type - postgresql-rds) instead of just using the name.

The outputs are saved into bundle file (or printed to stdout):

```yaml
version: 1
kind: backup
timestamp: 2018-03-15T14:00:39.556948+02:00
status: success
components:
  postgresql:
    timestamp: 2018-03-15T14:00:39.556948+02:00
    status: success
    kind: postgresql-rds
    outputs:
    - name: component.postgresql.rds.snapshot
      value: friday
```

Bundle files are gzip-compressed by default like every file hubctl writes (`--compressed=false` writes plain YAML; `zcat bundle.yaml` shows a compressed one). hubctl reads compressed and plain bundles alike. Bundles written to a local file stay unencrypted, while bundles sent to `s3://`, `gs://` or `az://` are encrypted when an encryption key is configured, see [[Encryption]]. When printed to stdout the bundle follows a `--- yaml` marker line, after the output of the component `backup` scripts.

No template processing is performed during `backup`. Code that relies on templates cannot assume they are processed because backup may happen from the clean source tree. Use `render` to create templates - parameters will be substituted from state file (if any) and stack level parameters.

`status` on component level is one of `success` or `error`. Additionally, `partial` on bundle level is allowed if `--allow-partial` is supplied. `partial` backup has at least one component status set to `error`, and at least one set to `success`.

## Restore

Restore process is part of `deploy` verb. The component must react to non-empty parameter and perform restore as part of the deployment process.

For example, declare `snapshot` parameter with `empty: allow` in `hub-component.yaml`:

```yaml
version: 1
kind: component
meta:
  name: postgresql-rds

parameters:
- name: component.postgresql.rds.snapshot
  empty: allow
```

Use the parameter in Terraform script template:

```hcl
variable "snapshot_identifier" {
  default = "${component.postgresql.rds.snapshot}"
}

resource "aws_db_instance" "postgresql" {
  snapshot_identifier = "${var.snapshot_identifier}"
}
```

If there is no snapshot defined, then variable content is empty string - that is fine from Terraform perspective. Also, `env:` is fully supported and may be used in shell scripts and/or Makefile.

### Bundle to parameters

Backup bundle should be converted into parameters file before use with `deploy`:

```text
hubctl backup unbundle bundle.yaml,s3://... [bundle2.yaml ...] \
    [-o restore-params.yaml,s3://...] \
    [-r / --rename pg1:postgresql,pg2:postgresql-rds] \
    [-e / --erase etcd,vault] \
    [-i / --include-only postgresql,postgresql-rds]
```

The `unbundle` sub-command will unroll backup bundles into `params.yaml` (or to stdout, after a `--- yaml` marker line). Like bundles, a parameters file written to disk is gzip-compressed unless `--compressed=false` is given; pass that flag if another tool has to read the file directly. Components are listed sorted by name, so the output is stable between runs. `--rename old:new` renames a component in the output (multiple pairs are comma-separated). Each bundle output becomes a parameter with a `component:` qualifier:

```yaml
parameters:
- name: component.postgresql.rds.snapshot
  component: postgresql
  value: friday
```

The bundles will be merged - a single backup from multiple backups for the same component name is selected based on the following priorities:

1. Backups from a later file - as ordered on command line, take over previous files.
2. `success` status on component level from an earlier file take over subsequent backup with `error` status and a warning is emitted.
3. If a backup with an earlier `timestamp` on component level overwrites later backup (due to file ordering) then a warning is emitted. We may want to fine-tune this with a command-line switch.

Component name from the bundle is placed into `component:` `params.yaml` qualifier. It is possible to rename components in the output with `--rename`.

To select specific components from the backup bundle (by name) use `--erase` or `--include-only`.

### Templates

Templating engine has `unbase64` parameter formatting option. Assuming `component.vault.app-roles` parameter's content is base64-encoded YAML file, it can be recreated by creating a template file with following content:

```text
${component.vault.app-roles/unbase64}
```
