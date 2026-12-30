# Component types in C#

The kernel's C# code reads and changes [component instances](../../platform/glossary.md#component-instance) through
classes. This topic says which component types have a class of their own, what the general class does for the others,
and where the code of each component type lives.

## How it works

### A class of its own or the general class

Two questions sort every component type: who defines it, and whether it has a C# class of its own.

| | A C# class of its own | The general class |
|---|---|---|
| Built-in: the kernel defines it, in C# code in the component type's folder | Entity, attribute, form, view, sitemap, app module | Every other component type that Dataverse defines, such as a duplicate detection rule |
| Configured: a solution defines it | Never | Always |

A class of its own derives from the general class. It owns the lifecycle of its component instances: creating, checking,
merging and deleting them, and their dependencies. The general class reads any component instance by its
component type definition: its values are the attributes of the component type's entity.

### One folder for each built-in component type

One folder of the code holds everything about one built-in component type: its component type definition, its class, its
merging code and its validation rules. The list of built-in component types is assembled from the folders when the
kernel is built. Adding or changing a built-in component type then touches one folder.

## Rules

- <a id="cls-1"></a>CLS-1 DO write readers, validation rules, workspace edits and queries against the C# classes of
  component instances, never against XML or files
- <a id="cls-2"></a>CLS-2 DO give a class of its own only to a built-in component type that many depend on, or whose
  solution layers merge
- <a id="cls-3"></a>CLS-3 DO keep a value that a C# class does not know by its attribute name, and report it as a
  diagnostic
- <a id="cls-4"></a>CLS-4 DO let the component type definition win where a C# class disagrees, such as on an
  attribute type, and report a diagnostic. The class can be older than the solutions it reads
- <a id="cls-5"></a>CLS-5 DO NOT branch on the component type, as a `switch` over component types does, outside its own
  class or one format package
- <a id="cls-6"></a>CLS-6 DO keep everything about one built-in component type in its folder
- <a id="cls-7"></a>CLS-7 DO support creating the component instances of every component type the kernel reads

## Acceptance

- A configured component type with no C# class is read, checked against its component type definition, merged, written
  and answered by the [metadata API](../apis-and-tools/metadata-api.md)

## Related

- [Component types](component-types.md): the component type definition that the general class reads by
- [Kinds of component types](kinds-of-component-types.md): built-in and configured component types
- [Component instances](component-instances.md): what the C# members of a component instance hold
- [Format packages](../formats/format-packages.md): how component instances are read and written in each file format
- [Extensions](../structure/extensions.md): how another library adds checks, file formats or runtimes
