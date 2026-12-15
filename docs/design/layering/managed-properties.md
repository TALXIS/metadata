# Managed properties

A [managed property](../../platform/glossary.md#dataverse-names) says whether others may change a component instance
once its solution is installed as managed. Publishers use managed properties to protect what their solution needs to
work. The kernel reads them with each component instance and applies them as Dataverse does. A change that Dataverse
would ignore or refuse is then reported before anyone deploys it.

## Example

A team builds a support desk. The team turns off "Display name can be modified" on the entity `sd_ticket`, and "Can be
customized" on the attribute `sd_priority`. Then it ships `SupportDesk` as a managed solution. A customer's developer
builds a solution over it:

| Change in the customer's solution | Managed property in `SupportDesk` | Result |
|---|---|---|
| Renames `sd_ticket` to "Case" | Display name can be modified: off | Left out, and reported |
| Adds the view "My tickets" to `sd_ticket` | New views can be created: on | Applied |
| Makes `sd_priority` required | Can be customized: off | Left out, and reported |

A later update of `SupportDesk` may change all three, because it comes from the same publisher.

## How it works

### Where managed properties apply

A publisher sets managed properties in the unmanaged layer of its development environment. They take effect once the
solution is installed as managed, and only the publisher's own updates change them. In a workspace, the solutions being
built are unmanaged, so nothing restricts changes to their own component instances. Reference solutions, which the
workspace depends on but doesn't build, are managed layers. Their managed properties restrict every solution above them.

### What managed properties control

| Component type | Managed properties |
|---|---|
| Entity | Can be customized, which turns all others off; display name; new forms, charts and views; hierarchical relationship; change tracking; search; any other property |
| Attribute | Can be customized; display name; requirement level; the date and time behavior of a date attribute; any other property |
| Relationship | Can be customized, and nothing else |
| Many other component types, such as a web resource, a process, a chart or a dashboard | Can be customized |

### Applying managed properties

The kernel composes each solution layer over the managed layers beneath it. It checks every change against their managed
properties. A forbidden change has the effect it has in Dataverse, and the kernel reports it as a
[diagnostic](../../platform/glossary.md#solutions-and-metadata).
[Deployed metadata](../../platform/glossary.md#solutions-and-metadata) restricts user layers the same way
([user layers](user-layers.md)).

## Rules

- <a id="mp-1"></a>MP-1 DO read and write the managed properties of every component instance with it, in every format. A
  solution written back without them loses its publisher's protection in every environment
- <a id="mp-2"></a>MP-2 DO apply the managed properties of a managed layer to every solution layer above it from another
  publisher, and to the unmanaged layer. Dataverse lets only the same publisher change a component instance that isn't
  customizable, and doesn't restrict unmanaged component instances
- <a id="mp-3"></a>MP-3 DO treat "Can be customized" off as every other managed property off. Dataverse does, so
  checking one managed property alone lets a forbidden change through
- <a id="mp-4"></a>MP-4 DO give a forbidden change the effect it has in Dataverse, and report it as a diagnostic.
  Applying it shows effective metadata that no environment has, and dropping it silently hides why a change does nothing

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| P01 | A managed component instance states through its managed properties what may be customized above it. With "Can be customized" off, nothing may | Documentation: [managed properties](https://learn.microsoft.com/power-platform/alm/managed-properties-alm) |
| P02 | An entity has the most managed properties: display name, new forms, charts and views, hierarchical relationship, change tracking, search and any other property | Documentation: [managed properties](https://learn.microsoft.com/power-platform/alm/managed-properties-alm#view-and-edit-table-managed-properties) |
| P03 | Managed properties are set in the unmanaged layer of a development environment. They take effect once the solution is installed as managed, and change only by an update from the same publisher | Documentation: [managed properties](https://learn.microsoft.com/power-platform/alm/managed-properties-alm) |
| P04 | An unmanaged change to a component instance that isn't customizable is left out without an error. For a component instance of a configured component type from another publisher, the change is refused | Assumed |
| P05 | Only a solution of the same publisher can change a component instance that isn't customizable: no solution layer of another publisher, and no unmanaged change. Managed properties don't restrict unmanaged component instances | Documentation: [use managed properties](https://learn.microsoft.com/power-platform/alm/use-managed-properties) |
| P06 | The managed properties of an attribute include its requirement level, the only one that uses `CanBeChanged`, and the behavior of a date and time attribute. A relationship has only "Can be customized" | Documentation: [use managed properties](https://learn.microsoft.com/power-platform/alm/use-managed-properties), [managed properties](https://learn.microsoft.com/power-platform/alm/managed-properties-alm#view-and-edit-relationship-managed-properties) |

## Acceptance

- A change that managed properties forbid is reported, with the solution that made it and the managed property it breaks
- An update from the same publisher changes a component instance that isn't customizable, and nothing is reported
- A solution being built changes its own entity freely, whatever managed properties it sets on that entity

## Related

- [Solution layers](solution-layers.md): the managed layers whose managed properties apply
- [User layers](user-layers.md): what deployed metadata lets a user or a team change
- [Solution operations](../changing/solution-operations.md): imports and updates, which bring managed properties
