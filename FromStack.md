Stack developer has an option to compose stacks by including an existing stack into a new stack as a base, by specifying `fromStack: <filesystem directory>` under top-level `meta` in the manifest:

```yaml
meta:
    name: dev
    brief: Development version of infra
    fromStack: ../infra
```

Hub CTL `elaborate` resolves `fromStack` **relative to the directory of the manifest that contains it**, so the result does not depend on where `hubctl elaborate` is run from. An absolute path works too. Stacks written for older versions used paths relative to the current working directory; if the path is not found next to the manifest but exists relative to the current directory, it is still used, with a deprecation warning - fix the path.

The parent stack directory must contain `hub.yaml` and, optionally, `params.yaml` and `params-<ENV>.yaml` where `ENV` is a content of `ENV` OS environment variable. Only these two parameters files are picked up from the parent directory automatically; any other file (such as `fine-tuning.yaml`) is not. The parent stack's `hub.yaml` may in turn refer to a grandparent stack via `fromStack` declaration, and so on. `kind: application` manifests cannot use `fromStack`.

Components of a parent stack are rebased onto the parent stack directory, so their `dir` / `source` paths keep working.

`hub.yaml` manifests are merged by `hubctl elaborate` as follows:

1. `meta` is taken from the child stack (the last in the chain); `meta.annotations` are merged, child wins.
2. `components` are merged. A component that the child declares with the same name as a parent component replaces the parent's reference as a whole (`source`, `depends`, `hooks`, ...); the other fields are not combined.
3. Children `requires` are short-circuited to parent `provides`, `provides` and `requires` are merged.
4. `lifecycle.order` are appended. In case the child stack overrides a parent stack component (by name) then the final `lifecycle.order` of the stack could be modified - child's `order` may insert its components into the original order, see below.
5. `lifecycle.verbs`, `mandatory`, `optional` and `requires.optional` lists, and `readyConditions` are merged. `lifecycle.bare` is taken from the child if set.
6. `outputs` are merged, child wins on the same name. `platform.provides` are merged.

Parameters are merged in order as usual - `params.yaml` files are processed from left to right, child stack parameters are merged into parent parameters with child settings taking precedence over parent settings if both are supplied.

For example:

`k8s-aws` stack with

- hub.yaml
- params.yaml
- fine-tuning.yaml

`k8s-aws-with-monitoring` stack with `fromStack: ../k8s-aws` under directory `monitoring/`

- hub.yaml
- params.yaml
- params-prod.yaml
- params-dev.yaml

`dev-stack` stack with `fromStack: ../monitoring`

- hub.yaml
- params.yaml
- params-prod.yaml
- params-dev.yaml

After performing `elaborate`:

```shell
cd dev-stack
hubctl elaborate hub.yaml params.yaml params-$ENV.yaml
```

the result is a flat `hub.yaml.elaborate` that could be deployed with `deploy`. Parameters files merge order for `ENV=dev`:

1. k8s-aws/params.yaml
2. monitoring/params.yaml
3. monitoring/params-dev.yaml
4. dev-stack/params.yaml
5. dev-stack/params-dev.yaml

(`k8s-aws/fine-tuning.yaml` is not read; to use it list it on the `elaborate` command line of a stack that needs it.)

## Lifecycle order

The parent order comes first; the child order is merged around the components both stacks share (shared components act as anchors). For example, parent `[a, b, c]` and child `[x, b, y]` give `a x b c y`.

If there is a parent stack A and a child stack B, with corresponding orders - for stack A:

- eks
- traefik
- dex

and for stack B:

- cert-manager
- traefik
- tls-host-controller

then the final deployment order is:

- eks
- cert-manager
- traefik
- dex
- tls-host-controller

Ie. `traefik` is anchoring to the order position in the parent stack and inserts every component in the child order prior to the anchor. Everything else goes after. There could be multiple anchors. You must also repeat the anchor component (`traefik`) declaration under `components` in the child stack. This is a safety measure.

The shared components must appear in the child order in the same relative order as in the parent. If they do not, `elaborate` fails with an error naming the components.
