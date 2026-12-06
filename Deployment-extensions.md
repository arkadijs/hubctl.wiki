There is a number of extensions to provide standard implementation for lifecycle operations with popular technologies:

- [[Helm|Helm extension]] [deploy](https://github.com/arkadijs/hubctl-extensions/blob/main/hubctl-component-helm-deploy) and [undeploy](https://github.com/arkadijs/hubctl-extensions/blob/main/hubctl-component-helm-undeploy)
- [[Kustomize|Kustomize extension]] [(un)deploy](https://github.com/arkadijs/hubctl-extensions/blob/main/hubctl-component-kustomize)
- [[Terraform|Terraform extension]] [(un)deploy](https://github.com/arkadijs/hubctl-extensions/blob/main/hubctl-component-terraform)
- Skaffold is run directly (`skaffold run` / `skaffold delete`), not through an extension.

For every lifecycle verb (`deploy`, `undeploy`, ...) `hubctl` looks in the component directory for an implementation, in this order, and uses the first match:

1. a `Makefile` with a target named after the verb;
2. an executable script `<verb>`, `bin/<verb>`, `_<verb>` (each also with `.sh`);
3. Helm: `values.yaml` (or `values.yaml.template`, `values.yaml.gotemplate`) - runs the `hubctl-component-helm-<verb>` extension;
4. Kustomize: `kustomization.yaml` (or `.template`, `.gotemplate`) - runs `hubctl-component-kustomize <verb>`;
5. Skaffold: `skaffold.yaml` (or `.template`, `.gotemplate`) - runs `skaffold run` / `skaffold delete`;
6. Terraform: `*.tf` or `*.tf.*` files - runs `hubctl-component-terraform <verb>`;
7. for components that `require: arm` (Azure Resource Manager templates, alpha), `hubctl-component-arm <verb>`.

The extensions themselves are looked up as described in [[Upgrading from hub|Upgrading-from-hub]] (`./.hubctl`, `$HUBCTL_EXTENSIONS`, `~/.hubctl`, `/usr/local/share/hubctl`, `$PATH`; scripts named `hubctl-*`, falling back to `hub-*`). Install them with `hubctl extensions install`.
