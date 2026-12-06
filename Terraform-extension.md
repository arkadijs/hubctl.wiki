Terraform [deploy](https://github.com/arkadijs/hubctl-extensions/blob/main/hubctl-component-terraform) calls `terraform init`, `terraform plan` and then `terraform apply`. It is used for a component directory that contains `*.tf` (or `*.tf.*` template) files and has no `deploy` script or Makefile target (see [[Deployment extensions]]).

Environment variables exported by `hub-component.yaml` - `COMPONENT_NAME`, `HUB_DOMAIN_NAME`, `HUB_CLOUD_PROVIDER` (`aws`, `azure` or `gcp`), `HUB_STATE_BUCKET`, and `HUB_STATE_REGION` (AWS) or `HUB_STATE_CONTAINER` and `AZURE_RESOURCE_GROUP_NAME` (Azure) - are used to derive the Terraform state backend on cloud object storage. The state key is `<STATE_PREFIX>/terraform.tfstate`, where `STATE_PREFIX` defaults to `<HUB_DOMAIN_NAME>/<component directory name>/<COMPONENT_NAME>` and can be set explicitly. The older names `CLOUD_KIND`, `STATE_BUCKET`, `STATE_REGION` and `STATE_CONTAINER` still work but print a deprecation warning.

`undeploy` calls `terraform plan -destroy` and then `terraform apply`.

Set `TERRAFORM_BIN` to use a specific Terraform binary, or `TERRAFORM_VERSION` to require (and look for `terraform-v<version>`) a given version. `TF_DATA_DIR` defaults to `.terraform/<HUB_DOMAIN_NAME>`.

Executable `pre-init`, `pre-deploy`, `post-deploy`, `pre-undeploy` and `post-undeploy` scripts in the component directory are invoked and could be used to alter `hubctl-component-terraform` behavior.

See [postgresql-rds](https://github.com/agilestacks/components/tree/master/postgresql-rds) component for example.
