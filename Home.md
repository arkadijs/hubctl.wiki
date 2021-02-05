Hub CLI is a stack composition and lifecycle tool:

- template and stack creation, stack deploy / undeploy / backup lifecycle;
- stack and component parameters, output variables, and state;
- management of templates, stacks, components on SuperHub Control Plane (optional).

[SuperHub] is a trademark and a website for Hub CLI. SuperHub [Control Plane] is Agile Stacks SaaS platform. In a context, we occasionally refer to Control Plane as SuperHub.


## Rationale

Assuming you're already committed to (idempotent) infrastructure automation with infrastructure as code - in the cloud or on-prem - Hub CLI could solve a specific problem for you. For example, how to deploy a VPC with a set of network rules, then a Kubernetes cluster, create Okta users, some databases, install Helm charts, then your applications? Making it all well play together - in a reproducible, _as a cattle_ way? Repeat 20 times every week in each datacenter or on different cloud providers or in each cloud region? Omit something or add something, making some installations subtly different yet manageable? Bridge independent instances together? Redeploy a piece of the system to repair or introduce changes? Undeploy safely?

Hub CLI core user experience is about connecting various pieces of software - called [[components|Component]] into a _stack_, each component developed independently yet designed to work together, and also being reusable. Components are wired via _parameters_ and _outputs_ that components consume and produce, respectively.

Components could be anything - Hub CLI is not tied to any particular technology, the only requirements are:

- it must be something executable: a binary, a script, or a special format the CLI knows about (Helm, Terraform, etc.);
- input parameters are passed via templates and environment variables;
- outputs are captured from stdout or files;
- the implementation should be idempotent (for best results).

To adopt a component Hub CLI needs just one file - a `hub-component.yaml` [[manifest|Manifest]]. In the manifest, component declares input parameters, for example: a DNS domain name `dns.domain`, a number of worker nodes `component.kubernetes.worker.count`. It also declares outputs, for example: `kubernetes.api.endpoint`. Component examples: Kubernetes cluster, complex database setup, microservice. There is a support for:

- exporting parameters as environment variables;
- templating with `${}`, Mustache, Golang templates;
- secure output capture via one-time pad;
- calculated parameters and outputs;
- synthetic components for calculations;
- default and empty values, base64 and bcrypt, and other small useful things.

To deploy a stack Hub CLI needs `hub.yaml` manifest that enumerates components, their locations, order, supported lifecycle operations, initial requirements, and initial parameters. Stack example: microservice or multitier application, with network infrastructure, persistence services, and 3rd party API integrations.

Components are [[deployed|Lifecycle]] in sequence. Outputs of components become parameters for subsequent components. There is support for mapping outputs and parameters, though most of the time it will just work. State and operation log is recorded and placed encrypted on shared object storage - S3, GCS, and Azure. Components could be undeployed and redeployed individually. Backups could be made and new instances of the stack brought up from snapshots in an organized way, ie. blue-green deployments.


## Core concepts

- [[Lifecycle]]
- [[Manifest]]
- [[Component]]
- [[Templating]]
- [[Vocabulary]]


## Toolbox

[Toolbox] is a [Docker image](https://hub.docker.com/r/agilestacks/toolbox) that could be used to perform lifecycle operations on a stack. The image contains all the tools installed and configured that are required by the software components supported by Agile Stacks.


## Extensions

[Hub CLI extensions] are scripts to augment Hub CLI functionality. They provides simplified command-line experience by leveraging `.env` and a number of files under `.hub/`.

- [[Configure]]
- [[Stack Deploy]]
- [[AWS extension]]
- [[Azure extension]]
- [[GCP extension]]
- [[Bubble DNS]] domain under `bubble.superhub.io`
- [[Pull extension]]

[[Deployment extensions]]:

- [[Helm extension]]
- [[Kustomize extension]]
- [[Terraform extension]]


## References

- [[Manifest reference]]
- [[CLI reference]]
- [[State reference]]
- [[Well-known requirements]]


## Tutorials

- [[Hub CLI on Windows]]


## Advanced topics

- [[FromStack]] composition
- [[Stack design]] best practices
- [[Backup]] and restore from snapshot
- [[Platform]] stack


## Pre-built components

We maintain a number of [components] in Hub CLI format that integrates well into Kubernetes infrastructure, notably:

- Kubernetes [Cluster Autoscaller](https://github.com/agilestacks/components/cluster-cluster)
- [External DNS](https://github.com/agilestacks/components/edns)
- [Traefik v2](https://github.com/agilestacks/components/traefik2) and [v1](https://github.com/agilestacks/components/traefik) ingress controller
- [Nginx](https://github.com/agilestacks/components/nginxing) ingress controller
- [Cert-manager](https://github.com/agilestacks/components/cert-manager) for TLS with Let's Encrypt
- [Dex](https://github.com/agilestacks/components/) for SSO, with Okta or static credentials, or really anything
- Kubernetes [Dashboard v2](https://github.com/agilestacks/components/)
- [Prometheus Operator](https://github.com/agilestacks/components/prometheus-operator)
- [Harbor](https://github.com/agilestacks/components/harbor) Docker registry
- [PostgreSQL](https://github.com/agilestacks/components/postgresql) database
- [Minio](https://github.com/agilestacks/components/minio) object storage
- [Kubeflow](https://github.com/agilestacks/components/kubeflow-v1.0) machine learning platform
- [Korral](https://github.com/agilestacks/korral) Kubernetes cost metrics exporter for Prometheus


## Pre-built stacks

- [App](https://github.com/agilestacks/stack-app-eks) stack for application development with External DNS, Traefik v2 ingress controller, TLS via Cert-manager with Let's Encrypt, Dex for SSO, Kubernetes Dashboard v2, Prometheus Operator, Harbor, PostgreSQL, and optionally Minio.
- [Machine Learning](https://github.com/agilestacks/stack-ml-eks) stack with Kubeflow and infrastructure components as listed above.


## SaaS

Totally optional, [Control Plane] is Agile Stacks Software as a Service to organize stack templates, environments, and stack instances in the cloud and on-prem. It is accessible via Control Plane's UI, [HTTP API], and [[hub]] [[api|hub_api]] from CLI.


[SuperHub]: https://superhub.io
[Control Plane]: https://controlplane.agilestacks.io
[Toolbox]: https://github.com/agilestacks/toolbox
[Hub CLI extensions]: https://github.com/agilestacks/hub-extensions
[HTTP API]: https://agilestacks.github.io/automation-hub/API.html
[components]: https://github.com/agilestacks/components
