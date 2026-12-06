Helm extension [deploy](https://github.com/arkadijs/hubctl-extensions/blob/main/hubctl-component-helm-deploy) calls `helm upgrade --install`. It is used for a component directory that contains a `values.yaml` (or `values.yaml.template` / `values.yaml.gotemplate`) and has no `deploy` script or Makefile target (see [[Deployment extensions]]). Environment variables exported by `hub-component.yaml` control:

- Release name is `COMPONENT_NAME`
- Kubeconfig context for `helm` and `kubectl` is `HUB_DOMAIN_NAME` (set up by the [[Kubernetes|Kubernetes extension]])
- Namespace is from `NAMESPACE`; it is created if missing
- Chart source is `HELM_CHART` - a chart directory (also looked up under `charts/`), a `.tgz` tarball, a URL, or a chart name resolved from a repository given in `HELM_REPO` (optionally `HELM_CHART_VERSION`, and `HELM_CHART_USERNAME` / `HELM_CHART_PASSWORD` for private repositories)
- Extra `helm` options are in `HELM_OPTS` (default `--wait --create-namespace`)
- Values are taken from `values.yaml`, `values-*.yaml` and `EXTRA_VALUES_FILE`; `CHART_VALUES_FILE` lists additional values files inside the chart (or URLs)

`COMPONENT_NAME`, `HUB_DOMAIN_NAME`, `NAMESPACE` and `HELM_CHART` must be set. Custom resource definitions placed in `crds/*.yaml` (or listed in `CRD`) are applied before the chart is installed.

[undeploy](https://github.com/arkadijs/hubctl-extensions/blob/main/hubctl-component-helm-undeploy) calls `helm uninstall`.

Executable `pre-deploy`, `post-deploy`, `pre-undeploy` and `post-undeploy` scripts in the component directory are invoked and could be used to alter `hubctl-component-helm-*` behavior: lines like `export NAME=value` printed by `pre-deploy` are applied to the `helm` environment.

Requires `helm` (v3), `kubectl`, `jq` and [yq](https://github.com/mikefarah/yq) v4.16 or newer on `PATH`.

See [nginxing](https://github.com/agilestacks/components/tree/master/nginxing) component for example.
