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

A deleted component instance takes its files with it, as SolutionPackager's extract deletes the files a solution no
longer has (B02). A new entry of a list that SolutionPackager sorts, such as the root components of `Solution.xml`, goes
where its extract would put it (B03). The next extract from Dataverse then leaves the file as the kernel wrote it.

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
- <a id="wb-7"></a>WB-7 DO put a new entry of a list that SolutionPackager sorts at its sorted place (B03). The next
  extract from Dataverse would otherwise move it, and the diff would show a change that nobody made

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| B01 | SolutionPackager's extract leaves a file untouched when its content is unchanged, so only changed files show in a diff. It skips a read-only file unless `/clobber` is set | Documentation: [source control with solution files](https://learn.microsoft.com/power-platform/alm/use-source-control-solution-files) |
| B02 | With `/allowDelete:Yes`, extract deletes the files in the folder that the solution no longer has | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#solutionpackager-command-line-arguments) |
| B03 | Extract sorts the root components and the `MissingDependencies` of `Solution.xml` by component type code, then schema name, then id. It writes the component instances of an app module in a stable order of its own | Assumed |

## Acceptance

- A component instance created in memory is written, and a changed one touches only its own files
- A write that fails halfway leaves every file as it was
- A write is refused when one of its files changed since the kernel read it
- Deleting a component instance deletes its files and no others
- A root component added by a workspace edit lands where SolutionPackager's extract puts it

## Related

- [Formats](formats.md): how a format package keeps the bytes of unchanged content, and the SolutionPackager folder
- [Workspace edits](../changing/workspace-edits.md): the changes that are written back
- [Metadata sources](metadata-sources.md): file sets and transactional file sets
- [Metadata versions](../layering/metadata-versions.md): the metadata delta of a change
