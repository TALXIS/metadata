# TALXIS repositories

The TALXIS platform lets people and coding agents build Dataverse [workloads](glossary.md#workload) from source files
and check them on one machine, without a live Dataverse environment. A workload then runs on Dataverse or on the TALXIS
runtime. This page lists the TALXIS repositories and what each owns.

## Example

In the [support desk](../design/purpose.md#example), each step of a change uses a different repository:

| Step | Repository |
|---|---|
| A [coding agent](glossary.md#coding-agent) adds the attribute `sd_priority` to the entity `sd_ticket` with a `txc workspace` command | TALXIS/cli |
| The kernel performs that workspace edit and checks the whole workload, with no environment | TALXIS/metadata |
| `dotnet build` validates the solution and packs it as a solution nupkg | TALXIS/sdk |
| `txc` starts a local environment with sample data, which imports the solution as Dataverse would | TALXIS/cli, TALXIS/backend |
| A tester opens the app module "Support desk" and the main form of tickets | TALXIS/frontend |
| A scenario in plain language checks that a new ticket gets a priority | TALXIS/testkit |
| The same solution imports into Dataverse, where Unified Interface shows the same form | Dataverse |

## Repositories

| Job | Repository | What it owns |
|---|---|---|
| Learn | [TALXIS/lab](https://github.com/TALXIS/lab) | A workshop that builds a workload with coding agents. Its checkpoints run the acceptance scenarios of all repositories together |
| Learn | [TALXIS/docs](https://github.com/TALXIS/docs) | The public documentation at docs.talxis.com |
| Learn | TALXIS/docs-patterns-practices, private | Patterns and practices for building workloads |
| Build | [TALXIS/cli](https://github.com/TALXIS/cli) | `txc`, the command line. Against Dataverse alone: sign-in, environments, solutions, schema, records, settings, users and roles. With source files: workspace edits as commands, templates mapped to them, deployment, local environments with the [local process](glossary.md#local-process) they run in, the language server's process. The MCP server offers both to coding agents |
| Build | [TALXIS/sdk](https://github.com/TALXIS/sdk) | The build SDK: building, validating and packing solution projects, building code projects, solution versions, and the graph of solutions the kernel loads, resolved from references |
| Build | [TALXIS/templates](https://github.com/TALXIS/templates) | The template pack |
| Build | [TALXIS/skills](https://github.com/TALXIS/skills) | Skills and plugins for coding agents in Claude Code and GitHub Copilot |
| Build | [TALXIS/agentbox](https://github.com/TALXIS/agentbox) | A place ready for coding agents to work in, as a container image or a setup script: tools, offline caches, the backend. No other repository requires it |
| Build | [TALXIS/ubml](https://github.com/TALXIS/ubml) | UBML, a notation for what a business needs, which gives coding agents direction |
| Understand and check | [TALXIS/metadata](https://github.com/TALXIS/metadata), the kernel | What solutions mean, as a library without a process: solution layers, effective metadata, validation, workspace edits, typed code, and the answers at its [seams](interfaces-between-repositories.md#seams). Beside it, the query library and the data packages library |
| Run | TALXIS/backend, private | The server side of the TALXIS runtime: the nupkgs that the local process loads, the hosted service, Dataverse's Web API and organization service, messages with plug-ins and business rules, records and their security, sign-in by token, environment snapshots, the agent server |
| Present | [TALXIS/frontend](https://github.com/TALXIS/frontend), the frontend | The UI side of the TALXIS runtime: controls, composites, the look, data and metadata providers, lint rules, and the [TALXIS host](glossary.md#talxis-host): the shell, the pages and the host services as one static website |
| Test | [TALXIS/testkit](https://github.com/TALXIS/testkit) | UI tests in plain language, with their step bindings, run against every host |
| Prototype | TALXIS/designkit, private | Clickable prototypes from solution source files, rendered with the frontend on sample data |

These concerns belong to none of the repositories above:

| Concern | Where it lives |
|---|---|
| Flows | A separate service with a repository of its own, never the backend. On Dataverse, Power Automate runs them |
| Connectors to other services, and the [connector gateway](glossary.md#connector-gateway) | The connectors repository (planned) |
| An editor extension, which connects an editor to the language server through the command line | A repository of its own |
| One deployment of a host: its addresses, identity provider and tenant settings | The workload that deploys it |

## The TALXIS runtime

The backend and the frontend together are the TALXIS [runtime](glossary.md#runtime). A workload reaches it through
metadata and the frontend's
[levels of extension](https://github.com/TALXIS/frontend/blob/master/docs/design/extending/extension-levels.md). The
frontend's UI components also run inside Unified Interface, as the frontend's topic
[Unified Interface](https://github.com/TALXIS/frontend/blob/master/docs/design/hosts/unified-interface.md)
describes.

Which runtime a workload is deployed to and which tools a team builds it with are two separate choices. A workload that
runs on Dataverse with Power Apps gets every development tool: the command line, the build SDK, the language server and
the local stack. The team tries it on one machine, and deploys it to Dataverse, where Unified Interface draws its
screens.

The kernel belongs to neither runtime, and both use it. A [local environment](glossary.md#local-environment) is the
backend on one machine, for a workload of either runtime.

## Related

- [Interfaces between repositories](interfaces-between-repositories.md#seams): how the repositories work together
- [From an edit to the screen](local-development/from-edit-to-screen.md): what each step of a hot reload does
- [Glossary](glossary.md): the terms every repository uses
- [Contributing across repositories](../contributing/README.md): the rules every repository shares
- [Kernel design](../design/README.md): the kernel's documents
- [Command line design](https://github.com/TALXIS/cli/blob/master/docs/design/README.md): the documents of the command
  line
- [Build SDK design](https://github.com/TALXIS/sdk/blob/master/docs/design/README.md): the documents of the build SDK
- [Frontend design](https://github.com/TALXIS/frontend/blob/master/docs/design/README.md): the frontend's documents
