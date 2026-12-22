# Roadmap

The roadmap gives the order of the kernel's milestones. Each milestone lists the topics of the
[design](design/README.md) and of [local development](platform/local-development/running-the-local-stack.md) it reaches
and the part of each topic it adds. A milestone is done when the Acceptance scenarios of those parts hold.

The roadmap carries no dates and no status. What the code still lacks is in [Gaps](gaps.md), by milestone; work in
flight is in the issue tracker.

Each milestone starts with a thin slice ([GAP-5](contributing/design-gaps-and-roadmap.md#gap-5)).

Milestones 1 to 4 build on each other. Milestones 5 to 9 are ordered by what they depend on, and can overlap.

## 1. Metadata without files

The metadata needs no folder to come from and no document to be written from. Component types are known by name, and
readers and writers work on file sets, one of them in memory.

| Topic | Part this milestone adds |
|---|---|
| [Component types](design/metadata/component-types.md) | Identified by name, a registry for each workspace |
| [Component types in C#](design/metadata/component-types-in-csharp.md) | All but creating the component instances of every component type |
| [Component instances](design/metadata/component-instances.md) | All |
| [Subcomponents](design/metadata/subcomponents.md) | All but sub-parts with solution layers of their own |
| [Origin of a component instance](design/metadata/origin-of-a-component-instance.md) | All |
| [Component elements](design/metadata/component-elements.md) | All |
| [Format packages](design/formats/format-packages.md) | The SolutionPackager folder |
| [SolutionPackager layout](design/formats/solutionpackager-layout.md) | All |
| [Writing back](design/formats/writing-back.md) | All |
| [Metadata sources](design/workspace/metadata-sources.md) | File sets |
| [Diagnostics](design/checking/diagnostics.md) | One C# type for every check |
| [Nupkgs](design/structure/nupkgs.md) | All |
| [Dataverse access library](design/libraries/dataverse-access-library.md) | All |

## 2. Whole-workload workspace

A workspace holds the solutions being built and everything they depend on, layered the way an environment would hold
them. The kernel resolves the effective metadata and the dependency graph over all of them, offline except where a live
environment is the metadata source.

| Topic | Part this milestone adds |
|---|---|
| [Workspace](design/workspace/workspace.md) | All |
| [Workspace dependencies](design/workspace/workspace-dependencies.md) | All but PD packages |
| [What a workspace can answer](design/workspace/what-a-workspace-can-answer.md) | All |
| [Solution nupkgs](design/workspace/solution-nupkgs.md) | All |
| [Dataverse's own solutions](design/workspace/dataverses-own-solutions.md) | All |
| [Metadata sources](design/workspace/metadata-sources.md) | The rest of the topic |
| [Captures of environments](design/workspace/captures-of-environments.md) | Live environments |
| [Where local state lives](platform/local-development/where-local-state-lives.md) | What is fetched from environments |
| [Solution formats](design/formats/solution-formats.md) | The solution zip |
| [Format packages](design/formats/format-packages.md) | The solution zip |
| [Managed and unmanaged builds](design/formats/managed-and-unmanaged-builds.md) | All |
| [Solution layers](design/layering/solution-layers.md) | All |
| [Solution layer order](design/layering/solution-layer-order.md) | All |
| [As developed and as installed](design/layering/as-developed-and-as-installed.md) | All |
| [Uninstalling and deleting](design/layering/uninstalling-and-deleting.md) | All |
| [Merging](design/layering/merging.md) | All |
| [Form differences](design/platform-component-types/form-differences.md) | All |
| [Form merging](design/platform-component-types/form-merging.md) | All |
| [Form differences in a workspace](design/platform-component-types/form-differences-in-a-workspace.md) | All |
| [Sitemap differences](design/platform-component-types/sitemap-differences.md) | All |
| [App modules](design/platform-component-types/app-modules.md) | All |
| [Option sets](design/platform-component-types/option-sets.md) | All |
| [Security roles](design/platform-component-types/security-roles.md) | All |
| [Ribbons](design/platform-component-types/ribbons.md) | All |
| [Tracked dependencies](design/platform-component-types/tracked-dependencies.md) | All |
| [Labels](design/metadata/labels.md) | All |
| [Effective metadata](design/layering/effective-metadata.md) | All but resolution contexts |
| [Draft, saved and published](design/versions/draft-saved-and-published.md) | The published and the unpublished state of a component instance |
| [Dependency graph](design/dependencies/dependency-graph.md) | All but soft dependencies |
| [Kinds of component types](design/metadata/kinds-of-component-types.md) | All |
| [Adding a component type](design/metadata/adding-a-component-type.md) | All |
| [Component types](design/metadata/component-types.md) | Configured component types |
| [Subcomponents](design/metadata/subcomponents.md) | Sub-parts with solution layers of their own |
| [Configured component types](design/configured-component-types/configured-component-types.md) | All |
| [Component type settings](design/configured-component-types/component-type-settings.md) | All |
| [Exported files](design/configured-component-types/exported-files.md) | All |
| [Lifecycle plug-ins](design/configured-component-types/lifecycle-plug-ins.md) | All |
| [Validation rules](design/checking/validation-rules.md) | All |
| [Data package checks](design/libraries/data-package-checks.md) | Coverage from the workspace |

## 3. Feedback on edit

A language server over the kernel is the first process host that runs the whole path from a change to its diagnostics.
From this milestone on, that path meets its [budget](design/structure/performance.md#budgets). The change feed comes
with the metadata deltas, so that programs beside the kernel follow changes from here on.

| Topic | Part this milestone adds |
|---|---|
| [Language server](design/apis-and-tools/language-server.md) | All |
| [Metadata versions](design/versions/metadata-versions.md) | All |
| [Change feed](design/versions/change-feed.md) | All |
| [Draft, saved and published](design/versions/draft-saved-and-published.md) | The rest of the topic |
| [Comparing states](design/versions/comparing-states.md) | All |
| [Compiled content](design/versions/compiled-content.md) | All |
| [Delta solutions](design/changing/delta-solutions.md) | All |
| [Syncing with a development environment](platform/local-development/syncing-with-a-development-environment.md) | All |
| [State of an environment](design/changing/state-of-an-environment.md) | What the last delivery sent to a development environment |
| [Where local state lives](platform/local-development/where-local-state-lives.md) | The solution state of a development environment |
| [Following workspace files](platform/local-development/following-workspace-files.md) | All |
| [From an edit to the screen](platform/local-development/from-edit-to-screen.md) | All |
| [Workspace edits](design/changing/workspace-edits.md) | Described as data, returned as text edits |
| [Diagnostics](design/checking/diagnostics.md) | Ranges |
| [Query library](design/libraries/query-library.md) | Ranges |
| [Solution operations](design/changing/solution-operations.md) | Direct changes in a development environment |
| [Performance](design/structure/performance.md) | The budgets of a change |

## 4. Offline loop

A workload is built or changed, checked, run and clicked through on one machine with no network. The kernel also runs in
a browser from this milestone on.

This milestone and milestones of two other repositories need each other:

| Repository | Needs from the kernel | Gives this milestone |
|---|---|---|
| TALXIS/backend, milestone 1 | The workspace, and the API packages of the metadata API and of the solution messages, with the import and uninstall of this milestone | The process of a local environment |
| TALXIS/backend, milestone 2 | Also the change feed (milestone 3) and the query library | The data API |
| TALXIS/frontend, milestones 2 to 4 | The browser build of this milestone | The rendering of declarations, the local host, and data providers for the backend, which the click-through needs |

| Topic | Part this milestone adds |
|---|---|
| [Purpose](design/purpose.md) | The coding agent of the example, offline |
| [Workspace edits](design/changing/workspace-edits.md) | Entities, attributes, forms, views, app modules, sitemaps, security roles and plug-in steps |
| [Target solution](design/changing/target-solution.md) | All |
| [Component types in C#](design/metadata/component-types-in-csharp.md) | Creating the component instances a workload consists of |
| [Command line and build](design/apis-and-tools/command-line-and-build.md) | All |
| [Build steps](design/apis-and-tools/build-steps.md) | All |
| [Running the local stack](platform/local-development/running-the-local-stack.md) | All |
| [Parallel instances and ports](platform/local-development/parallel-instances-and-ports.md) | All |
| [Building code projects](platform/local-development/building-code-projects.md) | All |
| [Debugging and tracing](platform/local-development/debugging-and-tracing.md) | All |
| [Code generation](design/apis-and-tools/code-generation.md) | All |
| [Metadata API](design/apis-and-tools/metadata-api.md) | Served by a local environment, and answered in a browser |
| [Solution messages](design/apis-and-tools/solution-messages.md) | Import and uninstall of a solution zip |
| [Diagnostics](design/checking/diagnostics.md) | Every unresolved reference |
| [Workload contract](design/apis-and-tools/workload-contract.md) | An acceptance test that clicks through an app module |
| [Supported runtimes](design/structure/supported-runtimes.md) | The browser build |

## 5. Solution lifecycle

What happens to a workload over time, reproduced as Dataverse does it: managed properties, every solution operation and
every solution message, and PD packages.

| Topic | Part this milestone adds |
|---|---|
| [Managed properties](design/layering/managed-properties.md) | All |
| [Solution operations](design/changing/solution-operations.md) | The rest of the topic |
| [State of an environment](design/changing/state-of-an-environment.md) | The rest of the topic |
| [Solution messages](design/apis-and-tools/solution-messages.md) | The full set, export and PD packages |
| [Workspace dependencies](design/workspace/workspace-dependencies.md) | A PD package as an entry point |
| [Dependencies between solutions](design/dependencies/dependencies-between-solutions.md) | All |
| [References from outside a solution](design/dependencies/references-from-outside-a-solution.md) | All |
| [Dependency graph](design/dependencies/dependency-graph.md) | Soft dependencies |

## 6. Metadata as a service

Programs beside the kernel get their metadata from it: the metadata API as a service that follows changes, and
metadata snapshots for a fast start. Last come metadata snapshots in static storage, which the frontend reads with the
kernel in the browser, progressively or completely.

| Topic | Part this milestone adds |
|---|---|
| [Captures of environments](design/workspace/captures-of-environments.md) | Captures kept current |
| [Metadata API](design/apis-and-tools/metadata-api.md) | `RetrieveMetadataChanges` |
| [Metadata snapshots](design/formats/metadata-snapshots.md) | All |

## 7. Workload contract

Every channel gets the same workload: declarative business rules with one meaning for all, and behavior told apart from
presentation in forms, views and commands.

| Topic | Part this milestone adds |
|---|---|
| [Workload contract](design/apis-and-tools/workload-contract.md) | The rest of the topic |
| [Behavior and presentation](design/metadata/behavior-and-presentation.md) | All |

## 8. Deployed metadata and user layers

People adjust forms, views, navigation and commands for themselves in user layers, where deployed metadata allows it.
The effective metadata then depends on who asks, and in which app module.

| Topic | Part this milestone adds |
|---|---|
| [User layers](design/layering/user-layers.md) | All |
| [What a user layer may change](design/layering/what-a-user-layer-may-change.md) | All |
| [Effective metadata](design/layering/effective-metadata.md) | Resolution contexts |

## 9. Additional formats and runtimes

A second on-disk format and a second runtime arrive as extensions, from outside the core package.

| Topic | Part this milestone adds |
|---|---|
| [Extensions](design/structure/extensions.md) | All |
