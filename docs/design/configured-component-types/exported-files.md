# Exported files

An export writes each component instance of a [configured component type](configured-component-types.md) into the
solution zip. This topic says what it writes, and in which file.

## Example

In the [support desk](../purpose.md#example), the source files of `SupportDesk` hold the
[escalation plan](configured-component-types.md#example), whose export key value is `sd_escalation`:

| File | Holds |
|---|---|
| `talxis_taskplans/sd_escalation/talxis_taskplan.xml` | The record of the escalation plan |
| `talxis_taskplans/sd_escalation/talxis_definition.json` | The plan as JSON, which the kernel checks against the task plan's JSON schema |
| `talxis_taskplans/sd_escalation/talxis_taskplansteps/<step>/talxis_taskplanstep.xml` | One step, with solution layers of its own |

## How it works

### What an export writes

An export writes each component instance as its whole record: every exported attribute, with the export key values as
its identity ([F25](#how-dataverse-does-it)). A component instance that carries only its export key values is a shell,
and an import leaves the existing one as it is ([T13](#how-dataverse-does-it)).

### Where the files lie

SolutionPackager knows no configured component type. Dataverse's export itself writes their component instances into the
solution zip, by the [file scope](../../platform/glossary.md#file-scope) and the file format their author chose
([settings](component-type-settings.md#how-it-works)). SolutionPackager extracts those files unchanged and packs them
back (F05, [F08](../formats/solutionpackager-layout.md#how-dataverse-does-it)). The format package therefore reads one
layout from a solution zip and from a folder.

| File scope | Where a component instance is | The escalation plan of the [example](configured-component-types.md#example) |
|---|---|---|
| None | An XML element named after its entity, inside one named after the entity set in `customizations.xml` (F25). SolutionPackager treats that XML element as one it doesn't know ([F17](../formats/solutionpackager-layout.md#how-dataverse-does-it)) | `<talxis_taskplan>` inside `<talxis_taskplans>` |
| Individual | `<entity set>/<export key values>/<logical name>.xml`, or `.json`. The folders of its children lie inside its own (F05, F24) | `talxis_taskplans/sd_escalation/talxis_taskplan.xml` |
| Global | One file for all, `Assets/<entity set>.xml` or `.json` (F05) | `Assets/talxis_taskplans.xml` |

With file scope Individual, a file attribute and an attribute exported as a file lie in the folder of their
component instance (F27). The configuration records of a configured component type are component instances too, in
`Assets/solutioncomponentconfigurations.xml`, the layout of file scope Global
([CC02](configured-component-types.md#how-dataverse-does-it)).

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| T06 | A configured component type has no XML schema | Observed: [Dataverse's component types](https://blog.networg.com/dataverse-solution-component-types/) |
| T13 | A component instance of a configured component type that carries only its export key values is a shell, and an import leaves it as it is. A deleted one is exported as [F26](#how-dataverse-does-it) says | Observed |
| F05 | Dataverse's export writes the component instances of a configured component type by file scope, and its import reads them back. None keeps them in `customizations.xml` (F25). Individual writes `<entity set>/<key>/<logical name>.<xml or json>`, and Global `Assets/<entity set>.<xml or json>`, beside `customizations.xml` in the solution zip. The component instances of a child component type are written the same way inside the folder of their parent component instance. A one-to-one child has no folder of its own | Documentation of the same layout with children, for custom APIs: [create a custom API with solution files](https://learn.microsoft.com/power-apps/developer/data-platform/create-custom-api-solution#step-2-add-the-definition-of-the-custom-api). Observed for Individual and Global: [fixture](../../../tests/TALXIS.Platform.Metadata.Tests/TestData/SolutionAwareDataWorkspace); the rest is observed |
| F07 | A many-to-many relationship between two solution-aware entities has a solution-aware intersect entity. Each association is a component instance of that intersect entity, exported like other configured component instances, and keyed by its two lookups. A lookup from one configured component instance to another is written as the other's export key, so it resolves in another environment | Documentation of a lookup written as an export key, for custom APIs: [create a custom API with solution files](https://learn.microsoft.com/power-apps/developer/data-platform/create-custom-api-solution#set-a-relation-to-a-plug-in-type-optional); the rest is observed |
| F24 | The `<key>` folder of F05 is named after the export key values of the component instance, escaped for a path. An export key of two attributes is written as `name=value` pairs, sorted by name and joined by commas. Without an export key, the primary key names the folder | Documentation of a folder named after a unique name, for custom APIs: [create a custom API with solution files](https://learn.microsoft.com/power-apps/developer/data-platform/create-custom-api-solution#step-2-add-the-definition-of-the-custom-api); the rest is observed |
| F25 | A component instance of a configured component type is an XML element named after the logical name of its entity: the root XML element of its file, or, with file scope None, a child of an XML element named after the entity set. Its export key values, or its primary key, are XML attributes; every other attribute is a child XML element named after it ([B04](../formats/writing-back.md#how-dataverse-does-it)). A component instance of a child entity is nested in its parent's | Observed |
| F26 | A component instance of a configured component type that a managed solution deletes is exported with only its export key values and a deleted state. A managed component instance of a protected solution is exported with its export key values only | Observed |
| F27 | A file attribute of a configured component type writes its file to `<attribute logical name>/<file name>` in the folder of the component instance. Its XML element holds the file name and a `mimetype` XML attribute. An attribute exported as a file ([F06](component-type-settings.md#how-dataverse-does-it)) is written to `<attribute logical name><file extension>` in the same folder, decoded from Base64 or as UTF-8 text. For a one-to-one child, the file name starts with its entity's logical name. Both need file scope Individual | Observed |

## Acceptance

- The component instances of one configured component type load with equal metadata from file scope None, Individual and
  Global

## Related

- [Component type settings](component-type-settings.md): the settings that decide where component instances are written
- [Format packages](../formats/format-packages.md): how a format package reads files and writes them back
- [Subcomponents](../metadata/subcomponents.md): the children whose folders lie inside their parent's
- [Labels](../metadata/labels.md#labels-in-source-files): how the files hold labels
