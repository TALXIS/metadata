# Kernel design documents

The kernel's design documents describe where the kernel will end up. The code converges on them, and a review of every
pull request checks the change against their rules ([Review questions](review-questions.md)).

Each topic answers one question under the [topic headings](../contributing/writing-a-page.md#topic-headings). Each rule
has an anchor that a review comment cites, such as [CLS-5](metadata/component-types-in-csharp.md#cls-5).

The documents describe the target, never the code as it is. What the code still lacks is in [Gaps](../gaps.md), and the
order of work is in [Roadmap](../roadmap.md). The design documents take precedence over an issue, a pull request
description or any other document. An error in them is corrected in a pull request of its own.

## Start here

| Page | Covers |
|---|---|
| [Purpose](purpose.md) | What the kernel is for, who uses it, what it leaves to other repositories, and the support desk of the examples |
| [Principles](principles.md) | The stances that decide a design question anywhere in the kernel |
| [Recording Dataverse behavior](../contributing/recording-dataverse-behavior.md) | What counts as evidence of Dataverse's behavior |
| [Review questions](review-questions.md) | The questions a review of a kernel pull request asks, beside those every repository asks |

## How the parts fit

Metadata passes through the kernel in steps, from the inputs to the programs that read the result:

| Step | Done by |
|---|---|
| 1. The resolved graph: the solutions of a [workspace](../platform/glossary.md#solutions-and-metadata) and what they depend on, from source files, solution nupkgs, a live environment or edits in memory | [Metadata sources](workspace/metadata-sources.md), the build integration |
| 2. Contributions: what each solution says about each component instance | [Format packages](formats/format-packages.md) |
| 3. [Solution layers](../platform/glossary.md#layers), in import order | Core package |
| 4. The [effective metadata](../platform/glossary.md#solutions-and-metadata), one [metadata version](../platform/glossary.md#solutions-and-metadata) at a time | Core package |
| 5. The dependency graph and the diagnostics | Core package, validation rules |
| 6. Answers to other programs: the language server, the metadata API, the workload contract, generated code | [Consumers](../platform/glossary.md#code-structure), through API packages and generators |

Each step is a pure function of the output of the step before it, and knows nothing of the steps that read its output.

## Metadata

What the kernel holds in memory.

| Page | Holds |
|---|---|
| [Solutions](metadata/solutions.md) | A solution's manifest, its publisher and prefixes, and solution versions |
| [Component types](metadata/component-types.md) | What a component type definition says, and the registry that holds them |
| [Kinds of component types](metadata/kinds-of-component-types.md) | Platform, transitional and configured component types, and which of them the kernel has built in |
| [Adding a component type](metadata/adding-a-component-type.md) | When a new component type is justified, and what to use otherwise |
| [Component types in C#](metadata/component-types-in-csharp.md) | The C# classes of component types, one folder for each |
| [Component instances](metadata/component-instances.md) | A component instance in memory: its identity and its values |
| [Subcomponents](metadata/subcomponents.md) | Component instances that belong to another one, and those with solution layers of their own |
| [Behavior and presentation](metadata/behavior-and-presentation.md) | Which values change what a workload does, and which only how it looks |
| [Origin of a component instance](metadata/origin-of-a-component-instance.md) | The place in the source that each component instance came from |
| [Component elements](metadata/component-elements.md) | The parts inside a component instance, such as the tabs of a form, and how each is identified |
| [Labels](metadata/labels.md) | Text in every language: how labels are held, read and written |

## Configured component types

An entity that a solution makes a component type.

| Page | Holds |
|---|---|
| [Configured component types](configured-component-types/configured-component-types.md) | What makes an entity a component type, and what the kernel reads of it |
| [Component type settings](configured-component-types/component-type-settings.md) | What its author chooses: export key, file format, file scope, layering and soft delete |
| [Exported files](configured-component-types/exported-files.md) | The files an export writes for its component instances |
| [Lifecycle plug-ins](configured-component-types/lifecycle-plug-ins.md) | Where plug-in code can hook into its import, export and uninstall |

## Platform component types

What Dataverse's server code does for particular
[platform component types](../platform/glossary.md#platform-component-type), which the kernel reproduces for existing
solutions.

| Page | Holds |
|---|---|
| [Form differences](platform-component-types/form-differences.md) | What the difference of a form holds: marks, ordinals, and how its nodes are matched and placed |
| [Form merging](platform-component-types/form-merging.md) | How the solution layers of a form merge, and the conflicts tab |
| [Form differences in a workspace](platform-component-types/form-differences-in-a-workspace.md) | When the kernel computes the difference of a form, and when it applies one |
| [Sitemap differences](platform-component-types/sitemap-differences.md) | The changes to a sitemap over a managed layer |
| [App modules](platform-component-types/app-modules.md) | The changes to an app module over a managed layer, and how its solution layers merge |
| [Option sets](platform-component-types/option-sets.md) | How the options of every managed layer combine |
| [Security roles](platform-component-types/security-roles.md) | What an import does to a custom and to a predefined security role |
| [Ribbons](platform-component-types/ribbons.md) | How each part of a ribbon customization resolves |
| [Tracked dependencies](platform-component-types/tracked-dependencies.md) | The references of each platform component type that make a dependency |

## Workspace

What is loaded together, and where it comes from.

| Page | Holds |
|---|---|
| [Workspace](workspace/workspace.md) | The solutions a repository builds, loaded with every solution they depend on |
| [Workspace dependencies](workspace/workspace-dependencies.md) | How a solution being built declares what it depends on, also across vendors and customers |
| [Metadata sources](workspace/metadata-sources.md) | Source files, solution nupkgs, solution zips and live environments |
| [Captures of environments](workspace/captures-of-environments.md) | Metadata loaded from a live environment, refreshed and combined with source files |
| [Solution nupkgs](workspace/solution-nupkgs.md) | A solution that travels between repositories as a nupkg |
| [Dataverse's own solutions](workspace/dataverses-own-solutions.md) | Dataverse's own solutions, shipped as metadata-only solution nupkgs |
| [What a workspace can answer](workspace/what-a-workspace-can-answer.md) | Which questions the loaded metadata can answer, and when the answer is unknown |

## Formats

How metadata is read from files and written to them.

| Page | Holds |
|---|---|
| [Solution formats](formats/solution-formats.md) | Which file formats a solution comes in |
| [Format packages](formats/format-packages.md) | How a format package reads files into contributions and writes them back |
| [SolutionPackager layout](formats/solutionpackager-layout.md) | Where each component type goes in the folder SolutionPackager writes |
| [Managed and unmanaged builds](formats/managed-and-unmanaged-builds.md) | Both kinds of solution zip packed from the same source files |
| [Writing back](formats/writing-back.md) | A change in memory written to disk: only what changed, all or nothing |
| [Metadata snapshots](formats/metadata-snapshots.md) | Effective metadata as files in static storage, read by the kernel in the browser |

## Layering

How the solutions of an environment become one result.

| Page | Holds |
|---|---|
| [Solution layers](layering/solution-layers.md) | The stack of solution layers of each component instance |
| [Solution layer order](layering/solution-layer-order.md) | What decides the order of the managed layers in a workspace |
| [As developed and as installed](layering/as-developed-and-as-installed.md) | The two projections of the same solutions: while one is developed, and once all are installed |
| [Uninstalling and deleting](layering/uninstalling-and-deleting.md) | What stays when a solution is uninstalled or a component instance is deleted |
| [Merging](layering/merging.md) | How the solution layers of one component instance combine, by its layer merge behavior |
| [Managed properties](layering/managed-properties.md) | Which customizations a managed solution allows on its component instances |
| [User layers](layering/user-layers.md) | Changes that a user or a team makes for themselves, above the solution layers |
| [What a user layer may change](layering/what-a-user-layer-may-change.md) | The changes a user layer may hold, and those that deployed metadata enforces |
| [Effective metadata](layering/effective-metadata.md) | The result of merging every solution layer, the same for every consumer |

## Dependencies

What needs what, and what that prevents.

| Page | Holds |
|---|---|
| [Dependency graph](dependencies/dependency-graph.md) | Which component instances need which others, and what the graph is used for |
| [Dependencies between solutions](dependencies/dependencies-between-solutions.md) | What a solution must declare, and what blocks an uninstall |
| [References from outside a solution](dependencies/references-from-outside-a-solution.md) | Tests, scripts and process descriptions that name component instances |

## Metadata versions

How metadata changes over time.

| Page | Holds |
|---|---|
| [Metadata versions](versions/metadata-versions.md) | A chain of immutable metadata versions, and the one way a change enters it |
| [Change feed](versions/change-feed.md) | What tells other programs which component instances changed |
| [Draft, saved and published](versions/draft-saved-and-published.md) | The three states of a change, and which of them a runtime follows |
| [Comparing states](versions/comparing-states.md) | Two states compared in component instances: review, drift and upgrade preview |
| [Compiled content](versions/compiled-content.md) | Scripts, bundles and assemblies in the change feed, by content hash |

## Changing

How a workload or an environment is changed.

| Page | Holds |
|---|---|
| [Workspace edits](changing/workspace-edits.md) | One named change, applied and checked in memory before any file is written |
| [Target solution](changing/target-solution.md) | Which solution a workspace edit changes, and when it writes a difference |
| [Solution operations](changing/solution-operations.md) | Import, update, upgrade, patch, uninstall and export |
| [State of an environment](changing/state-of-an-environment.md) | What the kernel keeps between two solution operations |
| [Delta solutions](changing/delta-solutions.md) | A solution made of only what changed |

## Checking

How a problem is found and reported.

| Page | Holds |
|---|---|
| [Diagnostics](checking/diagnostics.md) | A problem reported with its diagnostic code, severity and location |
| [Validation rules](checking/validation-rules.md) | The checks over a workspace, what each may read, and those that hold only on Dataverse |

## Serving

What other programs get from the kernel.

| Page | Holds |
|---|---|
| [Metadata API](apis-and-tools/metadata-api.md) | Dataverse's metadata requests, answered on a server or in a browser |
| [Solution messages](apis-and-tools/solution-messages.md) | The requests that import, export and uninstall solutions |
| [Language server](apis-and-tools/language-server.md) | The language features: what is wrong right after a change, told to an editor or a coding agent |
| [Workload contract](apis-and-tools/workload-contract.md) | What a workload offers to people and AI agents, described once for every channel |
| [Code generation](apis-and-tools/code-generation.md) | Typed C# and TypeScript code from the effective metadata |
| [Command line and build](apis-and-tools/command-line-and-build.md) | What the command line and the build SDK take from the kernel |
| [Build steps](apis-and-tools/build-steps.md) | What a build changes in metadata, each change a step of the kernel |

## Libraries

The kernel doesn't depend on the query library and the data packages library ([PR-12](principles.md#pr-12)).

| Page | Holds |
|---|---|
| [Query library](libraries/query-library.md) | How FetchXML and OData queries are read |
| [FetchXML checks](libraries/fetchxml-checks.md) | What stored FetchXML must hold to be valid |
| [Query diagnostic codes](libraries/query-diagnostic-codes.md) | The ranges of the `TXQ` codes |
| [Data packages library](libraries/data-packages-library.md) | How the data packages of the Configuration Migration tool are read and written |
| [Data package checks](libraries/data-package-checks.md) | What is checked in a data package, code by code |
| [Dataverse access library](libraries/dataverse-access-library.md) | The one library that signs in to Dataverse and talks with it |

## Structure

How the code is organized.

| Page | Holds |
|---|---|
| [Nupkgs](structure/nupkgs.md) | How the kernel's code is split into nupkgs, and what each may know |
| [Extensions](structure/extensions.md) | How another library adds checks, file formats or support for another runtime |
| [Performance](structure/performance.md) | The budgets the kernel meets |
| [Supported runtimes](structure/supported-runtimes.md) | The runtimes the kernel runs on, from .NET Framework to WebAssembly in a browser |
