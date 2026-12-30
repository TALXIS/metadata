# Dependencies between solutions

A solution depends on another when one of its component instances needs a component instance that the other solution
provides.

## Example

In the [support desk](../purpose.md#example), the main form of tickets shows the attribute `sd_priority`. A second
solution that adds the form but doesn't reference `SupportDesk` gets an error for `sd_priority`.

## How it works

The kernel derives these dependencies between solutions. It compares them with what the solution declares: the
references of its solution project, and the missing dependencies in its manifest.

## Rules

- <a id="dps-1"></a>DPS-1 DO report as an error a component instance that needs a component instance from a solution
  that its solution doesn't reference (D04)
- <a id="dps-2"></a>DPS-2 DO report a cycle of references between solutions as an error
- <a id="dps-3"></a>DPS-3 DO write the missing dependencies of a solution's manifest from the dependency graph (D03),
  leaving out the solution that defines a configured component type (D22)
- <a id="dps-4"></a>DPS-4 DO refuse to remove a component instance or uninstall a solution while something outside it
  depends on it (D02)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| D02 | A component instance can't be deleted while another depends on it | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components) |
| D03 | Export warns about component instances that a solution needs and doesn't contain. Its manifest lists each in `MissingDependencies`, with the required and the dependent component instance | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components), [missing dependencies](https://learn.microsoft.com/troubleshoot/power-platform/dataverse/working-with-solutions/missing-dependency-on-solution-import) |
| D04 | An import fails when a required component instance is neither in the solution nor in the target environment | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components) |
| D06 | A patch depends on its parent solution | Documentation: [patches](https://learn.microsoft.com/power-platform/alm/create-patches-simplify-solution-updates) |
| D21 | Adding a component instance to a solution with its required component instances ([AddSolutionComponentRequest](https://learn.microsoft.com/dotnet/api/microsoft.crm.sdk.messages.addsolutioncomponentrequest)) adds those that are unmanaged, and cascades through them. A managed required component instance becomes a missing dependency | Observed |
| D22 | A solution that holds component instances of a configured component type doesn't list the solution that defines the component type among its missing dependencies. That solution must be installed first | Observed |

## Acceptance

- A solution that adds a form to the system entity account, with a lookup to another vendor's entity, validates with
  every reference resolved

## Related

- [Dependency graph](dependency-graph.md): the dependencies between component instances, which these follow from
- [Workspace dependencies](../workspace/workspace-dependencies.md): how a solution project declares the solutions it
  builds on
- [Solution operations](../changing/solution-operations.md): import, upgrade and uninstall, which dependencies can
  refuse
- [Solution layer order](../layering/solution-layer-order.md): a solution sits above the solutions it depends on
