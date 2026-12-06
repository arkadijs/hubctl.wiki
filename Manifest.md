There are three types of manifest file:

- `hub-component.yaml` for component
- `hub.yaml` for stack
- `params.yaml` (any name) for stack parameters overlays, `kind: parameters`

`hub.yaml.elaborate` is a Hub CTL assembled manifest which is self-sufficient (contains multiple YAML documents) - fully describing the stack. It is what `hubctl deploy` takes. The file is gzip-compressed by default; run `hubctl elaborate --compressed=false` to write plain YAML, or read it with `zcat hub.yaml.elaborate`.

See [[Manifest reference]] for details.

## Component manifest

[[Component manifest|Manifest reference#component-manifest]] defines component interface: input parameters, requirements and provides, available lifecycle verbs, templates location, and outputs.

## Stack manifest

[[Stack manifest|Manifest reference#stack-manifest]] binds components together. It enumerates components, defines deployment order, requirements, mapping of outputs and parameters, etc.

### Directory Hierarchy

`hub.yaml` is placed into top-most directory of the stack and `hub-component.yaml` into top-most directory of the component, for example:

```text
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

```yaml
components:
- name: external-dns
  source:
    dir: components/external-dns
    git:
      remote: 'https://github.com/agilestacks/components.git'
      ref: master
      subDir: edns
```

`external-dns` component sources are under `./components/external-dns/` directory. Optional `source.git` is to manage updates from upstream with [[Pull extension]].

### Component lifecycle hooks

Sometimes before or after a component deployment, SREs need to perform an action that extends the component and often is environment or context-specific. To achieve that component lifecycle hooks were introduced. This approach allows keeping components KISS and if-less. Please refer to the example below:

```yaml
components:
- name: external-dns
  hooks:
  - file: .hubctl/pre-deploy-hook
    brief: Some description of my hook
    error: ignore
    triggers:
    - pre-deploy
  - file: .hubctl/post-deploy-hook
    brief: Some description of my hook
    triggers:
    - post-deploy
  source:
    dir: components/external-dns
    git:
      remote: 'https://github.com/agilestacks/components.git'
      ref: master
      subDir: edns
```

There are 2 hooks in the example:

- File `pre-deploy-hook` from the `.hubctl` directory relative to the directory where the stack manifest file is located (`hub.yaml`) will be executed BEFORE `external-dns` component is deployed. `error: ignore` means that stack deployment will continue even if there is an error in the hook (it exits with non 0 exit code)
- File `post-deploy-hook` from the `.hubctl` directory relative to the directory where the stack manifest file is located (`hub.yaml`) will be executed AFTER `external-dns` component is deployed.

Additionally,

- `triggers` are `pre-<verb>` and `post-<verb>` names, where verb is `deploy` or `undeploy`. Hooks are not run for other verbs such as `backup`. With `hubctl deploy --dry` the verb is `deploy-test`, so the trigger is `pre-deploy-test`.
- Each trigger is a shell-style glob pattern, not a regular expression: `pre-*` matches `pre-deploy` and `pre-undeploy`, `*-deploy` matches `pre-deploy` and `post-deploy` but not `pre-undeploy`.
- All hooks matching a trigger will be executed, and hook order from the `hooks` list will be maintained.
- A relative `file` is looked up in: the component directory, the stack directory (where `hub.yaml` is), then `bin/`, `.hubctl/`, `.hubctl/bin/`, `.hub/` and `.hub/bin/` of the stack directory, then the Hub CTL extensions directories and `PATH`. An absolute path is used as is.
- The hook is a program or script with the executable bit set. It runs with the component directory as the working directory and gets the component parameters that have `env:` set, plus `HUB_COMPONENT`, `HUB_COMPONENT_DIR` and `HUB_BASE_DIR`.
- `error: ignore` also covers a hook file that cannot be found. A hook without the executable bit is always an error.

### Parameters ambiguity

#### Outputs

When more than a single instance of the same component is deployed in the stack - think two PostgreSQL databases, then there is an ambiguity because both components provide the same outputs, ie. `endpoint` and `password`.

By default a plain name such as `${endpoint}` resolves to the output of the latest component that was deployed before the consumer (a later component in `lifecycle.order` overrides an earlier one). To bind input parameters of the `pgweb1` to specific PostgreSQL, use `depends`:

```yaml
components:
- name: pg1
  source:
    dir: components/postgresql
- name: pg2
  source:
    dir: components/postgresql
- name: pgweb1
  source:
    dir: components/pgweb
  depends:
  - pg1
```

The outputs of `depends` are searched in turn (the first listed component wins), then the outputs of all other components deployed earlier in the stack - the _global_ outputs pool. Components that provide a capability the consumer `requires` rank above the plain deployment order.

To address one component explicitly, qualify the name with the component: `${pg2:endpoint}`. A qualified reference is always exact and ignores `depends`.

#### Inputs

To set parameters for a specific component instance use `component`:

```yaml
parameters:
- name: component.postgresql.size
  component: pg1
  value: db.m5.large
- name: component.postgresql.size
  value: db.t3.small
```

The component `<name>` first looks for parameters that are qualified with `component: <name>`, then _global_ parameters space. Here `pg1` gets `db.m5.large` and any other component that uses `component.postgresql.size` gets `db.t3.small`. State files and `hubctl state param` write the qualified parameter as `component.postgresql.size|pg1`.

## Manifest composition

`hub.yaml.elaborate` manifest is composed by joining the stack manifest - with parameters from `params.yaml` files merged in and, if `fromStack` is used, the parent stacks merged - and the `hub-component.yaml` files of all components with [YAML] delimiter literal `---\n`. Thus the first document in the `hub.yaml.elaborate` is special: it is the stack. See [[FromStack]] for composing stacks.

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

See [[Well-known requirements|Well-known-requirements]] for the requirements Hub CTL checks on its own, and [[Lifecycle]] for optional requirements.

## Provides

Stack and components declare _provides_ - a capability that is added to the stack and provided by it after deployment.

```yaml
provides:
- kubernetes
- tls-ingress
```

The requires and provides are arbitrary literals. It could be the name of a product installed or generic capability e.g. `ingress`.

## Components

Components are building blocks of a stack. There could be multiple instances of the same component in the stack:

```yaml
components:
- name: backend-ecr
  source:
    dir: components/ecr
    git:
      remote: 'https://github.com/agilestacks/components.git'
      ref: master
      subDir: ecr
- name: frontend-ecr
  source:
    dir: components/ecr
```

## Parameters

Parameters declarations form a tree-like structure where leafs have values and nodes should have nested parameters:

```yaml
parameters:
- name: cloud
  brief: Cloud Parameters
  kind: user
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

```text
cloud.kind
cloud.account
cloud.regions
component.kubernetes.worker.size
deployment
```

Nested parameters inherit `kind`, `empty` and `component` from the parent unless they set their own.

The values are in most cases plain text / scalar type, yet we support arrays and maps - datatypes native to JSON and YAML. When a parameter with `env:` is exported to a component process, arrays and maps are JSON-encoded.

### Parameter kind

`kind` is one of:

- `user` - high-level user-provided parameters - the facts user do care about: which cloud and cloud account to use, what region to deploy to, etc. When no `value` is set Hub CTL looks for it in this order: `fromEnv` (`-e NAME=value` overrides first, then the OS environment), `fromFile`, an interactive question (only if stdin is a terminal and `empty: allow` is not set; press Enter to accept the default), the `default`, and finally `empty: allow` which assigns an empty string. If none of them produces a value `deploy` fails. `default:` is used by `user` parameters only; on other kinds it is ignored with a warning.
- `tech` - the implicit kind of everything else: lower-level technical parameters, which Hub CTL must derive from other places, such as backend service endpoint which may come from another stack or from component output.
- `link` - a stack level parameter whose `value` is expanded later, when a component uses it, so it can refer to outputs of components deployed earlier. See [[Mapping|Manifest reference#mapping]].

`elaborate` marks parameters that have `fromEnv` or `fromFile` as `kind: user`. In a `hub-component.yaml` only `kind: user` parameters are propagated to the stack level; the others are scoped to the component.

### Parameters file

Stack parameters should be placed in `params.yaml` file - separately from `hub.yaml`. It is possible to merge them though. There could be any number of parameters files:

```yaml
version: 1
kind: parameters
parameters:
- name: cloud.region
  value: us-east-2
```

```shell
hubctl elaborate hub.yaml params.yaml params-prod.yaml
```

Files are processed from left to right; a value in a later file overrides the earlier ones. A parameters file may also declare `outputs:`, which are added to the stack outputs.

### Parameter from environment variable

Parameters that are environment specific and managed with [`.envrc`](https://direnv.net) or [`.env`](https://pypi.org/project/python-dotenv/) could be captured from OS environment by `fromEnv: AWS_REGION`. The variable can also be supplied on the command line: `hubctl deploy -e AWS_REGION=us-east-2`.

### Parameter from file

Parameter value could be read from file `fromFile: config/stage/password`. The file content is used as is, including a trailing newline. `fromFile: $PASSWORD_FILE` takes the file name from the environment variable (or `-e PASSWORD_FILE=...`).

### Built-in parameters

Hub CTL provides a few parameters that can be used in `${}` expressions:

- `hub.componentName` - the name of the component being processed (`pg1` in `components: [{name: pg1}]`); exported to the component as `COMPONENT_NAME` and `HUB_COMPONENT`.
- `hub.stackName` - the stack name: from the state file, else `$HUB_STACK_NAME`, else derived from `meta.name`; exported as `STACK_NAME`.
- `hub.deploymentId` - a random UUID created by the first deploy and kept in the state file; exported as `DEPLOYMENT_ID`.
- `hub.provides` - space-separated list of the capabilities provided so far; exported as `HUB_PROVIDES`.

## Outputs

Outputs are scalar or structured values produced by component or stack.

```yaml
outputs:
- name: cloud.availabilityZones
- name: dns.domain
  value: ${dns.name}.${dns.baseDomain}
```

Without `value` an output takes the value of the parameter (component) or of the output or parameter (stack) of the same name. A component captures its outputs from what the `deploy` implementation prints in the `Outputs:` block, see [[Lifecycle|Lifecycle#outputs]]. With `hubctl deploy --git-outputs` (the default) Hub CTL also produces `hub.components.<component-name>.git.*` outputs.

### Securing outputs

Output could be a secret that should not be leaked to deployment log. Such outputs could be captured with `hubctl util otp` one-time pad ([[CTL reference|CTL-reference#hubctl-util-otp]]) or read from a file: a raw output value `file://path` (relative to the component directory) is replaced by the content of the file. Mark such an output `kind: secret`.

## Lifecycle

Standard verbs are: deploy, undeploy. Additional verbs could be: backup, connect, etc. Verbs are delegated to implementations in the component source code. There is additional support for Terraform, Make, and Helm in [[Deployment extensions]].

```yaml
lifecycle:
  verbs:
  - deploy
  - undeploy
  order:
  - postgresql
  - api
  - nginx-api
  - nginx-frontend
  readyConditions:
  - dns: ${dns.domain}
    url: https://${dns.domain}/api/v1/
    waitSeconds: 600
```

`readyConditions` specify additional checks that must complete successfully for the deployment to succeed:

- `dns` waits for the name to resolve to an address (other than `127.0.0.1`);
- `url` waits for an HTTP or HTTPS `GET` to answer with a status below 500 (redirects are not followed);
- the check is repeated every 10 seconds for up to `waitSeconds` (default 1200); `pauseSeconds` sleeps before the first attempt.

Conditions in `hub.yaml` run after all components are deployed; conditions in `hub-component.yaml` run right after that component. A failed condition fails the deployment, except for an optional component where it is only a warning.

## Where parameter defaults live

Hub CTL ships no built-in parameter defaults (the former `hub-well-known-parameters.yaml` was removed; it never applied anything). Declare `brief`, `description`, `kind` and defaults where they are visible:

- the stack manifest (`hub.yaml`): `value:` for a fixed value, `default:` (with `kind: user`) for one the user can override or is asked for;
- component manifests (`hub-component.yaml`): `value:`; a `default:` there only produces a warning;
- a shared parent stack via `fromStack`, to keep organization-wide defaults (cloud kind, region, base domain) in one place;
- `params.yaml` overlays, `-e NAME=value` and `fromEnv:` for per-environment values.

```yaml
parameters:
- name: cloud.kind
  brief: Cloud kind
  kind: user
  default: aws
- name: cloud.region
  brief: Cloud region
  kind: user
  default: us-east-2
```

[YAML]: https://en.wikipedia.org/wiki/YAML
