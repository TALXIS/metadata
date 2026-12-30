# Workspace dependencies

A [solution being built](../../platform/glossary.md#solution-being-built) builds on solutions of other projects, other
teams and other vendors. Its solution project declares them, the build resolves them, and the [workspace](workspace.md)
loads them.

## How it works

### Declaring what a workspace depends on

A solution project declares the solutions it depends on the way any project declares what it uses, and not what those
depend on in turn:

| Declared as | What it brings | Use |
|---|---|---|
| PD package dependency | A [PD package](../../platform/glossary.md#code-structure) from AppSource, or a PD package nupkg from NuGet: several solutions with migration code and configuration data, installed together in their order | How Microsoft and TALXIS distribute products. The way to depend on another vendor, whose PD package then runs its own upgrade |
| Solution dependency, by a project reference | A solution project in the same repository | The solutions that one repository builds |
| Solution dependency, by a reference to a [solution nupkg](solution-nupkgs.md) | One solution zip, without migration code or data | Like a project reference for the workspace. Another vendor's solution then upgrades without its vendor's code |

The caller hands the kernel the resolved graph: the package version of each nupkg and its place in the NuGet cache. In a
build, the caller is the build SDK
([the graph of solutions](https://github.com/TALXIS/sdk/blob/master/docs/design/what-a-build-hands-the-kernel.md#the-graph-of-solutions)).
A PD package that the repository builds is an entry point too: it names the solutions it installs, and their order
([SLO-1](../layering/solution-layer-order.md#slo-1)).

### Vendor and customer repositories

One solution is a solution being built in its vendor's repository, and a solution that every other repository depends
on. In the [support desk](../purpose.md#example), a vendor ships its three solutions in a PD package, and a customer
builds `CustomerDesk` on them:

| Solution | In the vendor's repository | In the customer's repository |
|---|---|---|
| `SupportDeskData`, `SupportDeskLogic`, `SupportDeskUI` | Solutions being built, stacked in the order of the vendor's import configuration | A PD package dependency: managed layers, read-only |
| `CustomerDesk` | Not loaded | Solution being built: whole component instances that it creates, and differences for those of the vendor's solutions that it changes |

The customer's repository builds `CustomerDesk` as a managed solution zip for test and production, differences included.
An environment that imports it after the vendor's PD package merges the same solution layers that the workspace merges.

## Rules

- <a id="wsd-1"></a>WSD-1 DO bring every solution that a solution being built depends on into the workspace, as a
  PD package dependency or a solution dependency. A reference into a solution that was not loaded cannot be checked
- <a id="wsd-2"></a>WSD-2 DO NOT evaluate project files in the kernel. The build integration hands it the graph that
  NuGet restore resolved, and a second resolver would disagree with it
- <a id="wsd-3"></a>WSD-3 DO accept a PD package as an entry point, and load the solutions it names. A deployment
  installs exactly those, so the workspace checks what an environment will hold
- <a id="wsd-4"></a>WSD-4 DO NOT hard-code a list of system entities or attributes; load Dataverse's own solutions as
  solution dependencies, such as their metadata-only solution nupkgs ([DSN-1](dataverses-own-solutions.md#dsn-1)). They
  change with each release and with the solutions installed in an environment

## Acceptance

- A solution that extends a system entity and an entity of another vendor's solution nupkg loads and validates offline,
  with every reference resolved

## Related

- [Workspace](workspace.md): the solutions of a workspace, loaded together
- [Solution nupkgs](solution-nupkgs.md): solution nupkgs, metadata-only ones included
- [What a workspace can answer](what-a-workspace-can-answer.md): what a lookup into a solution that was not loaded
  answers
- [Metadata sources](metadata-sources.md): where each solution is loaded from
- [Solution layers](../layering/solution-layers.md): the managed layers that dependencies load as
- [Command line and build](../apis-and-tools/command-line-and-build.md): the callers that hand over the graph
