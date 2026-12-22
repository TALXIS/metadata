# Option sets

An option set is a [platform component type](../../platform/glossary.md#platform-component-type) whose
[solution layers](../../platform/glossary.md#layers) Dataverse's server code resolves by a rule of its own
([T07](../layering/merging.md#how-dataverse-does-it)). The kernel resolves them by the same rule. The options of every
managed layer combine.

## Example

In the [support desk](../purpose.md#example), the solutions `SupportDesk` and `SupportDeskSla`, installed in that order,
both hold the global option set `sd_prioritylevel`:

| Solution | Options |
|---|---|
| `SupportDesk` | Low, Normal, High |
| `SupportDeskSla` | Adds Critical |
| Effective | All four options |

Uninstalling `SupportDeskSla` leaves three options.

## Rules

- <a id="opt-1"></a>OPT-1 DO combine the options of an option set from every managed layer, and restore the options
  beneath when a solution is uninstalled (R03)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| R03 | Every option that a managed solution gives an option set is available. Uninstalling the solution returns the options to their original state | Documentation: [merge](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-choice-columns-options) |

## Acceptance

- Installing `SupportDeskSla` over `SupportDesk` gives the four options of the example. Uninstalling it leaves three

## Related

- [Merging](../layering/merging.md): the layer merge behavior of every component type, and what an export writes for
  each
- [Labels](../metadata/labels.md): the options' labels, which have solution layers of their own
- [Solution layers](../layering/solution-layers.md): the stack that this rule resolves
- [Security roles](security-roles.md) and [ribbons](ribbons.md): other component types with a rule of their own
