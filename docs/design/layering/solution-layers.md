# Solution layers

A [solution layer](../../platform/glossary.md#layers) is what one solution says about one
[component instance](../../platform/glossary.md#solutions-and-metadata). Several solutions can hold the same
component instance, whatever its component type. Dataverse stacks their solution layers, one stack for each
component instance, and [merging](merging.md) resolves each stack into what users see.

## Example

In the [support desk](../purpose.md#example), `SupportDesk` creates the attribute `sd_priority` and the
[escalation plan](../configured-component-types/configured-component-types.md#example). The plan is a component instance
of a [configured component type](../../platform/glossary.md#configured-component-type). `SupportDeskSla`, installed
later, changes both. In another team's development environment both solutions are installed as managed, and a developer
there changes `sd_priority` directly:

| Solution layer, from the top | Requirement level of `sd_priority` | Time to escalate of the escalation plan |
|---|---|---|
| The unmanaged layer, which Dataverse shows as Active | `ApplicationRequired` | Not in this solution layer |
| The managed layer of `SupportDeskSla` | `Recommended` | 4 hours |
| The managed layer of `SupportDesk`, the base | `None` | 8 hours |

In each stack the top solution layer wins: the attribute is required, and the plan escalates after 4 hours. Removing the
unmanaged layer, with Dataverse's command Remove active customizations, makes the attribute recommended. Uninstalling
`SupportDeskSla` then makes it optional, and the plan escalates after 8 hours again.

## How it works

### The stack

| Part of the stack | What it is | Rows |
|---|---|---|
| System layer | The bottom: what the runtime builds in | L01 |
| Managed layers | One for each managed solution that holds the component instance, a later one above an earlier one | L02 |
| Base | The lowest managed layer. The publisher of its solution owns the component instance and its managed properties | [L07](uninstalling-and-deleting.md#how-dataverse-does-it) |
| Unmanaged layer | One for all unmanaged solutions and direct changes, shown as Active on top | L09, L14, L29 |
| Top | The highest solution layer. Where the top solution layer wins, it is in effect as it is ([merging](merging.md)) | L01 |
| [User layers](user-layers.md) | Above the solution layers: data, not solutions | |
| Vendor and customer layers | Names of a solution layer by whose it is, seen from the environment owner ([glossary](../../platform/glossary.md#layers)) | |

A component instance and each of its subcomponents have stacks of their own. An entity has one, and so has each of its
attributes, relationships, alternate keys, forms and views (L10). A solution can include a component instance with only
some of its subcomponents ([O12](../changing/solution-operations.md#how-dataverse-does-it)).

In Dataverse, a component instance has one record for each of its solution layers (L17). Each solution layer marks the
properties its solution changed (L12). An unmanaged change waits in an unpublished record until it is published
([L21](../versions/draft-saved-and-published.md#how-dataverse-does-it),
[PUB-3](../versions/draft-saved-and-published.md#pub-3)).

### How the kinds of component types carry the stack

Every [kind of component type](../metadata/kinds-of-component-types.md#kinds-of-component-types) has this stack.
Transitional and configured component types differ in these points:

| Aspect | Transitional and configured component types |
|---|---|
| A solution layer | One whole record of the component type's entity ([T16](../metadata/subcomponents.md#how-dataverse-does-it)) |
| Children of a parent-child relationship | Each stacks apart and has no base: its parent keeps it ([T17](../metadata/subcomponents.md#how-dataverse-does-it), [L24](uninstalling-and-deleting.md#how-dataverse-does-it)) |
| Soft delete | Where the [settings](../configured-component-types/component-type-settings.md#how-it-works) enable it ([L26](uninstalling-and-deleting.md#how-dataverse-does-it)) |
| An attribute marked not layered | One value that every solution layer shares ([T11](../configured-component-types/component-type-settings.md#how-dataverse-does-it)) |

## Rules

- <a id="sl-1"></a>SL-1 DO keep one stack of solution layers for each component instance. Assemble a component instance
  from its own stack and those of its subcomponents, such as an entity's attributes or a parent's children
- <a id="sl-7"></a>SL-7 DO mark in each solution layer which properties its solution changed, beside all properties
  (L12). [EM-5](effective-metadata.md#em-5) explains values with these marks
- <a id="sl-11"></a>SL-11 DO hold an attribute marked not layered once for the component instance, shared by all its
  solution layers. A change to it creates no unmanaged layer
  ([T11](../configured-component-types/component-type-settings.md#how-dataverse-does-it))

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| L01 | A component instance has a stack of solution layers: the system layer at the bottom, managed layers above it, one unmanaged layer on top | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm) |
| L02 | A managed solution installed later sits above those installed before | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm) |
| L09 | All unmanaged solutions and direct changes share one unmanaged layer | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm) |
| L10 | Each component instance has its own solution layers: the attributes, forms, views and relationships of an entity have stacks of their own | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm) |
| L12 | Dataverse's view of a solution layer shows the properties its solution changed, apart from all properties | Documentation: [view the solution layers](https://learn.microsoft.com/power-apps/maker/data-platform/solution-layers#view-the-solution-layers-for-a-component) |
| L14 | Dataverse's UI shows the unmanaged layer as Active, on top of the managed layers. The Active solution holds the unmanaged changes of an environment | Documentation: [view the solution layers](https://learn.microsoft.com/power-apps/maker/data-platform/solution-layers#view-the-solution-layers-for-a-component), [missing dependencies](https://learn.microsoft.com/troubleshoot/power-platform/dataverse/working-with-solutions/missing-dependency-on-solution-import) |
| L16 | Every solution-aware entity has the attributes `solutionid`, `overwritetime`, `componentstate` ([L13](../changing/solution-operations.md#how-dataverse-does-it)), `componentidunique`, `ismanaged` and `supportingsolutionid`. Learn marks `overwritetime`, `componentstate`, `componentidunique` and `supportingsolutionid` for internal use | Documentation: [savedquery](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/savedquery#read-only-columns-attributes) |
| L17 | A component instance has one record for each of its solution layers, told apart by `solutionid` and ordered by `overwritetime`. The record in effect carries a fixed minimum date, and each record beneath carries the time a solution layer above covered it. When the record in effect is marked deleted, the component instance is deleted. The alternate keys of a solution-aware entity include `componentstate` and `overwritetime`, so the records of one component instance repeat its alternate key values | Observed |
| L29 | Every unmanaged solution that contains a component instance exports the same unmanaged layer of it, with changes made through other unmanaged solutions | Observed: recording of 9.2.26112, 2026-12 |

## Acceptance

- The effective entity has the attributes of every solution that adds one, even when a solution above it includes the
  entity without them
- For the recorded fixtures, each component instance has the stack, in the order, that `msdyn_componentlayer` reports in
  the environment

## Related

- [Solution layer order](solution-layer-order.md): which solution layer sits above which
- [Merging](merging.md): how a stack becomes one component instance
- [As developed and as installed](as-developed-and-as-installed.md): which solution is the unmanaged layer
- [Uninstalling and deleting](uninstalling-and-deleting.md): what is left when a solution layer goes
- [User layers](user-layers.md): what users and teams change for themselves, above the solution layers
- [Solution operations](../changing/solution-operations.md): how import, update, upgrade and uninstall change the stacks
