# Roadmap

The roadmap gives the order of the kernel's milestones. Each milestone lists the topics of the
[design](design/README.md) it reaches and the part of each topic it adds. A milestone is done when the Acceptance
scenarios of those parts hold.

The roadmap carries no dates and no status. What the code still lacks is in [Gaps](gaps.md), by milestone; work in
flight is in the issue tracker.

Each milestone starts with a thin slice ([CN-23](platform/contributing.md#cn-23)).

Milestones 1 to 4 build on each other. Milestones 5 to 9 are ordered by what they depend on, and can overlap.

## 1. Metadata without files

The metadata needs no folder to come from and no document to be written from. Component types are known by name, and
readers and writers work on file sets, one of them in memory.

| Topic | Part this milestone adds |
|---|---|
| [Component types](design/metadata/component-types.md) | Identified by name, a registry for each workspace |
| [Component instances](design/metadata/component-instances.md) | All but behavior and presentation |
| [Component elements](design/metadata/component-elements.md) | All |
| [Formats](design/loading-and-saving/formats.md) | The SolutionPackager folder |
| [Writing back](design/loading-and-saving/writing-back.md) | All |
| [Metadata sources](design/loading-and-saving/metadata-sources.md) | File sets |
| [Diagnostics](design/checking/diagnostics.md) | One C# type for every check |
| [Nupkgs](design/structure/nupkgs.md) | All |

## 2. Whole-workload workspace

A workspace holds the solutions being built and everything they depend on, layered the way an environment would hold
them. The kernel resolves the effective metadata and the dependency graph over all of them, offline except where a live
environment is the metadata source.

| Topic | Part this milestone adds |
|---|---|
| [Workspace](design/loading-and-saving/workspace.md) | All but PD packages |
| [Solution nupkgs](design/loading-and-saving/solution-nupkgs.md) | All |
| [Metadata sources](design/loading-and-saving/metadata-sources.md) | Live environments |
| [Formats](design/loading-and-saving/formats.md) | The solution zip |
| [Solution layers](design/layering/solution-layers.md) | All |
| [Merging](design/layering/merging.md) | All |
| [Form, sitemap and app module differences](design/platform-component-types/form-sitemap-and-app-module-differences.md) | All |
| [Option sets, security roles and ribbons](design/platform-component-types/option-sets-security-roles-and-ribbons.md) | All |
| [Labels](design/metadata/labels.md) | All |
| [Effective metadata](design/layering/effective-metadata.md) | All but resolution contexts and changes in a running development environment |
| [Dependencies](design/layering/dependencies.md) | The dependency graph |
| [Dependencies that Dataverse tracks for each component type](design/platform-component-types/tracked-dependencies.md) | All |
| [Component types](design/metadata/component-types.md) | Configured component types |
| [Configured component types](design/metadata/configured-component-types.md) | All |
| [Validation rules](design/checking/validation-rules.md) | All |
| [Data packages library](design/libraries/data-packages.md) | Coverage from the workspace |

## 3. Feedback on edit

A language server over the kernel is the first process host that runs the whole path from a change to its diagnostics.
From this milestone on, that path meets its [budget](design/structure/performance.md#budgets). The change feed comes
with the metadata deltas, so that programs beside the kernel follow changes from here on.

| Topic | Part this milestone adds |
|---|---|
| [Language server](design/serving/language-server.md) | All |
| [Metadata versions](design/layering/metadata-versions.md) | Metadata deltas, the change feed, incremental work, comparison, delta delivery to a development environment, compiled content |
| [Effective metadata](design/layering/effective-metadata.md) | Changes in a running development environment |
| [Workspace edits](design/changing/workspace-edits.md) | Described as data, returned as text edits |
| [Diagnostics](design/checking/diagnostics.md) | Ranges |
| [Query library](design/libraries/query.md) | Ranges |
| [Solution operations](design/changing/solution-operations.md) | Direct changes in a development environment |
| [Metadata sources](design/loading-and-saving/metadata-sources.md) | Files changed outside the process, build output |
| [Performance and portability](design/structure/performance.md) | The budgets of a change |

## 4. Offline loop

A workload is built or changed, checked, run and clicked through on one machine with no network. The kernel also runs in
a browser from this milestone on.

This milestone and milestones of two other repositories need each other:

| Repository | Needs from the kernel | Gives this milestone |
|---|---|---|
| TALXIS/backend, milestone 1 | The workspace, and the API packages of the metadata API and of the solution messages, with the import and uninstall of this milestone | The process of a local environment |
| TALXIS/backend, milestone 2 | Also the change feed (milestone 3) and the query library | The data API |
| TALXIS/base-controls, milestones 2 to 4 | The browser build of this milestone | The rendering of declarations, the local host, and data providers for the backend, which the click-through needs |

| Topic | Part this milestone adds |
|---|---|
| [Purpose](design/purpose.md) | The coding agent of the example, offline |
| [Workspace edits](design/changing/workspace-edits.md) | Entities, attributes, forms, views, app modules, sitemaps, security roles and plug-in steps |
| [Command line and build](design/serving/command-line-and-build.md) | All |
| [Code generation](design/serving/code-generation.md) | All |
| [Metadata API](design/serving/metadata-api.md) | Served by a local environment, and answered in a browser |
| [Solution messages](design/serving/solution-messages.md) | Import and uninstall of a solution zip |
| [Diagnostics](design/checking/diagnostics.md) | Every unresolved reference |
| [Workload contract](design/serving/workload-contract.md) | An acceptance test that clicks through an app module |
| [Performance and portability](design/structure/performance.md) | The browser build |

## 5. Solution lifecycle

What happens to a workload over time, reproduced as Dataverse does it: managed properties, every solution operation and
every solution message, and PD packages.

| Topic | Part this milestone adds |
|---|---|
| [Managed properties](design/layering/managed-properties.md) | All |
| [Solution operations](design/changing/solution-operations.md) | The rest of the topic |
| [Solution messages](design/serving/solution-messages.md) | The full set, export and PD packages |
| [Workspace](design/loading-and-saving/workspace.md) | A PD package as an entry point |
| [Dependencies](design/layering/dependencies.md) | Refused removals and uninstalls |

## 6. Metadata as a service

Programs beside the kernel get their metadata from it: the metadata API as a service that follows changes, and
metadata snapshots for a fast start. Last come metadata snapshots in static storage, which the frontend reads with the
kernel in the browser, progressively or completely.

| Topic | Part this milestone adds |
|---|---|
| [Metadata sources](design/loading-and-saving/metadata-sources.md) | Captures kept current |
| [Metadata API](design/serving/metadata-api.md) | `RetrieveMetadataChanges` |
| [Metadata snapshots](design/loading-and-saving/metadata-snapshots.md) | All |

## 7. Workload contract

Every channel gets the same workload: declarative business rules with one meaning for all, and behavior told apart from
presentation in forms, views and commands.

| Topic | Part this milestone adds |
|---|---|
| [Workload contract](design/serving/workload-contract.md) | The rest of the topic |
| [Component instances](design/metadata/component-instances.md) | Behavior and presentation |

## 8. Deployed metadata and user layers

People adjust forms, views, navigation and commands for themselves in user layers, where deployed metadata allows it.
The effective metadata then depends on who asks, and in which app module.

| Topic | Part this milestone adds |
|---|---|
| [User layers](design/layering/user-layers.md) | All |
| [Effective metadata](design/layering/effective-metadata.md) | Resolution contexts |

## 9. Additional formats and runtimes

A second on-disk format and a second runtime arrive as extensions, from outside the core package.

| Topic | Part this milestone adds |
|---|---|
| [Extensions](design/structure/extensions.md) | All |
