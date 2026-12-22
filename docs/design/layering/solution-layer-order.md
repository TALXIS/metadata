# Solution layer order

The order of the [solution layers](../../platform/glossary.md#layers) in a stack decides which of them lies on top, and
so what users see. The kernel derives this order for the solutions of a workspace.

## How it works

In an environment, an import places a new managed layer by the first rule of L18 that applies. A workspace has no such
history, so the kernel derives the order from what decides it in an environment:

| Input | Effect on the order |
|---|---|
| Dependencies | A solution sits above the solutions it depends on (L15) |
| A [PD package](../../platform/glossary.md#code-structure), the one the repository builds included | Its solutions stack in the order of its import configuration, `ImportConfig.xml` (L22) |
| Patches and pending upgrades | A patch stays with its parent solution. A pending upgrade sits above its base solution and its patches (L03, L04) |
| Updates and upgrades | The managed layer of the solution stays where it is (L05) |
| Publisher | Where the environment allows it, a solution sits directly above the top solution layer of its publisher (L18, L19) |
| An environment read as a [metadata source](../../platform/glossary.md#solutions-and-metadata) | The order it recorded, which includes the positions that imports requested with `LayerDesiredOrder` (L06, L20) |

## Rules

- <a id="slo-1"></a>SLO-1 DO derive the order of managed layers from the inputs that [the table](#how-it-works) lists,
  and from nothing else
- <a id="slo-2"></a>SLO-2 DO report two solutions whose order nothing fixes when the effective metadata depends on that
  order, and pick no order. A guessed order is a precedence rule that Dataverse doesn't have
- <a id="slo-3"></a>SLO-3 DO NOT let a consumer choose the solutions of a workspace or their order. A test may state
  them

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| L03 | A patch sits on the solution layer of its parent solution, below solutions installed after the parent | Documentation: [layering within a managed solution](https://learn.microsoft.com/power-platform/alm/solution-layers-alm#layering-within-a-managed-solution), [patches](https://learn.microsoft.com/power-platform/alm/create-patches-simplify-solution-updates) |
| L04 | A pending upgrade, the solution with the suffix `_Upgrade`, sits above its base solution and its patches | Documentation: [layering within a managed solution](https://learn.microsoft.com/power-platform/alm/solution-layers-alm#layering-within-a-managed-solution) |
| L05 | An update or an upgrade of a solution changes its managed layer in place | Observed: [making solution imports fast](https://blog.networg.com/making-solution-imports-fast/) |
| L06 | An import can ask for the place of its managed layer with `LayerDesiredOrder`. Learn marks it for internal use, and only allow-listed solutions and publishers may use it | Documentation: [LayerDesiredOrder](https://learn.microsoft.com/dotnet/api/microsoft.crm.sdk.messages.importsolutionrequest.layerdesiredorder), [error codes](https://learn.microsoft.com/power-apps/developer/data-platform/reference/web-service-error-codes) |
| L15 | Dependencies between managed solutions, as well as import order, influence the order of their managed layers | Documentation: [implementation guide](https://learn.microsoft.com/dynamics365/guidance/implementation-guide/application-lifecycle-management-product#customer-engagement-apps) |
| L18 | An import places a new managed layer by the first rule that applies. The solution's own managed layer is changed where it is. A patch or a pending upgrade goes directly above the solution layers of its parent solution. A requested position applies (L06, L20). Where the environment allows it, the managed layer goes directly above the top solution layer of a solution of the same publisher. Otherwise it goes on top of the managed layers, below the unmanaged layer | Observed |
| L19 | A new developer environment doesn't apply the publisher rule of L18. A managed layer of the base's publisher went on top, above another publisher's managed layer, not directly above the base | Observed: recording of 9.2.26112, 2026-12 |
| L20 | A requested position asks to go below or above named solutions, or to be the base. It can't name the unmanaged, default or basic solution, nor a solution with a pending upgrade. A request to go below can name only solutions of the same publisher | Observed |
| L22 | Package Deployer imports the solutions of a PD package in the order that its `ImportConfig.xml` lists them. `pac package add-solution` sets that place with `--import-order` | Documentation: [ALM with Package Deployer](https://learn.microsoft.com/power-platform/architecture/reference-architectures/implement-alm-approach#workflow), [`pac package add-solution`](https://learn.microsoft.com/power-platform/developer/cli/reference/package#pac-package-add-solution) |

## Acceptance

- In the [support desk](../purpose.md#example), a patch of `SupportDesk` installed after `SupportDeskSla` sits below
  `SupportDeskSla` in every stack

## Related

- [Solution layers](solution-layers.md): the stack of one component instance, from the system layer to the top
- [Merging](merging.md): how the solution layers combine once their order is known
- [Workspace](../workspace/workspace.md): solutions being built and the solutions a workspace depends on
- [Dependencies between solutions](../dependencies/dependencies-between-solutions.md): the dependencies that fix a part
  of the order
- [Solution operations](../changing/solution-operations.md): how import, update, upgrade and uninstall change the stacks
