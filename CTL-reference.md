This page is the complete command reference for `hubctl`, generated from the built-in help (`hubctl help <command>`, `hubctl <command> -h`). Environment variables mentioned in flag descriptions (for example `HUBCTL_DEBUG` / `HUB_DEBUG`) are accepted with either the `HUBCTL_` or the legacy `HUB_` prefix.

For what the commands do and how the files fit together, start with [[Home]], [[Lifecycle]], [[State reference|State-reference]] and [[Upgrading from hub|Upgrading-from-hub]].

## Contents

- [hubctl](#hubctl)
- [hubctl backup](#hubctl-backup)
- [hubctl backup create](#hubctl-backup-create)
- [hubctl backup unbundle](#hubctl-backup-unbundle)
- [hubctl cel](#hubctl-cel)
- [hubctl configure](#hubctl-configure)
- [hubctl deploy](#hubctl-deploy)
- [hubctl doc](#hubctl-doc)
- [hubctl doctor](#hubctl-doctor)
- [hubctl elaborate](#hubctl-elaborate)
- [hubctl explain](#hubctl-explain)
- [hubctl ext](#hubctl-ext)
- [hubctl extensions](#hubctl-extensions)
- [hubctl extensions install](#hubctl-extensions-install)
- [hubctl extensions update](#hubctl-extensions-update)
- [hubctl init](#hubctl-init)
- [hubctl init component](#hubctl-init-component)
- [hubctl init stack](#hubctl-init-stack)
- [hubctl invoke](#hubctl-invoke)
- [hubctl kubeconfig](#hubctl-kubeconfig)
- [hubctl ls](#hubctl-ls)
- [hubctl pull](#hubctl-pull)
- [hubctl render](#hubctl-render)
- [hubctl show](#hubctl-show)
- [hubctl stack](#hubctl-stack)
- [hubctl state](#hubctl-state)
- [hubctl state component](#hubctl-state-component)
- [hubctl state component ls](#hubctl-state-component-ls)
- [hubctl state component rm](#hubctl-state-component-rm)
- [hubctl state edit](#hubctl-state-edit)
- [hubctl state migrate](#hubctl-state-migrate)
- [hubctl state output](#hubctl-state-output)
- [hubctl state output ls](#hubctl-state-output-ls)
- [hubctl state output rm](#hubctl-state-output-rm)
- [hubctl state param](#hubctl-state-param)
- [hubctl state param get](#hubctl-state-param-get)
- [hubctl state param ls](#hubctl-state-param-ls)
- [hubctl state param prune](#hubctl-state-param-prune)
- [hubctl state param rm](#hubctl-state-param-rm)
- [hubctl state param set](#hubctl-state-param-set)
- [hubctl state validate](#hubctl-state-validate)
- [hubctl toolbox](#hubctl-toolbox)
- [hubctl undeploy](#hubctl-undeploy)
- [hubctl util](#hubctl-util)
- [hubctl util otp](#hubctl-util-otp)
- [hubctl version](#hubctl-version)
- [hubctl completion](#hubctl-completion)
- [hubctl completion bash](#hubctl-completion-bash)
- [hubctl completion fish](#hubctl-completion-fish)
- [hubctl completion powershell](#hubctl-completion-powershell)
- [hubctl completion zsh](#hubctl-completion-zsh)

## Global flags

These flags are accepted by every command.

```
      --all-warnings                     Repeat all warnings before [successful] exit (default true)
      --aws_prefer_profile_credentials   Try AWS CLI config profile credentials first, before OS env
      --aws_profile string               AWS ~/.aws/credentials profile, AWS_PROFILE
      --aws_region string                AWS region hint (for S3 state access), AWS_DEFAULT_REGION
      --aws_use_iam_role_credentials     Try EC2 instance credentials (default true)
      --azure_credentials_file string    Path to Azure Service Principal auth JSON file, AZURE_AUTH_LOCATION, see https://docs.microsoft.com/en-us/go/azure/azure-sdk-go-authorization
      --compressed                       Write gzip compressed files (default true)
      --config string                    Config file (default is $HOME/.hubctl-config.{yaml,json} or $HOME/.hub-config.{yaml,json})
  -d, --debug                            Print debug info. Or set HUBCTL_DEBUG=1 (or HUB_DEBUG=1)
      --encrypted string                 Write encrypted files if HUB_CRYPTO_PASSWORD, HUB_CRYPTO_AWS_KMS_KEY_ARN, HUB_CRYPTO_AZURE_KEYVAULT_KEY_ID, HUB_CRYPTO_GCP_KMS_KEY_NAME is set. true / false (default "if-key-set")
  -f, --force                            Force operation despite of errors. Or set HUBCTL_FORCE=1 (or HUB_FORCE=1)
      --gcp_credentials_file string      Path to GCP Service Account keys JSON file, GOOGLE_APPLICATION_CREDENTIALS, see https://cloud.google.com/docs/authentication/getting-started
  -h, --help                             help for hubctl
      --log-destination string           stderr or stdout (default "stderr")
      --trace                            Print detailed trace info. Or set HUBCTL_TRACE=1 (or HUB_TRACE=1)
      --tty string                       Terminal mode for colors, etc. true / false. Or set HUBCTL_TTY (or HUB_TTY) (default "autodetect")
  -v, --verbose                          Verbose mode (default true)
```

## hubctl

Hub CTL is a stack composition and lifecycle tool

#### Synopsis

Hub CTL is a stack composition and lifecycle tool:
- template and stack creation, stack deploy / undeploy / backup lifecycle;
- stack and component parameters, output variables, and status


## hubctl backup

Create and manage backups

#### Synopsis

Create backup of stack components; transform backup bundle into parameters manifest.

#### Options

```
  -h, --help   help for backup
```

## hubctl backup create

Create backup bundle

#### Synopsis

Create backup of stack component(s).
Each stack component that supports 'backup' verb is invoked.
Bundle can be saved into multiple files and also sent to S3.

```
hubctl backup create hub.yaml.elaborate -s hub.yaml.state[,s3://bucket/hub.yaml.state] -o bundle.yaml [flags]
```

#### Options

```
      --allow-partial           Allow partial backups to succeed
  -b, --base-dir string         Path to component sources base directory (default to manifest dir)
      --clouds string           A list of enabled clouds: "aws,azure,gcp" (default to autodetect from environment)
  -c, --components string       A list of components to backup (in order, separated by comma)
  -y, --dry                     Invoke backup-test verb instead of backup
  -h, --help                    help for create
      --json                    JSON output
      --os-environment string   OS environment mode for child process, one of: everything, no-tfvars, strict (default "no-tfvars")
  -o, --output string           Bundle output file(s), for example bundle.yaml,s3://bucket/bundle.yaml (default to stdout)
  -s, --state string            Path to state file(s), for example hub.yaml.state,s3://bucket/hub.yaml.state
      --switch-kube-context     Switch current Kubeconfig context to new context. Use kubectl --context=domain.name instead
```

## hubctl backup unbundle

Create parameters for restore from bundle

#### Synopsis

Transform backup bundle(s) into parameters manifest.
Multiple bundles will be merged with priority determined by file order on command-line (from left to right).
Components can be renamed, included and excluded.
Parameters can be saved into multiple files and also sent to S3.

```
hubctl backup unbundle bundle.yaml [bundle2.yaml ...] -o restore-params.yaml[,s3://bucket/params.yaml] [flags]
```

#### Options

```
  -e, --erase string          Components to omit from parameters file, for example -e etcd,vault
  -h, --help                  help for unbundle
  -i, --include-only string   Include only specified components, for example -i postgresql,postgresql-rds
  -o, --output string         Parameters output file(s), optionally write to S3 (default to stdout)
  -r, --rename string         Components to rename, for example -r pg1:postgresql,pg2:postgresql-rds
```

## hubctl cel

Evaluate CEL expression

#### Synopsis

Evaluate CEL expression.
https://github.com/google/cel-spec/blob/master/doc/langdef.md

Set -d / --debug to print CEL internals.

$ hubctl cel '{"aws": "gp2", "gcp": "pd-ssd"}[cloud.kind]' cloud.kind=gcp
pd-ssd

$ hubctl cel -y '#{3 - int({"prime": "7"}[prime])}-${q}' prime=prime,q=x
-4-x


```
hubctl cel [-a] [-y] <expression> [bind.some.name=value1,...] [flags]
```

#### Options

```
  -a, --auto-vars               Auto-resolve variable into "<variable name>" if not found in bindings
  -h, --help                    help for cel
  -y, --yaml-value-expression   Process as #{CEL expression} YAML manifest value: expression
```

## hubctl configure

`configure` extension

```
hubctl configure [flags]
```

#### Options

```
  -h, --help   help for configure
```

## hubctl deploy

Deploy stack

#### Synopsis

Deploy stack instance by supplying a fully populated Hub Manifest.

```
hubctl deploy hub.yaml.elaborate [flags]
```

#### Options

```
  -b, --base-dir string                 Path to component sources base directory (default to manifest dir)
      --clouds string                   A list of enabled clouds: "aws,azure,gcp" (default to autodetect from environment)
  -c, --components string               Components or ranges (e.g. a,b or a...c, ...b, a...) to deploy. Combined with -o/-l the result is the union of both; it is an error to name a -c component that is already inside the -o/-l range
  -y, --dry                             Invoke deploy-test verb instead of deploy
  -e, --environment string              Set environment overrides: -e 'NAME=demo,INSTANCE=r4.large,...'
      --git-outputs                     Produce hub.components.<component-name>.git.* outputs (default true)
      --git-outputs-status              Produce hub.components.<component-name>.git.clean = {clean, dirty} which is expensive to calculate
  -h, --help                            help for deploy
  -l, --limit string                    Component to stop deploy at (inclusive); without -o starts from the first component. Union with -c; -c components must lie outside the -o/-l range
  -g, --load-global-state               (deprecated) Load global (final) state instead of the specific component
      --migrate-state                   Automatically migrate legacy v1 state file to v2 format
  -n, --no-state                        Skip state file load
  -o, --offset string                   Component to start deploy with (state file must exist); without -l runs to the last component. Union with -c; -c components must lie outside the -o/-l range
      --os-environment string           OS environment mode for child process, one of: everything, no-tfvars, strict (default "no-tfvars")
      --prune-state-parameters          Drop obsolete stack parameters from state that are not declared in manifest
      --reset-parameters string         Comma-separated parameter names to ignore when merging state parameters
  -s, --state string                    Path to state file(s), for example hub.yaml.state,s3://bucket/hub.yaml.state (default "hub.yaml.state")
      --switch-kube-context             Switch current Kubeconfig context to new context. Use kubectl --context=domain.name instead
      --write-oplog-to-state-on-error   Write operations log to state files on error
```

## hubctl doc

Generate hubctl reference in Markdown format

#### Synopsis

Generate command reference and store files under directory

```
hubctl doc <directory> [flags]
```

#### Options

```
  -h, --help   help for doc
```

## hubctl doctor

Check the local environment

#### Synopsis

Check hubctl version, required tools, extensions (location, naming, compatibility),
cloud credentials, state encryption settings, HUBCTL_* / HUB_* environment aliases and
the state file in the current directory.

Doctor works offline and never prints secret values.
Exit code is 1 only if a check FAILs (git or bash is missing); warnings do not fail.

```
hubctl doctor [flags]
```

#### Options

```
  -h, --help           help for doctor
      --json           Print the report as JSON
  -s, --state string   Local state file to inspect (default ./hub.yaml.state)
```

## hubctl elaborate

Assemble hub.yaml.elaborate

#### Synopsis

Assemble a complete Stack or Application deployment manifest by joining stack and components manifests.
Parameters are injected from parameters manifest(s) and optionally are read from state file.
The resulted hub.yaml.elaborate can be used with deploy command.

```
hubctl elaborate hub.yaml [hub-parameters.yaml ...] [-s hub.yaml.state] [-o hub.yaml.elaborate] [flags]
```

#### Options

```
  -b, --baseDir string             Path to component sources base directory (default to manifest dir)
  -e, --environment string         Set Hub environment variables: -e 'NAME=demo,INSTANCE=r4.large,...'
  -h, --help                       help for elaborate
  -o, --output string              Set output filename (default "hub.yaml.elaborate")
  -p, --platform-provides string   Set Platform stack provides: -p tiller,etcd,...
  -s, --state string               Path to state file(s) to load Platform stack outputs as input parameters, for example hub.yaml.state,s3://bucket/hub.yaml.state
      --state-stack-parameters     Also use stack parameters (from state) to load input parameters, otherwise only stack outputs are used (default true)
```

## hubctl explain

Explain stack outputs, provides, and parameters

#### Synopsis

Display stack outputs, component's parameters, outputs, and capabilities.
Parameters and outputs are read from state file. Elaborate file is optional.

```
hubctl explain [hub.yaml.elaborate] hub.yaml.state[,s3://bucket/hub.yaml.state] [flags]
```

#### Options

```
      --color              Colorized output
  -c, --component string   Component to explain
  -g, --global             Display Stack or Application parameters and outputs
  -h, --help               help for explain
      --json               JSON output
      --kv                 key=value output
  -l, --op-log             Display operations log (only)
  -r, --raw-outputs        Display raw component outputs
      --sh                 Shell output
      --yaml               YAML output
```

## hubctl ext

Call arbitrary extension

#### Synopsis

Call arbitrary extension via `hubctl-<extension name>` or `hub-<extension name>` calling convention

```
hubctl ext [subcommands...] [flags]
```

#### Options

```
  -h, --help   help for ext
```

## hubctl extensions

Manage Hub CTL extensions

#### Options

```
  -h, --help   help for extensions
```

## hubctl extensions install

Install Hub CTL extensions

#### Synopsis

Install Hub CTL extensions by cloning main branch from https://github.com/arkadijs/hubctl-extensions.git by default and installing dependencies.

```
hubctl extensions install [dir] [flags]
```

#### Options

```
      --channel string   Git branch, tag name or commit hash in remote git repository (default "main")
  -h, --help             help for install
      --repo string      Git repository remote URL with extensions (default "https://github.com/arkadijs/hubctl-extensions.git")
```

## hubctl extensions update

Update Hub CTL extensions

#### Synopsis

Update Hub CTL extensions via git pull and refresh dependencies.

```
hubctl extensions update [dir] [flags]
```

#### Options

```
  -h, --help   help for update
```

## hubctl init

Init stack or component manifest

#### Synopsis

Create stack or component manifest with initial values provided.

#### Options

```
  -h, --help   help for init
```

## hubctl init component

Init component manifest

#### Synopsis

Create component manifest with initial values provided.

```
hubctl init component [dir] [flags]
```

#### Options

```
  -h, --help   help for component
```

## hubctl init stack

Init stack manifest

#### Synopsis

Create stack manifest with initial values provided.

```
hubctl init stack [dir] [flags]
```

#### Options

```
  -h, --help   help for stack
```

## hubctl invoke

Invoke component's verb (from another component)

#### Synopsis

Invoke stack component's verb from other component during lifecycle operation.

```
hubctl invoke <component> <verb> [-e 'ADDITIONAL_ENV_VAR1=value,...'] [flags]
```

#### Options

```
  -b, --base-dir string         Path to component sources base directory (default from HUB_COMPONENTS_BASEDIR environment variable, then manifest dir)
  -m, --elaborate string        Path to hub.yaml.elaborate manifest file (default from HUB_ELABORATE environment variable)
  -e, --environment string      Set additional environment variables: -e 'PORT=5000,...'
  -h, --help                    help for invoke
      --os-environment string   OS environment mode for child process, one of: everything, no-tfvars, strict (default "no-tfvars")
  -s, --state string            Path to state files (default from HUB_STATE environment variable)
```

## hubctl kubeconfig

Create ~/.kube/config entry from state file

#### Synopsis

Create or update kubectl context with Kubernetes key files stored in state file.
The context name is stack FQDN, ie. dns.domain.
State files are separate command line arguments or separated by comma - to match
deploy -s / --state syntax.

```
hubctl kubeconfig hub.yaml.state[,s3://bucket/hub.yaml.state] [more.yaml.state] [flags]
```

#### Options

```
  -c, --context string        Context name (default to dns.domain output of kubernetes component)
  -h, --help                  help for kubeconfig
      --keep-tls-pems         Keep TLS PEM files
  -p, --providers string      Component name(s) providing Kubernetes outputs (default to kubernetes, eks, gke, aks, stack-k8s-aws, stack-k8s-eks, stack-k8s-gke, stack-k8s-aks, k8s-aws, k8s-eks, k8s-gke, k8s-aks, k8s-hybrid, k8s-metal, k8s-openshift)
  -k, --switch-kube-context   Switch current Kubeconfig context to new context
```

## hubctl ls

`ls` extension

```
hubctl ls [flags]
```

#### Options

```
  -h, --help   help for ls
```

## hubctl pull

`pull` extension

```
hubctl pull [flags]
```

#### Options

```
  -h, --help   help for pull
```

## hubctl render

Render component templates

#### Synopsis

Render component templates with additional parameters during lifecycle operation.

```
hubctl render <template glob> ... [-a 'additional.parameter1=value,...'] [flags]
```

#### Options

```
  -a, --additional-parameters string   Set additional parameters: -a 'component.password=qwerty,...'
  -c, --component string               Component name to load state at (default from HUB_COMPONENT environment variable)
  -m, --elaborate string               Path to hub.yaml.elaborate manifest file (default from HUB_ELABORATE environment variable)
  -h, --help                           help for render
  -k, --kind curly                     curly, mustache, go (default "curly")
  -s, --state string                   Path to state files (default from HUB_STATE environment variable)
```

## hubctl show

`show` extension

```
hubctl show [flags]
```

#### Options

```
  -h, --help   help for show
```

## hubctl stack

`stack` extension

```
hubctl stack [flags]
```

#### Options

```
  -h, --help   help for stack
```

## hubctl state

Inspect, migrate (v1 -> v2), and edit stack state files

#### Synopsis

Manage compressed and encrypted Hub CTL state files (local or S3/GCS/Azure):
- migrate v1 state files to component-scoped v2 format with fuzzy output pruning;
- interactively edit decrypted state YAML in $EDITOR;
- inspect, set, drop, or prune obsolete stack and component parameters/outputs.

#### Options

```
  -h, --help   help for state
```

## hubctl state component

Inspect or drop component entries in state

#### Options

```
  -h, --help   help for component
```

## hubctl state component ls

List components recorded in state

```
hubctl state component ls hub.yaml.state [flags]
```

#### Options

```
  -h, --help   help for ls
```

## hubctl state component rm

Remove retired component(s) completely from state

```
hubctl state component rm <component>... hub.yaml.state [flags]
```

#### Options

```
      --dry-run   Preview changes without writing
  -h, --help      help for rm
```

## hubctl state edit

Decrypt, edit state YAML in $EDITOR, validate, and re-save

```
hubctl state edit hub.yaml.state [flags]
```

#### Options

```
      --editor string   Editor command override (defaults to $VISUAL, $EDITOR, or vi)
  -h, --help            help for edit
```

## hubctl state migrate

Convert state file from v1 to v2 format with output pruning

```
hubctl state migrate [hub.yaml.elaborate] hub.yaml.state [flags]
```

#### Options

```
      --backup             Save a .v1.bak copy before overwriting local state file
      --dry-run            Preview migration report without writing changes
  -m, --elaborate string   Optional hub.yaml.elaborate for manifest-assisted pruning
  -h, --help               help for migrate
      --keep-orphans       Keep components not present in elaborate manifest
      --keep-undeclared    Keep component outputs not declared in component manifest
      --keep-unmatched     Keep unattributed outputs that cannot be matched to a component
  -o, --output string      Output state file path(s) (defaults to updating in place)
```

## hubctl state output

Inspect or drop component and stack outputs in state

#### Options

```
  -h, --help   help for output
```

## hubctl state output ls

List component and stack outputs stored in state

```
hubctl state output ls hub.yaml.state [flags]
```

#### Options

```
  -c, --component string   Filter by component
  -h, --help               help for ls
      --json               JSON output
      --yaml               YAML output
```

## hubctl state output rm

Remove matching output(s) from state

```
hubctl state output rm <comp:name | name-or-glob>... hub.yaml.state [flags]
```

#### Options

```
  -c, --component string   Filter by component
      --dry-run            Preview changes without writing
  -h, --help               help for rm
```

## hubctl state param

Inspect, set, drop, or prune stack parameters in state

#### Options

```
  -h, --help   help for param
```

## hubctl state param get

Print value of a parameter stored in state

```
hubctl state param get <name> hub.yaml.state [flags]
```

#### Options

```
  -c, --component string   Component qualifier
  -h, --help               help for get
```

## hubctl state param ls

List stack parameters stored in state

```
hubctl state param ls hub.yaml.state [flags]
```

#### Options

```
  -c, --component string   Filter by component qualifier
  -m, --elaborate string   Path to hub.yaml.elaborate to detect obsolete parameters
  -h, --help               help for ls
      --json               JSON output
      --obsolete           Show only parameters absent from hub.yaml.elaborate
      --yaml               YAML output
```

## hubctl state param prune

Drop obsolete parameters from state that were removed from manifests

```
hubctl state param prune -m hub.yaml.elaborate hub.yaml.state [flags]
```

#### Options

```
      --dry-run              Preview changes without writing
  -m, --elaborate string     Path to hub.yaml.elaborate
  -h, --help                 help for prune
      --include-components   Also prune obsolete parameters from per-component state
```

## hubctl state param rm

Remove global or component-scoped parameter(s) from state

```
hubctl state param rm <name-or-glob>... hub.yaml.state [flags]
```

#### Options

```
      --all-components     Remove matching parameter across global and all component scopes
  -c, --component string   Component qualifier (empty matches global parameters)
      --dry-run            Preview changes without writing
  -h, --help               help for rm
```

## hubctl state param set

Set or overwrite stack parameter(s) in state

```
hubctl state param set <key=value>... hub.yaml.state [flags]
```

#### Options

```
  -c, --component string   Component qualifier
      --dry-run            Preview changes without writing
      --env string         Optional environment variable binding
  -h, --help               help for set
```

## hubctl state validate

Check state file consistency (and consistency with the manifest)

#### Synopsis

Read a v1 or v2 state file as-is and report problems:
- state version, top-level outputs in v2, unknown statuses;
- components in state but not in manifest, and the other way around;
- duplicated or unknown 'lifecycle.order' entries;
- outputs stored under the wrong component, outputs kept by undeployed components;
- stack outputs that differ from a recomputation (needs the manifest);
- 'provides' pointing to missing components;
- stack status inconsistent with component statuses, interrupted operations.

Exit code is 1 when errors are found, 0 when only warnings or notes. Use --json for machine output.

```
hubctl state validate [hub.yaml.elaborate] hub.yaml.state [flags]
```

#### Options

```
  -m, --elaborate string   Optional hub.yaml.elaborate to validate against
  -h, --help               help for validate
      --json               JSON output
```

## hubctl toolbox

`toolbox` extension

```
hubctl toolbox [flags]
```

#### Options

```
  -h, --help   help for toolbox
```

## hubctl undeploy

Undeploy stack

#### Synopsis

Undeploy stack instance.

```
hubctl undeploy hub.yaml.elaborate [flags]
```

#### Options

```
  -b, --base-dir string                 Path to component sources base directory (default to manifest dir)
      --clouds string                   A list of enabled clouds: "aws,azure,gcp" (default to autodetect from environment)
  -c, --components string               Components or ranges (e.g. a,b or a...c, ...b, a...) to undeploy. Combined with -o/-l the result is the union of both; it is an error to name a -c component that is already inside the -o/-l range
  -y, --dry                             Invoke undeploy-test verb instead of undeploy
  -e, --environment string              Set environment overrides: -e 'NAME=demo,INSTANCE=r4.large,...'
      --guess                           Guess component to start undeploy with (useful for failed deployments) (default true)
  -h, --help                            help for undeploy
  -l, --limit string                    Component to stop undeploy at (inclusive); without -o starts from the first component. Union with -c; -c components must lie outside the -o/-l range
  -g, --load-global-state               (deprecated) Load global (final) state instead of the specific component
      --migrate-state                   Automatically migrate legacy v1 state file to v2 format
  -n, --no-state                        Skip state file load
  -o, --offset string                   Component to start undeploy with (state file must exist); without -l runs to the last component. Union with -c; -c components must lie outside the -o/-l range
      --os-environment string           OS environment mode for child process, one of: everything, no-tfvars, strict (default "no-tfvars")
      --prune-state-parameters          Drop obsolete stack parameters from state that are not declared in manifest
      --reset-parameters string         Comma-separated parameter names to ignore when merging state parameters
  -s, --state string                    Path to state file(s), for example hub.yaml.state,s3://bucket/hub.yaml.state (default "hub.yaml.state")
      --switch-kube-context             Switch current Kubeconfig context to new context. Use kubectl --context=domain.name instead
      --write-oplog-to-state-on-error   Write operations log to state files on error
```

## hubctl util

Utility functions

#### Options

```
  -h, --help   help for util
```

## hubctl util otp

Encode stdin with one-time pad

#### Synopsis

Encode stdin with one-time pad provided via HUB_RANDOM environment variable (base64).

The result is printed to stdout:

	secrets = <base64-encoded-result>

HUB_RANDOM is set by deploy command for components to output secrets securely.
In component's Makefile:

	@echo
	@echo Outputs:
	@echo "password = $(password)\ntoken = $(token)" | hubctl util otp
	@echo

Do not call "hubctl util otp" more than once from the same component.
https://en.wikipedia.org/wiki/One-time_pad


```
hubctl util otp [encode] [flags]
```

#### Options

```
  -h, --help   help for otp
```

## hubctl version

Print Hub CTL version

```
hubctl version [flags]
```

#### Options

```
  -h, --help   help for version
```

## hubctl completion

Generate the autocompletion script for the specified shell

#### Synopsis

Generate the autocompletion script for hubctl for the specified shell.
See each sub-command's help for details on how to use the generated script.


#### Options

```
  -h, --help   help for completion
```

## hubctl completion bash

Generate the autocompletion script for bash

#### Synopsis

Generate the autocompletion script for the bash shell.

This script depends on the 'bash-completion' package.
If it is not installed already, you can install it via your OS's package manager.

To load completions in your current shell session:

	source <(hubctl completion bash)

To load completions for every new session, execute once:

#### Linux:

	hubctl completion bash > /etc/bash_completion.d/hubctl

#### macOS:

	hubctl completion bash > $(brew --prefix)/etc/bash_completion.d/hubctl

You will need to start a new shell for this setup to take effect.


```
hubctl completion bash
```

#### Options

```
  -h, --help              help for bash
      --no-descriptions   disable completion descriptions
```

## hubctl completion fish

Generate the autocompletion script for fish

#### Synopsis

Generate the autocompletion script for the fish shell.

To load completions in your current shell session:

	hubctl completion fish | source

To load completions for every new session, execute once:

	hubctl completion fish > ~/.config/fish/completions/hubctl.fish

You will need to start a new shell for this setup to take effect.


```
hubctl completion fish [flags]
```

#### Options

```
  -h, --help              help for fish
      --no-descriptions   disable completion descriptions
```

## hubctl completion powershell

Generate the autocompletion script for powershell

#### Synopsis

Generate the autocompletion script for powershell.

To load completions in your current shell session:

	hubctl completion powershell | Out-String | Invoke-Expression

To load completions for every new session, add the output of the above command
to your powershell profile.


```
hubctl completion powershell [flags]
```

#### Options

```
  -h, --help              help for powershell
      --no-descriptions   disable completion descriptions
```

## hubctl completion zsh

Generate the autocompletion script for zsh

#### Synopsis

Generate the autocompletion script for the zsh shell.

If shell completion is not already enabled in your environment you will need
to enable it.  You can execute the following once:

	echo "autoload -U compinit; compinit" >> ~/.zshrc

To load completions in your current shell session:

	source <(hubctl completion zsh)

To load completions for every new session, execute once:

#### Linux:

	hubctl completion zsh > "${fpath[1]}/_hubctl"

#### macOS:

	hubctl completion zsh > $(brew --prefix)/share/zsh/site-functions/_hubctl

You will need to start a new shell for this setup to take effect.


```
hubctl completion zsh [flags]
```

#### Options

```
  -h, --help              help for zsh
      --no-descriptions   disable completion descriptions
```
