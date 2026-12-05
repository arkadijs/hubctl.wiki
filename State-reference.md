Hub CTL writes state as YAML into `hub.yaml.state` file compressed (by default) and encrypted (when writing to remote object storage).

S3, GCS, and Azure Storage are supported. A static password, AWS KMS key, or Azure Key Vault key could be used to encrypt the state. The encryption is AES256 GCM.

## State format v2

State `version: 2` stores outputs strictly in component scope: `components.<name>.capturedOutputs` holds only the outputs emitted by that component. The top-level `capturedOutputs` pool of version 1 is gone. When a component is deployed, undeployed, rendered, or invoked, outputs of all upstream components (per `lifecycle.order`) are replayed in a deterministic order:

1. all upstream components in `lifecycle.order` (later overrides earlier for unqualified names);
2. upstream providers of the component's `requires:` capabilities;
3. components listed in the component's `depends:` (first listed wins).

Qualified references like `${component:output}` are always exact. A synthetic `depends:` is no longer needed to propagate fresh outputs after a single-component redeploy (`-c`).

`hubctl deploy` refuses to write over a v1 state; convert it first.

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

`hubctl deploy --prune-state-parameters` skips stack parameters from state that are not declared in the manifests; `--reset-parameters a,b` ignores listed parameters from state.

Migration with `hub.yaml.elaborate` also prunes outputs of removed components, undeclared outputs, and attributes legacy unqualified outputs to components.

## Component selection

`-c` accepts ranges: `a...b`, `...b`, `a...`.
