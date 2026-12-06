`kubernetes` `configure` extension copies current or specified Kubecontext from Kubeconfig under `.hubctl/env/<domain>.kubeconfig`.

```text
Kubernetes parameters:
  --kubeconfig            Path to the kubeconfig. If not specified then use kubectl's default
  --kubecontext           Name of Kubernetes context in Kubeconfig file
                          "_" reserved for "current context"
  --current-kubecontext   Use current kubecontext (this is the default)
```
