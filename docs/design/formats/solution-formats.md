# Solution formats

A solution is stored as files in one of several [formats](../../platform/glossary.md#solutions-and-metadata). The kernel
reads and writes each of them with a [format package](format-packages.md) of its own.

## Example

In the [support desk](../purpose.md#example), two formats store the main form of tickets in different places:

| Format | Where the main form of tickets is |
|---|---|
| SolutionPackager folder | A file of its own, `Entities/sd_ticket/FormXml/main/{form id}.xml` |
| Solution zip | A `systemform` XML element inside `customizations.xml` |

Both format packages read it into the same component instance. Read from the folder and written back unchanged, the
folder keeps every byte. Read from the zip and written as a folder, it has equal metadata in different bytes.

## How it works

The formats, in the order they matter:

| Format | What it is | Why it matters |
|---|---|---|
| [SolutionPackager folder](solutionpackager-layout.md#the-solutionpackager-folder) | The XML layout that SolutionPackager unpacks a solution zip into: `Other/Solution.xml`, `Other/Customizations.xml` and folders such as `Entities` (F01) | Every solution kept in source control uses it, and so does a [metadata snapshot](metadata-snapshots.md) |
| [Solution zip](../../platform/glossary.md#code-structure) | The packed file that Dataverse imports and exports ([F08](solutionpackager-layout.md#how-dataverse-does-it)) | A solution nupkg carries one |
| Others | The YAML layout that Dataverse Git integration writes (F01, F22), and formats that TALXIS defines | Each is one more format package and changes nothing else |

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| F01 | SolutionPackager reads and writes two folder layouts. The XML format holds the solution in `Other/Solution.xml` and `Other/Customizations.xml`. The YAML source control format is the one Dataverse Git integration writes. SolutionPackager takes the YAML format when it finds `solutions/*/solution.yml`, and the XML format otherwise | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#source-control-file-formats) |
| F22 | The YAML source control format holds `solutions/<unique name>/solution.yml` in place of `Solution.xml`, and the publisher in `publishers/<unique name>/publisher.yml`. Each solution's `solutioncomponents.yml` lists the paths of its component instances, so several solutions share one folder. Folders of component types are lower case, such as `entities/<entity>/formxml`, with a file for each subcomponent, attributes included. Environment variable values are one file, `environment_variable_values.json`. SolutionPackager converts XML files to YAML and back | Documentation: [YAML source control format](https://learn.microsoft.com/power-platform/alm/solution-source-control-yaml-format) |
| F23 | An exported solution numbers the date and time behavior of an attribute 1 user local, 2 date only, 3 time zone independent | Observed |
| F28 | Each solution folder of the YAML format also holds `rootcomponents.yml` and `missingdependencies.yml`. Canvas apps (`.msapp`) and cloud flows exist only in this format. A component instance listed in `rootcomponents.yml` without its files is left out of the solution zip that packing makes, with only a warning | Documentation: [YAML source control format](https://learn.microsoft.com/power-platform/alm/solution-source-control-yaml-format) |

## Related

- [Format packages](format-packages.md): what the code for each format must do
- [SolutionPackager layout](solutionpackager-layout.md#the-solutionpackager-folder): where that folder holds each
  component type
- [Managed and unmanaged builds](managed-and-unmanaged-builds.md#managed-and-unmanaged-builds): both kinds of solution
  zip from one folder
- [Metadata snapshots](metadata-snapshots.md): effective metadata in the SolutionPackager layout
- [Solution nupkgs](../workspace/solution-nupkgs.md): solution zips that travel between repositories
