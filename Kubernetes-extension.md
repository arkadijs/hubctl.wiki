`kubernetes` `configure` extension copies current or specified Kubecontext from Kubeconfig under `.hubctl/env/<domain>.kubeconfig` (mode `0600`) and records its location in `.env` as `HUB_KUBECONFIG`. An existing `.hub/env/` directory of an older stack is still used until it is renamed to `.hubctl/`.

```text
Kubernetes parameters:
  --kubeconfig            Path to the kubeconfig. If not specified then use kubectl's default
  --kubecontext           Name of Kubernetes context in Kubeconfig file
                          "_" reserved for "current context"
  --current-kubecontext   Use current kubecontext (this is the default)
```

The context is chosen with `--kubecontext` or the `kubernetes.context` stack parameter, otherwise the current context is used. The kubeconfig is looked up in this order: `HUB_KUBECONFIG` (from `.env`), `KUBECONFIG`, `~/.kube/config`, then the in-cluster service account. The copied context is renamed to the stack domain name (`HUB_DOMAIN_NAME`), which is how the [[Helm|Helm extension]] and [[Kustomize|Kustomize extension]] address the cluster (`--context=$HUB_DOMAIN_NAME`).

If no kubeconfig is found, `configure` only warns: this is fine when one of the stack components creates the cluster (see the `deploy.after` example in [[Configure]]).
