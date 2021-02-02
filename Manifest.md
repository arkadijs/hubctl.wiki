There are two types of manifest:

- `hub-component.yaml` is Component manifest defining component interface: input parameters, requirements and provides, templates location, and outputs;
- `hub.yaml` is Stack manifest to assemble components together, wire them, define deployment order, requirements, etc.

`hub.yaml.elaborate` is a Hub CLI assembled manifest which is self-sufficient (contains multiple YAML documents) - fully describing the stack.


## Component manifest


## Stack manifest

### Directory Hierarchy

`hub.yaml` is placed into top-most directory of the stack and `hub-components.yaml` into top-most directory of the component, for example:

```
Root of the Stack
  hub.yaml
  /etc
    ...
  /databases  ## stack specific setup
    hub-component.yaml
  /secrets
    hub-component.yaml
  /components  # reusable software
    /eks
    /nginxing
      hub-component.yaml
```

### Component source location

### Parameters ambiguity

#### Outputs

When more than a single instance of the same component is deployed in the stack - think two PostgreSQL databases, then there is an ambiguity because both components provides same outputs, ie. `endpoint` and `password`.

To bind input parameters of the `pgweb` to specific PostgreSQL, use `depends`:

```yaml
components:
- name: pg1:
  source: components/postgresql
- name: pg2:
  source: components/postgresql
- name: pgweb1:
  source: components/pgweb
  depends:
  - pg1
```

The outputs of `depends` are searched in turn, then the _global_ outputs pool.

#### Inputs

To set parameters for a specific component instance use `component`:

```yaml
parameters:
- name: component.postgresql
  component: pg1
  parameters:
```

The component `<name>` first looks for parameters that are qualified with `component: <name>`, then _global_ parameters space.


## Manifest composition

`hub.yaml.elaborate` manifest is composed by joining `hub.yaml` and `hub-component.yaml` files with [YAML] delimiter literal `---\n`. Thus the first document in the `hub.yaml.elaborate` is special.


## Requirements

Both stack and component may describe dependencies that must be satisfied - _requires_, before (fully parameterized) stack could be deployed. Some examples of requirements:

- Cloud kind: AWS, Azure, GCP;
- Kubernetes
- What other types of components (_provides_) must be already deployed in the environment or will be deployed with the stack.

This is a high-level check which is possible to perform by checking the environment and tools or short-circuiting in-stack requirements to _provides_.

For example:

```yaml
requires:
- aws
- kubernetes
- postgresql
```

## Provides

Stack and components declares _provides_ - a capability that is added to the stack and provided by it after deployment.

```yaml
provides:
- kubernetes
- tls-ingress
```

The requires and provides are arbitrary literals. It could be the name of a product installed or generic capability e.g. `ingress`.


## Components

Components are building blocks of a stack. There could be multiple instances of the same component in the stack.


## Parameters

Parameters declarations form a tree-like structure where leafs have values and nodes should have nested parameters:

```yaml
parameters:
- name: cloud
  brief: Cloud Parameters
  kind: user
  description: ...
  parameters:
  - name: kind
    value: aws                 # set to value provided by user
    default: gcp               # use default, if not provided
  - name: account
    fromEnv: CLOUD_ACCOUNT
  - name: regions
    value: [us-east-1, us-east-2]
- name: component
  parameters: [{name: kubernetes.worker.size, value: m5.large,}]
- name: deployment
  value: standalone
```

Native YAML syntax could be used to short-circuit nested declarations. The above is effectively flattened into list of parameters:

```
cloud.kind
cloud.account
cloud.regions
component.kubernetes.worker.size
deployment
```

The values are in most cases plain text / scalar type, yet we support arrays and maps - datatypes native to JSON and YAML.

### Parameter kind


## Outputs


## Parameters file

### Parameters from environment variables


## Lifecycle


## Well-known parameters


[YAML]: https://en.wikipedia.org/wiki/YAML
