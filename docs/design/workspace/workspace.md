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
([solution layers](../layering/as-developed-and-as-installed.md#as-developed-and-as-installed)).

### Solutions by concern

A workload is split into solutions by concern: usually a data model solution, a business logic solution and a
presentation solution, as in the example. One large solution works too. The solutions being built stack on each other as
the solutions of other vendors do ([the order of solution layers](../layering/solution-layer-order.md#how-it-works)). A
solution that changes a form of a solution beneath it therefore holds a difference
([the target solution](../changing/target-solution.md#how-it-works)). Each workspace edit changes one of them, its
[target solution](../../platform/glossary.md#solutions-and-metadata).

## Rules

- <a id="ws-2"></a>WS-2 DO load the transitive closure of the solutions being built, each solution once however many
  paths lead to it, and nothing else. A second copy would stack twice, and an extra solution changes the effective
  metadata

## Acceptance

- A solution nupkg that both solutions being built depend on, directly and through each other, loads once

## Related

- [Workspace dependencies](workspace-dependencies.md#declaring-what-a-workspace-depends-on): how a solution project
  declares the solutions it depends on
- [What a workspace can answer](what-a-workspace-can-answer.md): what a lookup answers where the workspace holds only
  part of the metadata
- [Metadata sources](metadata-sources.md): where each solution is loaded from
- [Solution layer order](../layering/solution-layer-order.md): the order in which the solutions of a workspace stack
- [Dependency graph](../dependencies/dependency-graph.md) and
  [Dependencies between solutions](../dependencies/dependencies-between-solutions.md): references between
  component instances and between solutions
- [Workspace edits](../changing/workspace-edits.md): changes to the solutions being built
