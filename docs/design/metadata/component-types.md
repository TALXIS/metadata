# Component types

A component type is a kind of thing that a [solution](../../platform/glossary.md#solutions-and-metadata) can include,
such as entity, attribute, form or view. Each thing in a solution is a component instance of one component type. The
kernel, the C# library in this repository, handles every component type, including configured ones that a solution
defines. Adding a component type is rare: see
[Adding a component type](adding-a-component-type.md#adding-a-component-type).

## Example

In the [support desk](../purpose.md#example), the solution `SupportDesk` contains these component instances:

| Component instance | Its component type |
|---|---|
| The entity `sd_ticket` | Entity |
| The attribute `sd_priority` of tickets | Attribute, a [subcomponent](subcomponents.md) of an entity |
| The main form of tickets | Form |
| The view "Active tickets" | View |
| The app module "Support desk" | App module |

All five component types are built into Dataverse and into the kernel. The tab "Details" of the main form is not a
component instance. It is a [component element](component-elements.md): a solution can't include it alone, only the form
that holds it. Within the form, its optional XML attribute `id`, a GUID, identifies it.

## How it works

### What a component type definition says

Every component type has a component type definition, the data that tells the kernel how to handle its
component instances:

- its name, and its parent component type if it has one, as entity is for attribute
- how a component instance is identified
- the properties of a component instance, and which of them point at other component instances, its dependencies
- its [layer merge behavior](../../platform/glossary.md#layers): whether the top
  [solution layer](../../platform/glossary.md#layers) wins or the solution layers are merged, and whether an export
  writes a difference where a managed layer lies beneath ([merging](../layering/merging.md#layer-merge-behaviors))
- whether Overwrite Customizations replaces its component instances
  ([O08](../changing/solution-operations.md#how-dataverse-does-it))
- how its component instances are stored in each file format ([format packages](../formats/format-packages.md))

### The component type registry

Each workspace keeps a component type registry: the component types it knows, built-in and configured, with their
component type definitions. Two workspaces can know different configured component types, because their solutions
differ.

## Rules

- <a id="ct-1"></a>CT-1 DO identify a component type by its name, never by its component type code (T02)
- <a id="ct-2"></a>CT-2 DO NOT use a component type code outside the Dataverse
  [runtime profile](../../platform/glossary.md#solutions-and-metadata) and the format packages of Dataverse solutions,
  whose files store it
- <a id="ct-3"></a>CT-3 DO take component type definitions from the whole workspace, dependencies included. A
  configured component type and its component instances can be in different solutions
- <a id="ct-10"></a>CT-10 DO pass the component type registry of a workspace as an argument, never through a static
  field ([PRT-2](../structure/supported-runtimes.md#prt-2))
- <a id="ct-16"></a>CT-16 DO merge the solution layers of a component instance by the layer merge behavior its
  component type definition names ([MG-1](../layering/merging.md#mg-1))

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| T02 | A solution names a configured component type by the logical name of its entity, and an import matches it by that name. Its component type code is the `ObjectTypeCode` of the entity, which each environment assigns for itself, so the code can differ between environments | Observed: [Dataverse's component types](https://blog.networg.com/dataverse-solution-component-types/) |

## Related

- [Kinds of component types](kinds-of-component-types.md): how Dataverse holds a component type, and which ones a
  solution defines
- [Component types in C#](component-types-in-csharp.md): the C# classes that represent component instances
- [Adding a component type](adding-a-component-type.md): when one is worth its cost
- [Component instances](component-instances.md): the things in a solution, each of one component type
- [Merging](../layering/merging.md): the layer merge behaviors that a component type definition names
- [Configured component types](../configured-component-types/configured-component-types.md): component types that a
  solution defines
