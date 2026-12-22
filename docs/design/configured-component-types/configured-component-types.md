# Configured component types

A configured component type is an entity whose records Dataverse handles as component instances: solutions carry them,
stack them in [solution layers](../../platform/glossary.md#layers) and uninstall them. Dataverse's
`Solution Component Framework` (SCF) makes a component type of a
[solution-aware entity](../../platform/glossary.md#solution-aware-entity) that an author creates, with settings the
author chooses. This topic covers the parts that make an entity a configured component type, and what the kernel reads
of them.

Most configuration is records of an ordinary entity instead. A new component type needs the reasons of
[ACT-1 to ACT-3](../metadata/adding-a-component-type.md#act-1).

## Example

In the [support desk](../purpose.md#example), the gantt of tickets shows open tickets on a time axis. It names the
attributes where a bar starts and ends, so only deployments change it. The frontend ships a configured component type
for gantts, here the entity `talxis_gantt`
([where composite definitions are stored](https://github.com/TALXIS/frontend/blob/master/docs/design/rendering/where-composite-definitions-are-stored.md)).
The gantt of tickets is a component instance of it, with the export key value `sd_ticketgantt`. The
[settings](component-type-settings.md#example) and the [files](exported-files.md#example) of the example are in topics
of their own.

## How it works

### What makes an entity a configured component type

| Part | Where it is | What it does |
|---|---|---|
| The entity | `Entity.xml`, with `IsSolutionAware` 1 | Its records get solution layers ([L16](../layering/solution-layers.md#how-dataverse-does-it), [L17](../layering/solution-layers.md#how-dataverse-does-it)) and become component instances |
| The [export key](../../platform/glossary.md#export-key) | An alternate key in `Entity.xml`, with `IsExportKey` 1 | Identifies a component instance in every environment and names its folder ([T04](#how-dataverse-does-it), [CC03](component-type-settings.md#how-dataverse-does-it)) |
| The component type definition | A `solutioncomponentdefinition` record | Names the component type and gives it a component type code (CC01, [T02](../metadata/component-types.md#how-dataverse-does-it)) |
| The configuration | A `solutioncomponentconfiguration` record, named after the entity | Holds the settings of the component type ([T09](#how-dataverse-does-it), [F04](component-type-settings.md#how-dataverse-does-it)) |
| Attribute configurations | A `solutioncomponentattributeconfiguration` record for each attribute with settings of its own | Export and managed behavior of one attribute ([F06](component-type-settings.md#how-dataverse-does-it)) |
| Relationship configurations | A `solutioncomponentrelationshipconfiguration` record for each relationship with settings of its own | Dependencies, and what adding to a solution brings along ([CC05](component-type-settings.md#how-dataverse-does-it), [D23](../dependencies/dependency-graph.md#how-dataverse-does-it)) |

A solution carries all of them except the `solutioncomponentdefinition` record. The environment creates it when an
import creates the entity (CC02). Nobody writes code for the component type: one generic handling in Dataverse imports,
exports and uninstalls the component instances of every configured component type (CC10).

### What the kernel reads

| From the solution | The kernel uses it for |
|---|---|
| The entity, its export key and its configuration records | The component type definition, from the whole workspace ([CT-3](../metadata/component-types.md#ct-3)). No code of the kernel names the component type ([ACT-3](../metadata/adding-a-component-type.md#act-3)) |
| Export key values | The component instance id ([CI-1](../metadata/component-instances.md#ci-1)), and references between component instances ([F07](exported-files.md#how-dataverse-does-it)) |
| File format, file scope, attributes exported as files | Where the SolutionPackager format package reads and writes ([exported files](exported-files.md#where-the-files-lie)) |
| Attributes not exported | Nothing: no file holds their values |
| Not layered attributes | One value across the solution layers of a component instance |
| Parent-child relationships | Subcomponents, each with solution layers of its own ([T17](../metadata/subcomponents.md#how-dataverse-does-it), [SUB-2](../metadata/subcomponents.md#sub-2)) |
| Soft delete, publishable, soft dependencies | Solution operations and the dependency graph, as Dataverse does them |
| Lifecycle plug-ins | Nothing: the kernel runs no plug-in |

## Rules

- <a id="cct-1"></a>CCT-1 DO build the component type definition of a configured component type from its entity,
  export key and configuration records only
- <a id="cct-2"></a>CCT-2 DO take the component instance id from the export key values, or from the primary key where
  the entity has no export key
- <a id="cct-3"></a>CCT-3 DO resolve a lookup from one such component instance to another by the export key values of
  the one it points at ([F07](exported-files.md#how-dataverse-does-it))
- <a id="cct-14"></a>CCT-14 DO ship the entity, its export key and its configuration records in a solution beneath every
  solution that holds its component instances. Dataverse doesn't report that solution as missing
  ([D22](../dependencies/dependencies-between-solutions.md#how-dataverse-does-it))

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| T04 | A component instance of a configured component type is identified by the export key of its entity: an alternate key marked for export. Making an entity solution-aware through the Web API creates no alternate key and changes no attribute, so the author defines the export key ([CC03](component-type-settings.md#how-dataverse-does-it)). An older observation says it adds a required unique name attribute and makes it the export key. Without an export key, the primary key identifies the component instance. An import finds the existing record by its export key values and keeps its id, or gives it a new id, so the id of one component instance can differ between environments. References between such component instances use export key values ([F07](exported-files.md#how-dataverse-does-it)) | Observed; making an entity solution-aware: recording of 9.2.26112, 2026-12 |
| T09 | An entity becomes a configured component type when it is made solution-aware. Dataverse then registers a component type definition for it ([CC01](#how-dataverse-does-it)), and creates its `solutioncomponentconfiguration`, named after the entity. That configuration is set to XML, file scope Individual and shown to makers | Observed |
| CC01 | Dataverse creates a `solutioncomponentdefinition` record for an entity made solution-aware, and the Web API returns it. It holds the component type's `name`, its component type code (`objecttypecode`), its primary entity, and the path `<entity set>/<logical name>` of its XML elements in `customizations.xml`. It marks the component type as not merged | Observed: [Dataverse's component types](https://blog.networg.com/dataverse-solution-component-types/) for the Web API, `name` and `objecttypecode`; the rest is observed |
| CC02 | A solution carries a configured component type as its entity, with `IsSolutionAware` 1 and its export key marked `IsExportKey` 1 in `Entity.xml`, and as its `solutioncomponentconfiguration` records. Those records are component instances themselves, in `Assets/solutioncomponentconfigurations.xml`. The solution holds no `solutioncomponentdefinition` record; the environment creates one when the import creates the entity | Observed: [fixture](../../../tests/TALXIS.Platform.Metadata.Tests/TestData/SolutionAwareDataWorkspace) for the files; the rest is observed |
| CC10 | Dataverse imports and exports every configured and [transitional](../metadata/kinds-of-component-types.md#kinds-of-component-types) component type with one generic handling, and each platform component type with handling of its own. The handling of a platform component type can pass configured children of its component instances to the generic handling; that path is internal to Dataverse | Observed |

## Acceptance

- The gantt of tickets has one component instance id, `sd_ticketgantt`, whether read from source files, a solution zip
  or an environment

## Related

- [Component type settings](component-type-settings.md): what the author of a configured component type chooses
- [Exported files](exported-files.md): where an export writes its component instances
- [Lifecycle plug-ins](lifecycle-plug-ins.md): code that runs when a solution moves a component instance
- [Adding a component type](../metadata/adding-a-component-type.md): when a configured component type is worth its cost
- [Validation rules](../checking/validation-rules.md): checks of a component instance against its entity
- [Where composite definitions are stored](https://github.com/TALXIS/frontend/blob/master/docs/design/rendering/where-composite-definitions-are-stored.md)
  in the frontend: the configured component types it ships
