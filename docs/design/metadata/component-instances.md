# Component instances

A [component instance](../../platform/glossary.md#solutions-and-metadata) is one thing in a solution, such as the entity
`sd_ticket` or the main form of tickets. In memory the kernel holds its identity, its values and where it came from.
Readers, validation rules, workspace edits and writers all work on this one representation, so it must say what each
value means.

## Example

The attribute `sd_priority` of tickets, as the kernel holds it after reading the source files of the
[support desk](../purpose.md#example):

| Part | Value |
|---|---|
| Identity | Component type Attribute, component instance id `sd_ticket`/`sd_priority` |
| Behavior | Its attribute type, its options and its required level |
| Presentation | The order in which its options are shown |
| Origin | The folder of solution SupportDesk, the file of entity `sd_ticket`, line 40 |

## How it works

### Identity

A component instance is identified by the name of its component type and its component instance id. A component instance
id repeats across component types: an entity and a global option set can both be named `sd_priority`.

A [subcomponent](../../platform/glossary.md#solutions-and-metadata) includes its parent in its component instance id.
The attribute `sd_priority` of tickets is `sd_ticket`/`sd_priority`, and an attribute of the same logical name on
contact is another component instance.

Files write a GUID component instance id in different forms: in braces or without, in upper or lower case. A logical
name is always lowercase.

### Values

Validation rules, the dependency graph and writers read the C# members of a component instance. A value that the C#
class does not know is kept by its attribute name ([CT-6](component-types.md#ct-6)).

### Behavior and presentation

A component type definition sorts the properties and component elements of its component instances into behavior and
presentation:

| Kind | What it covers | Force |
|---|---|---|
| Behavior | What is required, valid, allowed and computed | Holds for every caller; the runtime enforces it |
| Presentation | Layout, order and formatting | Advice to a [channel](../../platform/glossary.md#workloads-and-apps) |

A [user layer](../layering/user-layers.md) changes presentation only. The
[workload contract](../serving/workload-contract.md) tells each channel what it must enforce.

### Origin

Each component instance records its origin: the identity of its
[metadata source](../../platform/glossary.md#solutions-and-metadata) and a position in it. A diagnostic turns the origin
into a file and a line, and writing back finds the files to change from it.

### Solutions and publishers

A solution's manifest describes the solution around its component instances:

| Part | Meaning |
|---|---|
| Unique name | Names the solution in every environment ([O17](../changing/solution-operations.md#how-dataverse-does-it)) |
| Publisher | Owns the solution. Its customization prefix, such as `sd_`, starts the names of new component instances; its option value prefix starts the values of new options |
| [Solution version](../../platform/glossary.md#solutions-and-metadata) | Four parts, compared on update, upgrade and patch |
| [Root components](../../platform/glossary.md#solutions-and-metadata) | Each with all its subcomponents, with selected ones, or as a shell ([O12](../changing/solution-operations.md#how-dataverse-does-it)) |
| Missing dependencies | What the target environment must already hold ([D03](../layering/dependencies.md#how-dataverse-does-it)) |

## Rules

- <a id="ci-1"></a>CI-1 DO identify a component instance by the name of its component type and its component instance id
- <a id="ci-2"></a>CI-2 DO compare GUID component instance ids ignoring case and braces, and every other
  component instance id exactly, with case
- <a id="ci-3"></a>CI-3 DO include the parent component instance in the component instance id of a subcomponent
- <a id="ci-4"></a>CI-4 DO give identity, names, labels, attribute types and references to other component instances C#
  members of their own, never untyped values. An untyped value hides a reference from the dependency graph and from
  validation rules
- <a id="ci-5"></a>CI-5 DO let the component type definition state which properties and component elements of its
  component instances are behavior and which are presentation
- <a id="ci-6"></a>CI-6 DO record an origin as a metadata source and a position that only that source interprets, never
  as a file name. A component instance from a solution zip, an environment or a workspace edit has no file of its own

## Acceptance

- The same solution read from its source files and from its solution zip gives equal component instances, apart from
  their origin

## Related

- [Component types](component-types.md): the component type definition of each component instance
- [Component elements](component-elements.md): the parts of a component instance that a solution can't include alone
- [Labels](labels.md): text in every language
- [Metadata sources](../loading-and-saving/metadata-sources.md): where an origin points
- [Writing back](../loading-and-saving/writing-back.md): how the origin leads to the files to change
- [User layers](../layering/user-layers.md): changes to presentation only
- [Workload contract](../serving/workload-contract.md): behavior that every channel enforces
