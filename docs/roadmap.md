# Roadmap

The kernel grows until a whole workload can be understood and run without an environment. This document gives the order
of the milestones on the way: what each adds, and the topics of the [design](design/README.md) it reaches. A milestone
is done when the Acceptance scenarios of the topics it reaches hold. Where several milestones reach one topic, the words
after the link name the part that each one adds.

The roadmap carries no dates and no status. What the code still lacks is in [Gaps](gaps.md), by milestone; work in
flight is in the issue tracker.

- <a id="rm-1"></a>RM-1 DO reach every milestone through a thin slice first: one entity, one form and one view through
  the whole path, then wider. A slice shows early where the parts don't fit, while each part is still small enough to
  change

Milestones 1 to 4 build on each other. Milestones 5 to 9 are ordered by what they depend on, and can overlap.

## 1. Metadata without files

The metadata needs no folder to come from and no document to be written from. Component types are known by name, and
readers and writers work on file sets, one of them in memory.

Topics: [Component types](design/metadata/component-types.md) (identified by name, a registry for each workspace),
[Component instances](design/metadata/component-instances.md),
[Component elements](design/metadata/component-elements.md), [Formats](design/loading-and-saving/formats.md) (the
SolutionPackager folder), [Writing back](design/loading-and-saving/writing-back.md),
[Metadata sources](design/loading-and-saving/metadata-sources.md) (file sets),
[Diagnostics](design/checking/diagnostics.md) (one C# type for every check), [Nupkgs](design/structure/nupkgs.md).

## 2. Whole-workload workspace

A workspace holds the solutions being built and everything they depend on, layered the way an environment would hold
them. The kernel resolves the effective metadata and the dependency graph over all of them, offline except where a live
environment is the metadata source.

Topics: [Workspace](design/loading-and-saving/workspace.md),
[Solution nupkgs](design/loading-and-saving/solution-nupkgs.md),
[Metadata sources](design/loading-and-saving/metadata-sources.md) (live environments),
[Formats](design/loading-and-saving/formats.md) (the solution zip),
[Solution layers](design/layering/solution-layers.md), [Merging](design/layering/merging.md),
[Form and sitemap differences](design/layering/form-and-sitemap-differences.md), [Labels](design/metadata/labels.md),
[Effective metadata](design/layering/effective-metadata.md), [Dependencies](design/layering/dependencies.md) (the
dependency graph), [Component types](design/metadata/component-types.md) (configured component types),
[Validation rules](design/checking/validation-rules.md), [Data packages library](design/libraries/data-packages.md)
(coverage from the workspace).

## 3. Feedback on edit

A language server over the kernel, the first process host that runs the whole path from a change to its diagnostics.
From this milestone on, that path meets its [budget](design/structure/performance.md#budgets).

Topics: [Language server](design/serving/language-server.md), [Metadata versions](design/layering/metadata-versions.md)
(metadata deltas, incremental work, comparison), [Workspace edits](design/changing/workspace-edits.md) (described as
data, returned as text edits), [Diagnostics](design/checking/diagnostics.md) (ranges),
[Query library](design/libraries/query.md) (ranges), [Solution operations](design/changing/solution-operations.md) (a
change delivered to a development environment), [Performance and portability](design/structure/performance.md) (the
budgets of a change).

## 4. Offline loop

A workload is built or changed, checked, run and clicked through on one machine with no network, as in the
[example](design/purpose.md#example) of Purpose. Milestones 1 and 2 of TALXIS/backend need only the kernel's
API packages, and supply the process and the data API that this milestone runs on.

Topics: [Workspace edits](design/changing/workspace-edits.md) (every component type a workload usually has),
[Command line and build](design/serving/command-line-and-build.md),
[Code generation](design/serving/code-generation.md), [Metadata API](design/serving/metadata-api.md) (served by a local
environment), [Solution messages](design/serving/solution-messages.md) (import and uninstall of a solution zip),
[Diagnostics](design/checking/diagnostics.md) (every unresolved reference),
[Workload contract](design/serving/workload-contract.md) (an acceptance test that clicks through an app module).

## 5. Solution lifecycle

What happens to a workload over time, reproduced as Dataverse does it: managed properties, every solution operation and
every solution message, and PD packages.

Topics: [Managed properties](design/layering/managed-properties.md),
[Solution operations](design/changing/solution-operations.md), [Solution messages](design/serving/solution-messages.md)
(the full set, export and PD packages), [Workspace](design/loading-and-saving/workspace.md) (a PD package as an entry
point), [Dependencies](design/layering/dependencies.md) (refused removals and uninstalls).

## 6. Metadata as a service

Programs beside the kernel get their metadata from it: a change feed, metadata snapshots for a fast start, and the
metadata API in a browser. Last in this milestone: [metadata snapshots](design/loading-and-saving/metadata-snapshots.md)
in static storage, which the frontend reads with the kernel in the browser, progressively or completely.

Topics: [Metadata versions](design/layering/metadata-versions.md) (the change feed),
[Metadata API](design/serving/metadata-api.md) (`RetrieveMetadataChanges`, the browser),
[Metadata snapshots](design/loading-and-saving/metadata-snapshots.md),
[Performance and portability](design/structure/performance.md) (the browser build).

## 7. Workload contract

Every channel gets the same workload: declarative business rules with one meaning for all, and behavior told apart from
presentation in forms, views and commands.

Topics: [Workload contract](design/serving/workload-contract.md),
[Component instances](design/metadata/component-instances.md) (behavior and presentation).

## 8. Deployed metadata and user layers

People adjust forms, views, navigation and commands for themselves in user layers, where deployed metadata allows it.
The effective metadata then depends on who asks, and in which app module.

Topics: [User layers](design/layering/user-layers.md), [Effective metadata](design/layering/effective-metadata.md)
(resolution contexts).

## 9. Additional formats and runtimes

A second on-disk format and a second runtime arrive as extensions, from outside the core package.

Topics: [Extensions](design/structure/extensions.md).
