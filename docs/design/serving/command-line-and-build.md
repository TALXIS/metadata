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

### The entry point

The command line is the entry point for people and coding agents. `txc` starts, stops and restores a
[local environment](../../platform/glossary.md#local-environment), and runs environment operations against it as it does
against a Dataverse environment. The local environment runs in a local process of the backend, which also keeps the
workspace loaded between commands and follows its files
([metadata sources](../loading-and-saving/metadata-sources.md#files-changed-outside-the-process)).

A command runs in one of three ways:

| Way | Where the work runs |
|---|---|
| In-process | In `txc` itself |
| Out of process, in the foreground | In the local process, while `txc` blocks until the process ends |
| Out of process, in the background | In the local process, which keeps running after `txc` returns |

An editor, such as VS Code, reaches the kernel through the [language server](language-server.md).

## Rules

- <a id="cl-1"></a>CL-1 DO give the command line and the build one entry point that loads a workspace, applies workspace
  edits and runs validation rules. A check that only one of them runs lets a solution pass one and fail the other
- <a id="cl-2"></a>CL-2 DO return diagnostics and results to the caller, never write to the console or set an exit code.
  The kernel then stays usable in a language server and a browser
- <a id="cl-3"></a>CL-3 DO make the command line the entry point: it starts, stops and restores the local process, and
  runs environment operations against it as against Dataverse. A coding agent often has nothing else
- <a id="cl-4"></a>CL-4 DO give a command the same result in-process and out of process, in the foreground or the
  background. A check that passes one way and fails another can't be trusted
- <a id="cl-5"></a>CL-5 DO run a command in-process when no local process can be reached. A command then never fails for
  want of a process
- <a id="cl-6"></a>CL-6 DO check the package version of the local process on connect, and treat another package version
  as a process that can't be reached. Its results could differ from the command line's
- <a id="cl-7"></a>CL-7 DO start the local process under a launch lock, so that parallel calls start one process

## Acceptance

- An agent with only the command line learns from its output which workspace edits apply to `sd_ticket` and how to build
  the support desk
- `txc workspace validate` reports the same diagnostics in-process, with no local process, and against a local process
- Two `txc` calls that start the local process at the same time start one process

## Related

- [Workspace](../loading-and-saving/workspace.md): how the resolved graph of solutions becomes a workspace
- [Language server](language-server.md): how an editor reaches the kernel
- [Metadata sources](../loading-and-saving/metadata-sources.md): how the local process follows files that change outside
  it
- [Workspace edits](../changing/workspace-edits.md): the edits the command line lists and runs
- [Diagnostics](../checking/diagnostics.md): what both report
- [Nupkgs](../structure/nupkgs.md): what the kernel may know of commands and builds
- [Platform overview](../../platform/overview.md): which repository owns what
