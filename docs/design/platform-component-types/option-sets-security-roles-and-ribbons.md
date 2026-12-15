# Option sets, security roles and ribbons

Option sets, security roles and ribbons are
[platform component types](../../platform/glossary.md#platform-component-type) whose
[solution layers](../../platform/glossary.md#layers) Dataverse's server code resolves by rules of their own
([T07](../layering/merging.md#how-dataverse-does-it)). The kernel resolves them by the same rules.
[Merging](../layering/merging.md#layer-merge-behaviors) gives the layer merge behavior of every component type, and what
an export writes for each.

## Example

In the [support desk](../purpose.md#example), the solutions `SupportDesk` and `SupportDeskSla`, installed in that order,
both hold the global option set `sd_prioritylevel`:

| Solution | Options |
|---|---|
| `SupportDesk` | Low, Normal, High |
| `SupportDeskSla` | Adds Critical |
| Effective | All four options |

Uninstalling `SupportDeskSla` leaves three options.

## How it works

| Component type | How its solution layers resolve | Rule |
|---|---|---|
| Option set | The options of every managed layer combine | [OSR-1](#osr-1) |
| Custom security role | An import replaces its privileges | [OSR-2](#osr-2) |
| Predefined security role | An import drops the privileges added by hand and keeps the changed privilege levels | [OSR-2](#osr-2) |
| Ribbon | Each part of a ribbon customization has solution layers of its own, and its top solution layer wins | [OSR-3](#osr-3) |

## Rules

- <a id="osr-1"></a>OSR-1 DO combine the options of an option set from every managed layer, and restore the options
  beneath when a solution is uninstalled (R03)
- <a id="osr-2"></a>OSR-2 DO let an import replace a custom security role (R04). For a predefined one, drop the
  privileges added by hand and keep the changed privilege levels (R05)
- <a id="osr-3"></a>OSR-3 DO resolve each part of a ribbon customization from its own solution layers, top wins (R02)

## How Dataverse does it

| Id | Behavior | [Evidence](../principles.md#evidence) |
|---|---|---|
| R02 | Ribbons merge. Each part of a ribbon customization, such as a custom action, a hidden action, a command, a rule or a context group, is a component instance with its own solution layers, and its top solution layer is in effect. Managed layers of publishers other than Microsoft go above Microsoft's. The ribbon is recalculated from the lowest solution layer up, the unmanaged layer last. A hidden action has no inverse: only a new solution version of the solution that added it removes it, never a patch | Documentation: [solution layers of a command](https://learn.microsoft.com/troubleshoot/power-platform/power-apps/create-and-use-apps/ribbon-issues-button-visible#determine-why-a-button-is-visible), [hide custom actions](https://learn.microsoft.com/power-apps/developer/model-driven-apps/define-custom-actions-modify-ribbon#types-of-custom-actions), [introduction to solutions](https://learn.microsoft.com/dynamics365/customerengagement/on-premises/developer/introduction-solutions#conflict-resolution) and the ribbon component types in [solutioncomponent](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponent) |
| R03 | Every option that a managed solution gives an option set is available. Uninstalling the solution returns the options to their original state | Documentation: [merge](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-choice-columns-options) |
| R04 | An import replaces the privileges of a custom security role with those of the imported solution | Documentation: [merge](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#replace-behavior-for-custom-security-roles) |
| R05 | An import of a predefined security role removes the privileges added by hand and keeps the changed privilege levels | Documentation: [merge](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-behavior-for-predefined-security-roles) |

## Acceptance

- Installing `SupportDeskSla` over `SupportDesk` gives the four options of the example. Uninstalling it leaves three
- Ribbons resolve as fixtures recorded from an environment say they do

## Related

- [Merging](../layering/merging.md): the layer merge behavior of every component type
- [Form, sitemap and app module differences](form-sitemap-and-app-module-differences.md): the platform component types
  that merge a difference
- [Solution layers](../layering/solution-layers.md): the stacks these rules resolve
- [Labels](../metadata/labels.md): the options' labels, which have solution layers of their own
