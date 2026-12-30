# Security roles

A security role is a [platform component type](../../platform/glossary.md#platform-component-type) whose
[solution layers](../../platform/glossary.md#layers) Dataverse's server code resolves by rules of its own
([T07](../layering/merging.md#how-dataverse-does-it)). The kernel resolves them by the same rules. The rule for a custom
security role differs from the rule for a predefined one.

## How it works

| Security role | How its solution layers resolve |
|---|---|
| Custom | An import replaces its privileges |
| Predefined | An import drops the privileges added by hand and keeps the changed privilege levels |

## Rules

- <a id="rol-1"></a>ROL-1 DO let an import replace a custom security role (R04). For a predefined one, drop the
  privileges added by hand and keep the changed privilege levels (R05)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| R04 | An import replaces the privileges of a custom security role with those of the imported solution | Documentation: [merge](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#replace-behavior-for-custom-security-roles) |
| R05 | An import of a predefined security role removes the privileges added by hand and keeps the changed privilege levels | Documentation: [merge](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-behavior-for-predefined-security-roles) |

## Related

- [Merging](../layering/merging.md): the layer merge behavior of every component type, and what an export writes for
  each
- [Solution layers](../layering/solution-layers.md): the stack that these rules resolve
- [Option sets](option-sets.md) and [ribbons](ribbons.md): other component types with a rule of their own
