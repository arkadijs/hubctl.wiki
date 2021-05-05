# Kustomize extension


Provides `deploy` and `undeploy` routines for `kustomize`

## Prerequisites

File `kustomize.yaml` should exist in the component root directory

### Required Environment Variables

Following environment variables should be defined in `hub-component.yaml` 

* `DOMAIN_NAME`: usually derived from `dns.domain` parameter
* `NAMESPACE`: target namespace for component

### Required Tools

Requires following tools to be installed and configured

* [yq](https://github.com/mikefarah/yq) (v4.1 or later)
* [kustomize](https://kustomize.ia) (v3.0 or later)
* [kubectl](http://kubectl.docs.kubernetes.io)

## Component Specirics

### Deploy

Deploys resources described in `kustomize.yaml` (or `kustomize.yaml.template`)

### Special case for CRD

User can copy definition of CRD in yaml format to `<component-dir>/crds/*.yaml` directory. These files will be processed before `kustomize build` will be executed

> Note: on undeploy CRDs will retain (to preserver user's custom resources created after deployment of the component)

Same logic (see above) for undeploy applies for all CustomResourceDefinitions described in `kustomize.yaml`

### Special case for Namespaces

`deploy` script will create a namespace (if it doesn't exist). If `kustomize` script will declare a namespace creation. Then this operation will be ignored. Custom label or annotations should be supplied as one of
  * `pre-deploy` script
  * patch in `kustomize.yaml`

> `undeploy` script won't delete namespace (To preserve resoruces created after deployment of the component)

## TODOS

- [ ] enable support for `kustomize.json`
- [ ] enable support for `crds/*.json`
- [ ] add directives for CRDs to retain or delete if defined in `kustomize` file
