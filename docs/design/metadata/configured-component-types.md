# Configured component types

A configured component type is an entity whose records Dataverse handles as component instances: solutions carry them,
stack them in [solution layers](../../platform/glossary.md#layers) and uninstall them. Most configuration is records of
an ordinary entity instead, and a new component type needs the reasons of [CT-11 to CT-13](component-types.md#ct-11).
Dataverse's `Solution Component Framework` (SCF) makes a component type of a
[solution-aware entity](../../platform/glossary.md#solution-aware-entity) that an author creates, with settings the
author chooses. The topic covers those settings, the files an export writes, and where code can hook in.

## Example

In the [support desk](../purpose.md#example), the escalation plan is a task plan that only deployments change. The
frontend ships a configured component type for task plans, here the entity `talxis_taskplan`
([composite definitions](https://github.com/TALXIS/base-controls/blob/master/docs/design/rendering/composite-definitions.md)).
Its author chose:

| Setting | Choice |
|---|---|
| Export key | The unique name attribute `talxis_uniquename`, in an alternate key marked for export |
| File format and file scope | XML, Individual |
| `talxis_definition`, the plan as JSON | Exported as a file with the extension `.json`, in UTF-8 |
| `talxis_lastrun`, which a service sets | Not exported, not layered |
| Steps, the entity `talxis_taskplanstep` | Children under a parent-child relationship, with soft delete |

The source files of `SupportDesk` then hold the escalation plan, whose export key value is `sd_escalation`:

| File | Holds |
|---|---|
| `talxis_taskplans/sd_escalation/talxis_taskplan.xml` | The record of the escalation plan |
| `talxis_taskplans/sd_escalation/talxis_definition.json` | The plan as JSON, which the kernel checks against the task plan's JSON schema |
| `talxis_taskplans/sd_escalation/talxis_taskplansteps/<step>/talxis_taskplanstep.xml` | One step, with solution layers of its own |

## How it works

### What makes an entity a configured component type

| Part | Where it is | What it does |
|---|---|---|
| The entity | `Entity.xml`, with `IsSolutionAware` 1 | Its records get solution layers ([L16](../layering/solution-layers.md#how-dataverse-does-it), [L17](../layering/solution-layers.md#how-dataverse-does-it)) and become component instances |
| The [export key](../../platform/glossary.md#export-key) | An alternate key in `Entity.xml`, with `IsExportKey` 1 | Identifies a component instance in every environment and names its folder ([T04](component-types.md#how-dataverse-does-it), CC03) |
| The component type definition | A `solutioncomponentdefinition` record | Names the component type and gives it a component type code (CC01, [T02](component-types.md#how-dataverse-does-it)) |
| The configuration | A `solutioncomponentconfiguration` record, named after the entity | Holds the settings of the component type ([T09](component-types.md#how-dataverse-does-it), F04) |
| Attribute configurations | A `solutioncomponentattributeconfiguration` record for each attribute with settings of its own | Export and managed behavior of one attribute (F06) |
| Relationship configurations | A `solutioncomponentrelationshipconfiguration` record for each relationship with settings of its own | Dependencies, and what adding to a solution brings along (CC05, [D23](../layering/dependencies.md#how-dataverse-does-it)) |

A solution carries all of them except the `solutioncomponentdefinition` record. The environment creates it when an
import creates the entity (CC02). Nobody writes code for the component type: one generic handling in Dataverse imports,
exports and uninstalls the component instances of every configured component type (CC10).

### The settings

| Setting | Set by | Default | What it changes |
|---|---|---|---|
| File format | `fileformat` | XML | Whether the file of a component instance is XML or JSON |
| [File scope](../../platform/glossary.md#file-scope) | `filescope` | Individual | Where an export writes the component instances ([formats](../loading-and-saving/formats.md#configured-component-types)) |
| Export key | The entity's alternate keys | None: the author defines it | Identity, folder names and references across environments ([T04](component-types.md#how-dataverse-does-it), CC03, CC04) |
| Exported | `isexportdisabled` | Exported | An attribute left out of every export keeps its value in each environment (F06) |
| Exported as a file | `isexportedasfile`, `fileextension`, `encodingformat` | In the record | A multiline text attribute in a file of its own (F06, [F27](../loading-and-saving/formats.md#how-dataverse-does-it)) |
| Not layered | A flag in the attribute's metadata | Layered | Every solution layer shares one value ([T11](component-types.md#how-dataverse-does-it)) |
| Managed behavior | `custommanagedbehaviortype` | None | State transition; its effect isn't recorded (F06) |
| Parent-child | The behavior of a one-to-many relationship | Not a child | Children inside their parent's XML element, kept by their parent ([T12](component-types.md#how-dataverse-does-it), [L24](../layering/solution-layers.md#how-dataverse-does-it)) |
| One-to-one child | `isonetoonechildcomponent` | No | A child with no folder of its own ([F05](../loading-and-saving/formats.md#how-dataverse-does-it)) |
| Soft delete | `issoftdeleteenabled` | No | A solution above can delete a component instance it doesn't own ([L26](../layering/solution-layers.md#how-dataverse-does-it)) |
| Publishable | The entity | No | Unmanaged changes take effect when published ([O21](../changing/solution-operations.md#how-dataverse-does-it)) |
| Dependency of each side | `primaryentitydependencytype`, `secondaryentitydependencytype` | Hard | A soft dependency doesn't block a soft delete ([D23](../layering/dependencies.md#how-dataverse-does-it)) |
| Shown to makers | `isdisplayable` | Yes | Whether makers see the component type in solutions (F04) |

### What an export writes

An export writes each component instance as its whole record: every exported attribute, with the export key values as
its identity ([F25](../loading-and-saving/formats.md#how-dataverse-does-it)). Dataverse's export writes the files into
the solution zip itself, by file scope, and SolutionPackager extracts them unchanged
([formats](../loading-and-saving/formats.md#configured-component-types)). A component instance that carries only its
export key values is a shell, and an import leaves the existing one as it is
([T13](component-types.md#how-dataverse-does-it)).

### Where code can hook in

For each component instance, Dataverse runs a [lifecycle message](../../platform/glossary.md#lifecycle-message) when an
import writes it, an export reads it, or an uninstall removes it ([T10](component-types.md#how-dataverse-does-it)).

| Hook | Runs | Can | Can't |
|---|---|---|---|
| A plug-in on a lifecycle message | For each component instance an import, an export or an uninstall touches | Check values and set defaults in PreOperation, notify an external service in PostOperation (CC08) | Replace Dataverse's own write, choose the solution layer it writes, merge solution layers (CC09, [T16](component-types.md#how-dataverse-does-it)) |
| A plug-in on the entity's Create, Update, Delete, Associate or Disassociate | On every write, those of imports and uninstalls included (CC07) | What a plug-in on any entity can | Run for an intersect entity's Create, Update or Delete (CC07) |
| A validation rule of the kernel, or a JSON schema the frontend ships | At build and on each edit, before any import | Find values that Dataverse's import lets through ([Y02](../checking/validation-rules.md#how-dataverse-does-it), [VR-6](../checking/validation-rules.md#vr-6), [CT-17](component-types.md#ct-17)) | Run in an environment |

The lifecycle messages are private, so plug-in registration tools don't offer them (CC06).

### What the kernel reads

| From the solution | The kernel uses it for |
|---|---|
| The entity, its export key and its configuration records | The component type definition, from the whole workspace ([CT-3](component-types.md#ct-3)). No code of the kernel names the component type ([CT-13](component-types.md#ct-13)) |
| Export key values | The component instance id ([CI-1](component-instances.md#ci-1)), and references between component instances ([F07](../loading-and-saving/formats.md#how-dataverse-does-it)) |
| File format, file scope, attributes exported as files | Where the SolutionPackager format package reads and writes ([formats](../loading-and-saving/formats.md#configured-component-types)) |
| Attributes not exported | Nothing: no file holds their values |
| Not layered attributes | One value across the solution layers of a component instance |
| Parent-child relationships | Subcomponents, each with solution layers of its own ([T17](component-types.md#how-dataverse-does-it), [CT-15](component-types.md#ct-15)) |
| Soft delete, publishable, soft dependencies | Solution operations and the dependency graph, as Dataverse does them |
| Lifecycle plug-ins | Nothing: the kernel runs no plug-in |

## Rules

- <a id="cct-1"></a>CCT-1 DO build the component type definition of a configured component type from its entity,
  export key and configuration records only
- <a id="cct-2"></a>CCT-2 DO take the component instance id from the export key values, or from the primary key where
  the entity has no export key
- <a id="cct-3"></a>CCT-3 DO resolve a lookup from one such component instance to another by the export key values of
  the one it points at ([F07](../loading-and-saving/formats.md#how-dataverse-does-it))
- <a id="cct-4"></a>CCT-4 DO define the export key on a unique name attribute before the first release. Dataverse makes
  its attributes required and not valid for update for good (CC03)
- <a id="cct-5"></a>CCT-5 DO start each export key value with the prefix of the publisher of its solution (CC04)
- <a id="cct-6"></a>CCT-6 DO keep the file format XML and the file scope Individual. One file for each
  component instance gives a diff for each, and the XML shape is the one recorded
  ([F25](../loading-and-saving/formats.md#how-dataverse-does-it))
- <a id="cct-7"></a>CCT-7 DO export an attribute that holds a document, such as JSON, as a file with the document's
  extension, in UTF-8. The document then diffs line by line, and an editor checks it against its schema
- <a id="cct-8"></a>CCT-8 DO NOT change the file format, the file scope or the export key once a solution with
  component instances is released. Every folder moves, and references in installed environments break
- <a id="cct-9"></a>CCT-9 DO leave out of the export an attribute whose value belongs to one environment, such as the
  time a service last ran
- <a id="cct-10"></a>CCT-10 DO mark an attribute that a service writes at runtime as not layered
  ([T11](component-types.md#how-dataverse-does-it)). Each write would otherwise create an unmanaged layer above the
  managed layers
- <a id="cct-11"></a>CCT-11 DO make a part that solutions above change alone a child under a parent-child relationship,
  ordered by an attribute where order matters ([T17](component-types.md#how-dataverse-does-it),
  [T18](component-types.md#how-dataverse-does-it))
- <a id="cct-12"></a>CCT-12 DO enable soft delete where a solution above must remove a component instance or a child
  that it doesn't own ([L26](../layering/solution-layers.md#how-dataverse-does-it),
  [T18](component-types.md#how-dataverse-does-it))
- <a id="cct-13"></a>CCT-13 DO NOT rely on a plug-in for the content or the solution layers of a component instance. The
  kernel runs no plug-in, and a third party can't register on the lifecycle messages (CC06)
- <a id="cct-14"></a>CCT-14 DO ship the entity, its export key and its configuration records in a solution beneath every
  solution that holds its component instances. Dataverse doesn't report that solution as missing
  ([D22](../layering/dependencies.md#how-dataverse-does-it))

## How Dataverse does it

| Id | Behavior | [Evidence](../principles.md#evidence) |
|---|---|---|
| CC01 | Dataverse creates a `solutioncomponentdefinition` record for an entity made solution-aware, and the Web API returns it. It holds the component type's `name`, its component type code (`objecttypecode`), its primary entity, and the path `<entity set>/<logical name>` of its XML elements in `customizations.xml`. It marks the component type as not merged | Observed: [Dataverse's component types](https://blog.networg.com/dataverse-solution-component-types/) for the Web API, `name` and `objecttypecode`; the rest is observed |
| CC02 | A solution carries a configured component type as its entity, with `IsSolutionAware` 1 and its export key marked `IsExportKey` 1 in `Entity.xml`, and as its `solutioncomponentconfiguration` records. Those records are component instances themselves, in `Assets/solutioncomponentconfigurations.xml`. The solution holds no `solutioncomponentdefinition` record; the environment creates one when the import creates the entity | Observed: fixture `tests/TALXIS.Platform.Metadata.Tests/TestData/SolutionAwareDataWorkspace` for the files; the rest is observed |
| CC03 | An export key has at most two attributes of its own. Defining the first alternate key of a solution-aware entity, an export key or not, makes Dataverse add `componentstate` and `overwritetime` to that alternate key, and make its attributes `SystemRequired` and not valid for update. Deleting the alternate key doesn't undo that. An attribute of such an alternate key must be valid for create, so it can't name `componentstate` itself. Dataverse refuses an export key value that ends in a dot | Observed; the alternate keys and required levels: recording of 9.2.26112, 2026-12 |
| CC04 | `allowexportkeywithoutprefix` of a `solutioncomponentconfiguration` allows export key values without a publisher's prefix. Without it, a value starts with the prefix of the publisher of its solution | Documentation for the attribute: [solutioncomponentconfiguration](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponentconfiguration#allowexportkeywithoutprefix); the prefix is assumed from the fixture's value |
| CC05 | Besides `primaryentitydependencytype` and `secondaryentitydependencytype` ([D23](../layering/dependencies.md#how-dataverse-does-it)), a `solutioncomponentrelationshipconfiguration` has `addrelatedcomponents` (default yes), `cascaderemovecomponents`, `forceaddingmanagedrelatedcomponents`, `respectparentrootcomponentbehavior` and `nomissingdependencyforapimanagedsolution` (default no). The last leaves a relationship to a component instance of an API-managed solution out of the missing dependencies | Documentation: [solutioncomponentrelationshipconfiguration](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponentrelationshipconfiguration#writable-columns-attributes); what the other four do is assumed |
| CC06 | The three lifecycle messages of [T10](component-types.md#how-dataverse-does-it), `ImportComponent`, `ExportComponent` and `UninstallComponent`, are private (`isprivate` of `sdkmessage`), so plug-in registration tools don't list them. No supported way lets a third party register a plug-in on them in Dataverse online | Documentation for `isprivate`: [sdkmessage](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/sdkmessage#writable-columns-attributes). Observed that they exist and are private: recording of 9.2.26112, 2026-12. Assumed for Dataverse online |
| CC07 | The lifecycle messages write through the entity's own Create, Update, Delete, Associate and Disassociate, so plug-ins registered on those run during an import or an uninstall too. An intersect entity has no message filters for Create, Update and Delete | Observed |
| CC08 | A plug-in step on a lifecycle message takes the pipeline stage PreValidation, PreOperation or PostOperation; MainOperation is internal. An import can fail after a plug-in ran for one component instance, so an external service learns of it safely only after the whole import | Documentation for the pipeline stages: [event execution pipeline](https://learn.microsoft.com/power-apps/developer/data-platform/event-framework#event-execution-pipeline); the rest is observed |
| CC09 | A plug-in on a lifecycle message runs before or after Dataverse's own write. Nothing lets it replace that write, or choose the solution layer that the write lands in | Observed |
| CC10 | Dataverse imports and exports every configured and [transitional](component-types.md#kinds-of-component-types) component type with one generic handling, and each platform component type with handling of its own. The handling of a platform component type can pass configured children of its component instances to the generic handling; that path is internal to Dataverse | Observed |
| F04 | A `solutioncomponentconfiguration` has `fileformat`, xml (0) or json (1), and `filescope`, None (0), Individual (1) or Global (2). Its other settings: `isonetoonechildcomponent`, `issoftdeleteenabled`, `isversioningenabled`, `isdisplayable` (shown to makers), `allowexportkeywithoutprefix`, `keepactivecustomizationafterconversion` (keeps unmanaged changes after a conversion), `invokesubstitution` (for an import in template mode) and `dependencyremovaldisabledforcomponents` | Documentation: [solutioncomponentconfiguration](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponentconfiguration#writable-columns-attributes) |
| F06 | A `solutioncomponentattributeconfiguration` points at one attribute. `isexportdisabled` leaves it out of the export; without one, every custom attribute is exported. `isexportedasfile`, with a `fileextension` and an `encodingformat` (None, Base64 or UTF8), writes a multiline text attribute to a file of its own, and needs file scope Individual. `custommanagedbehaviortype` is None or State Transition | Documentation for the attributes: [solutioncomponentattributeconfiguration](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponentattributeconfiguration#writable-columns-attributes); the default, the effects and the need for Individual are observed |

## Acceptance

- The escalation plan has one component instance id, `sd_escalation`, whether read from source files, a solution zip or
  an environment
- An environment where a service changed `talxis_lastrun` shows no difference from the source files that deployed it

## Related

- [Component types](component-types.md): when to add a component type, its kinds, and sub-parts with solution layers of
  their own
- [Formats](../loading-and-saving/formats.md#configured-component-types): the files of configured component types
- [Solution layers](../layering/solution-layers.md): records for each solution layer, and soft delete
- [Dependencies](../layering/dependencies.md): soft dependencies and the solution that defines a component type
- [Validation rules](../checking/validation-rules.md): checks of a component instance against its entity
- [Composite definitions](https://github.com/TALXIS/base-controls/blob/master/docs/design/rendering/composite-definitions.md)
  in the frontend: the configured component types it ships
