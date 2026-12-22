# Origin of a component instance

The kernel remembers where it read each [component instance](component-instances.md), so that a change is written back
to the right files and a diagnostic points at the right place.

## How it works

Each component instance records its origin: the identity of its
[metadata source](../../platform/glossary.md#solutions-and-metadata) and a place in it. Writing back finds the files to
change from it. The origin holds no line ([ORG-2](#org-2)). A diagnostic takes its line, when shown, from the span of
the component instance in the [text snapshot](../../platform/glossary.md#text-snapshot) of its file
([FM-2](../formats/format-packages.md#fm-2)).

## Rules

- <a id="org-1"></a>ORG-1 DO record an origin as a metadata source and a place that only that source interprets, never
  as a file name. A component instance from a solution zip, an environment or a workspace edit has no file of its own
- <a id="org-2"></a>ORG-2 DO NOT hold an absolute position, such as a line number, in a component instance or its
  content hash. An inserted line would otherwise change every component instance below it

## Related

- [Writing back](../formats/writing-back.md): how the origin leads to the files to change
- [Metadata sources](../workspace/metadata-sources.md): where an origin points
- [Diagnostics](../checking/diagnostics.md): locating a problem inside a component instance
