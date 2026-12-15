# Working on TALXIS Platform Metadata

Instructions for every coding agent and every agent session that works in this repository, the kernel. Read this file
first.

## Required reading

Read the [design documents](docs/design/README.md), the [code rules](docs/code-rules.md) and
[contributing](docs/platform/contributing.md) first. Use the terms of the [glossary](docs/platform/glossary.md).

## Checks

- DO follow the [rules for checks](docs/platform/contributing.md#checks): never weaken a check to make a change pass. If
  a check seems wrong, say so in the pull request and leave it failing
- DO run `dotnet build` and `dotnet test` before you finish ([Build and test](CONTRIBUTING.md#build-and-test))
