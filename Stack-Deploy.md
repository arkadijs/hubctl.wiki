`hubctl stack deploy` and `undeploy` are wrappers around `hubctl elaborate` and `hubctl deploy` to simplify command-line experience.

`hubctl stack` experience builds on top of `.hubctl/env/<domain>.{env,kubeconfig}` files and a `.env` symlink pointing to current active configuration `<domain>.env`. Files could be created by `hubctl configure` or manually.

Let's review a typical `.env` file with [App stack](https://github.com/agilestacks/stack-app-eks) configuration for Azure:

```dotenv
# stack definition files
HUB_FILES="hub.yaml params.yaml"
# deploy profiles are: local pod toolbox
HUB_DEPLOY_PROFILE="pod"
# Bubble DNS record TTL 72 hours. To renew run:
# hubctl configure -r aws --dns-update
HUB_STACK_NAME="ancient-odilee-431"
HUB_DOMAIN_NAME="ancient-odilee-431.epam.devops.delivery"
HUB_DOMAIN_SECRET="..."
HUB_BUBBLE_DNS="./.hubctl/env/ancient-odilee-431.epam.devops.delivery.bubble"
HUB_CLOUD_PROVIDER="azure"
AZURE_REGION="eastus2"
AZURE_SUBSCRIPTION_ID="966edf45-xxxx-xxxx-xxxx-xxxxxxxxxxx"
HUB_STATE_BUCKET="hubctl966edf45"
HUB_STATE_CONTAINER="hubctl"
HUB_STATE_REGION="eastus2"
HUB_STATE=".hubctl/ancient-odilee-431.epam.devops.delivery.state,az://hubctl966edf45/hubctl/ancient-odilee-431.epam.devops.delivery/hub/stack-app-eks/hub.state"
HUB_ELABORATE=".hubctl/ancient-odilee-431.epam.devops.delivery.elaborate,az://hubctl966edf45/hubctl/ancient-odilee-431.epam.devops.delivery/hub/stack-app-eks/hub.elaborate"
COMPONENT_DEX_PASSWORD_DB_EMAIL="arkadi@agilestacks.io"
COMPONENT_DEX_PASSWORD_DB_PASSWORD="qwerty"
COMPONENT_HARBOR_PASSWORD="qwerty"
COMPONENT_POSTGRESQL_PASSWORD="qwerty23"
COMPONENT_POSTGRESQL_USER="postgres"
# Location of sandboxed kubeconfig
HUB_KUBECONFIG="/home/user/stack-app-eks/.hubctl/env/ancient-odilee-431.epam.devops.delivery.kubeconfig"
```

- `HUB_FILES` tells `hubctl elaborate` how to assemble `.hubctl/ancient-odilee-431.epam.devops.delivery.elaborate`.
- `pod` profile is to launch provisioning operation in Kubernetes.
- The domain of the stack is `ancient-odilee-431.epam.devops.delivery` provided by [[Bubble DNS]].
- Azure is chosen cloud provider, deployment will be performed in `eastus2` region in a specified Azure subscription.
- Hub CTL state and Terraform state (if any) will be stored in `hubctl966edf45` Azure Storage Account.
- A number of `COMPONENT_*` variables are provided to populate `fromEnv:` parameters declared in `params.yaml`.
- Prior to deployment, `hubctl configure` saved a copy of Kubeconfig in `.hubctl/env/ancient-odilee-431.epam.devops.delivery.kubeconfig`.

`hubctl stack deploy` will export environment variables defined in `.env` and then it will launch `hubctl elaborate` and `hubctl deploy`.

```text
Usage:
$ hubctl stack deploy
Deploys entire stack

$ hubctl stack deploy -c component1,component2
Deploys two components

$ hubctl stack deploy -c component1,component2 --profile pod
Deploys two components and executes deployment in a pod

Parameters:
    -c --component        List of components to deploy
    --profile             Can be: local | toolbox | pod
    -o --offset           Deploy starting with the given component
    -l --limit            Component to stop deploy at
    -V  --verbose         Verbose outputs for debug purpose
    --tty                 Use TTY (terminal) mode for hubctl deploy
    --no-tty              Do not use TTY (terminal) mode for hubctl deploy
    --                    Separator to define "hubctl deploy" low level parameters (see: "hubctl deploy --help")
    -h  --help            Print this message
```

Note: extensions use `.hubctl/` as the working directory; an existing `.hub/` is still honoured until you `mv .hub .hubctl` (see [[Upgrading from hub|Upgrading-from-hub]]).
