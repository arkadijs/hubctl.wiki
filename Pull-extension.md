Significant number of infrastructure components supposed to be reusable. Reusable component could be maintained in a central repository and embedded into stack's source code repository with [Git subtree] while still maintaining link to upstream.

```yaml
components:
- name: backend-ecr
  source:
    dir: components/ecr
    git:
      remote: 'https://github.com/agilestacks/components.git'
      ref: master
      subDir: ecr  # `git subtree split` will be used to extract relevant commits
- name: tls-host-controller
  source:
    dir: components/tls-host-controller
    git:
      remote: 'https://github.com/agilestacks/tls-host-controller.git'
      ref: master
```

Use `hubctl pull` to add and update subtrees. It reads the `components[].source.git` stanzas of `hub.yaml`, prints the `git` commands needed and runs them (the commands are piped to `bash`; use `--show` to only print them):

```shell
hubctl pull
hubctl pull -c tls-host-controller
hubctl pull --show
hubctl pull --help
```

Options: `-c`, `--components <name>,...` limits the operation to the listed components; `-s`, `--show` shows the commands without executing them. An optional `hub.yaml` path and a worktree directory can be given as arguments; see `hubctl pull --help`.

Requirements: `git`, `bash`, and Node.js with NPM - the extension's Node.js dependencies are installed by `hubctl extensions install` / `update` when `npm` is found; otherwise those commands print a notice that `hubctl pull` is not available. Run it from inside the Git repository of your stack.

[Git subtree]: https://www.atlassian.com/git/tutorials/git-subtree
