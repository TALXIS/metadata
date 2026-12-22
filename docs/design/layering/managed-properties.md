# Managed properties

A [managed property](../../platform/glossary.md#dataverse-names) says whether others may change a component instance
once its solution is installed as managed. Every component instance has the managed property "Can be customized", and
many component types add more. Publishers use them to protect what their solution needs to work. The kernel reports a
change that Dataverse would ignore or refuse before anyone deploys it.

## Example

In the [support desk](../purpose.md#example), the team turns off "Display name can be modified" on the entity
`sd_ticket`. It turns off "Can be customized" on the attribute `sd_priority` and on the
[escalation plan](../configured-component-types/configured-component-types.md#example), a component instance of a
[configured component type](../../platform/glossary.md#configured-component-type). Then it ships `SupportDesk` as a
managed solution. A customer's developer builds a solution over it:

| Change in the customer's solution | Managed property in `SupportDesk` | Result |
|---|---|---|
| Renames `sd_ticket` to "Case" | Display name can be modified: off | Left out, and reported |
| Adds the view "My tickets" to `sd_ticket` | New views can be created: on | Applied |
| Makes `sd_priority` required | Can be customized: off | Left out, and reported |
| Makes the escalation plan escalate after 2 hours | Can be customized: off | Refused, and reported |

A later update of `SupportDesk` may turn these managed properties back on, because it comes from the same publisher. It
can't turn off one that is on.

## How it works

### Where managed properties apply

A publisher sets managed properties in the unmanaged layer of its development environment, and they take effect once the
solution is installed as managed (P03). The publisher of the [base](solution-layers.md#the-stack) owns them
([L07](uninstalling-and-deleting.md#how-dataverse-does-it)).

In a workspace, the solutions being built are unmanaged, so nothing restricts changes to their own component instances.
Solution dependencies and PD package dependencies, which the workspace loads but doesn't build, are managed layers, so
their managed properties apply ([MP-2](#mp-2)). [Deployed metadata](../../platform/glossary.md#solutions-and-metadata)
restricts [user layers](what-a-user-layer-may-change.md) the same way.

### How the kinds of component types differ

| [Kind](../metadata/kinds-of-component-types.md#kinds-of-component-types) | Managed properties |
|---|---|
| [Platform component types](../../platform/glossary.md#platform-component-type) | An entity has the most managed properties (P02), an attribute and a relationship fewer (P06), others as P08 lists. A change they forbid is left out without an error (P04) |
| [Transitional](../../platform/glossary.md#transitional-component-type) and configured component types | An update or delete by anyone but the publisher is refused, not left out. So is a new child under a parent that forbids it (P04) |

## Rules

- <a id="mp-1"></a>MP-1 DO read and write the managed properties of every component instance with it, in every format. A
  solution written back without them loses its publisher's protection
- <a id="mp-2"></a>MP-2 DO apply the managed properties of a managed layer to every solution layer above it from another
  publisher, and to the unmanaged layer (P05)
- <a id="mp-3"></a>MP-3 DO treat "Can be customized" off as every other managed property off (P01)
- <a id="mp-4"></a>MP-4 DO give a forbidden change the effect it has in Dataverse (P04), and report it as a
  [diagnostic](../../platform/glossary.md#solutions-and-metadata)
- <a id="mp-5"></a>MP-5 DO apply an update's change to a managed property only where it relaxes a restriction, and apply
  the rest of the update (P03)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| P01 | Every component instance has "Can be customized" (`IsCustomizable`). A managed component instance states through its managed properties what may be customized above it. With "Can be customized" off, nothing may | Documentation: [managed properties](https://learn.microsoft.com/power-platform/alm/managed-properties-alm), [use managed properties](https://learn.microsoft.com/power-platform/alm/use-managed-properties) |
| P02 | An entity has the most managed properties: display name, new forms, charts and views, creating attributes, hierarchical relationship, change tracking, search and any other property | Documentation: [managed properties](https://learn.microsoft.com/power-platform/alm/managed-properties-alm#view-and-edit-table-managed-properties), [use managed properties](https://learn.microsoft.com/power-platform/alm/use-managed-properties) |
| P03 | Managed properties are set in the unmanaged layer of a development environment and take effect once the solution is installed as managed. Only an update from the same publisher changes them, and only to make them less restrictive: a stricter value in an update is ignored, and the rest of the update applies | Documentation: [use managed properties](https://learn.microsoft.com/power-platform/alm/use-managed-properties#update-managed-properties) |
| P04 | A change to a component instance that isn't customizable, by another publisher's solution layer or as an unmanaged change, is left out without an error. For a component instance of a configured component type, an update or delete by anyone but its publisher is refused, and adding a subcomponent under a parent that forbids it is refused | Observed |
| P05 | Only a solution of the same publisher can change a component instance that isn't customizable: no solution layer of another publisher, and no unmanaged change. Managed properties don't restrict unmanaged component instances | Documentation: [use managed properties](https://learn.microsoft.com/power-platform/alm/use-managed-properties) |
| P06 | The managed properties of an attribute include its requirement level, the only one that uses `CanBeChanged`, and the behavior of a date and time attribute. A relationship has only "Can be customized" | Documentation: [use managed properties](https://learn.microsoft.com/power-platform/alm/use-managed-properties), [managed properties](https://learn.microsoft.com/power-platform/alm/managed-properties-alm#view-and-edit-relationship-managed-properties) |
| P07 | An environment where a managed solution of a publisher is installed can't hold an unmanaged solution of that publisher | Documentation: [use managed properties](https://learn.microsoft.com/power-platform/alm/use-managed-properties#update-managed-properties) |
| P08 | Forms, charts, views, option sets, web resources, processes, security roles and many other component types have "Can be customized". Forms and views also have "Can be deleted". A process also says whether plug-in steps of other publishers run for the message of its custom process action | Documentation: [use managed properties](https://learn.microsoft.com/power-platform/alm/use-managed-properties) |

## Acceptance

- A change that managed properties forbid is reported, with the solution that made it and the managed property it breaks
- An update from the same publisher changes a component instance that isn't customizable, and nothing is reported
- A solution being built changes its own entity freely, whatever managed properties it sets on that entity

## Related

- [Solution layers](solution-layers.md): the managed layers whose managed properties apply
- [What a user layer may change](what-a-user-layer-may-change.md): what deployed metadata lets a user or a team change
- [Solution operations](../changing/solution-operations.md): imports and updates, which bring managed properties
