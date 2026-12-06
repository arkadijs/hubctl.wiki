### Component

A piece of software such as a microservice, database setup, Helm chart, Terraform scripts, etc. together with a `hub-component.yaml` manifest.

### Stack

A set of components bound by `hub.yaml` manifest.

### Stack instance

Stack that is deployed.

### Parameter

A scalar or structured value with a name, e.g. `kubernetes.api.endpoint` supplied by user or derived from an output.

### Output

A scalar or structured value with a name, e.g. `component.ingress.fqdn` produced by component.

### Requirement

Arbitrary string literal, e.g. `tls-ingress` to describe capability provided by component or required by component.

### Verb

A lifecycle operation that a component implements: `deploy`, `undeploy`, or a custom one run with `hubctl invoke`. See [[Component]].

### Hook

A script that runs before or after a lifecycle verb of a component, configured in the stack manifest. See [[Manifest|Manifest#component-lifecycle-hooks]].

### Elaborated manifest

`hub.yaml.elaborate`: the stack and all its component manifests, parameter files and parent stacks (`fromStack`) joined into one self-contained file by `hubctl elaborate`. This is what `deploy` takes.

### State file

`hub.yaml.state`: a file recording the parameters, outputs, `provides` and the operations history of a deployed stack instance. See [[State reference|State-reference]].

### Platform

A stack which `outputs` and `provides` could be used to parameterize another stack(s). For example, a full-featured Kubernetes stack provides Kubernetes API and a number of infrastructure components, such as External DNS, Cert-manager, etc.
