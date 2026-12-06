Component is a piece of software that knows how to deploy (and undeploy) itself. It is a directory with a `hub-component.yaml` [[manifest|Manifest]] that declares the component parameters, outputs, requirements and the capabilities it provides, plus an implementation of the lifecycle verbs. A stack lists the components in its `hub.yaml`, see [[Manifest]] and [[Manifest-reference|Manifest-reference#component-manifest]].

## Implementation

Hub CTL does not prescribe the deployment technology. For each lifecycle verb (`deploy`, `undeploy`, or a custom verb given to `hubctl invoke`) it looks into the component directory and runs the first implementation it finds, in this order:

1. `Makefile` with a `<verb>:` target - `make <verb>`.
2. An executable script: `<verb>`, `bin/<verb>`, `_<verb>`, with an optional `.sh` suffix of each - for example `deploy.sh`.
3. Helm: `values.yaml` (also `.template`, `.gotemplate`) is present - runs the `helm` extension.
4. Kustomize: `kustomization.yaml` (also `.template`, `.gotemplate`) is present - runs the `kustomize` extension.
5. Skaffold: `skaffold.yaml` (also `.template`, `.gotemplate`) is present - runs `skaffold` (`run` for `deploy`, `delete` for `undeploy`).
6. Terraform: any `*.tf` or `*.tf.*` file is present - runs the `terraform` extension.
7. The `arm` extension, if the component `requires` `arm`.

The Helm, Kustomize and Terraform support comes from the extensions (`hubctl-extensions`), so these need to be installed, see `hubctl extensions install` in [[CTL reference|CTL-reference#hubctl-extensions-install]].

With `hubctl deploy --dry` the `deploy-test` verb is used in place of `deploy` (and `undeploy-test` for `undeploy`).

If no implementation is found, the operation fails, unless the component sets `lifecycle.bare: allow` in `hub-component.yaml`. Such a "bare" component has no implementation; it is useful to create synthetic outputs out of parameters.

A script or Makefile gets the component parameters in its environment (see `env:` in [[Manifest|Manifest#parameters]]) and runs with the component directory as the working directory. It reports outputs by printing them to standard output, see [[Lifecycle|Lifecycle#outputs]].

Do not forget to make the scripts executable; Hub CTL warns if the permission bit is not set.
