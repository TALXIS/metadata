# Component type settings

The author of a [configured component type](configured-component-types.md) chooses how its component instances are
identified, exported, layered and deleted. This topic lists the settings, and says which to choose.

## Example

The author of `talxis_gantt`, the configured component type of the
[gantt of tickets](configured-component-types.md#example), chose:

| Setting | Choice |
|---|---|
| Export key | The unique name attribute `talxis_uniquename`, in an alternate key marked for export |
| File format and file scope | XML, Individual |
| `talxis_definition`, the settings as JSON | Exported as a file with the extension `.json`, in UTF-8 |
| `talxis_lastcheckedon`, which a service sets | Not exported, not layered |
| Columns, the entity `talxis_ganttcolumn` | Children under a parent-child relationship, ordered by `talxis_order`, with soft delete |

## How it works

| Setting | Set by | Default | What it changes |
|---|---|---|---|
| File format | `fileformat` | XML | Whether the file of a component instance is XML or JSON |
| [File scope](../../platform/glossary.md#file-scope) | `filescope` | Individual | Where an export writes the component instances ([exported files](exported-files.md#where-the-files-lie)) |
| Export key | The entity's alternate keys | None: the author defines it | Identity, folder names and references across environments ([T04](configured-component-types.md#how-dataverse-does-it), CC03, CC04) |
| Exported | `isexportdisabled` | Exported | An attribute left out of every export keeps its value in each environment (F06) |
| Exported as a file | `isexportedasfile`, `fileextension`, `encodingformat` | In the record | A multiline text attribute in a file of its own (F06, [F27](exported-files.md#how-dataverse-does-it)) |
| Not layered | A flag in the attribute's metadata | Layered | Every solution layer shares one value ([T11](#how-dataverse-does-it)) |
| Managed behavior | `custommanagedbehaviortype` | None | State transition; its effect isn't recorded (F06) |
| Parent-child | The behavior of a one-to-many relationship | Not a child | Children inside their parent's XML element, kept by their parent ([T12](../metadata/subcomponents.md#how-dataverse-does-it), [L24](../layering/uninstalling-and-deleting.md#how-dataverse-does-it)) |
| One-to-one child | `isonetoonechildcomponent` | No | A child with no folder of its own ([F05](exported-files.md#how-dataverse-does-it)) |
| Soft delete | `issoftdeleteenabled` | No | A solution above can delete a component instance it doesn't own ([L26](../layering/uninstalling-and-deleting.md#how-dataverse-does-it)) |
| Publishable | The entity | No | Unmanaged changes take effect when published ([O21](../changing/solution-operations.md#how-dataverse-does-it)) |
| Dependency of each side | `primaryentitydependencytype`, `secondaryentitydependencytype` | Hard | A soft dependency doesn't block a soft delete ([D23](../dependencies/dependency-graph.md#how-dataverse-does-it)) |
| Shown to makers | `isdisplayable` | Yes | Whether makers see the component type in solutions (F04) |

## Rules

- <a id="ccs-1"></a>CCS-1 DO define the export key on a unique name attribute before the first release. Dataverse makes
  its attributes required and not valid for update for good (CC03)
- <a id="ccs-2"></a>CCS-2 DO start each export key value with the prefix of the publisher of its solution (CC04)
- <a id="ccs-3"></a>CCS-3 DO keep the file format XML and the file scope Individual. One file for each
  component instance gives a diff for each, and the XML shape is the one recorded
  ([F25](exported-files.md#how-dataverse-does-it))
- <a id="ccs-4"></a>CCS-4 DO export an attribute that holds a document, such as JSON, as a file with the document's
  extension, in UTF-8. The document then diffs line by line, and an editor checks it against its schema
- <a id="ccs-5"></a>CCS-5 DO NOT change the file format, the file scope or the export key once a solution with
  component instances is released. Every folder moves, and references in installed environments break
- <a id="ccs-6"></a>CCS-6 DO leave out of the export an attribute whose value belongs to one environment, such as the
  time a service last checked it
- <a id="ccs-7"></a>CCS-7 DO mark an attribute that a service writes at runtime as not layered
  ([T11](#how-dataverse-does-it)). Each write would otherwise create an unmanaged layer above the managed layers
- <a id="ccs-8"></a>CCS-8 DO make a part that solutions above change separately a child of a parent-child relationship,
  ordered by an attribute where needed ([T17](../metadata/subcomponents.md#how-dataverse-does-it),
  [T18](../metadata/subcomponents.md#how-dataverse-does-it))
- <a id="ccs-9"></a>CCS-9 DO enable soft delete where a solution above must remove a component instance or a child that
  it doesn't own ([L26](../layering/uninstalling-and-deleting.md#how-dataverse-does-it),
  [T18](../metadata/subcomponents.md#how-dataverse-does-it))

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| T11 | An attribute of the entity of a configured component type can be marked as not layered. Every solution layer of a component instance then shares its value, and a change to it creates no unmanaged layer | Observed |
| CC03 | An export key has at most two attributes of its own. Defining the first alternate key of a solution-aware entity, an export key or not, makes Dataverse add `componentstate` and `overwritetime` to that alternate key. Its attributes become `SystemRequired` and not valid for update. Deleting the alternate key doesn't undo that. An attribute of such an alternate key must be valid for create, so it can't name `componentstate` itself. Dataverse refuses an export key value that ends in a dot | Observed; the alternate keys and required levels: recording of 9.2.26112, 2026-12 |
| CC04 | `allowexportkeywithoutprefix` of a `solutioncomponentconfiguration` allows export key values without a publisher's prefix. Without it, a value starts with the prefix of the publisher of its solution | Documentation for the attribute: [solutioncomponentconfiguration](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponentconfiguration#allowexportkeywithoutprefix); the prefix is assumed from the fixture's value |
| CC05 | Besides `primaryentitydependencytype` and `secondaryentitydependencytype` ([D23](../dependencies/dependency-graph.md#how-dataverse-does-it)), a `solutioncomponentrelationshipconfiguration` has `addrelatedcomponents` (default yes), `cascaderemovecomponents`, `forceaddingmanagedrelatedcomponents`, `respectparentrootcomponentbehavior` and `nomissingdependencyforapimanagedsolution` (default no). The last leaves a relationship to a component instance of an API-managed solution out of the missing dependencies | Documentation: [solutioncomponentrelationshipconfiguration](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponentrelationshipconfiguration#writable-columns-attributes); what the other four do is assumed |
| F04 | A `solutioncomponentconfiguration` has `fileformat`, xml (0) or json (1), and `filescope`, None (0), Individual (1) or Global (2). Its other settings: `isonetoonechildcomponent`, `issoftdeleteenabled`, `isversioningenabled`, `isdisplayable` (shown to makers), `allowexportkeywithoutprefix`, `keepactivecustomizationafterconversion` (keeps unmanaged changes after a conversion), `invokesubstitution` (for an import in template mode) and `dependencyremovaldisabledforcomponents` | Documentation: [solutioncomponentconfiguration](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponentconfiguration#writable-columns-attributes) |
| F06 | A `solutioncomponentattributeconfiguration` points at one attribute. `isexportdisabled` leaves it out of the export; without one, every custom attribute is exported. `isexportedasfile`, with a `fileextension` and an `encodingformat` (None, Base64 or UTF8), writes a multiline text attribute to a file of its own, and needs file scope Individual. `custommanagedbehaviortype` is None or State Transition | Documentation for the attributes: [solutioncomponentattributeconfiguration](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponentattributeconfiguration#writable-columns-attributes); the default, the effects and the need for Individual are observed |

## Acceptance

- An environment where a service changed `talxis_lastcheckedon` shows no difference from the source files that deployed
  it

## Related

- [Exported files](exported-files.md): what the file format and the file scope change
- [Subcomponents](../metadata/subcomponents.md): children with solution layers of their own
- [Solution layers](../layering/solution-layers.md): records for each solution layer
- [Uninstalling and deleting](../layering/uninstalling-and-deleting.md): soft delete
- [Dependency graph](../dependencies/dependency-graph.md): soft dependencies
- [Adding a component type](../metadata/adding-a-component-type.md): when a configured component type is worth its cost
