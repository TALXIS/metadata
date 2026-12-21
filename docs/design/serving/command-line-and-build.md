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

### What a build changes

A build fills in what a solution's source files miss and are meant to hold
([WB-10](../loading-and-saving/writing-back.md#wb-10)). These are root components, plug-in steps, and the data files of
web resources and plug-in assemblies. They are committed. The build keeps files and ids written by hand, and CI produces
the same files in its own build.

A build also changes metadata in what it packs, never in the source files. It stamps the solution version, takes the
publisher and the prefix from the project, and writes the names of plug-in assemblies. These are kernel steps with
explicit parameters, which the build integration hands over with the graph of solutions
([WS-3](../loading-and-saving/workspace.md#ws-3)). The build, a process host and the language server run the same steps,
as a .NET design-time build computes what the compiler will see. Managed or unmanaged is one such parameter
([FM-13](../loading-and-saving/formats.md#fm-13)).

A target will be another parameter of the build: which runtime, Dataverse or the TALXIS runtime, and which output.
Outputs are a solution zip, a PD package, an import into a TALXIS environment and a self-contained bundle. A target
never changes the source files, and no code may assume that Dataverse is the only runtime
([PR-7](../principles.md#pr-7)).

### The development loop

The local process runs the local stack: the local environment, the [local host](../../platform/glossary.md#local-host)
and a watcher for each code project in use ([build output](../loading-and-saving/metadata-sources.md#build-output)). The
build SDK names each code project's watch or build command and its output folder. People and agents run the stack in the
foreground or in the background, and ask for its status, logs and traces, wait for it and stop it, through commands of
the command line ([CL-12](#cl-12) to [CL-14](#cl-14)). Their names and their place in the command tree follow the
command line's own rules for its command surface, in TALXIS/cli. The commands typed first in one project reach the same
stack ([CL-15](#cl-15)): `npm run dev` for JavaScript, `dotnet run` or F5 for .NET. Aspire's dashboard is one viewer of
the stack's OpenTelemetry, not an orchestrator.

### Parallel instances

Several agents may work on one machine, each in a folder of its own. Each folder that runs the local stack is one
instance ([CL-19](#cl-19)). Its listeners take free ports the first time it starts, and keep them on later starts
while they are free ([CL-18](#cl-18)). The SDK for .NET ignores the port in the address it is given
([microsoft/PowerPlatform-DataverseServiceClient#523](https://github.com/microsoft/PowerPlatform-DataverseServiceClient/issues/523)).
So the command line gives each instance a host name of its own, and sends the client to the instance's port through
the proxy setting, for its own calls and for the tools it starts ([CL-20](#cl-20), BPH-2 in TALXIS/backend). An agent
finds its instance's addresses in the JSON output of the command line's status command.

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
- <a id="cl-7"></a>CL-7 DO start the local process of an instance under a launch lock, so that parallel calls for it
  start one process
- <a id="cl-8"></a>CL-8 DO make each change a build makes to metadata a kernel step with explicit parameters, which a
  process host and the language server run too. They would otherwise see other metadata than the build packs
- <a id="cl-9"></a>CL-9 DO let the local process run the watch or build command that the build SDK names for each code
  project, and follow its output folder. Any bundler then works
- <a id="cl-10"></a>CL-10 DO start a code project's watcher only when its sources change or its output is first needed,
  and stop it when idle. One watcher can hold hundreds of MB
- <a id="cl-11"></a>CL-11 DO build every component type through TALXIS's own build targets, never Microsoft's code app
  tooling. Each component type then has the same hot reload and the same way to debug
- <a id="cl-12"></a>CL-12 DO let the command line keep the local stack in the foreground, or run it in the background.
  An agent kills a command that holds its terminal
- <a id="cl-13"></a>CL-13 DO make starting in the background idempotent: where the local stack already runs, report its
  address, logs and process id, and start nothing. An agent starts a second server when nothing tells it one runs
- <a id="cl-14"></a>CL-14 DO give status, logs, traces, wait and stop commands, each with JSON output, and the same
  through the command line's MCP server. Their names follow the command line's rules for its command surface
  ([contributing to TALXIS/cli](https://github.com/TALXIS/cli/blob/master/CONTRIBUTING.md)). An agent reads output, not
  a dashboard
- <a id="cl-15"></a>CL-15 DO make a project's familiar commands, such as `npm run dev` or F5, start or join the local
  stack through the launch lock. Agents try them before `txc`, and a second server would follow the same files
- <a id="cl-16"></a>CL-16 DO export OpenTelemetry from the local process only when an endpoint is set, and require no
  viewer. Any viewer then works, Aspire's dashboard included
- <a id="cl-17"></a>CL-17 DO keep source maps and PDBs with every output of a build. A debugger otherwise shows the
  bundle or nothing
- <a id="cl-18"></a>CL-18 DO give each listener of an instance a free port when the instance first starts, record the
  ports in the user profile, and keep them on later starts while they are free. Two instances would otherwise take the
  same port, and an address that changes on every start breaks what tools and browsers keep
- <a id="cl-19"></a>CL-19 DO name an instance by a hash of its folder's real path, labelled with the folder's name
  unless one is given, never by Git. People use other source control, or lay out folders in other ways
- <a id="cl-20"></a>CL-20 DO send the command line's own SDK client, and every tool it starts, to an instance through a
  proxy setting that covers only the instance's host name, and leave the proxy settings of every other host as they
  are. The SDK for .NET ignores the port, and a proxy setting needs no administrator, certificate or network

## Acceptance

- An agent with only the command line learns from its output which workspace edits apply to `sd_ticket` and how to build
  the support desk
- `txc workspace validate` reports the same diagnostics in-process, with no local process, and against a local process
- Two `txc` calls that start the local process of one folder at the same time start one process
- `npm run dev` in the project of a code component of the support desk joins the local stack started in the background
- Two agents in two folders of one machine each run an instance on free ports, and the status command gives each its own
- An instance that is stopped and started again has the same addresses
- Package Deployer, started by the command line, imports a PD package into an instance with no administrator step

## Related

- [Workspace](../loading-and-saving/workspace.md): how the resolved graph of solutions becomes a workspace
- [Language server](language-server.md): how an editor reaches the kernel
- [Metadata sources](../loading-and-saving/metadata-sources.md): how the local process follows files that change outside
  it
- [Workspace edits](../changing/workspace-edits.md): the edits the command line lists and runs
- [Metadata versions](../layering/metadata-versions.md#compiled-content): compiled content in the change feed
- [Effective metadata](../layering/effective-metadata.md#changes-in-a-running-development-environment): how a running
  development environment applies a change
- [Diagnostics](../checking/diagnostics.md): what both report
- [Nupkgs](../structure/nupkgs.md): what the kernel may know of commands and builds
- [Platform overview](../../platform/overview.md): which repository owns what
