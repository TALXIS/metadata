# Build steps

A build changes a solution between its source files and its output. Each change is a step of the kernel, so the build,
the [command line](command-line-and-build.md) and the language server work on the same metadata.

## How it works

### What a build changes

A build fills in what a solution's source files miss and are meant to hold ([WB-10](../formats/writing-back.md#wb-10)).
These are root components, plug-in steps, and the data files of web resources and plug-in assemblies. They are
committed. The build keeps files and ids written by hand, and CI produces the same files in its own build.

A build also changes metadata in what it packs, never in the source files. It stamps the solution version, takes the
publisher and the prefix from the project, and writes the names of plug-in assemblies. These are kernel steps with
explicit parameters, which the build integration hands over with the graph of solutions
([WSD-2](../workspace/workspace-dependencies.md#wsd-2)). The build, a process host and the language server run the same
steps ([BST-1](#bst-1)), as a .NET design-time build computes what the compiler will see. Managed or unmanaged is one
such parameter ([MUB-2](../formats/managed-and-unmanaged-builds.md#mub-2)).

### Build targets

A target is another parameter of the build: which runtime, Dataverse or the TALXIS runtime, and which output. Outputs
are a solution zip, a PD package, an import into a TALXIS environment and a self-contained bundle. A target never
changes the source files. Dataverse is one runtime among others ([PR-7](../principles.md#pr-7)).

## Rules

- <a id="bst-1"></a>BST-1 DO make each change that a build makes to metadata a kernel step with explicit parameters,
  which every process host can run

## Related

- [Command line and build](command-line-and-build.md): what both take from the kernel
- [Managed and unmanaged builds](../formats/managed-and-unmanaged-builds.md#managed-and-unmanaged-builds): both kinds of
  solution zip from one folder
- [Writing back](../formats/writing-back.md): what the kernel writes into source files
- [Compiled content](../versions/compiled-content.md#compiled-content): what the build of a code project supplies
- [Loading a workspace](https://github.com/TALXIS/cli/blob/master/docs/design/loading-a-workspace.md) in TALXIS/cli:
  where the command line, the local process and the language server run the same steps
  ([LDW-1](https://github.com/TALXIS/cli/blob/master/docs/design/loading-a-workspace.md#ldw-1))
