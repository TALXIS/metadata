# Metadata sources

A [metadata source](../../platform/glossary.md#solutions-and-metadata) is where the metadata of a
[workspace](workspace.md) comes from. It only supplies inputs, and never decides what they mean. The same solution
therefore gives the same answers whichever metadata source it was loaded from.

## Example

A team developed a support desk directly in a Dataverse development environment and never kept it in source control. The
kernel loads the solution from that environment into a workspace, as it would load source files. The same validation
rules check it. The kernel then writes the solution out as a SolutionPackager folder, and the team works in source
control from then on.

## How it works

### Kinds of metadata source

| Metadata source | What it supplies |
|---|---|
| File set | The files a format package reads: a folder, files in memory, or a folder with an editor's unsaved documents on top. A transactional file set buffers writes and discards them all when one fails |
| Solution nupkgs | [Solution nupkgs](solution-nupkgs.md) in the NuGet cache, each carrying one solution zip |
| Metadata snapshot | Effective metadata saved earlier ([metadata snapshots](metadata-snapshots.md)) |
| Live environment | A Dataverse environment or a local environment, read through its APIs. Entities come from `RetrieveMetadataChanges` ([V01](../layering/metadata-versions.md#how-dataverse-does-it)), other component instances as records ([A05](../serving/metadata-api.md#how-dataverse-does-it)), and solutions and solution layers as H01 and H02 say |

### Live environments and captures

A live environment is a complete metadata source. A [workload](../../platform/glossary.md#workloads-and-apps) that was
never kept in source control loads from it into a workspace, and can then be written out in any format. A change made
directly in a development environment comes back to source files the same way.

A capture is the metadata loaded from a live environment. It holds either the solution layers of each component instance
or only their [effective metadata](../../platform/glossary.md#solutions-and-metadata), and records which.

A capture also records what it covers ([coverage](workspace.md#coverage)). Comparing a capture with the source files
finds drift: changes made in the environment that the source files lack
([metadata versions](../layering/metadata-versions.md)).

### The caller names every input

A load reads only the inputs its caller names. The [build integration](workspace.md#declaring-dependencies) or the
command line resolves them beforehand. It restores nupkgs, signs a person in and chooses the environment. A load is then
a function of its inputs, and works the same offline.

## Rules

- <a id="src-1"></a>SRC-1 DO keep the kernel unaware of which metadata source supplied a solution, such as a folder, a
  solution nupkg or a live environment. Code that asks gives different answers for the same metadata
- <a id="src-2"></a>SRC-2 DO load a live environment as a complete metadata source, which can then be written out in any
  format. A workload that was never in source control has no other way in
- <a id="src-3"></a>SRC-3 DO record in each capture whether it holds the solution layers or only the effective metadata.
  A question about solution layers, such as which solution sets a value, must not be answered from effective metadata
- <a id="src-4"></a>SRC-4 DO NOT restore nupkgs, download a file or call an environment during a load. The caller names
  every input, so a load works offline and gives the same result every time
- <a id="src-5"></a>SRC-5 DO NOT send any request, not even to refresh a capture, when the caller has set the process
  offline. A request without a network stalls every check that waits for it

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| H01 | Solutions and the component instances they include are records of `solution` and `solutioncomponent` | Documentation: [solutioncomponent](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponent) |
| H02 | Records of the virtual entity `msdyn_componentlayer` hold the solution layers of a component instance. Each names its solution and order, and holds its changes and the component instance as JSON | Documentation: [msdyn_componentlayer](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/msdyn_componentlayer) |

## Acceptance

- A solution loads from an in-memory file set and is written back to it, with no disk
- The same solution loaded from an environment and from its source files gives two workspaces that agree on everything
  the source files state
- A solution loaded from an environment and written out as a SolutionPackager folder loads again with equal metadata
- Loading a workspace from source files and the NuGet cache sends no network request

## Related

- [Workspace](workspace.md): which solutions a load brings in, and coverage
- [Formats](formats.md): how a format package reads a file set
- [Solution nupkgs](solution-nupkgs.md): solutions from the NuGet cache
- [Metadata snapshots](metadata-snapshots.md): effective metadata saved for a fast load
- [Metadata versions](../layering/metadata-versions.md): drift and the change feed
- [Writing back](writing-back.md): writes through a transactional file set
