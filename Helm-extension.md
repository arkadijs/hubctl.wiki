Helm extension [deploy](https://github.com/agilestacks/hub-extensions/blob/master/hub-component-helm-deploy) calls `helm upgrade --install`. Environment variables exported by `hub-component.yaml` controls:

- Release name is `COMPONENT_NAME`
- Kubeconfig context for `helm` is `DOMAIN_NAME`
- Namespace is from `NAMESPACE`
- Chart source is `HELM_REPO`, `HELM_CHART`, and optionally `HELM_CHART_VERSION`

[undeploy](https://github.com/agilestacks/hub-extensions/blob/master/hub-component-helm-undeploy) calls `helm uninstall`.

`pre-/post-(un)deploy` script hooks are invoked and could be used to alter `hub-component-helm-*` behavior.

See [nginxing](https://github.com/agilestacks/components/tree/master/nginxing) component for example.
