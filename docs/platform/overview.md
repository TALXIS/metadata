# Platform overview

The TALXIS platform lets people and coding agents build Dataverse [workloads](glossary.md#workload) from source files
and check them on one machine, without a live Dataverse environment. A workload then runs on Dataverse or on the TALXIS
runtime. This page lists the TALXIS repositories, what each owns, and how they work together.

## Example

A team builds a support desk with a coding agent. Each step uses a different repository:

| Step | Repository |
|---|---|
| The agent adds the attribute `sd_priority` to the entity `sd_ticket` with a `txc workspace` command | TALXIS/cli |
| The kernel performs that workspace edit and checks the whole workload, with no environment | TALXIS/metadata |
| `dotnet build` validates the solution and packs it as a solution nupkg | TALXIS/sdk |
| `txc` starts a local environment with sample data, which imports the solution as Dataverse would | TALXIS/cli, TALXIS/backend |
| A tester opens the app module "Support desk" and the main form of tickets | TALXIS/base-controls |
| A scenario in plain language checks that a new ticket gets a priority | TALXIS/testkit |
| The same solution imports into Dataverse, where Unified Interface shows the same form | Dataverse |

## Repositories

| Job | Repository | What it owns |
|---|---|---|
| Learn | [TALXIS/lab](https://github.com/TALXIS/lab) | A workshop that builds a workload with coding agents, end to end. Its checkpoints show the acceptance scenarios of the repositories holding together |
| Learn | [TALXIS/docs](https://github.com/TALXIS/docs) | The public documentation at docs.talxis.com |
| Build | [TALXIS/cli](https://github.com/TALXIS/cli) | `txc`, the command line for people and agents: workspace edits as commands, the mapping of templates to them, deployment, signing a person in, starting a local environment, and the process of the language server |
| Build | [TALXIS/sdk](https://github.com/TALXIS/sdk) | The build SDK for MSBuild: it builds solution projects, validates them, stamps solution versions, packs solution nupkgs, and resolves references to projects and nupkgs into the graph of solutions the kernel loads |
| Build | [TALXIS/templates](https://github.com/TALXIS/templates) | The template pack: the content of the templates that create component instances |
| Build | [TALXIS/skills](https://github.com/TALXIS/skills) | Skills and plugins that teach coding agents in Claude Code and GitHub Copilot to build workloads |
| Build | [TALXIS/agentbox](https://github.com/TALXIS/agentbox) | The container coding agents run in, with the tools and their offline caches, the backend included |
| Build | [TALXIS/ubml](https://github.com/TALXIS/ubml) | UBML, a notation that describes what a business needs, to give coding agents direction |
| Understand and check | [TALXIS/metadata](https://github.com/TALXIS/metadata), the kernel | What solutions mean: component types, solution layers, effective metadata, dependencies and validation. Also workspace edits, user layers, typed code, and the answers of the metadata API, the solution messages, the language features and the workload contract, with no process of its own. The query library and the data packages library live beside it |
| Run | TALXIS/backend, private | The server side of the TALXIS runtime: its process, Dataverse's Web API and organization service, one pipeline of messages with plug-ins and business rules, records in a database provisioned from the change feed, security on records, sign-in by token, environment snapshots, stored user layers, and a server through which agents use a workload |
| Present | [TALXIS/base-controls](https://github.com/TALXIS/base-controls), the frontend | The UI side of the TALXIS runtime: field controls, composites, pages, the shell, host services, the look, data and metadata providers in the browser, guardrails for code that extends it, and the TALXIS host |
| Test | [TALXIS/testkit](https://github.com/TALXIS/testkit) | UI tests written in plain language, with their step bindings, run against every host |

Three concerns belong to none of these repositories:

- Flows run in a separate service with a repository of its own, never in the backend. On Dataverse, Power Automate runs
  them.
- An editor extension, in its own repository, starts the language server when it finds a solution manifest.
- One deployment of a host, with its addresses, identity provider and tenant settings, belongs to the workload that
  deploys it.

## The TALXIS runtime

A [runtime](glossary.md#runtime) is what a workload is deployed to and doesn't modify. Dataverse with its own UI,
Unified Interface, is one runtime. The backend and the frontend together are the TALXIS runtime. A workload reaches the
TALXIS runtime through metadata and the frontend's
[levels of extension](https://github.com/TALXIS/base-controls/blob/master/docs/design/extending/extension-levels.md),
and changes nothing in it.

The kernel belongs to neither runtime: both use it to understand a workload. The frontend can run the kernel in a
browser, behind its metadata provider, for example to apply user layers on Dataverse. The frontend's UI components also
run inside Unified Interface, as the frontend's topic
[Unified Interface](https://github.com/TALXIS/base-controls/blob/master/docs/design/hosting/unified-interface.md)
describes.

A local environment is the backend on one machine, with a small database and sample data. It stands in for a Dataverse
environment in tests and prototypes.

## Seams

The kernel meets every other program at a [seam](glossary.md#seam):

| Seam | What crosses it | Used by |
|---|---|---|
| Library API | Load, query, change, validate and write metadata | The command line, the build SDK, the backend |
| [Language features](../design/serving/language-server.md) | The same, driven by documents open in an editor | The language server, in the command line |
| [Metadata API](../design/serving/metadata-api.md) | Dataverse's Web API shapes for metadata: `EntityDefinitions`, `RelationshipDefinitions`, `GlobalOptionSetDefinitions` | The backend serves it, and the frontend reads it |
| Component instance records | Records of `systemform`, `savedquery`, `appmodule`, `sitemap` and similar entities, projected from the effective metadata | The backend's data API. A front end that reads other shapes gets an adapter outside the kernel |
| [Solution messages](../design/serving/solution-messages.md) | Import, upgrade, uninstall and export, with their parameters, results and refusals | The backend |
| [Workload contract](../design/serving/workload-contract.md) | What a caller can do in a workload: entities and attributes with their requirements, named queries, commands and business rules | The backend enforces it, and the frontend and the server for agents present it, so a business rule holds on every channel |
| [Change feed](../design/layering/metadata-versions.md) | What changed between two metadata versions | The backend changes its database from it. A program that caches metadata, such as the frontend, refreshes from it |
| [Formats](../design/loading-and-saving/formats.md) and [metadata sources](../design/loading-and-saving/metadata-sources.md) | The C# types that a new format or metadata source implements | [Extensions](../design/structure/extensions.md) |
| External references | The identities of component instances, as documents outside a solution name them | Tests, scripts, plug-in code and descriptions of the business |

## Concepts that cross repositories

| Concept | Kernel | Backend | Frontend |
|---|---|---|---|
| User layers | Resolves them: [user layers](../design/layering/user-layers.md) | Stores and serves them | Lets a person change, switch and reset them: [user layers](https://github.com/TALXIS/base-controls/blob/master/docs/design/rendering/user-layers.md) |
| Configured component types | Reads and checks them: [component types](../design/metadata/component-types.md) | None | Ships the configured component types of its composite definitions: [composite definitions](https://github.com/TALXIS/base-controls/blob/master/docs/design/rendering/composite-definitions.md) |
| Query model | Defines it: [query library](../design/libraries/query.md) | Plans queries in it | Has its own: [data providers](https://github.com/TALXIS/base-controls/blob/master/docs/design/data/data-providers.md) |
| Code apps | Generates their TypeScript types: [code generation](../design/serving/code-generation.md) | Serves their data | Hosts them: [hosts](https://github.com/TALXIS/base-controls/blob/master/docs/design/hosting/hosts.md) |

## Related

- [Glossary](glossary.md): the terms every repository uses
- [Contributing across repositories](contributing.md): the rules every repository shares, diagnostic codes included
- [Reviewing a pull request](review.md): how every pull request is checked against the documents
- [Kernel design](../design/README.md): the kernel's documents
- [Frontend design](https://github.com/TALXIS/base-controls/blob/master/docs/design/README.md): the frontend's documents
