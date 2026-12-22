# Format packages

A [format](../../platform/glossary.md#solutions-and-metadata) is a file layout that metadata is read from and written
to, such as the folder that SolutionPackager unpacks a solution into. A
[format package](../../platform/glossary.md#code-structure) is the nupkg of the kernel that reads one format and writes
it back. Every solution in source control is stored in a format, so the way a format package writes decides how clean
each diff is.

## How it works

A format package reads the files of one solution from a [file set](../../platform/glossary.md#file-set) and writes them
back. What it reads becomes the [contributions](../../platform/glossary.md#contribution) of that solution. The
core package stacks the contributions of all solutions into [solution layers](../../platform/glossary.md#layers).

The format package reads each file from a [text snapshot](../../platform/glossary.md#text-snapshot) and hands the core
[contribution changes](../../platform/glossary.md#contribution-change) ([FM-15](#fm-15)). It keeps the text and the span
of each component instance and component element only where a solution is written back ([FM-2](#fm-2), [FM-16](#fm-16)).
Writing back then replaces the spans of what changed ([writing back](writing-back.md)).

The [component type definition](../metadata/component-types.md#what-a-component-type-definition-says) says how its
component instances are stored in each format. Most component types differ only in the name of their XML element, their
folder and their file name pattern.

## Rules

- <a id="fm-1"></a>FM-1 DO write every component instance from its metadata alone, without the text it was read from. A
  component instance created in memory, or read from another format, has no such text
- <a id="fm-2"></a>FM-2 DO keep a file of a solution being built as its text snapshot and spans, never as a parsed
  document. Only the format package uses them, to keep the bytes of unchanged content
- <a id="fm-3"></a>FM-3 DO make the SolutionPackager format package write an unchanged solution back without a changed
  byte. A rewritten file hides the real change in noise
- <a id="fm-4"></a>FM-4 DO NOT require byte-for-byte output from another format package, or test a feature by its bytes.
  Equal metadata is the test there
- <a id="fm-5"></a>FM-5 DO load every solution that Dataverse's own tools produce, whatever options they ran with, such
  as SolutionPackager's `/localize`. A team can't export years of solutions again to suit the kernel
- <a id="fm-6"></a>FM-6 DO read and write files only through a file set, and take a file set, never a directory path, in
  a public API. A solution in memory, in a solution zip or in a browser has no directory
- <a id="fm-7"></a>FM-7 DO keep content that the format package does not understand, and write it back unchanged. That
  covers unknown XML elements and XML attributes, and component instances of unknown component types. Dataverse adds
  such content with its releases
- <a id="fm-8"></a>FM-8 DO NOT fail a load because of content that the format package does not understand. One unknown
  file would block every check; workspace validation warns about it instead
  ([VR-5](../checking/validation-rules.md#vr-5))
- <a id="fm-9"></a>FM-9 DO give a format package one generic reader and one generic writer, driven by the
  component type definition. A class for each component type repeats the same code
- <a id="fm-10"></a>FM-10 DO override the generic reader or writer only where the file layout of a component type
  differs in kind, as an entity's folder does. Every override is code to keep in step with SolutionPackager
- <a id="fm-11"></a>FM-11 DO read every value that a file holds into its component instance, such as whether a view is
  the quick find view. A value left only in the text is lost to every check and every other format
- <a id="fm-15"></a>FM-15 DO read every file from a text snapshot, an editor's unsaved document included, and hand the
  core only contribution changes ([MV-15](../versions/metadata-versions.md#mv-15))
- <a id="fm-16"></a>FM-16 DO NOT keep more than the contributions of a solution that is never written back, such as any
  solution dependency, Dataverse's own solutions included

## Acceptance

- For every built-in component type, reading a solution, discarding the text snapshots, writing and reading again gives
  equal metadata
- A solution extracted with `/localize` loads with the same labels as the same solution extracted without it
- The same solution read from a solution zip and from a SolutionPackager folder gives equal metadata

## Related

- [SolutionPackager layout](solutionpackager-layout.md#the-solutionpackager-folder): where the folder holds each
  component type
- [Solution formats](solution-formats.md#solution-formats): the formats, each with its own format package
- [Writing back](writing-back.md): which files a change writes
- [Metadata sources](../workspace/metadata-sources.md): file sets, and where else metadata comes from
- [Component types](../metadata/component-types.md): the component type definition that drives the generic reader and
  writer
- [Validation rules](../checking/validation-rules.md): the warning for a file the kernel does not know
