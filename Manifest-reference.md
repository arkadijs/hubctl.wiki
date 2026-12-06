On top level stack manifest contains following sections:

- meta: name, brief
- components references: what and where are the components
- requires and provides
- lifecycle: verbs, optional and mandatory components, ready conditions
- parameters: stack inputs, mappings
- stack outputs

Component manifest:

- meta: name, description, version, etc.
- requires and provides
- lifecycle: verbs, fine-tuning for Hub CTL
- parameters: inputs, defaults, mapping to OS environment
- component outputs
- templates: where are the templates

Hub CTL `elaborate` verifies manifests according to the [schema](https://github.com/arkadijs/hubctl/blob/main/cmd/hubctl/manifest/manifest.schema.json). A schema violation (for example a misspelled field) is reported as a warning and `elaborate` carries on.

For high-level introduction see [[Manifest]].


## Stack manifest

`hub.yaml` is a canonical name for stack manifest.

### Meta

```yaml
version: 1
kind: stack
meta:
  name: happy-meal
  title: Happy Meal
  brief: Kubernetes with monitoring and DevOps tools
  description: >
    ...
  fromStack: ../../stacks/base-stack
```

`fromStack` is the parent stack directory, relative to the directory of this manifest. See [[FromStack]].

### Component references

```yaml
components:
- name: storage-class
  source:
    dir: components/storage-class
    git:  # optional, to maintain `dir` as subtree of the Git repo with `hubctl pull`
      remote: 'https://github.com/agilestacks/components.git'
      ref: master
      subDir: storage-class
  depends:  # optional, search order to match parameters to outputs
  - kubernetes
```

### Component lifecycle hooks

```yaml
components:
- name: external-dns
  hooks:
  - file: .hubctl/pre-deploy-hook
    brief: Some description of my hook
    error: ignore  # keep going if the hook fails
    triggers:      # shell globs matched against `pre-<verb>` and `post-<verb>`
    - pre-deploy
  - file: .hubctl/post-deploy-hook
    brief: Some description of my hook
    triggers:
    - post-deploy
  source:
    dir: components/external-dns
```

`file` and `triggers` are required. See [[Manifest|Manifest#component-lifecycle-hooks]] for where hook files are looked up, how triggers are matched and what environment a hook gets.

### Requires and provides

```yaml
requires:
- aws

provides:
- devops
```

#### Platform

This may appear in `hub.yaml.elaborate` after `elaborate` is called with `--state` (to obtain platform stack outputs and provides) or `--platform-provides`. Remember, `.elaborate` file is self-contained, thus besides mapping platform's outputs to stack parameters, `requires` must be satisfied too - from the platform `provides`. See [[Platform]].

```yaml
platform:
  provides:
  - kubernetes
```

### Lifecycle

```yaml
lifecycle:
  verbs:
  - deploy
  - undeploy
  order:
  - kubernetes
  - traefik
  - kube-dashboard
  # by default every component is mandatory until `mandatory` block exist,
  #     then everything else is optional
  # so use either `mandatory` or `optional`
  mandatory:
  - kubernetes
  optional:
  - kube-dashboard
  requires:
    optional:  # see Lifecycle > Deploy > Optional requirements
    - vault
  readyConditions:
  - dns: api.${dns.domain}              # resolves to an address
    url:  https://api.${dns.domain}/v1  # answers with an HTTP status below 500
    waitSeconds: 600  # how long to wait for the condition, default 1200
    pauseSeconds: 0   # pause before starting poll loop
```

See [[Lifecycle]] for optional requirements and mandatory / optional components, and [[Manifest|Manifest#lifecycle]] for ready conditions.

### Parameters

```yaml
parameters:
- name: cloud.region
  brief: Cloud region
  value: us-east-2
  # parameter value might be set separately for each component
  component: external-dns
  kind: user    # user, tech (the default) or link. For `user`, if value is not set then
                # it is taken from fromEnv, fromFile, asked interactively (stdin is a TTY), or default
  default: aws  # `kind: user` only: used if user parameter value is not provided
  empty: allow  # if value is not set then it is not an error, empty string is assigned
  fromEnv: AWS_REGION  # capture user parameter value from OS environment
  # read from file
  fromFile: config/secret

# a special case to read file pointed by OS env var `ENV` or `hubctl deploy -e ENV=...`
# this is not an expression, only $ as first character triggers redirection
- name: secret
  fromFile: $ENV

# final name is `cloud.kind` and the kind is `user`
- name: cloud
  kind: user
  parameters:
  - name: kind
    value: aws
```

For convenience, `parameters` could be nested so that parent `name` is prepended and attributes such as `empty: allow`, `kind: user` and `component` are inherited. `elaborate` will annotate `fromEnv` and `fromFile` parameters with `kind: user`.

`value` supports substitution expressions such as `${cloud.region}` or `1 ${var2} 3 ${var4}` and `#{}` [CEL expressions], see Component manifest > Parameters below. Parameters that are listed in the [[Manifest]] page under _Built-in parameters_ (`hub.stackName`, ...) can be used too.

#### Mapping

Some parameters cannot be resolved at beginning of the deployment. To map output to a different name use `kind: link` parameter. The interpretation of `value` will be deferred until parameter is used:

```yaml
- name: component.backend.image
  value: ${backend-ecr:component.ecr.image}
  kind: link
```

`backend-ecr` is a component deployed prior to `backend`. There are several ECRs thus output is fully qualified. `kind: link` is supported at stack level only.

### Stack outputs

```yaml
outputs:
- name: component.ingress.fqdn
  brief: Ingress FQDN
  description: >
    ...
  value: ${component.ingress.fqdn}  # optional, defaults to `${name}`
  kind: secret/token  # optional, secret/<kind> is the only supported variation
# or from a specific component
- name: kubernetes:dns.domain
```

A stack output named `<component>:<output>` is taken from that component's output; a `value` set on it is ignored with a warning. Otherwise `value` is expanded from the outputs, then the stack parameters. `#{}` CEL expressions and `${}` that refer to a value that itself needs expansion are not supported in stack outputs.

### Extensions

This section is used by [Hub CTL extensions]. Hub CTL will verify the structure of this block but will ignore it.

```yaml
extensions:
  include:
  - params.yaml
  - params/env.yaml
  configure:
  - aws
  - kubernetes
  deploy:
    before:
    after:
    - inventory-configmap
  undeploy:
    before:
    after:
```

## Component manifest

`hub-component.yaml` is a canonical name for component manifest.

### Meta

```yaml
version: 1
kind: component
meta:
  name: dex
  title: Dex
  brief: Dex OIDC and OAuth2 provider
  description: >
    ...
  category: Edge Proxy
  version: 2.26.0
  maturity: ga  # beta alpha
  license: Apache 2.0
```

### Requires and provides

```yaml
requires:
- kubernetes

provides:
- ingress
```

### Lifecycle

```yaml
lifecycle:
  verbs:  # add custom verbs for `hubctl invoke`
  - deploy
  - undeploy
  bare: allow  # set to allow components without deploy or undeploy implementation
               # useful for creating synthetic outputs
  readyConditions:
  - dns: api.${dns.domain}              # resolves to an address
    url:  https://api.${dns.domain}/v1  # answers with an HTTP status below 500
    waitSeconds: 600  # how long to wait for the condition, default 1200
    pauseSeconds: 0   # pause before starting poll loop
  options:
    random:
      bytes: 128  # size of the one-time pad (HUB_RANDOM) for `hubctl util otp`, default 128
```

`allow` is the only accepted value of `bare`. For one-time pad see _Securing outputs_ in [[Manifest|Manifest#securing-outputs]].

### Parameters

```yaml
parameters:
- name: cloud.region
  brief: Cloud region
  value: us-east-2  # default value to use if not passed from stack level parameter
  empty: allow      # if value is not set then it is not an error, empty string is assigned
  env: AWS_REGION   # export the value to the component process environment
```

Component parameters are scoped to the component. Only `kind: user` parameters are propagated to the stack level. Use `value:` for defaults in a component manifest; `default:` only applies to `kind: user` and produces a warning elsewhere.

#### CEL expressions

Parameter `value` supports [CEL] expressions enclosed in `#{}` such as `Cloud region is ${cloud.region} and number of availability zones is #{len(cloud.availabilityZones)}`. The result of an expression is substituted as text.

CEL has some unexpected results for corner cases, use `hubctl cel` to debug.

### Component outputs

```yaml
outputs:
- name: component.ingress.fqdn
  brief: Ingress FQDN
  value: ${dns.name}.${dns.baseDomain}
  fromTfVar: fqdn  # either `value` or `fromTfVar`; without both, the component parameter of the same `name`
  kind: secret/token  # optional, secret/<kind> is the only supported variation
```

`value` is expanded from the component's own parameters (`${}` and `#{}` CEL). `fromTfVar` names a key printed by the component implementation in the `Outputs:` block, see [[Lifecycle|Lifecycle#outputs]]. The key may carry decoders: `fromTfVar: config/base64/json` base64-decodes the raw value and then parses it as JSON into a structured value. A raw value of `file://path` is replaced with the content of the file (a relative path is relative to the component directory).

`brief` and `kind` will be propagated to stack level outputs if `component:output` syntax is used on `hub.yaml` level.

### Templates

```yaml
templates:
  kind: curly  # mustache go
  directories:
  - config
  files:
  - "*.template"
  extra:
  - kind: mustache
    files:
    - terraform/*.tf.template
  - kind: go
    files:
    - helm/values*.yaml.gotemplate
```

See [[Templating]].

[Hub CTL extensions]: https://github.com/arkadijs/hubctl-extensions
[CEL]: https://github.com/google/cel-go
