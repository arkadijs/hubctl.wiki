Terraform [deploy](https://github.com/arkadijs/hubctl-extensions/blob/main/hub-component-terraform) calls `terraform plan` and then `terraform apply`. Environment variables exported by `hub-component.yaml` `COMPONENT_NAME`, `HUB_DOMAIN_NAME`, `CLOUD_KIND`, `STATE_BUCKET`, `STATE_REGION`, and `STATE_CONTAINER` on Azure are used to derive path to Terraform state file on cloud object storage.

`undeploy` calls `terraform plan -destroy` and then `terraform apply`.

`pre-/post-(un)deploy` script hooks are invoked and could be used to alter `hub-component-terraform` behavior.

See [postgresql-rds](https://github.com/agilestacks/components/tree/master/postgresql-rds) component for example.
