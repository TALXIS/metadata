# Behavior and presentation

What a [component instance](component-instances.md) holds is either behavior, which every caller must obey, or
presentation, which advises the program that shows it.

## How it works

A component type definition sorts the properties and component elements of its component instances into behavior and
presentation:

| Kind | What it covers | Force |
|---|---|---|
| Behavior | What is required, valid, allowed and computed | Holds for every caller; the runtime enforces it |
| Presentation | Layout, order and formatting | Advice to a [channel](../../platform/glossary.md#workloads-and-apps) |

A [user layer](../layering/user-layers.md) changes presentation only. The
[workload contract](../apis-and-tools/workload-contract.md) tells each channel what it must enforce.

## Rules

- <a id="psn-1"></a>PSN-1 DO let the component type definition state which properties and component elements of its
  component instances are behavior and which are presentation

## Related

- [User layers](../layering/user-layers.md): changes to presentation only
- [Workload contract](../apis-and-tools/workload-contract.md): behavior that every channel enforces
- [Component types](component-types.md): what else a component type definition says
