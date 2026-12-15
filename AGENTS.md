# Working on TALXIS Platform Metadata

Instructions for every coding agent and every agent session that works in this repository, the kernel. Read this file
first.

## Required reading

| Order | Document | Content |
|---|---|---|
| 1 | [docs/design/README.md](docs/design/README.md) | The index of the design documents: the target the code converges on. They take precedence over an issue, a pull request description or another document |
| 2 | [docs/design/review.md](docs/design/review.md) | What the review of every pull request checks |
| 3 | [docs/platform/glossary.md](docs/platform/glossary.md) | One term for each concept, shared with the backend and the frontend |
| 4 | [docs/code-rules.md](docs/code-rules.md) | The code rules and the checks that enforce them |
| 5 | [docs/platform/contributing.md](docs/platform/contributing.md) | The rules every TALXIS repository shares |

## Checks

These rules about checks bind every change an agent makes. Each links to its full text.

- DO NOT weaken a check to pass it: no check switched off or lowered, no suppressed diagnostic, no edited baseline or
  banned symbol list ([CN-7](docs/platform/contributing.md#cn-7))
- DO redesign the change when a check blocks it. If the check seems wrong, say so in the pull request and leave it
  failing ([CN-8](docs/platform/contributing.md#cn-8))
- DO change checks, baselines, banned symbol lists and public API files only with a review by the maintainers
  ([CN-9](docs/platform/contributing.md#cn-9))
- DO add a new code rule together with its check ([CN-10](docs/platform/contributing.md#cn-10))
- DO run `dotnet build` and `dotnet test` before you finish ([Build and test](CONTRIBUTING.md#build-and-test))
