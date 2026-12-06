# Hub CTL

Hub CTL (`hubctl`, formerly `hub`) is a stack composition and lifecycle tool:

- template and stack creation, stack deploy / undeploy / backup lifecycle;
- stack and component parameters, output variables, and state.

## Getting started

1. [[Install|Installation]] `hubctl` - a release archive, a static binary, or the [[Docker image|Docker-image]] - and run `hubctl doctor` to check your environment.
2. Learn how a stack is described: [[Manifest]] (`hub.yaml`) and [[Component]] (`hub-component.yaml`); [[Vocabulary]] explains the terms.
3. Run it: `hubctl elaborate hub.yaml params.yaml -o hub.yaml.elaborate`, then `hubctl deploy hub.yaml.elaborate -e NAME=stage`, then `hubctl explain hub.yaml.state` - see [[Lifecycle]].
4. Using the old `hub`? See [[Upgrading from hub|Upgrading-from-hub]].

## Rationale

Assuming you're already committed to (idempotent) infrastructure automation with infrastructure as code - in the cloud or on-prem - Hub CTL could solve a specific problem for you. For example, how to deploy a VPC with a set of network rules, then a Kubernetes cluster, create Okta users, some databases, install Helm charts, then your applications? Making it all play together - in a reproducible, _as a cattle_ way? Repeat 20 times every week in each data center or on different cloud providers or in each cloud region? Omit something or add something, making some installations subtly different yet manageable? Bridge independent instances together? Redeploy a piece of the system to repair or introduce changes? Undeploy safely?

Hub CTL core user experience is about connecting various pieces of software - called [[components|Component]] into a _stack_, each component developed independently yet designed to work together, and also being reusable. Components are wired by producing _parameters_ and consuming _outputs_.

Components could be anything - Hub CTL is not tied to any particular technology - the only requirements are:

- it must be something executable: a binary, a script, or a format the CLI knows about - Helm, Terraform, etc.;
- input parameters are passed via templates and environment variables;
- outputs are captured from stdout or files;
- the implementation should be idempotent (for best results).

To adopt a component Hub CTL needs just one file - a `hub-component.yaml` [[manifest|Manifest]]. In the manifest, component declares input parameters, for example: DNS domain name `dns.domain`, number of worker nodes `component.kubernetes.worker.count`. It also declares outputs, for example `kubernetes.api.endpoint`. Component examples: Kubernetes cluster, complex database setup, microservice. There is support for:

- exporting parameters as environment variables;
- templating with `${}`, Mustache, Golang templates;
- secure output capture via one-time pad;
- calculated parameters and outputs;
- synthetic components for calculations;
- default and empty values, base64 and bcrypt, and other small useful things.

To deploy a stack Hub CTL needs `hub.yaml` manifest that enumerates components, component locations, order, supported lifecycle operations, initial requirements, and initial parameters. Stack example: microservice or multitier application, with network infrastructure, persistence services, and 3rd party API integrations.

Components are [[deployed|Lifecycle]] in sequence. Outputs of components become parameters for subsequent components. There is support for mapping outputs and parameters, though most of the time it will just work. State and operation log is recorded in a state file - local, or on shared object storage (S3, GCS, or Azure) - encrypted when you configure a key. Components could be undeployed and redeployed individually. Backups can be made, then new instances of the stack could be brought up from snapshots in an organized way, ie. blue-green deployments.

## Installation and upgrading

- [[Installation]] - release archives, static binaries, signature verification, extensions, building from source;
- [[Docker image|Docker-image]] - `ghcr.io/arkadijs/hubctl`, a multi-arch image with `hubctl`, the extensions and the common CLI tools; image tags explained;
- [[Upgrading from hub|Upgrading-from-hub]] - coming from the old `hub` CLI or from state v1: what changed, how to migrate the state.

## Core concepts

- [[Lifecycle]] - deploy, undeploy, backup; partial runs with `-c`, `-o`, `-l`
- [[Manifest]] and [[Manifest reference|Manifest-reference]] - stacks, components, parameters, outputs
- [[Component]] - how a component is implemented and discovered
- [[FromStack]] - stack inheritance
- [[Platform]] and [[Well-known requirements|Well-known-requirements]] - the cloud platform and tool requirements a stack declares
- [[Templating]] - `${}`, Mustache and Go templates
- [[Stack design|Stack-design]] - patterns for composing stacks
- [[Vocabulary]]

## State and operations

- [[State reference|State-reference]] - the state file, storage backends (local, S3, GCS, Azure), `hubctl state` commands
- [[Encryption]] - passwords and KMS keys
- [[Backup]]
- [[CTL reference|CTL-reference]] - every command and flag

## Toolbox

The toolbox is a fat [[Docker image|Docker-image]] - `ghcr.io/arkadijs/hubctl-toolbox` - that performs lifecycle operations on a stack from a container or a Kubernetes pod (`HUB_DEPLOY_PROFILE=docker|kubernetes`, `hubctl toolbox`). It is the `hubctl` image plus helm, terraform, the Azure and Google Cloud CLIs and vim, for linux/amd64 and linux/arm64. It replaces the third-party `ghcr.io/epam/hub-toolbox` image, which ships the legacy `hub` binary.

## Extensions

[Hub CTL extensions] are scripts to augment Hub CTL functionality. They provide a simplified command-line experience by leveraging `.env` and files under `.hubctl/`.

- [[Configure]]
- [[Stack Deploy]]
- [[AWS extension]]
- [[Azure extension]]
- [[Kubernetes extension]]
- [[Env extension]]
- [[Bubble DNS]] - removed hosted DNS service: what to do instead
- [[Pull extension]]

[[Deployment extensions]]:

- [[Helm extension]]
- [[Kustomize extension]]
- [[Terraform extension]]

Cloud-based CI/CD integrations:

- [[Bitbucket Pipelines]]

## References

- [[Manifest reference]]
- [[CTL reference]]
- [[State reference]]
- [[Well-known requirements]]

## Tutorials

- [[Hub CTL on Windows]]

## Advanced topics

- [[FromStack]] composition
- [[Stack design]] best practices
- [[Backup]] and restore from snapshot
- [[Platform]] stack
- [[Encryption]] applied to state and elaborate files

[Hub CTL extensions]: https://github.com/arkadijs/hubctl-extensions
