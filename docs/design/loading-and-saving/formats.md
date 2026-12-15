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
| Others | The YAML layout that Dataverse Git integration writes (F01, F22), the [metadata snapshot](metadata-snapshots.md) format, and formats that TALXIS defines | Each is one more format package and changes nothing else |

### The SolutionPackager folder

The SolutionPackager format package reads and writes the folder exactly as SolutionPackager extracts it (F08 to F21).
Each component type definition names the XML element in `customizations.xml` (F09), the folder, the file name pattern
and one of four shapes:

| Shape | Example from the support desk |
|---|---|
| One file for all component instances (F10) | `Other/SiteMap.xml` |
| One file for each component instance (F11) | `OptionSets/sd_priority.xml` |
| A folder for each component instance, with files for its subcomponents (F12) | `Entities/sd_ticket/Entity.xml`, and the main form of tickets in `Entities/sd_ticket/FormXml/main` |
| A content file beside a data file (F13) | `WebResources/sd_/scripts/ticket.js` beside `ticket.js.data.xml` |

The generic reader and writer serve the first two shapes and the layout of configured component types (F05). The other
two shapes need overrides ([FM-10](#fm-10)).

The format package keeps what SolutionPackager leaves alone, and writes it back unchanged ([FM-7](#fm-7)). That covers
an XML element left in `Other/Customizations.xml`, and a file that no component type claims (F08, F17). A folder
extracted as both managed and unmanaged holds the managed variant in `_managed` files (F18, F19). A folder may lack
files that `/map` supplies when it is packed (F21).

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

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| F01 | SolutionPackager reads and writes two folder layouts. The XML format holds the solution in `Other/Solution.xml` and `Other/Customizations.xml`. The YAML source control format is the one Dataverse Git integration writes | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#source-control-file-formats) |
| F02 | SolutionPackager's `/localize` option extracts all string resources into RESX files, and merges them back on pack | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#solutionpackager-command-line-arguments) |
| F03 | With `/localize`, the XML files still hold every label inline | Assumed |
| F04 | Besides the file format ([T05](../metadata/component-types.md#how-dataverse-does-it)), a `solutioncomponentconfiguration` record has the attributes `filescope` (None, Individual or Global) and `isonetoonechildcomponent` | Documentation: [solutioncomponentconfiguration](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponentconfiguration) |
| F05 | The attributes of F04 lay out the component instances of a configured component type. Individual gives one file each, `<entity set>/<key>/<logical name>.xml`; Global gives one file for all, `Assets/<entity set>.xml`. The `<key>` folder is the value of the entity's export key. The root XML element carries that value as an XML attribute too. An entity without an export key uses its primary key. Subcomponents take the same shape inside their parent's folder, and a one-to-one subcomponent needs no `<key>` folder | Observed for Individual, Global and the export key: fixture `tests/TALXIS.Platform.Metadata.Tests/TestData/SolutionAwareDataWorkspace`. Subcomponents and the primary key are assumed |
| F06 | A `solutioncomponentattributeconfiguration` record can mark an attribute `isexportedasfile`, with a `fileextension` and an `encodingformat` (Base64 or UTF8). Its value is then a file beside the file of its component instance | Documentation: [solutioncomponentattributeconfiguration](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponentattributeconfiguration); where the file goes is assumed |
| F07 | Associations between component instances of a configured component type are relationship XML elements in `Customizations.xml` | Assumed |
| F08 | SolutionPackager moves the component instances of each component type it knows out of `customizations.xml` into files of their own. What remains goes to `Other/Customizations.xml` unchanged. A file of the solution zip that no component type claims is extracted unchanged at its path. Packing adds such files back, except those under `bin` and `obj` | Documentation that it splits a solution zip into files: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool); the rest is assumed |
| F09 | In `customizations.xml`, the component instances of one component type sit in one XML element under the root XML element `ImportExportXml`. Most are named as the plural of the component type, such as `Entities`, `Roles`, `Workflows`, `WebResources` and `AppModules`. Exceptions include `optionsets`, `EntityRelationships`, `SolutionPluginAssemblies`, `CustomControls` for code components and `SiteMap`. Further exceptions are `RibbonDiffXml` for ribbon changes outside any entity, `Maps` for import maps, `serviceplans` and `serviceplanappmodulesset` | Assumed |
| F10 | Some component types keep all their component instances in one file. The sitemap is `Other/SiteMap.xml`, and ribbon changes outside any entity are `Other/RibbonCustomization.xml`. Connection roles, field security profiles and entity maps are `Other/ConnectionRoles.xml`, `Other/FieldSecurityProfiles.xml` and `Other/EntityMaps.xml`. Service endpoints are `PluginAssemblies/ServiceEndpoints.xml`. Service plans are `ServicePlans/ServicePlans.xml` and `ServicePlans/ServicePlanAppModules.xml` | Assumed |
| F11 | Most other component types keep one file for each component instance, in a folder of their own. The folders are `OptionSets`, `Roles`, `Dashboards`, `Dialogs`, `Templates`, `SdkMessages`, `SdkMessageProcessingSteps`, `EntityPrivileges`, `MobileOfflineProfiles` and `SyncAttributeMappingProfiles`. Further folders are `TeamTemplates`, `InteractionCentricDashboards`, `EntityDataProviders`, `EntityDataSources`, `WebWizards`, `Maps`, `ComplexControls` and `Connectors`. `ChannelAccess` has the subfolders `Profiles` and `ProfileRules`. The file is named after the component instance's name, with characters that a file name can't hold replaced. Where it has no name, as a dashboard, a dialog, a plug-in step or a privilege, its id names the file. A canvas app is `CanvasApps/<name>.meta.xml`, and a stored procedure is a `.sql` file in `StoredProcedures`. An email template keeps its subject, body and attachments in files of their own | Assumed |
| F12 | An entity is a folder `Entities/<schema name>` holding `Entity.xml`, its ribbon changes in `RibbonDiff.xml`, and each form as `FormXml/<kind of form>/{form id}.xml`, such as `FormXml/main`. The folder also holds each view as `SavedQueries/{view id}.xml` and each chart as `Visualizations/{chart id}.xml`. An app module is `AppModules/<unique name>/AppModule.xml`, with its navigation settings in a subfolder, and its sitemap is `AppModuleSiteMaps/<unique name>/AppModuleSiteMap.xml` | Documentation for `Entity.xml`, `RibbonDiff.xml` and forms: [code components ALM](https://learn.microsoft.com/power-apps/developer/component-framework/code-components-alm#using-solutionpackager-with-code-components); the rest is assumed |
| F13 | A code component is a folder `Controls/<namespace>.<constructor>`. The folder holds the files of its build and `ControlManifest.xml.data.xml`, which describes them for packing. Web resources, plug-in assemblies, reports and workflows are stored the same way. Their content stays as it is, such as a script, an assembly or the XAML of a workflow, beside a `.data.xml` file | Documentation for code components: [code components ALM](https://learn.microsoft.com/power-apps/developer/component-framework/code-components-alm#using-solutionpackager-with-code-components); the other component types are assumed |
| F14 | `Other/Relationships.xml` lists the names of the solution's relationships, and `Other/Relationships/<entity>.xml` holds the relationships of each entity. Packing fails when two relationships have the same name | Assumed |
| F15 | A workflow carries its id in the XML attribute `WorkflowId`, a plug-in assembly in `PluginAssemblyId`, and a plug-in step in `SdkMessageProcessingStepId`. A security role carries it in the XML attribute `id`, and a field security profile in `fieldsecurityprofileid`. A web resource, a report and an SDK message carry it in the XML element `WebResourceId`, `reportid` and `SdkMessageId`. A dashboard and a dialog carry it in the XML element `FormId`. An entity, a global option set and a relationship are identified by their `Name`. A code component is identified by `<namespace>.<constructor>`, and an entity map by its source and target entity | Assumed |
| F16 | A file of its own declares on its root XML element the namespaces that `customizations.xml` declares, such as `xmlns:xsi`. Packing moves the declarations back to the root of `customizations.xml` | Assumed |
| F17 | SolutionPackager may not know an XML element of `customizations.xml` whose first child has a name. It then makes a folder named after that XML element, with a file `<name>.meta.xml` for each child. The name is the first value found, in this order: `<Name>`, `@Name`, `<SchemaName>`, `<name>`, `@name`, `<schemaName>`, where `@` marks an XML attribute. A child without any of them is named by a hash of its content. An unknown XML element whose first child has no name stays in `Other/Customizations.xml` | Assumed |
| F18 | With `/packagetype:Both`, SolutionPackager extracts the unmanaged and the managed solution zip of one solution into one folder and keeps their differences. Packing that folder makes either solution zip, or both | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#managed-and-unmanaged-solutions) |
| F19 | Where the two differ, such a folder holds a second file with the suffix `_managed`, such as `Other/Solution_managed.xml` and `Other/SiteMap_managed.xml`. This happens for the solution manifest, the files of an entity, the sitemap, app modules and app module sitemaps. Packing the managed solution zip takes the `_managed` file where one exists | Assumed |
| F20 | `/localize` writes one RESX file for each language, `Resources/<language code>/resources.<language code>.resx`, and `/sourceLoc` writes a template, `Resources/template_resources.resx`. The labels of configured component types stay in their XML files | Documentation that `/sourceLoc` writes a template: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#solutionpackager-command-line-arguments); the file names and configured component types are assumed |
| F21 | With `/map`, packing reads each file that matches a directive from another location, such as a plug-in assembly from its build output. The folder in source control may then lack that file. A directive maps a folder, a file to a file, or a file name pattern to a path | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#use-the-map-command-argument) |
| F22 | The YAML source control format holds `solutions/<unique name>/solution.yml` in place of `Solution.xml`, and the publisher in `publishers/<unique name>/publisher.yml`. Each solution's `solutioncomponents.yml` lists the paths of its component instances, so several solutions share one folder. Folders of component types are lower case, such as `entities/<entity>/formxml`, with a file for each subcomponent, attributes included. Environment variable values are one file, `environment_variable_values.json`. SolutionPackager converts XML files to YAML and back | Documentation: [YAML source control format](https://learn.microsoft.com/power-platform/alm/solution-source-control-yaml-format) |
| F23 | An exported solution numbers the date and time behavior of an attribute 1 user local, 2 date only, 3 time zone independent | Observed |

## Acceptance

- For every built-in component type, reading a solution, discarding the original documents, writing and reading again
  gives equal metadata
- An unchanged solution in the SolutionPackager folder is written back without a changed byte
- A solution holding an XML element and a component instance unknown to the format package loads with a diagnostic. Both
  are written back unchanged
- A solution extracted with `/localize` loads with the same labels as the same solution extracted without it
- The same solution read from a solution zip and from a SolutionPackager folder gives equal metadata
- A component instance created in memory is written where SolutionPackager's extract would put it, in its shape, folder
  and file name
- A folder extracted with `/packagetype:Both` loads as the unmanaged solution, and as the managed one from its
  `_managed` files

## Related

- [Writing back](writing-back.md): which files a change writes
- [Metadata sources](metadata-sources.md): file sets, and where else metadata comes from
- [Component types](../metadata/component-types.md): the component type definition that drives the generic reader and
  writer
- [Labels](../metadata/labels.md): labels in every language
- [Principles](../principles.md): no feature patches XML
