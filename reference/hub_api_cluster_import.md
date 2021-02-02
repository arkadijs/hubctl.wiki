## hub api cluster import

Import Kubernetes cluster

### Synopsis

Import Kubernetes cluster into SuperHub to become Platform Stack.

Currently supported cluster types are:
- k8s-aws - Agile Stacks Kubernetes on AWS
- eks - AWS EKS
- gke - GCP GKE
- aks - Azure AKS
- metal - Bare-metal
- hybrid - Hybrid bare-metal
- openshift - OpenShift on AWS

Cluster TLS auth is read from stdin in the order:
- k8s-aws, hybrid, metal - Client cert, Client key, CA cert (optional).
- eks - CA cert, optional if --eks-endpoint is omited, then it will be discovered via AWS API
- openshift - optional CA cert
GKE and AKS certificates are discovered by import adapter component.

User-supplied FQDN must match Cloud Account's base domain.
If no FQDN is supplied, then the name is prepended to Environment's Cloud Account base domain name
to construct FQDN.

```
hub api cluster import <k8s-aws | eks | gke | aks | metal | hybrid | openshift> <name or FQDN> -e <id | environment name> [-m <id | template name>] < keys.pem [flags]
```

### Options

```
      --acm                           Provision ACM for ingress TLS (AWS only)
      --aks-cluster string            Azure AKS cluster native name
      --azure-resource-group string   Azure resource group name
  -b, --bearer-token string           Use Bearer token to authenticate (to the OpenShift cluster)
      --cert-manager                  Provision Cert-Manager for ingress TLS (default true)
      --create-new-template           Do not reuse existing template, always create fresh one (set name via --template)
      --create-template               Create adapter template if no existing template is found for reuse (default true)
  -y, --dry                           Save parameters and envrc to Template's Git but do not start the import
      --eks-cluster string            AWS EKS cluster native name
      --eks-endpoint string           AWS EKS cluster API endpoint (discovered via AWS EKS API if cluster name is supplied)
  -e, --environment string            Put cluster in Environment, supply name or id
      --gke-cluster string            GCP GKE cluster native name
  -h, --help                          help for import
      --k8s-endpoint string           Agile Stacks Kubernetes cluster API endpoint, default to api.{domain}
      --kube-dashboard                Provision Kube Dashboard
      --kube-dashboard-mode string    Kube Dashboard access mode, one of: read-only, admin (default "read-only")
      --metal-endpoint string         Bare-metal cluster Kubernetes API endpoint (IP or hostname [:port])
      --metal-ingress string          Bare-metal cluster static ingress (IP or hostname, default to IP or hostname of the API endpoint)
      --region string                 Cloud region if different from Cloud Account default region
  -m, --template string               Use specified adapter template, by name or id
  -w, --wait                          Wait for deployment and tail logs
      --zone string                   Cloud zone if different from Cloud Account default zone
```

### Options inherited from parent commands

```
      --all-warnings                     Repeat all warnings before [successful] exit (default true)
      --api string                       Hub API service base URL, HUB_API (default "https://api.app.arkadi.dev.superhub.io")
      --aws_prefer_profile_credentials   Try AWS CLI config profile credentials first, before OS env
      --aws_profile string               AWS ~/.aws/credentials profile, AWS_PROFILE (default "agilestacks-dev")
      --aws_region string                AWS region hint (for S3 state access), AWS_DEFAULT_REGION (default "us-east-2")
      --aws_use_iam_role_credentials     Try EC2 instance credentials (default true)
      --azure_credentials_file string    Path to Azure Service Principal auth JSON file, AZURE_AUTH_LOCATION, see https://docs.microsoft.com/en-us/go/azure/azure-sdk-go-authorization
      --cache string                     API cache file (default is $HOME/.hub-cache.yaml)
      --compressed                       Write gzip compressed files (default true)
      --config string                    Config file (default is $HOME/.hub-config.{yaml,json})
  -d, --debug                            Print debug info. Or set HUB_DEBUG=1
      --deref-secrets                    Always retrieve secrets to catch API errors (HUB_API_DEREF_SECRETS)
      --encrypted string                 Write encrypted files if HUB_CRYPTO_PASSWORD, HUB_CRYPTO_AWS_KMS_KEY_ARN, HUB_CRYPTO_AZURE_KEYVAULT_KEY_ID is set. true / false (default "if-key-set")
  -f, --force                            Force operation despite of errors. Or set HUB_FORCE=1
      --gcp_credentials_file string      Path to GCP Service Account keys JSON file, GOOGLE_APPLICATION_CREDENTIALS, see https://cloud.google.com/docs/authentication/getting-started
      --log-destination string           stderr or stdout (default "stderr")
      --timeout int                      API HTTP timeout in seconds (default 30)
      --trace                            Print detailed trace info. Or set HUB_TRACE=1
      --tty string                       Terminal mode for colors, etc. true / false. Or set HUB_TTY (default "autodetect")
  -v, --verbose                          Verbose mode (default true)
```

### SEE ALSO

* [hub api cluster](hub_api_cluster)	 - Create or import Kubernetes cluster

###### Auto generated by spf13/cobra on 2-Feb-2021
