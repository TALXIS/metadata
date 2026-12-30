# Command line and build

The command line tool and the build SDK are the two [process hosts](../../platform/glossary.md#user-interface) that
developers and agents run most. For source files, the command line loads a workspace, runs workspace edits and
validation rules, and prints diagnostics. A build does the same for one project and its dependencies. Both live in other
repositories ([TALXIS repositories](../../platform/repositories.md#repositories)) and take what solution files mean from
the kernel. Commands of the command line that work only against an environment need no workspace, and this page isn't
about them.

## Example

In the [support desk](../purpose.md#example), a developer removes the attribute `sd_priority` but forgets the view
"Active tickets". `txc workspace validate` reports the view with a TXM diagnostic. The build of the solution project
reports the same diagnostic, at the same position, because both call the same kernel.

## How it works

Each process host resolves its inputs, among them the graph of solutions
([command line](https://github.com/TALXIS/cli/blob/master/docs/design/loading-a-workspace.md),
[build SDK](https://github.com/TALXIS/sdk/blob/master/docs/design/what-a-build-hands-the-kernel.md)). The kernel loads
that graph ([workspace](../workspace/workspace.md)). From then on, the command line and the build call the same library.

## Rules

- <a id="cl-1"></a>CL-1 DO give the command line and the build one entry point that loads a workspace, applies workspace
  edits and runs validation rules. A check that only one of them runs lets a solution pass one and fail the other
- <a id="cl-2"></a>CL-2 DO return diagnostics and results to the caller, never write to the console or set an exit code.
  The kernel then stays usable in a language server and a browser

## Related

- [Build steps](build-steps.md#what-a-build-changes): what a build changes in a solution
- [Workspace dependencies](../workspace/workspace-dependencies.md#declaring-what-a-workspace-depends-on): the graph that
  the kernel accepts
- [Workspace edits](../changing/workspace-edits.md): the edits the command line lists and runs
- [Diagnostics](../checking/diagnostics.md): what both report
- [Running the local stack](https://github.com/TALXIS/cli/blob/master/docs/design/local-stack/running-the-local-stack.md#run-1)
  in TALXIS/cli: the command line as the entry point of a developer's machine
- [Nupkgs](../structure/nupkgs.md): what the kernel may know of commands and builds
