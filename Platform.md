Platform stack `outputs` and `provides` could be used to parameterize another stack. For example, a full-featured Kubernetes stack provides Kubernetes API and a number of infrastructure components, such as External DNS, Cert-manager, etc.

The integration point is `elaborate`:

```shell
hubctl elaborate hub.yaml -o hub.yaml.elaborate -s platform.yaml.state
```

`platform.yaml.state` is the [[state file|State-reference]] of the deployed platform stack. When it is given, `elaborate`:

- **Fills unset parameters.** A stack parameter that has no value gets the value of the platform stack output of the same name (for an output named `component:name` - the `name` part). Stack parameters recorded in the platform state, such as `dns.domain`, are used as well unless `--state-stack-parameters=false` is given, in which case only the stack outputs are used. Parameters named `hub.*` are never filled. Values that are already set are kept. If the parameter is bound to the environment with `fromEnv`, the platform value becomes the parameter `default` instead - the environment variable still wins, and `elaborate` warns if it overwrites a different default.
- **Fills Kubernetes access.** If the stack requires `kubernetes` (or `kubectl`), parameters such as `kubernetes.api.endpoint`, `kubernetes.api.caCert`, `kubernetes.api.token`, `dns.domain` are added to the stack and filled from the platform stack outputs, or else from the outputs of the component that provides `kubernetes`.
- **Satisfies requirements.** A stack requirement that the platform state lists in its `provides` is removed from the elaborated stack requirements, so the stack can be deployed without a component that provides it. The requirements that are checked in the environment (`aws`, `azure`, `gcp`, `gcs`, `kubectl`, `kubernetes`, `helm`, `vault`) are never removed, see [[Well-known requirements|Well-known-requirements]].
- **Records the platform.** The platform `provides` are saved in the `platform.provides` section of `hub.yaml.elaborate`, so that the file is self-contained.

To state what the platform provides without a state file use `-p`:

```shell
hubctl elaborate hub.yaml -p tiller,etcd
```

`-p` and `-s` may be combined; the resulting `platform.provides` is the union of both.

`-s` accepts a comma-separated list of state files, for example local and `s3://bucket/platform.yaml.state`. These are alternatives, not a set to merge: the first one that can be read is used. Parameters of several different platform stacks cannot be combined; merge them in a parameters file (`params.yaml`) instead.
