# Command line and build

The command line tool and the build SDK are the two [process hosts](../../platform/glossary.md#user-interface) that
developers and agents run most. The command line loads a workspace, runs workspace edits and validation rules, and
prints diagnostics. A build does the same for one project and its dependencies. Both live in other repositories
([platform overview](../../platform/overview.md#repositories)) and take everything about solutions from the kernel.

## Example

In the [support desk](../purpose.md#example), a developer removes the attribute `sd_priority` but forgets the view
"Active tickets". `txc workspace validate` reports the view with a TXM diagnostic. The build of the solution project
reports the same diagnostic, at the same position, because both call the same kernel.

## How it works

The build integration of the build SDK resolves references to projects and nupkgs into the graph of solutions. It hands
that graph to the kernel, which loads it ([workspace](../loading-and-saving/workspace.md)). From then on, the command
line and the build call the same library.

## Rules

- <a id="cl-1"></a>CL-1 DO give the command line and the build one entry point that loads a workspace, applies workspace
  edits and runs validation rules. A check that only one of them runs lets a solution pass one and fail the other
- <a id="cl-2"></a>CL-2 DO return diagnostics and results to the caller, never write to the console or set an exit code.
  The kernel then stays usable in a language server and a browser

## Acceptance

- An agent with only the command line learns from its output which workspace edits apply to `sd_ticket` and how to build
  the support desk

## Related

- [Workspace](../loading-and-saving/workspace.md): how the resolved graph of solutions becomes a workspace
- [Workspace edits](../changing/workspace-edits.md): the edits the command line lists and runs
- [Diagnostics](../checking/diagnostics.md): what both report
- [Nupkgs](../structure/nupkgs.md): what the kernel may know of commands and builds
- [Platform overview](../../platform/overview.md): which repository owns what
