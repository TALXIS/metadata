# Adding a component type

Adding a [component type](component-types.md) is rare. This topic says when one is worth its cost, and when to hold
configuration as records of an entity instead.

## Example

The team of the [support desk](../purpose.md#example) wants checklists that support engineers tick off while they triage
a ticket. A checklist is not a new component type. Support managers change checklists in production, so they are records
of an entity `sd_checklist`. If every environment must start with the same checklists, a
[data package](../../platform/glossary.md#code-structure) moves those records with the deployment. Its schema tells the
import not to update existing records ([CM13](../libraries/data-packages-library.md#how-dataverse-does-it)), so a
deployment keeps what the managers changed.

## How it works

A component type costs time in every solution import, load, check and merge, in Dataverse and in the kernel. Its shape
can't change once solutions contain its component instances. So most configuration is records of an entity, as the
checklists of the [example](#example) are ([ACT-1](#act-1) to [ACT-3](#act-3)).
[Configured component types](../configured-component-types/configured-component-types.md) says how to build a
component type that passes them.

## Rules

- <a id="act-1"></a>ACT-1 DO NOT add a component type unless only deployments change its component instances, its shape
  is stable and many workloads use it heavily
- <a id="act-2"></a>ACT-2 DO keep what users or administrators change at runtime as records of an entity. Move the
  records every environment needs with a data package
- <a id="act-3"></a>ACT-3 DO make a component type that passes ACT-1 a configured one. The kernel then needs no code for
  it, and Dataverse imports its component instances as records
- <a id="act-4"></a>ACT-4 DO hold a [composite definition](../../platform/glossary.md#composite-definition) that only
  deployments change as a component instance of a configured component type
  ([sub-parts](subcomponents.md#sub-parts-with-solution-layers-of-their-own)), which the frontend ships. Check the
  entities, attributes and views it names, and its values against the JSON schema that the frontend ships with the
  configured component type. Hold one that users or administrators change at runtime as records ([ACT-2](#act-2))

## Acceptance

- A composite definition with a value that its JSON schema doesn't allow fails validation with one diagnostic

## Related

- [Component type settings](../configured-component-types/component-type-settings.md): the choices to make for a new
  configured component type
- [Kinds of component types](kinds-of-component-types.md): built-in and configured component types
- [Subcomponents](subcomponents.md): parts that need solution layers of their own
- [Data packages](../libraries/data-packages-library.md): records that move with a deployment
- [Where composite definitions are stored](https://github.com/TALXIS/frontend/blob/master/docs/design/rendering/where-composite-definitions-are-stored.md)
  in the frontend: the configured component types it ships
