# Workspace

A [workspace](../../platform/glossary.md#solutions-and-metadata) is the source of a
[workload](../../platform/glossary.md#workloads-and-apps): the solutions a repository builds, loaded together with every
solution they depend on. A solution means little alone. Its forms show attributes of other solutions' entities, and its
views filter on system attributes. The kernel reads, checks and changes the whole workspace together, without an
environment.

## Example

In the [support desk](../purpose.md#example), one repository builds three solutions, one for each concern, and a
PD package that installs them in this order. Its workspace holds these solutions:

| Solution | Kind | Comes in through |
|---|---|---|
| `SupportDeskData`: the entity `sd_ticket`, its attribute `sd_priority` and an empty main form of tickets | Solution being built | Its solution project |
| `SupportDeskLogic`: plug-in steps and business rules on `sd_ticket` | Solution being built | Its solution project, which references the project of `SupportDeskData` |
| `SupportDeskUI`: the tabs of the main form of tickets, as a difference, and the app module "Support desk" | Solution being built | Its solution project, which references the project of `SupportDeskData` |
| A knowledge base that another team of the organization builds | Solution dependency | A solution nupkg |
| Dataverse's own solutions, with `account` and `contact` | Solution dependency | Metadata-only solution nupkgs |

The main form of tickets shows `sd_priority` and a lookup to `account`. Both resolve in the workspace, offline.

## How it works

### Solutions in a workspace

A workspace holds [solutions being built](../../platform/glossary.md#solution-being-built) and the solutions they depend
on. A solution being built comes from a solution project: a project in the repository whose build makes one solution
zip. The solutions it depends on load as managed layers, read-only, below the solutions that depend on them
([solution layers](../layering/solution-layers.md#as-developed-and-as-installed)).

### Declaring what a workspace depends on

A solution project declares the solutions it depends on the way any project declares what it uses, and not what those
depend on in turn:

| Declared as | What it brings | Use |
|---|---|---|
| PD package dependency | A [PD package](../../platform/glossary.md#code-structure) from AppSource, or a PD package nupkg from NuGet: several solutions with migration code and configuration data, installed together in their order | How Microsoft and TALXIS distribute products. The way to depend on another vendor, whose PD package then runs its own upgrade |
| Solution dependency, by a project reference | A solution project in the same repository | The solutions that one repository builds |
| Solution dependency, by a reference to a [solution nupkg](solution-nupkgs.md) | One solution zip, without migration code or data | Like a project reference for the workspace. Another vendor's solution then upgrades without its vendor's code |

NuGet restore in the build resolves the nupkgs. The build integration, the part of the build SDK that knows how
references resolve, reads the resolved graph. It hands the kernel the package version of each nupkg and its place in the
NuGet cache. A PD package that the repository builds is an entry point too: it names the solutions it installs, and
their order ([SL-3](../layering/solution-layers.md#sl-3)).

### Solutions by concern

A workload is split into solutions by concern: usually a data model solution, a business logic solution and a
presentation solution, as in the example. One large solution works too. The solutions being built stack on each other as
the solutions of other vendors do
([the order of solution layers](../layering/solution-layers.md#the-order-of-solution-layers-in-a-workspace)). A solution
that changes a form of a solution beneath it therefore holds a difference
([workspace edits](../changing/workspace-edits.md#whole-component-instances-and-differences)). Each workspace edit
changes one of them, its [target solution](../../platform/glossary.md#solutions-and-metadata).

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

### Coverage

A lookup in a workspace answers found, not found or unknown. Unknown means that the loaded metadata does not cover the
question. A solution it depends on may lie outside the workspace, or a metadata-only solution nupkg or a
[capture](metadata-sources.md#live-environments-and-captures) may hold only part of a solution. Each loaded solution
records what it covers.

## Rules

- <a id="ws-1"></a>WS-1 DO bring every solution that a solution being built depends on into the workspace, as a
  PD package dependency or a solution dependency. A reference into a solution that was not loaded cannot be checked
- <a id="ws-2"></a>WS-2 DO load the transitive closure of the solutions being built, each solution once however many
  paths lead to it, and nothing else. A second copy would stack twice, and an extra solution changes the effective
  metadata
- <a id="ws-3"></a>WS-3 DO NOT evaluate project files in the kernel. The build integration hands it the graph that NuGet
  restore resolved, and a second resolver would disagree with it
- <a id="ws-4"></a>WS-4 DO accept a PD package as an entry point, and load the solutions it names. A deployment installs
  exactly those, so the workspace checks what an environment will hold
- <a id="ws-5"></a>WS-5 DO answer "not found" only when the workspace covers the question, and "unknown" otherwise. A
  report that something does not exist, when its solution was not loaded, sends a person after a false error
- <a id="ws-6"></a>WS-6 DO NOT certify a workload as sound when one of its checks got the answer unknown. A check that
  passed on partial metadata can still fail at import
- <a id="ws-7"></a>WS-7 DO NOT hard-code a list of system entities or attributes, and load Dataverse's own solutions as
  solution dependencies instead, such as from their metadata-only solution nupkgs ([SN-4](solution-nupkgs.md#sn-4)).
  They change with each release and with the solutions installed in an environment

## Acceptance

- A solution nupkg that both solutions being built depend on, directly and through each other, loads once
- A solution that extends a system entity and an entity of another vendor's solution nupkg loads and validates offline,
  with every reference resolved

## Related

- [Metadata sources](metadata-sources.md): where each solution is loaded from
- [Solution nupkgs](solution-nupkgs.md): solution nupkgs, metadata-only ones included
- [Solution layers](../layering/solution-layers.md): the order in which the solutions of a workspace stack
- [Dependencies](../layering/dependencies.md): references between component instances and between solutions
- [Workspace edits](../changing/workspace-edits.md): changes to the solutions being built
- [Command line and build](../serving/command-line-and-build.md): the build integration
