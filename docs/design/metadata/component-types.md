# Component types

A component type is a kind of thing that a [solution](../../platform/glossary.md#solutions-and-metadata) can include,
such as entity, attribute, form or view. Each thing in a solution is a component instance of one component type. The
kernel, the C# library in this repository, handles every component type, including configured ones that a solution
defines. Adding a component type is rare: see [When to add a component type](#when-to-add-a-component-type).

## Example

In the [support desk](../purpose.md#example), the solution `SupportDesk` contains these component instances:

| Component instance | Its component type |
|---|---|
| The entity `sd_ticket` | Entity |
| The attribute `sd_priority` of tickets | Attribute, a [subcomponent](../../platform/glossary.md#solutions-and-metadata) of an entity |
| The main form of tickets | Form |
| The view "Active tickets" | View |
| The app module "Support desk" | App module |

All five component types are built into Dataverse and into the kernel. The tab "Details" of the main form is not a
component instance. It is a [component element](component-elements.md): a solution can't include it alone, only the form
that holds it. Within the form, its optional XML attribute `id`, a GUID, identifies it.

The team also wants checklists that support engineers tick off while they triage a ticket. A checklist is not a new
component type. Support managers change checklists in production, so they are records of an entity `sd_checklist`. If
every environment must start with the same checklists, a [data package](../../platform/glossary.md#code-structure) moves
those records with the deployment.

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
- how its component instances are stored in each file format ([formats](../loading-and-saving/formats.md))

### Kinds of component types

Dataverse holds a component type in one of three ways (T15). The names follow
[Dataverse's component types](https://blog.networg.com/dataverse-solution-component-types/).

| Kind | Examples | Its component type definition | Its component instances in a solution |
|---|---|---|---|
| [Platform component type](../../platform/glossary.md#platform-component-type) | Entity, attribute, form, view, sitemap, security role, code component, canvas app | Dataverse's server code, with a fixed component type code (T01) | XML elements of `customizations.xml`, some with a content file, and files of their own for code components and canvas apps (T14). SolutionPackager splits them into files ([formats](../loading-and-saving/formats.md#where-solutionpackager-puts-each-component-type)) |
| [Transitional component type](../../platform/glossary.md#transitional-component-type) | Environment variable (`environmentvariabledefinition`) and its value (`environmentvariablevalue`) | A `solutioncomponentdefinition` record, which keeps the fixed component type code from before Dataverse moved the component type off its own code | As configured component types store them ([F11](../loading-and-saving/formats.md#how-dataverse-does-it)) |
| [Configured component type](configured-component-types.md) | Microsoft's newer ones, such as `customapi`, `pluginpackage` and `settingdefinition`, and every solution-aware entity an author creates, such as the task plans of the [example](configured-component-types.md#example) | A `solutioncomponentdefinition` record that Dataverse creates for the entity, with the entity's `ObjectTypeCode` as its code (T02, T09) | Records, in `customizations.xml` or in files by file scope, which SolutionPackager extracts unchanged ([formats](../loading-and-saving/formats.md#configured-component-types)) |

Dataverse handles every platform component type with code of its own, and transitional and configured component types
with one generic handling ([CC10](configured-component-types.md#how-dataverse-does-it)). How the kinds differ is in
[solution layers](../layering/solution-layers.md#how-the-kinds-of-component-types-carry-the-stack),
[merging](../layering/merging.md#how-the-kinds-of-component-types-merge),
[managed properties](../layering/managed-properties.md#how-the-kinds-of-component-types-differ) and
[dependencies](../layering/dependencies.md#how-the-kinds-of-component-types-differ). What Dataverse's code does for
particular platform component types is in [platform component types](../README.md#platform-component-types).

The kind is how Dataverse holds a component type. Built-in or configured is a separate question: who gives the kernel
the component type definition. Platform and transitional component types are built-in, because Dataverse defines them. A
configured component type arrives with its entity and its configuration in a solution, so it is configured in the kernel
too.

### Built-in and configured component types

Two questions sort every component type: who defines it, and whether it has a C# class of its own.

| | A C# class of its own | The general class |
|---|---|---|
| Built-in: the kernel defines it, in C# code in the component type's folder | Entity, attribute, form, view, sitemap, app module | Every other component type that Dataverse defines, such as a duplicate detection rule |
| Configured: a solution defines it | Never | Always |

A configured component type is, in Dataverse, an entity made solution-aware. Dataverse registers it as a component type
and creates a `solutioncomponentconfiguration` record that says how its component instances are stored (T09,
[configured component types](configured-component-types.md)). The kernel reads both from wherever the solution comes
from: source files, a solution zip, a solution nupkg or an environment. Nobody writes C# for it.

A class of its own derives from the general class. It owns the lifecycle of its component instances: creating, checking,
merging and deleting them, and their dependencies. The general class reads any component instance by its
component type definition: its values are the attributes of the component type's entity.

### When to add a component type

A component type costs time in every solution import, load, check and merge, in Dataverse and in the kernel. Its shape
can't change once solutions contain its component instances. So most configuration is records of an entity, as the
checklists of the [example](#example) are ([CT-11](#ct-11) to [CT-13](#ct-13)).
[Configured component types](configured-component-types.md) says how to build a component type that passes them.

### Sub-parts with solution layers of their own

Each solution layer of a component instance of a configured component type holds the whole record, and the top
solution layer wins (T16). Forms and sitemaps merge their component elements across solution layers, but that
[merge](../platform-component-types/form-sitemap-and-app-module-differences.md) is fixed for their XML elements. A
configured component type can't take part in it, whether its files hold XML or JSON.

A component type whose sub-parts need solution layers of their own is a parent with
[subcomponents](../../platform/glossary.md#subcomponent): the children of a parent-child relationship (T12). Each child
has solution layers of its own, so a solution above carries only the children it changes (T17). T18 gives the limits of
this design. A component element, by contrast, has no solution layers of its own.

### One folder for each built-in component type

One folder of the code holds everything about one built-in component type: its component type definition, its class, its
merging code and its validation rules. The list of built-in component types is assembled from the folders when the
kernel is built. Adding or changing a built-in component type then touches one folder.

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
- <a id="ct-4"></a>CT-4 DO write readers, validation rules, workspace edits and queries against the C# classes of
  component instances, never against XML or files
- <a id="ct-5"></a>CT-5 DO give a class of its own only to a built-in component type that many depend on, or whose
  solution layers merge
- <a id="ct-6"></a>CT-6 DO keep a value that a C# class does not know by its attribute name, and report it as a
  diagnostic
- <a id="ct-7"></a>CT-7 DO let the component type definition win where a C# class disagrees, such as on an
  attribute type, and report a diagnostic. The class can be older than the solutions it reads
- <a id="ct-8"></a>CT-8 DO NOT branch on the component type, as a `switch` over component types does, outside its own
  class or one format package
- <a id="ct-9"></a>CT-9 DO keep everything about one built-in component type in its folder
- <a id="ct-10"></a>CT-10 DO pass the component type registry of a workspace as an argument, never through a static
  field ([PF-4](../structure/performance.md#pf-4))
- <a id="ct-11"></a>CT-11 DO NOT add a component type unless only deployments change its component instances, its shape
  is stable and many workloads use it heavily
- <a id="ct-12"></a>CT-12 DO keep what users or administrators change at runtime as records of an entity. Move the
  records every environment needs with a data package
- <a id="ct-13"></a>CT-13 DO make a component type that passes CT-11 a configured one. The kernel then needs no code for
  it, and Dataverse imports its component instances as records
- <a id="ct-14"></a>CT-14 DO support creating the component instances of every component type the kernel reads
- <a id="ct-15"></a>CT-15 DO delete the subcomponents of a component instance with it, such as the attributes of an
  entity
- <a id="ct-16"></a>CT-16 DO merge the solution layers of a component instance by the layer merge behavior its
  component type definition names ([MG-1](../layering/merging.md#mg-1))
- <a id="ct-17"></a>CT-17 DO hold a [composite definition](../../platform/glossary.md#composite-definition) that only
  deployments change as a component instance of a configured component type
  ([sub-parts](#sub-parts-with-solution-layers-of-their-own)), which the frontend ships. Check the entities, attributes
  and views it names, and its values against the JSON schema that the frontend ships with the configured component type.
  Hold one that users or administrators change at runtime as records ([CT-12](#ct-12))

## How Dataverse does it

| Id | Behavior | [Evidence](../principles.md#evidence) |
|---|---|---|
| T01 | Every component type has a number, its component type code, in the `componenttype` choice of `solutioncomponent`. Built-in codes are fixed, for example 1 entity, 2 attribute, 26 view (`savedquery`), 60 form (`systemform`), 66 code component (`customcontrol`), 91 plug-in assembly, 300 canvas app and 380 environment variable (`environmentvariabledefinition`) | Documentation: [solutioncomponent](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponent) |
| T02 | A solution names a configured component type by the logical name of its entity, and an import matches it by that name. Its component type code is the `ObjectTypeCode` of the entity, which each environment assigns for itself, so the code can differ between environments | Observed: [Dataverse's component types](https://blog.networg.com/dataverse-solution-component-types/) |
| T04 | A component instance of a configured component type is identified by the export key of its entity: an alternate key marked for export. Making an entity solution-aware through the Web API creates no alternate key and changes no attribute, so the author defines the export key ([CC03](configured-component-types.md#how-dataverse-does-it)). An older observation says it adds a required unique name attribute and makes it the export key. Without an export key, the primary key identifies the component instance. An import finds the existing record by its export key values and keeps its id, or gives it a new id, so the id of one component instance can differ between environments. References between such component instances use export key values ([F07](../loading-and-saving/formats.md#how-dataverse-does-it)) | Observed; making an entity solution-aware: recording of 9.2.26112, 2026-12 |
| T06 | A configured component type has no XML schema | Observed: [Dataverse's component types](https://blog.networg.com/dataverse-solution-component-types/) |
| T09 | An entity becomes a configured component type when it is made solution-aware. Dataverse then registers a component type definition for it ([CC01](configured-component-types.md#how-dataverse-does-it)), and creates its `solutioncomponentconfiguration`, named after the entity. That configuration is set to XML, file scope Individual and shown to makers | Observed |
| T10 | Dataverse imports, exports and uninstalls each component instance of a configured component type through messages of their own, so plug-ins registered on them run for every component instance ([CC06 to CC09](configured-component-types.md#how-dataverse-does-it)). An import creates, updates or associates; an uninstall deletes, updates or disassociates; an export reads. A failure in one fails the whole import | Observed |
| T11 | An attribute of the entity of a configured component type can be marked as not layered. Every solution layer of a component instance then shares its value, and a change to it creates no unmanaged layer | Observed |
| T12 | A configured component type can be the child of another. Under a parent-child relationship, a child is exported inside its parent's XML element, needs its parent, shares its security and ownership, and can't be deleted alone. Under a parental relationship, the child stays an independent component instance, exported on its own, with security and ownership of its own, and can be deleted alone. Either way, adding a child to a solution adds its parent as required, and adding the parent adds its children. Each association between two of them is a component instance of an intersect entity, itself a configured component type ([F07](../loading-and-saving/formats.md#how-dataverse-does-it)) | Observed |
| T13 | A component instance of a configured component type that carries only its export key values is a shell, and an import leaves it as it is. A deleted one is exported as [F26](../loading-and-saving/formats.md#how-dataverse-does-it) says | Observed |
| T14 | Code components and canvas apps have files of their own outside `customizations.xml`, and import handling of their own | Assumed |
| T15 | An environment defines some component types through `solutioncomponentdefinition` records, 230 in a new developer environment. The component type code of each is the `ObjectTypeCode` of its entity, in all but one. Those with codes below 10000 are older component types that Dataverse moved there from its own code, such as `environmentvariabledefinition` (380) and `environmentvariablevalue` (381). Microsoft's newer ones, such as `customapi`, `pluginpackage` and `settingdefinition`, have codes of 10000 or more. Entity, attribute, form, view, code component and canvas app have no such record | Observed: recording of 9.2.26112, 2026-12 |
| T16 | Each solution layer of a component instance of a configured component type holds the whole record, and the top solution layer wins. No setting of `solutioncomponentconfiguration` and no extension point merges the parts of one record from several solution layers. The merge of forms and sitemaps by XML element is fixed for those component types | Observed |
| T17 | Each child of a configured component type (T12) has solution layers of its own. A solution above can carry only the children it changes, while the parent is present beneath | Observed |
| T18 | An upper solution layer can't mark a child as removed: a soft delete ([L26](../layering/solution-layers.md#how-dataverse-does-it)), where the configuration of the component type enables it, or an attribute that hides the child stands in. The order of children needs an attribute of its own. The parent record itself is top wins | Observed |

## Acceptance

- A configured component type with no C# class is read, checked against its component type definition, merged, written
  and answered by the [metadata API](../serving/metadata-api.md)
- A composite definition with a value that its JSON schema doesn't allow fails validation with one diagnostic
- A solution above a parent configured component type that changes one child carries only that child. The effective
  metadata holds the other children as the solution beneath has them

## Related

- [Component instances](component-instances.md): values, subcomponents and where a component instance came from
- [Component elements](component-elements.md): the parts of a component instance that a solution can't include alone
- [Merging](../layering/merging.md): layer merge behaviors, and Dataverse's rows T03 and T07
- [Extensions](../structure/extensions.md): how another library adds checks, file formats or runtimes
- [Configured component types](configured-component-types.md): the settings, files and hooks of a
  configured component type
- [Formats](../loading-and-saving/formats.md): how component instances are stored in each file format
- [Data packages](../libraries/data-packages.md): records that move with a deployment
- [Composite definitions](https://github.com/TALXIS/frontend/blob/master/docs/design/rendering/composite-definitions.md)
  in the frontend: the configured component types it ships
