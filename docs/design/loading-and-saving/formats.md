# Formats

A [format](../../platform/glossary.md#solutions-and-metadata) is a file layout that metadata is read from and written
to, such as the folder that SolutionPackager unpacks a solution into. A
[format package](../../platform/glossary.md#code-structure) is the nupkg of the kernel that reads one format and writes
it back. Every solution in source control is stored in a format, so the way a format package writes decides how clean
each diff is.

## Example

A team builds a support desk. Two formats store the main form of tickets in different places:

| Format | Where the main form of tickets is |
|---|---|
| SolutionPackager folder | A file of its own, `Entities/sd_ticket/FormXml/main/{form id}.xml` |
| Solution zip | A `systemform` XML element inside `customizations.xml` |

Both format packages read it into the same component instance. Read from the folder and written back unchanged, the
folder keeps every byte. Read from the zip and written as a folder, it has equal metadata in different bytes.

## How it works

### What a format package does

A format package reads the files of one solution and writes them back. Those files reach it only through a file set: a
folder, files held in memory, or a folder with an editor's unsaved documents on top.

What a format package reads becomes the contributions of one solution. A contribution is what one solution states about
one component instance. The core package stacks the contributions of all solutions into
[solution layers](../../platform/glossary.md#layers).

The [component type definition](../metadata/component-types.md#what-a-component-type-definition-says) says how its
component instances are stored in each format. Most component types differ only in the name of their XML element, their
folder and their file name pattern. One generic reader and one generic writer serve them.

### The formats

The formats, in the order they matter:

| Format | What it is | Why it matters |
|---|---|---|
| SolutionPackager folder | The XML layout that SolutionPackager unpacks a solution zip into: `Other/Solution.xml`, `Other/Customizations.xml` and folders such as `Entities` (F01) | Every solution kept in source control uses it, so writing it back without noise is a hard constraint |
| [Solution zip](../../platform/glossary.md#code-structure) | The packed file that Dataverse imports and exports | A solution nupkg carries one |
| Others | The YAML layout that Dataverse Git integration writes (F01), the [metadata snapshot](metadata-snapshots.md) format, and formats that TALXIS defines | Each is one more format package and changes nothing else |

### Round trip

Only the SolutionPackager format package must write an unchanged solution back byte for byte. To do so, it may keep the
original document of a component instance, the document it was read from. It patches that document only to keep the
bytes, line endings and encoding of unchanged content.

No feature patches XML ([principles](../principles.md)). A feature changes the metadata, and the format package decides
the bytes. For every other format package, and for every feature, a round trip passes when the metadata is equal.

## Rules

- <a id="fm-1"></a>FM-1 DO write every component instance from its metadata alone, without the document it was read
  from. A component instance created in memory, or read from another format, has no such document
- <a id="fm-2"></a>FM-2 DO keep the original document of a component instance inside the format package, and use it only
  to keep the bytes of unchanged content. Code outside that reads or patches it works for one format only and bypasses
  the metadata
- <a id="fm-3"></a>FM-3 DO make the SolutionPackager format package write an unchanged solution back without a changed
  byte. Every solution in source control is in that format, and a rewritten file hides the real change in noise
- <a id="fm-4"></a>FM-4 DO NOT require byte-for-byte output from another format package, or test a feature by its bytes.
  Equal metadata is the test there, and a byte test fails a change that is correct
- <a id="fm-5"></a>FM-5 DO load every solution that Dataverse's own tools produce, whatever options they ran with, such
  as SolutionPackager's `/localize`. A team cannot export years of solutions again to suit the kernel
- <a id="fm-6"></a>FM-6 DO read and write files only through a file set, which has an in-memory implementation. The same
  code then serves a command line, a test, an editor and a browser, and no test needs a disk
- <a id="fm-7"></a>FM-7 DO keep content that the format package does not understand, and write it back unchanged. That
  covers an unknown XML element or XML attribute, and a component instance of an unknown component type. Dataverse adds
  such content with its releases, and dropping it loses data at the next save
- <a id="fm-8"></a>FM-8 DO NOT fail a load because of content that the format package does not understand, and report it
  as a diagnostic instead. One unknown file would otherwise block every check of the workload
- <a id="fm-9"></a>FM-9 DO give a format package one generic reader and one generic writer, driven by the
  component type definition. A class for each component type repeats the same code, and the copies drift apart
- <a id="fm-10"></a>FM-10 DO override the generic reader or writer only where the file layout of a component type
  differs in kind. An entity keeps its forms and views in files of their own, and a web resource is a binary file beside
  a data file. Every override is code to keep in step with SolutionPackager

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (a recording from an environment) or assumed (not yet shown; a
recording must confirm it before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| F01 | SolutionPackager reads and writes two folder layouts. The XML format holds the solution in `Other/Solution.xml` and `Other/Customizations.xml`. The YAML source control format is the one Dataverse Git integration writes | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#source-control-file-formats) |
| F02 | SolutionPackager's `/localize` option extracts all string resources into RESX files, and merges them back on pack | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#solutionpackager-command-line-arguments) |
| F03 | With `/localize`, the XML files still hold every label inline | Assumed |
| F04 | Besides the file format ([T05](../metadata/component-types.md#how-dataverse-does-it)), a `solutioncomponentconfiguration` record has the attributes `filescope` (None, Individual or Global) and `isonetoonechildcomponent` | Documentation: [solutioncomponentconfiguration](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponentconfiguration) |
| F05 | These attributes lay out the component instances of a configured component type. Individual gives one file each, `<entity set>/<key>/<logical name>.xml`; Global gives one file for all, `Assets/<entity set>.xml`. Subcomponents take the same shape inside their parent's folder, and a one-to-one subcomponent needs no `<key>` folder | Assumed |
| F06 | A `solutioncomponentattributeconfiguration` record can mark an attribute `isexportedasfile`, with a `fileextension` and an `encodingformat` (Base64 or UTF8). Its value is then a file beside the file of its component instance | Documentation: [solutioncomponentattributeconfiguration](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponentattributeconfiguration); where the file goes is assumed |
| F07 | Associations between component instances of a configured component type are relationship XML elements in `Customizations.xml` | Assumed |

## Acceptance

- For every built-in component type, reading a solution, discarding the original documents, writing and reading again
  gives equal metadata
- An unchanged solution in the SolutionPackager folder is written back without a changed byte
- A solution holding an XML element and a component instance unknown to the format package loads with a diagnostic. Both
  are written back unchanged
- A solution extracted with `/localize` loads with the same labels as the same solution extracted without it
- The same solution read from a solution zip and from a SolutionPackager folder gives equal metadata

## Related

- [Writing back](writing-back.md): which files a change writes
- [Metadata sources](metadata-sources.md): file sets, and where else metadata comes from
- [Component types](../metadata/component-types.md): the component type definition that drives the generic reader and
  writer
- [Labels](../metadata/labels.md): labels in every language
- [Principles](../principles.md): no feature patches XML
