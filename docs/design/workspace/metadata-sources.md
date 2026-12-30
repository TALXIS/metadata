# Metadata sources

A [metadata source](../../platform/glossary.md#solutions-and-metadata) is where the metadata of a
[workspace](workspace.md) comes from. It only supplies inputs, and never decides what they mean. The same solution
therefore gives the same answers whichever metadata source it was loaded from.

## How it works

### Kinds of metadata source

| Metadata source | What it supplies |
|---|---|
| [File set](../../platform/glossary.md#file-set) | The files a format package reads and writes |
| Solution nupkgs | [Solution nupkgs](solution-nupkgs.md) in the NuGet cache, each carrying one solution zip |
| Metadata snapshot | Effective metadata saved earlier ([metadata snapshots](../formats/metadata-snapshots.md)) |
| Build output | The output folder of a code project, as a file set: compiled content for component instances that the source files declare ([build output](../versions/compiled-content.md#build-output)) |
| Live environment | A Dataverse environment or a local environment, read into a [capture](captures-of-environments.md#captures-of-environments) |

### Who resolves the inputs

The caller resolves the inputs of a load beforehand ([SRC-4](#src-4)): it restores nupkgs, signs a person in and chooses
the environment. In a build, that is the build SDK
([what a build hands the kernel](https://github.com/TALXIS/sdk/blob/master/docs/design/what-a-build-hands-the-kernel.md)).
For its own loads, it is the command line
([loading a workspace](https://github.com/TALXIS/cli/blob/master/docs/design/loading-a-workspace.md)).

## Rules

- <a id="src-1"></a>SRC-1 DO keep the kernel unaware of which metadata source supplied a solution, such as a folder, a
  solution nupkg or a live environment. Code that asks gives different answers for the same metadata
- <a id="src-4"></a>SRC-4 DO NOT restore nupkgs, call a NuGet feed, download a file or call an environment during a
  load. The caller names every input, so a load works offline and gives the same result every time
- <a id="src-5"></a>SRC-5 DO NOT send any request, not even to refresh a capture, when the caller has set the process
  offline. A request without a network stalls every check that waits for it

## Acceptance

- A solution loads from an in-memory file set and is written back to it, with no disk
- The same solution loaded from an environment and from its source files gives two workspaces that agree on everything
  the source files state

## Related

- [Workspace](workspace.md): which solutions a load brings in
- [Captures of environments](captures-of-environments.md#captures-of-environments): how a live environment is read
- [Solution nupkgs](solution-nupkgs.md): solutions from the NuGet cache
- [Metadata snapshots](../formats/metadata-snapshots.md): effective metadata saved for a fast load
- [Format packages](../formats/format-packages.md): how a format package reads a file set
- [Writing back](../formats/writing-back.md): writes through a transactional file set
