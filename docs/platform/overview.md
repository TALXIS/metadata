# Platform overview

The TALXIS platform lets people and coding agents build Dataverse [workloads](glossary.md#workload) from source files
and check them on one machine, without a live Dataverse environment. A workload then runs on Dataverse or on the TALXIS
runtime. This page lists the TALXIS repositories, what each owns, and how they work together.

## Example

In the [support desk](../design/purpose.md#example), each step of a change uses a different repository:

| Step | Repository |
|---|---|
| A [coding agent](glossary.md#coding-agent) adds the attribute `sd_priority` to the entity `sd_ticket` with a `txc workspace` command | TALXIS/cli |
| The kernel performs that workspace edit and checks the whole workload, with no environment | TALXIS/metadata |
| `dotnet build` validates the solution and packs it as a solution nupkg | TALXIS/sdk |
| `txc` starts a local environment with sample data, which imports the solution as Dataverse would | TALXIS/cli, TALXIS/backend |
| A tester opens the app module "Support desk" and the main form of tickets | TALXIS/base-controls |
| A scenario in plain language checks that a new ticket gets a priority | TALXIS/testkit |
| The same solution imports into Dataverse, where Unified Interface shows the same form | Dataverse |

## Repositories

| Job | Repository | What it owns |
|---|---|---|
| Learn | [TALXIS/lab](https://github.com/TALXIS/lab) | A workshop that builds a workload with coding agents. Its checkpoints run the acceptance scenarios of all repositories together |
| Learn | [TALXIS/docs](https://github.com/TALXIS/docs) | The public documentation at docs.talxis.com |
| Learn | TALXIS/docs-patterns-practices, private | Patterns and practices for building workloads |
| Build | [TALXIS/cli](https://github.com/TALXIS/cli) | `txc`, the command line: workspace edits as commands, templates mapped to them, deployment, sign-in, local environments, the language server's process |
| Build | [TALXIS/sdk](https://github.com/TALXIS/sdk) | The build SDK: building, validating and packing solution projects, solution versions, and the graph of solutions the kernel loads, resolved from references |
| Build | [TALXIS/templates](https://github.com/TALXIS/templates) | The template pack |
| Build | [TALXIS/skills](https://github.com/TALXIS/skills) | Skills and plugins for coding agents in Claude Code and GitHub Copilot |
| Build | [TALXIS/agentbox](https://github.com/TALXIS/agentbox) | The container coding agents run in: tools, offline caches, the backend |
| Build | [TALXIS/ubml](https://github.com/TALXIS/ubml) | UBML, a notation for what a business needs, which gives coding agents direction |
| Understand and check | [TALXIS/metadata](https://github.com/TALXIS/metadata), the kernel | What solutions mean, as a library without a process: solution layers, effective metadata, validation, workspace edits, typed code, and the answers at its [seams](#seams). Beside it, the query library and the data packages library |
| Run | TALXIS/backend, private | The server side of the TALXIS runtime: its process, Dataverse's Web API and organization service, messages with plug-ins and business rules, records and their security, sign-in by token, environment snapshots, the agent server |
| Present | [TALXIS/base-controls](https://github.com/TALXIS/base-controls), the frontend | The UI side of the TALXIS runtime: controls, composites, the look, data and metadata providers, lint rules, and the [TALXIS host](glossary.md#talxis-host): the shell, the pages and the host services as one static website |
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
[levels of extension](https://github.com/TALXIS/base-controls/blob/master/docs/design/extending/extension-levels.md).
The frontend's UI components also run inside Unified Interface, as the frontend's topic
[Unified Interface](https://github.com/TALXIS/base-controls/blob/master/docs/design/hosting/unified-interface.md)
describes.

The kernel belongs to neither runtime, and both use it. A [local environment](glossary.md#local-environment) is the
backend on one machine.

### From an edit to the screen

Development works like a hot reload: a [saved change](glossary.md#saved-change) to source files reaches an open screen
without a restart, as the frontend's live preview. A [draft](glossary.md#draft) reaches only the editor. What a runtime
follows is a setting: saved changes when working and debugging locally, only the
[published metadata version](glossary.md#published-metadata-version) in production
([MV-19](../design/layering/metadata-versions.md#mv-19)). The hot reload holds only if every step does work in
proportion to the change, never to the size of the workload:

| Step | Does only | Rule |
|---|---|---|
| Write the source files | The lines of the component instances that changed | [WB-1](../design/loading-and-saving/writing-back.md#wb-1) |
| Build compiled content | The code projects whose sources changed, each with its own watch or build command | [CL-10](../design/serving/command-line-and-build.md#cl-10) |
| Recompute the effective metadata | What the change touches, as a metadata delta | [MV-2](../design/layering/metadata-versions.md#mv-2) |
| Regenerate code | The files whose entities or messages changed | [CG-7](../design/serving/code-generation.md#cg-7) |
| Apply it to a local environment | The changed component instances, announced by id | BWF-4 in TALXIS/backend, workspace following |
| Redraw the screen | The changed component instances; the route, the open record and unsaved input stay | [FDP-4](https://github.com/TALXIS/base-controls/blob/master/docs/design/data/data-providers.md#fdp-4) |

## Seams

The kernel meets every other program at a [seam](glossary.md#seam):

| Seam | What crosses it | Used by |
|---|---|---|
| Library API | Load, query, change, validate and write metadata | The command line, the build SDK, the backend |
| [Language features](../design/serving/language-server.md) | The same, driven by documents open in an editor | The language server, in the command line |
| [Metadata API](../design/serving/metadata-api.md) | Dataverse's Web API shapes for metadata: `EntityDefinitions`, `RelationshipDefinitions`, `GlobalOptionSetDefinitions` | The backend serves it. The frontend reads it, and on Dataverse answers it with the kernel in a web worker ([UL-8](../design/layering/user-layers.md#ul-8)) |
| Component instance records | Records of `systemform`, `savedquery`, `appmodule`, `sitemap` and similar entities, projected from the effective metadata | The backend's data API. A front end that reads other shapes gets an adapter outside the kernel |
| [Solution messages](../design/serving/solution-messages.md) | Import, upgrade, uninstall and export, with their parameters, results and refusals | The backend |
| [Workload contract](../design/serving/workload-contract.md) | What a caller can do in a workload: entities and attributes with their requirements, named queries, commands and business rules | The backend enforces it for every channel. The frontend and the agent server present it, and may evaluate a business rule early |
| [Change feed](../design/layering/metadata-versions.md) | The saved changes between two metadata versions, and each publish | The backend changes its database from it. A program that caches metadata, such as the frontend, refreshes from it |
| [Formats](../design/loading-and-saving/formats.md) and [metadata sources](../design/loading-and-saving/metadata-sources.md) | The C# types that a new format or metadata source implements | [Extensions](../design/structure/extensions.md) |
| External references | The identities of component instances, as documents outside a solution name them | Tests, scripts, plug-in code and descriptions of the business |

## Concepts that cross repositories

| Concept | Kernel | Backend | Frontend |
|---|---|---|---|
| User layers | Resolves them: [user layers](../design/layering/user-layers.md) | Stores and serves them | Lets a person change, switch and reset them: [user layers](https://github.com/TALXIS/base-controls/blob/master/docs/design/rendering/user-layers.md) |
| Configured component types | Reads and checks them: [component types](../design/metadata/component-types.md) | None | Ships the configured component types for composite definitions that only deployments change: [composite definitions](https://github.com/TALXIS/base-controls/blob/master/docs/design/rendering/composite-definitions.md) |
| Query model | Defines it: [query library](../design/libraries/query.md) | Plans queries in it | Has its own: [data providers](https://github.com/TALXIS/base-controls/blob/master/docs/design/data/data-providers.md) |
| Code apps | Generates their TypeScript types: [code generation](../design/serving/code-generation.md) | Serves their data | Hosts them: [hosts](https://github.com/TALXIS/base-controls/blob/master/docs/design/hosting/hosts.md) |

## Related

- [Glossary](glossary.md): the terms every repository uses
- [Contributing across repositories](contributing.md): the rules every repository shares, diagnostic codes included
- [Reviewing a pull request](review.md): how every pull request is checked against the documents
- [Kernel design](../design/README.md): the kernel's documents
- [Frontend design](https://github.com/TALXIS/base-controls/blob/master/docs/design/README.md): the frontend's documents
