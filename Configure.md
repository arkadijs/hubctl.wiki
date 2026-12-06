`hubctl configure` reads `hub.yaml` `extensions` section and configures stack for deployment. It integrates with `hubctl stack deploy` to provide a simplified command-line experience around `hubctl deploy` (and `undeploy`).

`configure` works on the `.env` file created by `hubctl stack init` (run it first, in the stack directory; `configure` stops with an error if there is no `.env`). It is provided by [hubctl-extensions](https://github.com/arkadijs/hubctl-extensions) - install them with `hubctl extensions install`.

```yaml
extensions:
  include:
  - params.yaml
  configure:
  - aws
  - kubernetes
  - env
  deploy:
    after:
    - inventory-configmap
```

With the example above, [[aws|AWS extension]] extension will be called to make sure AWS cloud account is setup:

- S3 account specific bucket `<account number>.hubctl` exists or it will be created (an existing `<account number>.superhub.io` is reused);
- Route 53 hosted zone for the stack is created (when the stack has a `dns.domain` parameter).

[[kubernetes|Kubernetes extension]] extension will copy Kubeconfig under `.hubctl/env/<domain>.kubeconfig`.

[[env|Env extension]] extension will parse `params.yaml` to find `fromEnv:` parameters to prompt user for values.

The result will be saved into `.hubctl/env/<domain>.env` and a symlink `.env` pointing to the current active configuration will be created (or replaced).

`inventory-configmap` `deploy.after` hook saves essential information about the stack into `kube-system/hubctl` configmap for `hubctl show`.

```text
Usage:
  hubctl configure [-r requirement] [parameters]

Common parameters:
  -r  --requirement       Configure one requirement (can be repeated multiple times)
      --profile           Set specific executor
  -S  --silent            Suppress console outputs in favor of result codes
  -V  --verbose           Verbose outputs for debug purposes
  -h  --help              Print this message

Use: hubctl configure -r aws -r kubernetes   # configure specified requirements only
```

The stack definition files are taken from the `HUB_FILES` variable in `.env`, as set by `hubctl stack init -f <file>`. The `-f`/`--file` option of `configure` still works but is deprecated. `hubctl configure --help` also prints the parameters of the requirements listed in `extensions.configure` (for example the AWS parameters).

In case you have Kubernetes component such as [EKS](https://github.com/agilestacks/stack-k8s-eks) in your stack, then `extensions` section may look like the following:

```yaml
extensions:
  include:
  - params.yaml
  configure:
  - aws
  - env
  deploy:
    after:
    - kubernetes
    - inventory-configmap
```

`kubernetes` is moved under `deploy.after` hook to create `.hubctl/env/<domain>.kubeconfig` after stack is deployed.
