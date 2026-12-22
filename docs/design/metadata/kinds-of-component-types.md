# Kinds of component types

Two separate questions sort [component types](component-types.md): in which of three ways Dataverse holds them, and
whether the kernel takes their [component type definition](../../platform/glossary.md#component-type-definition) from
its own code or from a solution.

## How it works

### How Dataverse holds a component type

Dataverse holds a component type in one of three ways (T15). The names follow
[Dataverse's component types](https://blog.networg.com/dataverse-solution-component-types/).

| Kind | Examples | Its component type definition | Its component instances in a solution |
|---|---|---|---|
| [Platform component type](../../platform/glossary.md#platform-component-type) | Entity, attribute, form, view, sitemap, security role, code component, canvas app | Dataverse's server code, with a fixed component type code (T01) | XML elements of `customizations.xml`, some with a content file, and files of their own for code components and canvas apps (T14). SolutionPackager splits them into files ([SolutionPackager layout](../formats/solutionpackager-layout.md#where-solutionpackager-puts-each-component-type)) |
| [Transitional component type](../../platform/glossary.md#transitional-component-type) | Environment variable (`environmentvariabledefinition`) and its value (`environmentvariablevalue`) | A `solutioncomponentdefinition` record, which keeps the fixed component type code from before Dataverse moved the component type off its own code | As configured component types store them ([F11](../formats/solutionpackager-layout.md#how-dataverse-does-it)) |
| [Configured component type](../configured-component-types/configured-component-types.md) | Microsoft's newer ones, such as `customapi`, `pluginpackage` and `settingdefinition`, and every solution-aware entity an author creates, such as the task plans of the [example](../configured-component-types/configured-component-types.md#example) | A `solutioncomponentdefinition` record that Dataverse creates for the entity, with the entity's `ObjectTypeCode` as its code ([T02](component-types.md#how-dataverse-does-it), [T09](../configured-component-types/configured-component-types.md#how-dataverse-does-it)) | Records, in `customizations.xml` or in files by file scope, which SolutionPackager extracts unchanged ([exported files](../configured-component-types/exported-files.md#where-the-files-lie)) |

Dataverse handles every platform component type with code of its own, and transitional and configured component types
with one generic handling ([CC10](../configured-component-types/configured-component-types.md#how-dataverse-does-it)).
How the kinds differ is in
[solution layers](../layering/solution-layers.md#how-the-kinds-of-component-types-carry-the-stack),
[merging](../layering/merging.md#how-the-kinds-of-component-types-merge),
[managed properties](../layering/managed-properties.md#how-the-kinds-of-component-types-differ) and
[dependencies](../dependencies/dependency-graph.md#how-the-kinds-of-component-types-differ). What Dataverse's code does
for particular platform component types is in [platform component types](../README.md#platform-component-types).

### Built-in and configured component types

The kind is how Dataverse holds a component type. Built-in or configured is a separate question: who gives the kernel
the component type definition. Platform and transitional component types are built-in, because Dataverse defines them. A
configured component type arrives with its entity and its configuration in a solution, so it is configured in the kernel
too.

A configured component type is, in Dataverse, an entity made solution-aware. Dataverse registers it as a component type
and creates a `solutioncomponentconfiguration` record that says how its component instances are stored
([T09](../configured-component-types/configured-component-types.md#how-dataverse-does-it),
[configured component types](../configured-component-types/configured-component-types.md)). The kernel reads both from
wherever the solution comes from: source files, a solution zip, a solution nupkg or an environment. Nobody writes C# for
it.

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| T01 | Every component type has a number, its component type code, in the `componenttype` choice of `solutioncomponent`. Built-in codes are fixed, for example 1 entity, 2 attribute, 26 view (`savedquery`), 60 form (`systemform`), 66 code component (`customcontrol`), 91 plug-in assembly, 300 canvas app and 380 environment variable (`environmentvariabledefinition`) | Documentation: [solutioncomponent](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponent) |
| T14 | Code components and canvas apps have files of their own outside `customizations.xml`, and import handling of their own | Assumed |
| T15 | An environment defines some component types through `solutioncomponentdefinition` records, 230 in a new developer environment. The component type code of each is the `ObjectTypeCode` of its entity, in all but one. Those with codes below 10000 are older component types that Dataverse moved there from its own code, such as `environmentvariabledefinition` (380) and `environmentvariablevalue` (381). Microsoft's newer ones, such as `customapi`, `pluginpackage` and `settingdefinition`, have codes of 10000 or more. Entity, attribute, form, view, code component and canvas app have no such record | Observed: recording of 9.2.26112, 2026-12 |

## Related

- [Component types](component-types.md): what a component type definition says
- [Component types in C#](component-types-in-csharp.md): which component types have a C# class of their own
- [Adding a component type](adding-a-component-type.md): which kind a new one should be
- [Configured component types](../configured-component-types/configured-component-types.md): how an entity becomes a
  component type
- [SolutionPackager layout](../formats/solutionpackager-layout.md): where the files of each component type lie
