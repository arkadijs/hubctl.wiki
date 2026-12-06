`hubctl configure` reads `hub.yaml` `extensions` section and configures stack for deployment. It integrates with `hubctl stack deploy` to provide a simplified command-line experience around `hubctl deploy` (and `undeploy`).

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

- S3 account specific bucket `<account number>.superhub.io` exists or it will be created;
- Route 53 hosted zone for the stack is created.

[[kubernetes|Kubernetes extension]] extension will copy Kubeconfig under `.hubctl/env/<domain>.kubeconfig`.

[[env|Env extension]] extension will parse `params.yaml` to find `fromEnv:` parameters to prompt user for values.

The result will be saved into `.hubctl/env/<domain>.env` and a symlink `.env` pointing to the current active configuration will be created (or replaced).

`inventory-configmap` `deploy.after` hook saves essential information about the stack into `kube-system/hubctl` configmap for `hubctl show`.

```text
Usage:
  hubctl configure -f hub.yaml <parameters>

Common parameters:
  -f  --file              Path to stack definition file (can be repeated multiple times)
  -r  --requirement       Configure one requirement (can be repeated multiple times)
  -i  --init-dotenv FILE  Start with initial values from the .env FILE
  -s  --silent            Suppress console outputs in favor of result codes
  -V  --verbose           Verbose outputs for debug purposes
  -h  --help              Print this message

Use: hubctl configure -r aws -r kubernetes   # configure specified requirements only
```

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
