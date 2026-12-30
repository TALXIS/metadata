# Writing back

Writing back turns a change made in memory, such as a
[workspace edit](../../platform/glossary.md#solutions-and-metadata), into the source files of one solution. Only what
changed is written, all or nothing. People review the diff of every change, so a write that touches more than the change
hides it in noise.

## Example

In the [support desk](../purpose.md#example), a workspace edit with the
[target solution](../../platform/glossary.md#solutions-and-metadata) `SupportDeskData` adds the attribute `sd_priority`
to the entity `sd_ticket`. The writer changes one file of `SupportDeskData`, `Entities/sd_ticket/Entity.xml`, and in it
only the lines of the new attribute's XML element. Every other file keeps its bytes. Had the write failed halfway, no
file would have changed.

## How it works

### What is written

The workspace hands the writer the [metadata delta](../../platform/glossary.md#solutions-and-metadata) of a change: the
component instances it touched. The format package decides the bytes of each file it writes. It replaces the span of
each changed component instance or component element in the file's
[text snapshot](../../platform/glossary.md#text-snapshot), and keeps every other byte ([FM-2](format-packages.md#fm-2),
[FM-3](format-packages.md#fm-3)).

### All or nothing

A write goes through a [transactional file set](../../platform/glossary.md#file-set). The writer first compares each
file it will write with the file the kernel read. It then writes all of them, and the file set discards every write if
one fails.

## Rules

- <a id="wb-1"></a>WB-1 DO write only the component instances that changed, and in each file only the lines that change,
  by replacing their spans. A hot reload rebuilds and redraws from what changed, and a diff then shows only the change
- <a id="wb-2"></a>WB-2 DO write the files of one workspace edit through a transactional file set. A failure halfway
  would leave a solution that does not load
- <a id="wb-3"></a>WB-3 DO refuse a write when a file changed in its file set since the kernel last read its
  text snapshot. The write would otherwise overwrite a change made by a person or another tool
- <a id="wb-5"></a>WB-5 DO write a solution from its own [contributions](../../platform/glossary.md#contribution), never
  from the [effective metadata](../../platform/glossary.md#solutions-and-metadata), which also holds what other
  solutions contribute
- <a id="wb-6"></a>WB-6 DO NOT change the source files of a solution because the kernel was updated. Every repository
  would then get a diff that nobody asked for
- <a id="wb-7"></a>WB-7 DO put a new entry of a sorted list, such as the root components of `Solution.xml`, where
  SolutionPackager's sort puts it (B03, B04). The next extract from Dataverse would otherwise move it
- <a id="wb-8"></a>WB-8 DO delete the files of a deleted component instance, and no others, as SolutionPackager's
  extract does (B02)
- <a id="wb-9"></a>WB-9 DO write a form back into the one file it was read from, and a new form into a `_managed` file.
  Never create the form's other file, which would define the form twice
  ([managed and unmanaged builds](managed-and-unmanaged-builds.md#managed-and-unmanaged-builds))
- <a id="wb-10"></a>WB-10 DO NOT write into the repository anything beyond the changes asked for, such as a journal
  folder or a file of state
  ([LST-1](https://github.com/TALXIS/cli/blob/master/docs/design/local-stack/where-local-state-lives.md#lst-1)). The
  build's helpers, which fill in source files meant to be committed, are no such write
  ([what a build changes](../apis-and-tools/build-steps.md#what-a-build-changes))

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| B01 | SolutionPackager's extract leaves a file untouched when its content is unchanged, so only changed files show in a diff. It skips a read-only file unless `/clobber` is set | Documentation: [source control with solution files](https://learn.microsoft.com/power-platform/alm/use-source-control-solution-files) |
| B02 | With `/allowDelete:Yes`, extract deletes the files in the folder that the solution no longer has. By default it asks on the console. With `/allowWrite:No`, extract writes and deletes nothing | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#solutionpackager-command-line-arguments) |
| B03 | Extract sorts the root components and the `MissingDependencies` of `Solution.xml` by component type code, then schema name, then id. It writes the component instances of an app module in a stable order of its own | Assumed |
| B04 | Dataverse's export writes the child XML elements of a component instance of a configured component type sorted by name ([F25](../configured-component-types/exported-files.md#how-dataverse-does-it)) | Observed |

## Acceptance

- A solution that the kernel changed, packed, imported into Dataverse, exported and extracted again shows no diff
- Two solutions being built change the same entity. An attribute added through one of them leaves every file of the
  other with its bytes

## Related

- [Format packages](format-packages.md): how a format package keeps the bytes of unchanged content
- [SolutionPackager layout](solutionpackager-layout.md#the-solutionpackager-folder): the files a write goes to
- [The target solution](../changing/target-solution.md#the-target-solution): which solution a workspace edit changes
- [Workspace edits](../changing/workspace-edits.md): the changes that are written back
- [Metadata sources](../workspace/metadata-sources.md): where file sets come from
- [Metadata versions](../versions/metadata-versions.md): the metadata delta of a change
