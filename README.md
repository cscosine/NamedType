# NamedType

Strong types for C++ (header-only): the cscosine copy of
[joboccara/NamedType](https://github.com/joboccara/NamedType), built and released by
[third_party_base_libs](https://github.com/cscosine/third_party_base_libs). Upstream's README:
[README.upstream.md](README.upstream.md); where this copy comes from and what we changed:
[cscosine/README.md](cscosine/README.md). The upstream files are kept as they are: no hook touches them (the
`exclude:` of `.pre-commit-config.yaml`).

<!-- cs-template:begin (this block is owned by cs-project-template: do not edit; the rest of the file is the project's) -->
## Getting started

NamedType is built by the project that consumes it: no setup or build CI of its own. Formatting and checks:
`pre-commit install` once, then `pre-commit run --all-files` (also run by `.github/workflows/checks.yml`).

The shared files (setup, checks, CI, agent rules) come from
[cs-project-template](https://github.com/cscosine/cs-project-template); to bring them to its latest version, on a
branch: `copier update --defaults`.

## Working in VS Code

```bash
./open-code.sh [filter]       # Windows: .\open-code.ps1 [filter]
```

It opens VS Code on a build made by the project that builds NamedType; the filter, a part of its name (`gcc`),
chooses among several. For the first time in a window, the tests and the debugger refer to
[Working in VS Code](https://github.com/cscosine/cs-project-template/blob/main/docs/vscode.md).
<!-- cs-template:end -->
