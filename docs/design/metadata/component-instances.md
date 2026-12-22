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
| Origin | The folder of solution SupportDesk, the file of entity `sd_ticket` |

## How it works

### Identity

A component instance is identified by the name of its component type and its component instance id. A component instance
id repeats across component types: an entity and a global option set can both be named `sd_priority`.

Files write a GUID component instance id in different forms: in braces or without, in upper or lower case. A logical
name is always lowercase.

A component instance has one identity in its source files and in every output of a build ([CI-9](#ci-9)). Where a build
needs an id that the source files lack, such as a new web resource's, the build's helpers write it there once
([WB-10](../formats/writing-back.md#wb-10)). Later builds read it from there. Build output supplies content to
component instances and declares none of its own ([CMC-1](../versions/compiled-content.md#cmc-1)).

### Values

Validation rules, the dependency graph and writers read the C# members of a component instance. A value that the C#
class does not know is kept by its attribute name ([CLS-3](component-types-in-csharp.md#cls-3)).

### Solutions

Each component instance belongs to one or more solutions. What a solution and its publisher hold is in
[solutions](solutions.md).

## Rules

- <a id="ci-1"></a>CI-1 DO identify a component instance by the name of its component type and its component instance id
- <a id="ci-2"></a>CI-2 DO compare GUID component instance ids ignoring case and braces, and every other
  component instance id exactly, with case
- <a id="ci-4"></a>CI-4 DO give identity, names, labels, attribute types and references to other component instances C#
  members of their own, never untyped values. An untyped value hides a reference from the dependency graph and from
  validation rules
- <a id="ci-7"></a>CI-7 DO NOT give the public C# types of the metadata setters or mutable collections. A change goes
  through builders or `With…` methods ([MV-13](../versions/metadata-versions.md#mv-13))
- <a id="ci-9"></a>CI-9 DO give a component instance one identity in its source files and every build output, never an
  id that each build mints again. Such an id differs between machines and environments

## Acceptance

- The same solution read from its source files and from its solution zip gives equal component instances, apart from
  their origin

## Related

- [Component types](component-types.md): the component type definition of each component instance
- [Subcomponents](subcomponents.md): component instances that belong to another, and their component instance ids
- [Behavior and presentation](behavior-and-presentation.md): what the runtime enforces, and what is advice
- [Component elements](component-elements.md): the parts of a component instance that a solution can't include alone
- [Origin of a component instance](origin-of-a-component-instance.md): where a component instance was read from
- [Labels](labels.md): text in every language
