`env` `configure` extension reads the stack definition files (`hub.yaml`, `params.yaml`; or the files given with `-f`) to find `fromEnv:` parameters. For each variable that is not yet defined it prompts the user for a value (when running in a terminal), or accepts the default with `--defaults` or when not interactive (currently a random value is the only kind of default supported). The result is saved into the `.env` file of the stack (`.hubctl/env/<domain>.env`, see [[Configure]]).

```text
Environment variables parameters:
  -f --file     Path to hub.yaml or parameter files (can repeat multiple times; default: hub.yaml params.yaml)
  --defaults    Do not ask for user input and accept default values instead
```
