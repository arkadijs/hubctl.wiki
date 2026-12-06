Prior to component deployment Hub CTL performs parameters templating in files specified in the component manifest `templates` section:

```yaml
templates:
  kind: curly  # the default, ${} templating engine
  directories:
  - config
  - app/config
  files:
  - "*.template"
  extra:
  - kind: mustache
    directories:
    - terraform
    files:
    - "*.tf.template"
  - kind: go
    files:
    - helm/values*.yaml.gotemplate
```

## Selecting files

`templates.files`, `templates.directories` and every `extra` entry take globs. A glob is a path that contains `*` or `[`; globs are matched non-recursively, relative to the component directory. The example above matches the following files:

```text
config/*.template
app/config/*.template
terraform/*.tf.template
helm/values*.yaml.gotemplate
```

- A glob in `files` is applied inside each of `directories`. Without `directories` it is applied to the component directory itself, and `files` may then include a directory part, like `helm/values*.yaml.gotemplate`.
- With `directories` but without `files`, every file of each directory (`*`) is a template.
- A `files` entry without glob characters names a single file, relative to the component directory (`directories` do not apply to it). If it has no `.template` / `.gotemplate` suffix and a file with such a suffix exists (`config.yaml.template`), that file is used.
- A glob that matches nothing is only a warning. A named file that does not exist is an error.
- `${...}` expressions are allowed in the globs and are expanded from the component parameters before the search.
- `kind` of the top-level `templates` applies to `files` and `directories` of the top level; each `extra` entry has its own `kind` (default `curly`), `files` and `directories`. Supported kinds are `curly`, `mustache` and `go`.

The result is written next to the template. A `.template` or `.gotemplate` suffix is stripped from the output file name; the output file keeps the permissions of the template. We recommend suffixing template files with `.template` or `.gotemplate` and adding the generated files to `.gitignore`. If there is no suffix to strip, the substitution is performed in place (the template file is overwritten, unless an error occurs - then it is left untouched).

## What is available in a template

During `deploy` and `undeploy` a template can refer to the component's own parameters (as they appear in the component's environment, for example `component.ingress.fqdn`, `hub.componentName`). To get parameters and the outputs of the upstream components too, render the templates by hand with `hubctl render`, see [[CTL reference|CTL-reference#hubctl-render]]. For `curly` templates, to read outputs of other components during deployment, link them to a parameter with `kind: link`, see [[Manifest-reference|Manifest-reference#mapping]].

A reference to an unknown name is an error. A file without any substitution gets a warning, "No substitutions found".

## Curly

The default kind. The parameter name is included between curly brackets `${}`, i.e. `${kubernetes.api.endpoint}`. Allowed characters in the name are letters, digits and `_ . - | : /`. Values are trimmed of leading and trailing whitespace (so a trailing newline from `fromFile` is dropped).

A component-qualified name, `${name|component}`, picks the value of the parameter of another component, see [[Manifest|Manifest#parameters-ambiguity]].

A substitution may be followed by one or more encodings or functions: `${param/encoding}`. Several of them are applied from left to right, in the order they are written: `${component.dex.passwordDb.password/bcrypt/base64}` first hashes the password and then base64-encodes the hash. An unknown name is an error. The available encodings are:

| Name | Result |
|------|--------|
| `base64` | base64 encode |
| `unbase64` | base64 decode |
| `bcrypt` | bcrypt hash of the value (differs on every run) |
| `json` | JSON; use for lists and maps, also quotes a string |
| `yaml` | YAML |
| `first` | the part before the first space |
| `parseURL` | parses a URL (adds the default port 80 or 443 to `http` / `https`) |
| `isSecure` | `true` for an `https` URL |
| `insecure` | `true` for a non-`https` URL |
| `hostname` | host of a URL, without the port |
| `port` | port of a URL, an explicit or the default one |
| `scheme` | `http` or `https` etc. |

Beware that `|` in a name is the component-qualification and `/` separates encodings, so a parameter name that contains `/` cannot be used in a template.

## Mustache

Set `kind: mustache`.

This is a simple substitution: the parameter name is enclosed in `{{}}`, exactly like `${}` of the curly kind with the same name lookup, qualified names and encodings: `{{component.cert-manager.issuerEmail}}`, `{{component.dex.password/base64}}`. No sections, partials or other Mustache features are interpreted - the file is scanned for `{{name}}` with the characters of a parameter name only, anything else is left as is.

## Go

Set `kind: go`.

Full-featured [Golang templates]. Dotted parameter names turn into nested maps and `-` in a name is replaced with `_`; a reference starts with a dot: `{{ .component.cert_manager.issuerEmail }}`. A value that is a list or a map keeps its structure so `range` and `index` work. Whitespace around string values is trimmed.

[Sprig] functions are available, and in addition:

| Function | Result |
|----------|--------|
| `bcrypt` | bcrypt hash of a string |
| `formatSubdomain` | turns a text into a DNS label: lowercase alphanumerics and dashes, starts with a letter, 63 characters at most. Optional arguments are the maximum length and the delimiter to use instead of `-` |
| `unquote`, `uquote` | removes the surrounding quotes (`'`, `"` or backtick) |

If a name is both a value and a prefix of another name (`a` and `a.b`), only one of them is available in the Go template and a warning is printed.

[Golang templates]: https://pkg.go.dev/text/template
[Sprig]: https://masterminds.github.io/sprig/
