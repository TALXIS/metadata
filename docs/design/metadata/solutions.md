# Solutions

A [solution](../../platform/glossary.md#solution) is what Dataverse imports into an environment: a versioned set of
component instances of one publisher. This topic covers the solution and its publisher. What an import, an update or an
uninstall does is in [solution operations](../changing/solution-operations.md).

## Example

The [support desk](../purpose.md#example) ships in the solution `SupportDesk`:

| Part | In `SupportDesk` |
|---|---|
| Unique name | `SupportDesk` |
| Publisher | Unique name `supportdeskteam`, customization prefix `sd`, option value prefix 47300 |
| Solution version | 1.4.0.0 |
| Root components | The entity `sd_ticket` with all its subcomponents, and the app module "Support desk" |
| Missing dependencies | None: everything it uses is in it or in Dataverse's system solution |

A patch of it has the solution version 1.4.1.0. `SupportDeskSla` is another solution of the same publisher.

## How it works

### What a solution's manifest holds

| Part | Meaning |
|---|---|
| Unique name | Names the solution in every environment ([O17](../changing/solution-operations.md#how-dataverse-does-it)) |
| Publisher | Owns the component instances created in the solution (SP02) |
| [Solution version](../../platform/glossary.md#solution-version) | Four numbers: major, minor, build and revision (SP03) |
| Managed or unmanaged | How the solution was exported, which decides its [solution layer](../../platform/glossary.md#solution-layer) on import |
| Parent solution | Set only on a patch ([O06](../changing/solution-operations.md#how-dataverse-does-it)) |
| [Root components](../../platform/glossary.md#root-component) | Each with all its subcomponents, with selected ones, or as a shell ([O12](../changing/solution-operations.md#how-dataverse-does-it)) |
| Missing dependencies | What the target environment must already hold ([D03](../dependencies/dependencies-between-solutions.md#how-dataverse-does-it)) |

### Publishers

A publisher has a unique name and two prefixes (SP01). The customization prefix starts the names of new entities,
attributes and relationships, such as `sd_ticket`. The option value prefix starts the values of new options, so two
publishers' options rarely collide in one option set.

A component instance belongs to the publisher of the solution it was created in. It can move to another solution of that
publisher, never to another publisher's (SP02). Managed properties protect it against other publishers
([managed properties](../layering/managed-properties.md)).

## Rules

- <a id="sln-1"></a>SLN-1 DO identify a solution and a publisher by their unique names
- <a id="sln-2"></a>SLN-2 DO compare solution versions as four numbers, never as text. As text, 1.10.0.0 sorts before
  1.9.0.0
- <a id="sln-3"></a>SLN-3 DO give a new entity, attribute or relationship a name that starts with the customization
  prefix of the target solution's publisher, and a new option a value that starts with its option value prefix
- <a id="sln-4"></a>SLN-4 DO NOT move a component instance to a solution of another publisher (SP02)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| SP01 | A publisher's customization prefix has at most 8 characters. Its option value prefix is a number from 10000 to 99999, prepended to the values of new options | Documentation: [publisher](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/publisher), [merge choice options](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-choice-columns-options) |
| SP02 | The publisher of the solution where a component instance was created owns it. Ownership moves between solutions of one publisher, not across publishers, and can't change once a managed solution has introduced the component instance | Documentation: [solution publisher](https://learn.microsoft.com/power-platform/alm/solution-concepts-alm#solution-publisher) |
| SP03 | A solution version has the format major.minor.build.revision | Documentation: [solution version numbers](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions#understanding-version-numbers-for-updates) |

## Acceptance

- A workspace edit that adds an attribute to `sd_ticket` in `SupportDesk` names it `sd_...`, and a new option of
  `sd_priority` gets a value that starts with 47300, such as 473000000

## Related

- [Component instances](component-instances.md): what a solution holds
- [Solution operations](../changing/solution-operations.md): import, update, upgrade, patch, uninstall and export
- [Solution layers](../layering/solution-layers.md): where a solution's content sits in an environment
- [Dependencies between solutions](../dependencies/dependencies-between-solutions.md): missing dependencies
