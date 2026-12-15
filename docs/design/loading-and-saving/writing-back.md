# Writing back

Writing back turns a change made in memory, such as a
[workspace edit](../../platform/glossary.md#solutions-and-metadata), into the source files of one solution. Only what
changed is written, all or nothing. People review the diff of every change, so a write that touches more than the change
hides it in noise.

## Example

A workspace edit adds the attribute `sd_priority` to the entity `sd_ticket` of the support desk. The writer changes one
file, `Entities/sd_ticket/Entity.xml`, and in it only the XML element of the new attribute. Every other file keeps its
bytes. Had the write failed halfway, no file would have changed.

## How it works

### What is written

The workspace tells the writer which component instances a change touched: the
[metadata delta](../../platform/glossary.md#solutions-and-metadata) of the change. The writer writes those and no
others. How a file keeps its unchanged bytes is up to the format package ([round trip](formats.md#round-trip)).

A solution is written from its own [contributions](formats.md#what-a-format-package-does), never from the
[effective metadata](../../platform/glossary.md#solutions-and-metadata). The effective metadata also holds what other
solutions contribute.

### All or nothing

The files of one workspace edit are written through a transactional file set, which discards every write if one fails
([kinds of metadata source](metadata-sources.md#kinds-of-metadata-source)). Before it writes, the writer checks that no
file changed in the file set since the kernel read it.

## Rules

- <a id="wb-1"></a>WB-1 DO write only the component instances that changed, and touch only the files they require.
  Rewriting other files adds noise to the diff and slows every write
- <a id="wb-2"></a>WB-2 DO write the files of one workspace edit through a transactional file set. A failure halfway
  would leave a solution that does not load
- <a id="wb-3"></a>WB-3 DO refuse a write when a file changed in its file set since the kernel read it. The write would
  otherwise overwrite a change made by a person or another tool
- <a id="wb-4"></a>WB-4 DO require the caller to name the solution to write when a workspace holds several solutions
  being built. A guess can put a component instance into the wrong solution
- <a id="wb-5"></a>WB-5 DO write a solution from its own contributions, never from the effective metadata. Otherwise the
  component instances of other solutions are copied into it
- <a id="wb-6"></a>WB-6 DO NOT change the source files of a solution because the kernel was updated. Every repository
  would then get a diff that nobody asked for

## Acceptance

- A component instance created in memory is written, and a changed one touches only its own files
- A write that fails halfway leaves every file as it was
- A write is refused when one of its files changed since the kernel read it

## Related

- [Formats](formats.md): how a format package keeps the bytes of unchanged content
- [Workspace edits](../changing/workspace-edits.md): the changes that are written back
- [Metadata sources](metadata-sources.md): file sets and transactional file sets
- [Metadata versions](../layering/metadata-versions.md): the metadata delta of a change
