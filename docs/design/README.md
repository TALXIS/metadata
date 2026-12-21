# Kernel design documents

The kernel's design documents describe where the kernel will end up. The code converges on them, and a review of every
pull request checks the change against their rules ([Review](review.md)).

Each topic answers one question under the [topic headings](../platform/writing-documents.md#topic-headings). Each rule
has an anchor that a review comment cites, such as [CT-8](metadata/component-types.md#ct-8).

The documents describe the target, never the code as it is. What the code still lacks is in [Gaps](../gaps.md), and the
order of work is in [Roadmap](../roadmap.md). The design documents take precedence over an issue, a pull request
description or any other document. An error in them is corrected in a pull request of its own.

## Start here

| Page | Covers |
|---|---|
| [Purpose](purpose.md) | What the kernel is for, who uses it, what it leaves to other repositories, and the support desk of the examples |
| [Principles](principles.md) | The stances that decide a design question anywhere in the kernel, and what counts as evidence of Dataverse's behavior |
| [Review](review.md) | The questions a review of a kernel pull request asks, beside those every repository asks |

## How the parts fit

Metadata passes through the kernel in steps, from the inputs to the programs that read the result:

| Step | Done by |
|---|---|
| 1. The resolved graph: the solutions of a [workspace](../platform/glossary.md#solutions-and-metadata) and what they depend on, from source files, solution nupkgs, a live environment or edits in memory | [Metadata sources](loading-and-saving/metadata-sources.md), the build integration |
| 2. Contributions: what each solution says about each component instance | [Format packages](loading-and-saving/formats.md) |
| 3. [Solution layers](../platform/glossary.md#layers), in import order | Core package |
| 4. The [effective metadata](../platform/glossary.md#solutions-and-metadata), one [metadata version](../platform/glossary.md#solutions-and-metadata) at a time | Core package |
| 5. The dependency graph and the diagnostics | Core package, validation rules |
| 6. Answers to other programs: the language server, the metadata API, the workload contract, generated code | [Consumers](../platform/glossary.md#code-structure), through API packages and generators |

Each step is a pure function of the output of the step before it, and knows nothing of the steps that read its output.

## Metadata

| Topic | Covers |
|---|---|
| [Component types](metadata/component-types.md) | Built-in and configured component types, when to add one, and the C# classes that represent them |
| [Configured component types](metadata/configured-component-types.md) | An entity made solution-aware: the settings its author chooses, the files an export writes, and where code can hook in |
| [Solutions](metadata/solutions.md) | A solution's manifest, its publisher and prefixes, and solution versions |
| [Component instances](metadata/component-instances.md) | A component instance in memory: its values, its subcomponents, and which values are behavior or presentation |
| [Component elements](metadata/component-elements.md) | The parts inside a component instance, such as the tabs and sections of a form, and how each is identified |
| [Labels](metadata/labels.md) | Text in every language: how labels are held, the base language, and how translations are read and written |

## Loading and saving

| Topic | Covers |
|---|---|
| [Workspace](loading-and-saving/workspace.md) | The solutions a repository builds and every solution they depend on, read, checked and changed together |
| [Metadata sources](loading-and-saving/metadata-sources.md) | Source files, solution nupkgs, solution zips and live environments, and how they are combined |
| [Formats](loading-and-saving/formats.md) | How a format package reads files into the contributions of one solution and writes them back |
| [Solution nupkgs](loading-and-saving/solution-nupkgs.md) | A solution that travels between repositories as a nupkg, and what a consumer gets from it |
| [Writing back](loading-and-saving/writing-back.md) | A change in memory written to disk: only what changed, all or nothing, with no noise in the diff |
| [Metadata snapshots](loading-and-saving/metadata-snapshots.md) | Effective metadata in static storage, read by the kernel in the browser, progressively or completely |

## Layering

| Topic | Covers |
|---|---|
| [Solution layers](layering/solution-layers.md) | How the solutions in an environment stack up for each component instance, managed and unmanaged |
| [Merging](layering/merging.md) | How the solution layers of one component instance combine, by its layer merge behavior |
| [Managed properties](layering/managed-properties.md) | Which customizations a managed solution allows on its component instances |
| [User layers](layering/user-layers.md) | Changes that a user or a team makes to forms and views for themselves, above the solution layers |
| [Effective metadata](layering/effective-metadata.md) | The result of merging every solution layer, which a runtime uses, and how it is kept current |
| [Dependencies](layering/dependencies.md) | Which component instances need which others, how the kernel finds them, and what they prevent |
| [Metadata versions](layering/metadata-versions.md) | Metadata versions, metadata deltas, comparing two states, and the change feed |

## Changing

| Topic | Covers |
|---|---|
| [Workspace edits](changing/workspace-edits.md) | One named change by a person, a template or a coding agent, applied and checked in memory before any file is written |
| [Solution operations](changing/solution-operations.md) | Import, update, upgrade, patch, uninstall and export, and the state an environment keeps between them |

## Checking

| Topic | Covers |
|---|---|
| [Diagnostics](checking/diagnostics.md) | A problem reported with its diagnostic code, severity and location, and the workspace edit that fixes it |
| [Validation rules](checking/validation-rules.md) | The checks over a workspace and its effective metadata, what each may read, and those that hold only on Dataverse |

## Serving

| Topic | Covers |
|---|---|
| [Metadata API](serving/metadata-api.md) | Dataverse's metadata requests answered from source files, a live environment or both, on a server or in a browser |
| [Solution messages](serving/solution-messages.md) | The requests that import, export and uninstall solutions, answered by an API package of the kernel |
| [Language server](serving/language-server.md) | What is wrong right after a change, told to an editor or a coding agent, and the fixes it can apply |
| [Workload contract](serving/workload-contract.md) | What a workload offers to people and AI agents, described once for every front end, API and conversation |
| [Code generation](serving/code-generation.md) | Typed C# and TypeScript code from the effective metadata, and what that code may rely on |
| [Command line and build](serving/command-line-and-build.md) | What the command line and the build SDK take from the kernel, and what they keep for themselves |

## Structure

| Topic | Covers |
|---|---|
| [Nupkgs](structure/nupkgs.md) | How the kernel's code is split into nupkgs, and what each may know and depend on |
| [Extensions](structure/extensions.md) | How another library adds checks, file formats or support for another runtime without a change to the kernel |
| [Performance and portability](structure/performance.md) | The budgets the kernel meets, and the runtimes it runs on, from .NET Framework to WebAssembly in a browser |

## Platform component types

The folder `platform-component-types` holds what Dataverse's server code does for particular
[platform component types](../platform/glossary.md#platform-component-type), which the kernel reproduces for existing
solutions.

| Topic | Covers |
|---|---|
| [Form, sitemap and app module differences](platform-component-types/form-sitemap-and-app-module-differences.md) | The changes to a form, a sitemap or an app module that a solution stores over a managed layer, and how they are applied |
| [Option sets, security roles and ribbons](platform-component-types/option-sets-security-roles-and-ribbons.md) | The rules of their own by which their solution layers resolve |
| [Dependencies that Dataverse tracks for each component type](platform-component-types/tracked-dependencies.md) | The references of each platform component type that make a dependency |

## Libraries

The kernel doesn't depend on these libraries ([PR-12](principles.md#pr-12)).

| Topic | Covers |
|---|---|
| [Query library](libraries/query.md) | How the query library reads, checks and rewrites FetchXML and OData queries |
| [Data packages library](libraries/data-packages.md) | The data packages of the Configuration Migration tool, read and checked against the effective metadata |
