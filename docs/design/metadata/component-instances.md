# Component instances

A [component instance](../../platform/glossary.md#solutions-and-metadata) is one thing in a solution, such as the entity
`sd_ticket` or the main form of tickets. In memory the kernel holds its identity, its values and where it came from.
Readers, validation rules, workspace edits and writers all work on this one representation, so it must say what each
value means.

## Example

The attribute `sd_priority` of tickets, as the kernel holds it after reading the support desk's source files:

| Part | Value |
|---|---|
| Identity | Component type Attribute, component instance id `sd_ticket`/`sd_priority` |
| Behavior | Its attribute type, its options and its required level |
| Presentation | The order in which its options are shown |
| Origin | The folder of solution SupportDesk, the file of entity `sd_ticket`, line 40 |

## How it works

### Identity

A component instance is identified by the name of its component type and its component instance id. A component instance
id repeats across component types: an entity and a global option set may both be named `sd_priority`.

A [subcomponent](../../platform/glossary.md#solutions-and-metadata) includes its parent in its component instance id.
The attribute `sd_priority` of tickets is `sd_ticket`/`sd_priority`, and an attribute of the same logical name on
contact is another component instance.

A GUID component instance id matches whatever its case and braces. Every other component instance id, such as a logical
name, matches exactly.

### Values

What other code relies on has a C# member of its own. These are identity, names, labels in every language,
attribute types and each reference to another component instance. Validation rules, the dependency graph and writers
read these members. A value that the C# class does not know is kept by its attribute name
([CT-6](component-types.md#ct-6)).

### Behavior and presentation

A component type definition sorts the properties and component elements of its component instances into behavior and
presentation:

| Kind | What it covers | Force |
|---|---|---|
| Behavior | What is required, valid, allowed and computed | Holds for every caller; the runtime enforces it |
| Presentation | Layout, order and formatting | Advice to a [channel](../../platform/glossary.md#workloads-and-apps) |

A [user layer](../layering/user-layers.md) may change presentation only. The
[workload contract](../serving/workload-contract.md) tells each channel what it must enforce.

### Origin

Each component instance records its origin: the identity of its
[metadata source](../../platform/glossary.md#solutions-and-metadata) and a position in it. A diagnostic turns the origin
into a file and a line, and writing back finds the files to change from it. Only the metadata source interprets the
position.

## Rules

- <a id="ci-1"></a>CI-1 DO identify a component instance by the name of its component type and its component instance
  id. A component instance id alone repeats across component types
- <a id="ci-2"></a>CI-2 DO compare GUID component instance ids ignoring case and braces, and every other
  component instance id exactly, with case. One file writes a GUID in braces and upper case and another without, while a
  logical name is always lowercase
- <a id="ci-3"></a>CI-3 DO include the parent component instance in the component instance id of a subcomponent.
  Attributes with the same logical name in different entities are different component instances
- <a id="ci-4"></a>CI-4 DO give identity, names, labels, attribute types and each reference to another
  component instance a C# member of its own, never an untyped value. An untyped value hides a reference from the
  dependency graph and from validation rules
- <a id="ci-5"></a>CI-5 DO let the component type definition state which properties and component elements of its
  component instances are behavior and which are presentation. Otherwise a user layer could change a required level, and
  a channel could not tell what it must enforce
- <a id="ci-6"></a>CI-6 DO record a component instance's origin as its metadata source and a position only that source
  interprets, never as a file name or a document. A component instance from a solution zip, an environment or a
  workspace edit has neither, yet diagnostics and writing back need its origin

## Acceptance

- The attribute `sd_priority` of tickets and an attribute `sd_priority` of contact load as two component instances
- A GUID written in braces and upper case in one file and without braces in another names one component instance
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
