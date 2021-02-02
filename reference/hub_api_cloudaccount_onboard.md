## hub api cloudaccount onboard

Onboard Cloud Account

### Synopsis

Onboard Cloud Account to SuperHub.

Domain must be a sub-domain of superhub.io or prefix, for example dev-01.superhub.io, dev-01.

AWS:

	$ hub api cloudaccount onboard dev-01.superhub.io aws us-east-2 <access key> <secret key>
	$ hub api cloudaccount onboard dev-01.superhub.io aws us-east-2 <profile>
	$ hub api cloudaccount onboard dev-01.superhub.io aws us-east-2 <Role ARN>
	$ hub api cloudaccount onboard dev-01.superhub.io aws us-east-2  # credentials from OS environment, default profile, or EC2 metadata

A cross account role will be created in your AWS account. The keys are not stored in SuperHub.

AWS GovCloud:

	$ hub api cloudaccount onboard dev-01.superhub.io aws us-gov-east-1 <Public Cloud creds> <GovCloud access key> <GovCloud secret key>
	$ hub api cloudaccount onboard dev-01.superhub.io aws us-gov-east-1 <Public Cloud creds> <GovCloud profile>
	$ hub api cloudaccount onboard dev-01.superhub.io aws us-gov-east-1 <Public Cloud creds> <GovCloud Role ARN>
	$ hub api cloudaccount onboard dev-01.superhub.io aws us-gov-east-1 <Public Cloud creds>  # GovCloud credentials from OS environment, default profile, or EC2 metadata

AWS GovCloud Route53 has private VPC-bound zones only, thus we need a <Public Cloud creds>
of public cloud AWS account for public DNS management.
<Public Cloud creds> is either <profile> or <access key> <secret key> pair. The supplied
credentials should be of the user with limited permissions - only on Route53.

The public cloud account could be the account associated with the GovCloud account or it
could be an independent account.

SuperHub will store public cloud keys encrypted.

Azure:

	$ hub api cloudaccount onboard dev-01.superhub.io azure eastus2 creds.json
	$ hub api cloudaccount onboard dev-01.superhub.io azure eastus2  # credentials from $AZURE_AUTH_LOCATION

where creds.json is a file with Service Principal credentials created by:

	$ az ad sp create-for-rbac -n <name> --sdk-auth > creds.json

This is the file usually used via AZURE_AUTH_LOCATION environment variable.

For details please consult
https://docs.microsoft.com/en-us/cli/azure/create-an-azure-service-principal-azure-cli
https://docs.microsoft.com/en-us/go/azure/azure-sdk-go-authorization

GCP:

	$ hub api cloudaccount onboard gcp dev-01.superhub.io gcp us-central1 creds.json
	$ hub api cloudaccount onboard gcp dev-01.superhub.io gcp us-central1  # credentials from $GOOGLE_APPLICATION_CREDENTIALS

where creds.json is a file with Service Account credentials usually used via GOOGLE_APPLICATION_CREDENTIALS environment variable.

For details please consult
https://cloud.google.com/iam/docs/creating-managing-service-accounts
https://cloud.google.com/docs/authentication/getting-started

```
hub api cloudaccount onboard <domain> <aws | azure | gcp> <default region> [credentials...] [flags]
```

### Options

```
      --aws-keypair string   AWS EC2 SSH key-pair name (default to autogenerate new key-pair)
      --aws-vpc string       AWS VPC Id to associate created hosted zone to (making the zone private)
  -h, --help                 help for onboard
  -w, --wait                 Wait for deployment and tail logs
  -z, --zone string          Default cloud account zone (default to first zone in region)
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

* [hub api cloudaccount](hub_api_cloudaccount)	 - Onboard and manage Cloud Accounts

###### Auto generated by spf13/cobra on 2-Feb-2021
