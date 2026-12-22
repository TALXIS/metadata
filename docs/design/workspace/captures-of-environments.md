# Captures of environments

A [capture](../../platform/glossary.md#capture) is the metadata loaded from a live environment. Through it, a
[workload](../../platform/glossary.md#workloads-and-apps) that was never in source control becomes source files, and a
workspace gets solutions that have no source.

## Example

Suppose the [support desk](../purpose.md#example) was developed directly in a Dataverse development environment and
never kept in source control. The kernel loads the solution from that environment into a workspace, as it would load
source files. The same validation rules check it. The kernel then writes the solution out as a SolutionPackager folder,
and the team works in source control from then on.

## How it works

### Reading a live environment

A Dataverse environment or a local environment is read through its APIs with the one library of Dataverse access
([DVA-1](../libraries/dataverse-access-library.md#dva-1)). Entities come from `RetrieveMetadataChanges`
([V01](../versions/change-feed.md#how-dataverse-does-it)), other component instances as records
([A05](../apis-and-tools/metadata-api.md#how-dataverse-does-it), V04), and solutions and solution layers as H01 and H02
say.

### What a capture holds

A capture holds either the solution layers of each component instance or only their
[effective metadata](../../platform/glossary.md#solutions-and-metadata). It also records what it covers
([what a workspace can answer](what-a-workspace-can-answer.md)).

Comparing a capture with the source files finds drift: changes made in the environment that the source files lack
([comparing states](../versions/comparing-states.md)). A change made directly in a development environment comes back to
source files the same way, in a
[pull](https://github.com/TALXIS/cli/blob/master/docs/design/environments/syncing-with-a-development-environment.md#syn-4).

### Combined metadata sources

A workspace can take a solution dependency that has no source, such as another vendor's solution, from a capture of a
live environment ([CAP-4](#cap-4)). The solutions being built stack above it. The capture fills in as lookups need it,
one [metadata version](../versions/metadata-versions.md) at a time ([CAP-5](#cap-5)). Where Dataverse's own solutions
come from [metadata-only solution nupkgs](dataverses-own-solutions.md), the first load touches no environment.

## Rules

- <a id="cap-1"></a>CAP-1 DO load a live environment as a complete metadata source, which can then be written out in any
  format. A workload that was never in source control has no other way in
- <a id="cap-2"></a>CAP-2 DO record in each capture whether it holds the solution layers or only the effective metadata.
  A question about solution layers, such as which solution sets a value, must not be answered from effective metadata
- <a id="cap-3"></a>CAP-3 DO refresh a capture with what changed since the metadata version stamp of its last read
  ([V01](../versions/change-feed.md#how-dataverse-does-it)). Read the environment again whole when that stamp has
  expired ([V02](../versions/change-feed.md#how-dataverse-does-it))
- <a id="cap-4"></a>CAP-4 DO let a workspace take solution dependencies without source from a capture of a live
  environment, with the solutions being built above them
- <a id="cap-5"></a>CAP-5 DO fill in a capture when a lookup answers unknown, by building the next metadata version from
  the component instances that the process host fetched. The load itself calls no environment
  ([SRC-4](metadata-sources.md#src-4))

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| H01 | Solutions and the component instances they include are records of `solution` and `solutioncomponent` | Documentation: [solutioncomponent](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponent) |
| H02 | Records of the virtual entity `msdyn_componentlayer` hold the solution layers of a component instance. Each names its solution and order, and holds its changes and the component instance as JSON | Documentation: [msdyn_componentlayer](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/msdyn_componentlayer) |
| V04 | The records of component instances carry `versionnumber`, which every change moves, and every import moves too, also where nothing changed. A form has no `modifiedon`. Change tracking works for forms and views; for forms, only published changes appear in it. Unpublished changes to forms, sitemaps and app modules are read only through `RetrieveUnpublished` and `RetrieveUnpublishedMultiple`; ordinary reads, the solution layers and an export give the published state | Observed: recording of 9.2.26112, 2026-12 |

## Acceptance

- A solution loaded from an environment and written out as a SolutionPackager folder loads again with equal metadata
- After an attribute is added in the environment, a refreshed capture equals a capture read whole

## Related

- [Metadata sources](metadata-sources.md): every kind of metadata source, and what all of them obey
- [Dataverse access library](../libraries/dataverse-access-library.md#dva-1): how a process host signs in to an
  environment
- [Comparing states](../versions/comparing-states.md): how drift is found
- [The change feed](../versions/change-feed.md): what carries each change to the consumers
- [Where local state lives](https://github.com/TALXIS/cli/blob/master/docs/design/local-stack/where-local-state-lives.md)
  in TALXIS/cli: where a process host keeps a capture, and how it fetches what a lookup answered unknown
  ([LST-4](https://github.com/TALXIS/cli/blob/master/docs/design/local-stack/where-local-state-lives.md#lst-4))
- [Format packages](../formats/format-packages.md): how a captured solution is written out as files
