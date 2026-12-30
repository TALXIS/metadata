# Ribbons

A ribbon is a [platform component type](../../platform/glossary.md#platform-component-type) whose
[solution layers](../../platform/glossary.md#layers) Dataverse's server code resolves by a rule of its own
([T07](../layering/merging.md#how-dataverse-does-it)). The kernel resolves them by the same rule. Each part of a ribbon
customization has solution layers of its own, and its top solution layer wins.

## Rules

- <a id="rib-1"></a>RIB-1 DO resolve each part of a ribbon customization from its own solution layers, top wins (R02)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| R02 | Ribbons merge. Each part of a ribbon customization, such as a custom action, a hidden action, a command, a rule or a context group, is a component instance with its own solution layers, and its top solution layer is in effect. Managed layers of publishers other than Microsoft go above Microsoft's. The ribbon is recalculated from the lowest solution layer up, the unmanaged layer last. A hidden action has no inverse: only a new solution version of the solution that added it removes it, never a patch | Documentation: [solution layers of a command](https://learn.microsoft.com/troubleshoot/power-platform/power-apps/create-and-use-apps/ribbon-issues-button-visible#determine-why-a-button-is-visible), [hide custom actions](https://learn.microsoft.com/power-apps/developer/model-driven-apps/define-custom-actions-modify-ribbon#types-of-custom-actions), [introduction to solutions](https://learn.microsoft.com/dynamics365/customerengagement/on-premises/developer/introduction-solutions#conflict-resolution) and the ribbon component types in [solutioncomponent](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponent) |

## Acceptance

- Ribbons resolve as fixtures recorded from an environment say they do

## Related

- [Merging](../layering/merging.md): the layer merge behavior of every component type, and what an export writes for
  each
- [Solution layers](../layering/solution-layers.md): the stack that this rule resolves
- [Option sets](option-sets.md) and [security roles](security-roles.md): other component types with a rule of their own
