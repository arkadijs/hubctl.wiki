A requirement is requested via `requires:` in `hub.yaml` or `hub-component.yaml`. There is usually no need to repeat requirements on `hub.yaml` level: `elaborate` propagates the requirements that no component of the stack provides from `hub-component.yaml`-s to the top level. The requirements that are provided by a component (`provides:`) are matched to that component, see [[Lifecycle]].

Hub CTL knows how to check and set up a few requirements. Any other requirement name is simply matched against `provides`; if nothing provides it, the stack is assumed to be set up by the environment and deployment goes on after a warning (at stack level) or fails if a component requires something that no upstream component provides (unless declared optional, see [[Manifest-reference|Manifest-reference#lifecycle]]).

## Tools

| Requirement | Check | Minimum version |
|-------------|-------|-----------------|
| `kubectl` | `kubectl version --client` | 1.18.15 |
| `helm` | `helm version` | 3.5.1 |
| `terraform` | `terraform version` | 0.14.0 |
| `vault` | `vault version` | 1.3.2 |
| `gcs` | `gcloud version` (uses `gcloud storage`) | 246.0.0 |

Hub CTL checks that the tool runs and has the minimum version. A lower version is not an error, only a warning. `tiller`, `external-dns`, `cert-manager`, `ingress`, `tls-ingress` and `istio` are recognized names, but nothing is checked for them - they are assumed to be set up (only visible in verbose mode).

## Clouds

- `aws` checks that `aws --version` is 2.0.0 or newer and runs `aws s3 ls --page-size 5`
- `azure` (and `arm`) checks `az storage account list`; if `az` is not logged in, Hub CTL logs in with a service principal from `AZURE_TENANT_ID`, `AZURE_CLIENT_ID` and `AZURE_CLIENT_SECRET` (or `AZURE_CERTIFICATE_PATH`), and maps `AZURE_*` variables to the `ARM_*` ones for the Terraform provider. The minimum `az` version is 2.30.0
- `gcp` checks `gcloud version` (246.0.0 or newer) and `gcloud auth list`; if there is no active account, Hub CTL activates the service account from `GOOGLE_APPLICATION_CREDENTIALS` and sets the gcloud project from the credentials file

A cloud-native component that creates cloud resources yet can do it on more than one type of cloud may specify multiple clouds in `requires`:

```yaml
requires:
- aws
- azure
- gcp
```

At runtime, Hub CTL checks the environment to guess which clouds are available and drops the others from the requirements. A cloud is considered enabled if one of these OS environment variables is set:

- `aws`: `AWS_PROFILE`, `AWS_DEFAULT_REGION` or `AWS_ACCESS_KEY_ID`
- `azure`: `AZURE_AUTH_LOCATION`, `AZURE_TENANT_ID` or `AZURE_RESOURCE_GROUP_NAME`
- `gcp`: `GOOGLE_APPLICATION_CREDENTIALS`

If none is found, all the listed clouds are required, and a warning suggests to specify the clouds explicitly. Use `hubctl deploy --clouds aws,gcp` (also `undeploy`, `invoke` and `render`) to override the guess.

## Kubernetes

`kubernetes` (and `kubectl`) requirement is a special case. In addition to the `kubectl` check, Hub CTL makes sure that a Kubeconfig context exists:

1. The context name is the `dns.domain` output of the Kubernetes provider component or stack parameter. If it is not set, `HUB_DOMAIN_NAME` or `DOMAIN_NAME` OS environment variable is used, then `dns.name`, then `HUB_STACK_NAME` or `STACK_NAME`.
2. If the context exists, it is used as is (with `--switch-kube-context`, the current context is switched to it). A warning is printed if the cluster CA certificate of the existing context differs from the one in the outputs - a leftover from a previous deployment under the same name.
3. If the context does not exist, Hub CTL creates it from `kubernetes.api.*` outputs of the provider component, or from stack parameters with the same names. What is used depends on `kubernetes.flavor` (default `k8s-aws`): `kubernetes.api.caCert` is always needed, `kubernetes.api.clientCert` and `kubernetes.api.clientKey` for `k8s-aws`, `hybrid` and `metal`, `kubernetes.api.token` for `gke`, `aks` and `openshift`, `kubernetes.eks.cluster` for `eks`. `kubernetes.api.endpoint` defaults to the domain name.

The component that provides `kubernetes` should therefore emit these outputs. The names of provider components that Hub CTL recognizes by default when no `provides` is declared are `kubernetes`, `eks`, `gke`, `aks`, `k8s-aws` and the like.
