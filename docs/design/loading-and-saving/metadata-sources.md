# Metadata sources

A [metadata source](../../platform/glossary.md#solutions-and-metadata) is where the metadata of a
[workspace](workspace.md) comes from. It only supplies inputs, and never decides what they mean. The same solution
therefore gives the same answers whichever metadata source it was loaded from.

## Example

Suppose the [support desk](../purpose.md#example) was developed directly in a Dataverse development environment and
never kept in source control. The kernel loads the solution from that environment into a workspace, as it would load
source files. The same validation rules check it. The kernel then writes the solution out as a SolutionPackager folder,
and the team works in source control from then on.

## How it works

### Kinds of metadata source

| Metadata source | What it supplies |
|---|---|
| [File set](../../platform/glossary.md#file-set) | The files a format package reads and writes |
| Solution nupkgs | [Solution nupkgs](solution-nupkgs.md) in the NuGet cache, each carrying one solution zip |
| Metadata snapshot | Effective metadata saved earlier ([metadata snapshots](metadata-snapshots.md)) |
| Build output | The output folder of a code project, as a file set: compiled content for component instances that the source files declare ([build output](#build-output)) |
| Live environment | A Dataverse environment or a local environment, read through its APIs with the one library of Dataverse access ([NP-12](../structure/nupkgs.md#np-12)). Entities come from `RetrieveMetadataChanges` ([V01](../layering/metadata-versions.md#how-dataverse-does-it)), other component instances as records ([A05](../serving/metadata-api.md#how-dataverse-does-it)), and solutions and solution layers as H01 and H02 say |

### Live environments and captures

A [capture](../../platform/glossary.md#capture) is the metadata loaded from a live environment. It holds either the
solution layers of each component instance or only their
[effective metadata](../../platform/glossary.md#solutions-and-metadata). It also records what it covers
([coverage](workspace.md#coverage)).

Comparing a capture with the source files finds drift: changes made in the environment that the source files lack
([metadata versions](../layering/metadata-versions.md)). A change made directly in a development environment comes back
to source files the same way.

### Combined metadata sources

A workspace can take solution dependencies that have no source, such as another vendor's solutions, from a capture of a
live environment, with the solutions being built stacked above them. The capture fills in as lookups need it. When a
lookup answers unknown, the process host fetches the missing component instances from the environment into the capture,
and the kernel builds the next [metadata version](../layering/metadata-versions.md). Where Dataverse's own solutions
come from [metadata-only solution nupkgs](solution-nupkgs.md#dataverses-own-solutions), the first load touches no
environment.

### What a process host keeps

A process host keeps what it fetched from environments, and the solution state of a development environment
([SO-6](../changing/solution-operations.md#so-6)), in a temporary folder. A cleaned folder costs only a rebuild:
captures are fetched again, and the next delivery sends the whole solution
([SO-7](../changing/solution-operations.md#so-7)).

### Files changed outside the process

People and other tools change files in the workspace folder while a process host keeps the workspace loaded. One such
process host is the local process of a [local environment](../../platform/glossary.md#local-environment). Watching the
files is the process host's job. It hands each changed file to the core as contribution changes, and the core reads no
file ([MV-15](../layering/metadata-versions.md#mv-15)). A Git branch switch or a generator writing many files is one
burst, which builds one metadata version ([MV-3](../layering/metadata-versions.md#mv-3)). A half-written file keeps its
last readable state ([MV-5](../layering/metadata-versions.md#mv-5)).

### Build output

A code project is a project whose build compiles content that a solution declares, such as a script library, a plug-in
or a code component. Its output folder is one more metadata source: a file set that a process host follows like the
source files (SRC-11 to SRC-15). It supplies [compiled content](../layering/metadata-versions.md#compiled-content) to
component instances that the source files declare, such as the web resource `sd_/scripts/ticket.js`, and declares none
of its own.

### Who resolves the inputs

The [build integration](workspace.md#declaring-what-a-workspace-depends-on) or the command line resolves the inputs of a
load beforehand. It restores nupkgs, signs a person in and chooses the environment.

## Rules

- <a id="src-1"></a>SRC-1 DO keep the kernel unaware of which metadata source supplied a solution, such as a folder, a
  solution nupkg or a live environment. Code that asks gives different answers for the same metadata
- <a id="src-2"></a>SRC-2 DO load a live environment as a complete metadata source, which can then be written out in any
  format. A workload that was never in source control has no other way in
- <a id="src-3"></a>SRC-3 DO record in each capture whether it holds the solution layers or only the effective metadata.
  A question about solution layers, such as which solution sets a value, must not be answered from effective metadata
- <a id="src-4"></a>SRC-4 DO NOT restore nupkgs, call a NuGet feed, download a file or call an environment during a
  load. The caller names every input, so a load works offline and gives the same result every time
- <a id="src-5"></a>SRC-5 DO NOT send any request, not even to refresh a capture, when the caller has set the process
  offline. A request without a network stalls every check that waits for it
- <a id="src-6"></a>SRC-6 DO refresh a capture with what changed since the metadata version stamp of its last read
  ([V01](../layering/metadata-versions.md#how-dataverse-does-it)). Read the environment again whole when that stamp has
  expired (V02)
- <a id="src-7"></a>SRC-7 DO keep what a process host fetches from environments in a temporary folder, never in the
  repository, and rebuild it when the folder was cleaned
- <a id="src-8"></a>SRC-8 DO store everything in that folder under the user account and tenant, environment, connection
  profile, repository and branch it belongs to. Nothing then mixes between them
- <a id="src-9"></a>SRC-9 DO let a workspace take solution dependencies without source from a capture of a live
  environment, with the solutions being built above them
- <a id="src-10"></a>SRC-10 DO fill in a capture when a lookup answers unknown: the process host fetches the missing
  component instances from the environment, and the kernel builds the next metadata version. The load itself still calls
  no environment (SRC-4)
- <a id="src-11"></a>SRC-11 DO follow, in a process host that keeps a workspace loaded, the files that people and other
  tools change in the workspace folder. Its metadata would otherwise describe files that are no longer on disk
- <a id="src-12"></a>SRC-12 DO confirm each file that a watcher reports by its content hash. An equal file, the echo of
  the process host's own write included, then changes nothing ([MV-6](../layering/metadata-versions.md#mv-6))
- <a id="src-13"></a>SRC-13 DO rescan the folder by size and modified time where events may be lost, and read only the
  files that differ. A watcher loses events when it overflows, and on network shares and container mounts
- <a id="src-14"></a>SRC-14 DO answer a request only on current metadata, with every file change made before the request
  in its metadata version. An agent that writes a file and runs a command at once would otherwise get answers about the
  old content
- <a id="src-15"></a>SRC-15 DO watch only the files of the solutions being built. The solutions they depend on come from
  nupkgs, which never change, or from captures that the process host fills in itself
- <a id="src-16"></a>SRC-16 DO load build output as a metadata source that only supplies content to component instances
  that the source files declare. A second declaration gives one component instance two identities

## How Dataverse does it

| Id | Behavior | [Evidence](../principles.md#evidence) |
|---|---|---|
| H01 | Solutions and the component instances they include are records of `solution` and `solutioncomponent` | Documentation: [solutioncomponent](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponent) |
| H02 | Records of the virtual entity `msdyn_componentlayer` hold the solution layers of a component instance. Each names its solution and order, and holds its changes and the component instance as JSON | Documentation: [msdyn_componentlayer](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/msdyn_componentlayer) |

## Acceptance

- A solution loads from an in-memory file set and is written back to it, with no disk
- The same solution loaded from an environment and from its source files gives two workspaces that agree on everything
  the source files state
- A solution loaded from an environment and written out as a SolutionPackager folder loads again with equal metadata
- After an attribute is added in the environment, a refreshed capture equals a capture read whole
- After a Git branch switch, the next request is answered on the files of the new branch, from one metadata version

## Related

- [Workspace](workspace.md): which solutions a load brings in, and coverage
- [Formats](formats.md): how a format package reads a file set
- [Solution nupkgs](solution-nupkgs.md): solutions from the NuGet cache
- [Metadata snapshots](metadata-snapshots.md): effective metadata saved for a fast load
- [Metadata versions](../layering/metadata-versions.md): drift and the change feed
- [Writing back](writing-back.md): writes through a transactional file set
- [Command line and build](../serving/command-line-and-build.md): the local process that keeps a workspace loaded
