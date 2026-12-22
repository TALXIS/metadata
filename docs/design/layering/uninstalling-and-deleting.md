# Uninstalling and deleting

A solution layer can be removed from a stack, as an uninstall does, and a solution can delete a component instance. What
remains of the component instance depends on the other [solution layers](../../platform/glossary.md#layers) of its
stack.

## How it works

Removing the top solution layer brings the one beneath into effect
([L11](../changing/solution-operations.md#how-dataverse-does-it)). Removing the [base](solution-layers.md#the-stack)
deletes the component instance, unless a managed layer of the same publisher lies above and becomes the base. A
managed layer of another publisher directly above the base blocks the removal (L07).

A deletion is a solution layer too, whose record marks the component instance deleted
([L17](solution-layers.md#how-dataverse-does-it)). A soft delete is such a deletion in a solution layer above the base,
where the component type allows it (L26). A solution layer above it that holds the component instance again brings it
back (L27).

## Rules

- <a id="del-1"></a>DEL-1 DO hold a deletion as a solution layer that marks the component instance deleted
  ([L17](solution-layers.md#how-dataverse-does-it)). While that solution layer is on top, the effective metadata lacks
  the component instance
- <a id="del-2"></a>DEL-2 DO soft-delete a component instance only where its component type definition enables soft
  delete and its base belongs to another solution. Delete it for real otherwise (L26)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| L07 | The publisher of the solution that holds the lowest managed layer of a component instance, its base, owns the component instance and its managed properties. When that solution is uninstalled and a managed layer of the same publisher lies above, that managed layer becomes the base and the component instance stays. A managed layer of another publisher directly above the base blocks an uninstall or upgrade that would delete the base. A child of a parent-child relationship is the exception (L24) | Documentation: [layering within a managed solution](https://learn.microsoft.com/power-platform/alm/solution-layers-alm#layering-within-a-managed-solution), [removing dependencies](https://learn.microsoft.com/power-platform/alm/removing-dependencies#example-scenarios), [shared component instance with several publishers](https://learn.microsoft.com/troubleshoot/power-platform/dataverse/working-with-solutions/multiple-publisher-shared-component-failure) |
| L24 | A child of a parent-child relationship ([T12](../metadata/subcomponents.md#how-dataverse-does-it)) has no base that owns it: its parent keeps it. While the parent exists, any solution layer of the child can be uninstalled, the lowest included | Observed |
| L25 | Uninstalling the base of a component instance keeps the component instance where a managed layer of the same publisher lies anywhere above. That managed layer becomes the base, beneath the managed layers of other publishers. Where it was the top, an unmanaged layer with its content appears on top, so what is in effect doesn't change. Whether import, export and upgrade decide by the top and the base alone is open | Observed for an uninstall: recording of 9.2.26112, 2026-12, a web resource under three managed layers. Open for import, export and upgrade |
| L26 | Where the `solutioncomponentconfiguration` of a configured component type enables soft delete (`issoftdeleteenabled`), deleting a component instance whose base belongs to another solution marks it deleted in the deleting solution's layer, and the effective metadata lacks it ([L17](solution-layers.md#how-dataverse-does-it)). The delete is real where the base is unmanaged or belongs to the deleting solution. A child of a parent-child relationship is deleted for real when no other solution layer holds it | Documentation for the setting: [solutioncomponentconfiguration](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponentconfiguration#writable-columns-attributes); the rest is observed |
| L27 | A soft-deleted component instance returns when a solution layer above it holds the component instance again. In a solution file, a component instance without a state is published. Undeleting fails when a component instance it needs is gone | Observed |
| L28 | A soft delete doesn't reach the children of a component instance, except for a publishable component type ([O21](../changing/solution-operations.md#how-dataverse-does-it)), whose children are soft-deleted with it but not undeleted with it. Uninstalling the base solution deletes the component instance, even where a solution above soft-deleted it | Observed |

## Acceptance

- Where soft delete is enabled, the gantt of tickets that `SupportDeskSla` deletes is gone until a solution above holds
  it again. Uninstalling `SupportDesk` deletes it for good (L28)

## Related

- [Solution layers](solution-layers.md): the stack, its base and its top, with the gantt of tickets as the example
- [Solution operations](../changing/solution-operations.md): uninstall and upgrade, which remove solution layers
- [Dependencies between solutions](../dependencies/dependencies-between-solutions.md): what a removal must not break
- [Component type settings](../configured-component-types/component-type-settings.md): the setting that enables soft
  delete
