Hub CTL performs lifecycle operations such as `deploy`, `undeploy`, `backup` on stack components by calling implementation provided by the component in a sequence defined in stack manifest. Stack deployment starts with parameters supplied by user. Each component declares required parameters and may produce some outputs. In turn, outputs become parameters for subsequent components.

We highly recommend for both deploy and undeploy to be idempotent operation.

## Elaborate

Execution of lifecycle operation requires _elaborate_-d manifest `hub.yaml.elaborate` which is an assembly of `hub.yaml` stack and `hub-component.yaml` components manifests with some transformation applied to parameters, usually declared in `params*.yaml`. See [[Manifest]] and [[Manifest reference]] for details.

```shell
hubctl elaborate hub.yaml params.yaml -o hub.yaml.elaborate
```

## Deploy

After `hub.yaml.elaborate` is created:

```shell
hubctl deploy hub.yaml.elaborate -e NAME=stage
```

Components will be deployed in sequence: templates are formatted, OS environment variables are exported, component implementation is called, outputs are parsed and stored into state, state file is persisted; then next component is processed until `order` is exhausted. On error Hub CTL will stop, until forced with `-f / --force`. With `-d / --debug` it will additionally show parameters values and outputs captured; values of secret-looking names (`password`, `token`, `key`, `cert`, `secret`, ...) stay masked unless `--trace` is given. `-y / --dry` invokes the `deploy-test` verb instead of `deploy`.

### Deploying part of a stack

Use `-c` (components), `-o` (offset) and `-l` (limit) to deploy a part of the stack:

```shell
hubctl deploy hub.yaml.elaborate -s hub.yaml.state -c db,app     # listed components only
hubctl deploy hub.yaml.elaborate -s hub.yaml.state -c db...app   # ranges: a...c, ...b, a...
hubctl deploy hub.yaml.elaborate -s hub.yaml.state -o db -l app  # from db to app, inclusive
```

`-c` alone selects the listed components; `-o` / `-l` alone select a window from the offset (default: first component) to the limit (default: last component), both inclusive. When combined, the selections are joined (a union), and it is an error to name a `-c` component that already lies inside the `-o` / `-l` window. Undeploy takes the same flags. Components that are not selected keep their recorded outputs in the state file; the outputs of components upstream of a selected one are replayed to it, see [[State reference|State-reference]].

Implementation search precedence:

1. Makefile with a `deploy:` target (runs `make deploy`)
2. One of `deploy`, `bin/deploy`, `_deploy`, `deploy.sh`, `bin/deploy.sh`, `_deploy.sh`
3. Helm is triggered by presence of any of `values.yaml`, `values.yaml.template`, `values.yaml.gotemplate`
4. Kustomize by `kustomization.yaml`, `kustomization.yaml.template`, `kustomization.yaml.gotemplate`
5. Skaffold by `skaffold.yaml`, `skaffold.yaml.template`, `skaffold.yaml.gotemplate` (runs `skaffold run` for `deploy` and `skaffold delete` for `undeploy`)
6. Terraform by `*.tf` or `*.tf.*`
7. Azure Resource Manager templates, when the component `requires: arm`

The same lookup applies to every verb (`undeploy`, `backup`, ...) with the verb name in place of `deploy`. Scripts must have the executable bit set (hubctl warns when it is missing). Helm, Kustomize, Terraform and ARM are driven by Hub CTL [[Deployment extensions]], which must be installed (`hubctl extensions install`); `make`, scripts and `skaffold` are called directly. If nothing is found the component fails, unless it declares `lifecycle.bare: allow` (see below).

### Outputs

Output capture is historically tailored to the Terraform output format, but anything including `echo` will do. Hub CTL scans the implementation's stdout for an `Outputs:` line followed by `name = value` lines up to the first empty line:

```text
Outputs:
vpc = vpc-123456
role_arn = arn:aws:iam:...
secrets = <one-time pad gibberish>
<empty line>
```

Multiple `Outputs:` blocks are supported. These are _raw outputs_ (`hubctl explain --raw-outputs` shows them). A raw output becomes a component output - visible to downstream components and in the state - only when the component manifest declares it:

```yaml
outputs:
- name: vpc.id           # the captured output name, as seen by other components
  fromTfVar: vpc         # the raw output to take the value from
- name: ca.cert
  fromTfVar: ca/base64   # optional encodings: base64 (decode), json (parse into a structure)
```

A raw output value of the form `file://path` is replaced by the content of the file (a relative path is resolved against the component directory). Outputs without `fromTfVar` are calculated from a `value:` expression instead. The reserved raw output names `secrets` (a one-time-pad protected chunk of extra `name = value` lines for secret values) and `provides` (dynamic provides, see below) are consumed by Hub CTL itself.

### Requires

Before component implementation is invoked, Hub CTL verifies that each requirement declared in `requires` is either provided by external means - by the environment or [[platform|Platform]] stack, or is short-circuited to in-stack `provides` of component prior in the sequence.

#### Kubernetes

Kubernetes requirement has as special meaning to Hub CTL. When `requires: kubernetes` is encountered, Hub CTL will check if `${dns.domain}` Kubeconfig context exists. If not, then Hub CTL will create one by using `dns.domain`, `kubernetes.api.*` stack parameters or component outputs.

### Provides

Hub CTL parameter `hub.provides` and `HUB_PROVIDES` env var exports a space-separated list of currently known provides to the component.

Component may declare `provides` in `hub-component.yaml`. Additionally, _dynamic provides_ could be sent as the reserved `provides` raw output - a **comma**-separated list (a space-separated value would be taken as one capability name):

```text
Outputs:
provides = tls-ingress,daemonset-ingress
<empty line>
```

`HUB_PROVIDES` lists the currently known provides sorted and separated by spaces.

### Bare lifecycle

If the component manifest sets `lifecycle.bare: allow` (the only accepted value) then a missing `deploy` / `undeploy` implementation is not an error. This is to produce synthetic outputs.

### State

Component state `deployed`, `undeployed` or `error` is written into the [[state|State-reference]] file. If component error-ed then log is also saved. A stack that was not completely deployed is `incomplete`. State file can be examined with `hubctl explain` (`-l / --op-log` shows the operations log only, `-r / --raw-outputs` the raw outputs, `-c <component>` a single component).

### Invoke

`hubctl invoke` could be used to call component verbs other than `deploy`, `undeploy`, and `backup`. For example:

```shell
hubctl invoke vault unseal
hubctl invoke vault connect
```

The implementation for `unseal` will be searched and invoked; templates are processed and OS environment variables are set according to component manifest.

### Conditional deployment

When component declares `requires` - a list of capabilities that must be provided by prior components, platform stack, or environment - it became a list of hard requirements that must be satisfied before component (deploy) implementation is invoked. Failure to satisfy any requirement is hard error.

Component provides capabilities by declaring them in component's manifest `provides` list. Additionally, dynamic capabilities are collected from the `provides` raw output of `deploy` (see [Provides](#provides) above).

An aggregation of component's _provides_ became (platform) stack provides.

A list of well known `requires` are built into Hub CTL. Such requirements could be sourced from environment, such as `aws` (a working AWS CLI). These requirements cannot be tuned.

### Optional and Mandatory

A component might be declared _optional_ on stack level

```yaml
lifecycle:
  optional:
  - s3-bucket
```

Failure to deploy optional component is soft error. By default, all components are mandatory. Those declared `optional` became optional. If `mandatory` components are specified, then everything else is optional.

```yaml
lifecycle:
  mandatory:
  - kubernetes
  - tiller
  - traefik
```

### Optional requirements

A requirement could be softened by tuning it via `lifecycle` in **stack** manifest:

```yaml
lifecycle:
  requires:
    optional:
    - vault
    - cdn:control-plane
    - component.ingress.ssl.enabled:acm

```

`vault` and `cdn` are capabilities, `control-plane` and `acm` are component names. `vault` requirement is relaxed for all components, while `cdn` just for `control-plane`. Requirement became _optional_. `acm` is deployed only if ingress parameter `component.ingress.ssl.enabled` requests TLS-enabled stack (evaluates to truth-y value, ie. everything else besides `false`, `""` empty string, `0`, `(unknown)`).

When an optional requirement cannot be satisfied for a particular component, the component deployment (or undeployment) implementation is not invoked.

Requirements tuning of Base stack will be merged with tuning of derived stack. The following rules are used:

- `requirement` supersedes all prior `requirement:component` - making requirement optional for everyone;
- `requirement:component` supersedes prior `requirement` - making requirement optional for `component`. There could be multiple declarations for different components;
- `:` erase all prior tuning;
- `requirement:` erase all prior tuning for `requirement`;
- `:component` erase all prior tuning for `component`;
- otherwise, the entry is appended.

## Undeploy

Undeploy is very similar to deploy, except outputs are not captured and only component status - `undeployed` or `error` +log is written into state.

## Backup

Components that export `backup` verb are subject for `hubctl backup` processing. See [[Backup]].

## Parameters evolution

Below is detailed explanation how parameters and outputs are processed within Hub CTL.

### Elaborate

During `elaborate` Hub CTL creates a final manifest assembly that consists of:

- a leading document constructed from `hub.yaml`, `params*.yaml`, `fromStack` YAML-s, adding parameters marked `kind: user` in `*/hub-component.yaml`;
- all component's `hub-component.yaml` with the component name (`meta.name`) changed to match `hub.yaml` specified name.

Let's take Agile Stack's infra Dev stack as an example. The stack is built from:

- `agilestacks/hub.yaml` - core infra;
- `agilestacks/params.yaml` - parameters for the infra;
- `dev/hub.yaml` - uses `fromStack: agilestacks` and adds some components: prometheus, etc.;
- `dev/params.yaml` - parameters for additional components;
- `dev/params-dev.yaml` - additional Dev stack parameters.

Separation between `hub.yaml` and `params*.yaml` is a convenience.

The files will be parsed and parameters will be arranged by `hubctl elaborate` in following order:

1. `hub-component.yaml` of all `agilestacks` components, in order of `components:`
2. `hub-component.yaml` of all `dev` components
3. `agilestacks/hub.yaml`
4. `agilestacks/params.yaml`
5. `dev/hub.yaml`
6. `dev/params.yaml`
7. `dev/params-dev.yaml`

`hub-component.yaml` `kind: user` parameters (1) are brought to the top level - first document of `hub.yaml.elaborate` with a `component` qualifier.

Parameters from (1), (2) to (7) are [merged](https://github.com/arkadijs/hubctl/blob/main/cmd/hubctl/compose/elaborate.go) in the order specified:

1. `kind: user` takes priority over `kind: tech`.
2. `value`, `default`, `fromEnv`, `env`, and `brief` are overwritten.
3.  In case top-level parameter - ie. from `hub.yaml` or `params*.yaml` has no `component` qualifier, then `elaborate` **additionally** checks for all previously encountered parameters of the same name **with** a qualifier, then do merge into those. This is the reason for the following in `hub.yaml.elaborate`:

```yaml
- name: component.auth-service.authApiSecret
  kind: user
  fromEnv: AUTH_API_SECRET
- name: component.auth-service.authApiSecret
  component: auth-service
  kind: user
  fromEnv: AUTH_API_SECRET
```

### Deploy

During `deploy` following things happens:

1. Top-level parameters are [locked](https://github.com/arkadijs/hubctl/blob/main/cmd/hubctl/parameters/eval.go):
  - `kind: user` parameters with no values are fetched from `fromEnv` (if any) or asked on the terminal (if stdin is a TTY);
  - `default` values are substituted;
  - expression evaluations are performed;
  - cycles of any length become errors that print the path, for example `cycle a -> b -> c -> a`;
  - empty parameters become errors until suppressed with `empty: allow`;
  - all errors and warnings are collected and reported.
2. If there is a state file, then stack parameters from state are loaded and [merged](https://github.com/arkadijs/hubctl/blob/main/cmd/hubctl/state/merge.go) into the top-level parameters: a parameter that is empty now takes the state value, a parameter with a different non-empty value keeps its current value (both with a warning), and a state parameter that the manifests do not declare at all is added as is. `--prune-state-parameters` skips those undeclared state parameters (except `hub.*`), `--reset-parameters name,name|component,prefix*` ignores the listed ones; to clean up state permanently see `hubctl state param` in [[State reference|State-reference]].
3. The _locked_ set of top-level parameters are never changed after this step.

Top-level parameters can reference each other via expressions.

On each component deploy:

1. Parameters are [expanded](https://github.com/arkadijs/hubctl/blob/main/cmd/hubctl/parameters/eval.go):
  - parameters with no values are [searched](https://github.com/arkadijs/hubctl/blob/main/cmd/hubctl/parameters/eval.go) in the top-level scope taking in account `component` and `depends` qualifiers;
  - expression evaluations are performed;
  - unknown empty parameters (without `value:` expression) become errors until suppressed with `empty: allow` at which point their value assigned to empty string.
2. Component parameters are never sent to top-level scope, but they are written into state file for informational purposes.
3. `env:` variables are set, then merged on top of OS environ to create process environment for component invocation.
4. Outputs are collected and put onto global _outputs_ scope - with a qualifier - of the component producing the output `${component:parameter}`. So that when _parameters_ qualifiers are processed, the `name|qualifier` is searched first and then just plain `name`. Outputs and parameters are processed independently although they looks very similar to the user. Outputs have higher precedence.

Component-level parameters may reference each other in expressions, top to bottom.

Set parameter `value: " "` or `empty: allow` to make empty parameter on `hub-component.yaml` level. During template processing and OS environment setup spaces are trimmed, effectively creating an empty substitution.

Capturing empty parameter from top-level scope does not require `empty: allow` on component level. But it might be useful to proceed with deployment when _optional_ upstream component failed thus no outputs were produced.

#### Values from state

In step (2) above, empty stack parameters are replaced with values from state, if any, and stack parameters known only to the state are kept. This is done for two reasons:

1. In a collaborative environment, my peers may have already introduced a change into stack state - added a new stack-level parameter, for example, but this change is either (a) not yet completely communicated via version control (Git), or (b) I have no known value to set `fromEnv` variable to. Yet I'd like to make changes (deploy or undeploy a component) that are not related to the change introduced. Thus loading a missing value to proceed is useful in such workflow.
2. Due to technical errors on my workstation, such as incomplete environment setup, out-of-date source code, etc., I may perform a destructive operation without any indication - by re-deploying a component with optional parameter unset or defaulted to incorrect value.

In case the previously set value must be erased, Hub CTL requires this to be specified explicitly by setting stack-level parameter to `<space>`:

```yaml
- name: component.dex.passwordDb.email
  value: ' '
```

This is consistent with apply semantic in Terraform and kubectl for scalar attributes.
