Provides `deploy` and `undeploy` routines for `kustomize`. It is used for a component directory that contains `kustomization.yaml` (or `kustomization.yaml.template` / `kustomization.yaml.gotemplate`) and has no `deploy` script or Makefile target (see [[Deployment extensions]]).

## Prerequisites

File `kustomization.yaml` (or its `.template` / `.gotemplate` variant) should exist in the component root directory

### Environment Variables

Following environment variables should be defined in `hub-component.yaml`

* `HUB_DOMAIN_NAME`: usually derived from `dns.domain` parameter; it is the `kubectl` context name set up by the [[Kubernetes|Kubernetes extension]] (if unset, the current context is used)
* `NAMESPACE`: target namespace for component

### Required Tools

Requires following tools to be installed and configured

* [yq](https://github.com/mikefarah/yq) (v4.16 or later; not the Python `yq`)
* [kustomize](https://kustomize.io) (v3.0 or later) - optional: if it is not installed, `kubectl kustomize` is used
* [kubectl](https://kubectl.docs.kubernetes.io)

## Component Specifics

### Deploy

Deploys resources described in `kustomization.yaml`

### Special case for CRD

User can copy definition of CRD in yaml format to `<component-dir>/crds/*.yaml` directory. These files are applied before the other resources (`CustomResourceDefinition` resources found in the `kustomize build` output are applied first as well)

> Note: on undeploy CRDs will retain (to preserve user's custom resources created after deployment of the component)

Same logic (see above) for undeploy applies for all CustomResourceDefinitions described in `kustomization.yaml`

### Special case for Namespaces

`deploy` script will create the namespaces referenced by the built resources (if they don't exist). If the `kustomization.yaml` resources declare a `Namespace`, it is taken out of the main build and applied first. Custom label or annotations should be supplied as one of

* `pre-deploy` script
* patch in `kustomization.yaml`

> `undeploy` script won't delete namespace (To preserve resources created after deployment of the component)
