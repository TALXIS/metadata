# Formats

A [format](../../platform/glossary.md#solutions-and-metadata) is a file layout that metadata is read from and written
to, such as the folder that SolutionPackager unpacks a solution into. A
[format package](../../platform/glossary.md#code-structure) is the nupkg of the kernel that reads one format and writes
it back. Every solution in source control is stored in a format, so the way a format package writes decides how clean
each diff is.

## Example

In the [support desk](../purpose.md#example), two formats store the main form of tickets in different places:

| Format | Where the main form of tickets is |
|---|---|
| SolutionPackager folder | A file of its own, `Entities/sd_ticket/FormXml/main/{form id}.xml` |
| Solution zip | A `systemform` XML element inside `customizations.xml` |

Both format packages read it into the same component instance. Read from the folder and written back unchanged, the
folder keeps every byte. Read from the zip and written as a folder, it has equal metadata in different bytes.

## How it works

### What a format package does

A format package reads the files of one solution from a [file set](../../platform/glossary.md#file-set) and writes them
back. What it reads becomes the [contributions](../../platform/glossary.md#contribution) of that solution. The
core package stacks the contributions of all solutions into [solution layers](../../platform/glossary.md#layers).

The format package reads each file from a [text snapshot](../../platform/glossary.md#text-snapshot) and hands the core
[contribution changes](../../platform/glossary.md#contribution-change). It keeps the text and the spans only where a
solution is written back, which then replaces the spans of what changed ([writing back](writing-back.md)).

The [component type definition](../metadata/component-types.md#what-a-component-type-definition-says) says how its
component instances are stored in each format. Most component types differ only in the name of their XML element, their
folder and their file name pattern.

### The formats

The formats, in the order they matter:

| Format | What it is | Why it matters |
|---|---|---|
| SolutionPackager folder | The XML layout that SolutionPackager unpacks a solution zip into: `Other/Solution.xml`, `Other/Customizations.xml` and folders such as `Entities` (F01) | Every solution kept in source control uses it, and so does a [metadata snapshot](metadata-snapshots.md) |
| [Solution zip](../../platform/glossary.md#code-structure) | The packed file that Dataverse imports and exports (F08) | A solution nupkg carries one |
| Others | The YAML layout that Dataverse Git integration writes (F01, F22), and formats that TALXIS defines | Each is one more format package and changes nothing else |

### The SolutionPackager folder

The SolutionPackager format package reads and writes the folder as SolutionPackager extracts it (F05, F08 to F21, F24 to
F27). Each component type definition names the XML element in `customizations.xml`, the folder, the file name pattern
and one of four shapes:

| Shape | Example from the support desk |
|---|---|
| One file for all component instances (F10) | `Other/SiteMap.xml` |
| One file for each component instance (F11) | `OptionSets/sd_priority.xml` |
| A folder for each component instance, with files for its subcomponents (F12) | `Entities/sd_ticket/Entity.xml`, and the main form of tickets in `Entities/sd_ticket/FormXml/main` |
| A content file beside a data file (F13) | `WebResources/sd_/scripts/ticket.js` beside `ticket.js.data.xml` |

The generic reader and writer serve the first two shapes and the layout of
[configured component types](#configured-component-types). The other two shapes need overrides ([FM-10](#fm-10)).

SolutionPackager leaves some content as it is. An XML element that it can't split stays in `Other/Customizations.xml`,
and a file that no component type claims keeps its path (F08, F17). A folder may lack files that `/map` supplies when it
is packed (F21). Source files also often lack the content of a web resource, a plug-in assembly or a code component,
which [build output](metadata-sources.md#build-output) supplies.

### Managed and unmanaged builds

A folder extracted as both managed and unmanaged holds a second file with the suffix `_managed` where the two exports
differ (F18, F19). An older extract held a form with a managed layer beneath twice: a whole copy, and the difference in
its `_managed` file (F29). A form's managed and unmanaged exports hold the same difference
([M38](../platform-component-types/form-sitemap-and-app-module-differences.md#how-dataverse-does-it)), so one file per
form is enough.

| In the source files | Holds |
|---|---|
| `Entities/sd_ticket/FormXml/main/{form id}_managed.xml` | The main form of tickets: whole in the solution that creates it, a difference in a solution above it |
| `Other/Solution.xml` | `Managed` 2, so SolutionPackager packs a managed solution zip from the files (F31) |

The build packs from these files a managed solution zip for test and production, or an unmanaged one from a staging copy
([FM-14](#fm-14)). The choice is a parameter of the build (F30).

### Where SolutionPackager puts each component type

| Component type | XML element under `ImportExportXml` (F09) | File or folder (F10 to F14) | Identified by (F15) |
|---|---|---|---|
| Entity | `Entities` | `Entities/<schema name>/Entity.xml` | `Name` |
| Form | Inside its entity | `Entities/<entity>/FormXml/<kind of form>/{form id}.xml` | Form id |
| View | Inside its entity | `Entities/<entity>/SavedQueries/{view id}.xml` | View id |
| Chart | Inside its entity | `Entities/<entity>/Visualizations/{chart id}.xml` | Chart id |
| Ribbon changes of an entity | Inside its entity | `Entities/<entity>/RibbonDiff.xml` | Its entity |
| Global option set | `optionsets` | `OptionSets/<name>.xml` | `Name` |
| Relationship | `EntityRelationships` | `Other/Relationships.xml`, and `Other/Relationships/<entity>.xml` for each entity | `Name` |
| App module | `AppModules` | `AppModules/<unique name>/AppModule.xml`, its navigation settings in a subfolder | |
| App module sitemap | `AppModuleSiteMaps` | `AppModuleSiteMaps/<unique name>/AppModuleSiteMap.xml` | |
| Sitemap | `SiteMap` | `Other/SiteMap.xml` | |
| Ribbon changes outside any entity | `RibbonDiffXml` | `Other/RibbonCustomization.xml` | |
| Connection role | `ConnectionRoles` | `Other/ConnectionRoles.xml` | |
| Field security profile | `FieldSecurityProfiles` | `Other/FieldSecurityProfiles.xml` | XML attribute `fieldsecurityprofileid` |
| Entity map | `EntityMaps` | `Other/EntityMaps.xml` | Source and target entity |
| Service endpoint | `ServiceEndpoints` | `PluginAssemblies/ServiceEndpoints.xml` | |
| Service plan | `serviceplans`, `serviceplanappmodulesset` | `ServicePlans/ServicePlans.xml`, `ServicePlans/ServicePlanAppModules.xml` | |
| Security role | `Roles` | `Roles/<name>.xml` | XML attribute `id` |
| Plug-in step | `SdkMessageProcessingSteps` | `SdkMessageProcessingSteps/{id}.xml` | XML attribute `SdkMessageProcessingStepId` |
| SDK message | | `SdkMessages/<name>.xml` | XML element `SdkMessageId` |
| Dashboard | `Dashboards` | `Dashboards/{id}.xml` | XML element `FormId` |
| Dialog | `Dialogs` | `Dialogs/{id}.xml` | XML element `FormId` |
| Email template | `Templates` | `Templates/<name>.xml`, its subject, body and attachments in files of their own | |
| Import map | `Maps` | `Maps/<name>.xml` | |
| Workflow | `Workflows` | Its XAML beside a `.data.xml` file | XML attribute `WorkflowId` |
| Plug-in assembly | `SolutionPluginAssemblies` | The assembly beside a `.data.xml` file | XML attribute `PluginAssemblyId` |
| Web resource | `WebResources` | `WebResources/<name>` beside `<name>.data.xml` | XML element `WebResourceId` |
| Report | `Reports` | The report beside a `.data.xml` file | XML element `reportid` |
| Code component | `CustomControls` | `Controls/<namespace>.<constructor>/`, its build output and `ControlManifest.xml.data.xml` | `<namespace>.<constructor>` |
| Canvas app | | `CanvasApps/<name>.meta.xml` | |
| Stored procedure | | `StoredProcedures/<name>.sql` | |
| Environment variable (`environmentvariabledefinition`) | | `environmentvariabledefinitions/<schema name>/environmentvariabledefinition.xml` (F05) | Schema name |
| Others with a folder of their own | | `EntityPrivileges`, `MobileOfflineProfiles`, `SyncAttributeMappingProfiles`, `TeamTemplates`, `InteractionCentricDashboards`, `EntityDataProviders`, `EntityDataSources`, `WebWizards`, `ComplexControls`, `Connectors`, `ChannelAccess/Profiles`, `ChannelAccess/ProfileRules` | Name, or id where it has none |

### Configured component types

SolutionPackager knows no configured component type. Dataverse's export already writes their component instances into
the solution zip, by the [file scope](../../platform/glossary.md#file-scope) and the file format their author chose
([settings](../metadata/configured-component-types.md#the-settings)). SolutionPackager extracts those files unchanged
and packs them back (F05, F08). The format package therefore reads one layout from a solution zip and from a folder.

| File scope | Where a component instance is | The escalation plan of the [example](../metadata/configured-component-types.md#example) |
|---|---|---|
| None | An XML element named after its entity, inside one named after the entity set in `customizations.xml` (F25). SolutionPackager treats that XML element as one it doesn't know (F17) | `<talxis_taskplan>` inside `<talxis_taskplans>` |
| Individual | `<entity set>/<export key values>/<logical name>.xml`, or `.json`. The folders of its children lie inside its own (F05, F24) | `talxis_taskplans/sd_escalation/talxis_taskplan.xml` |
| Global | One file for all, `Assets/<entity set>.xml` or `.json` (F05) | `Assets/talxis_taskplans.xml` |

With file scope Individual, a file attribute and an attribute exported as a file lie in the folder of their
component instance (F27). The configuration records of a configured component type are component instances too, in
`Assets/solutioncomponentconfigurations.xml`, the layout of file scope Global
([CC02](../metadata/configured-component-types.md#how-dataverse-does-it)).

## Rules

- <a id="fm-1"></a>FM-1 DO write every component instance from its metadata alone, without the text it was read from. A
  component instance created in memory, or read from another format, has no such text
- <a id="fm-2"></a>FM-2 DO keep, for a file of a solution being built, its text snapshot and the span of each
  component instance and component element in it, never a parsed document. Only the format package uses them, to keep
  the bytes of unchanged content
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
- <a id="fm-12"></a>FM-12 DO load a form from its `_managed` file where one exists, and from its other file otherwise.
  Report a form that both files hold, and load it once (F29)
- <a id="fm-13"></a>FM-13 DO take managed or unmanaged as a parameter of the pack, and never change a source file to
  switch between them (F30)
- <a id="fm-14"></a>FM-14 DO pack an unmanaged solution zip from a staging copy of the source files, in which each
  form's `_managed` file is also written under its plain file name. SolutionPackager leaves the form out otherwise (F32)
- <a id="fm-15"></a>FM-15 DO read every file from a text snapshot, an editor's unsaved document included, and hand the
  core only contribution changes ([MV-15](../layering/metadata-versions.md#mv-15))
- <a id="fm-16"></a>FM-16 DO NOT keep anything of a solution that is never written back, such as Dataverse's own
  solutions and other solution dependencies, beyond its contributions

## How Dataverse does it

| Id | Behavior | [Evidence](../principles.md#evidence) |
|---|---|---|
| F01 | SolutionPackager reads and writes two folder layouts. The XML format holds the solution in `Other/Solution.xml` and `Other/Customizations.xml`. The YAML source control format is the one Dataverse Git integration writes. SolutionPackager takes the YAML format when it finds `solutions/*/solution.yml`, and the XML format otherwise | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#source-control-file-formats) |
| F02 | SolutionPackager's `/localize` option extracts all string resources into RESX files, and merges them back on pack | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#solutionpackager-command-line-arguments) |
| F03 | With `/localize`, the XML files still hold every label inline | Assumed |
| F05 | Dataverse's export writes the component instances of a configured component type by file scope, and its import reads them back. None keeps them in `customizations.xml` (F25). Individual writes `<entity set>/<key>/<logical name>.<xml or json>`, and Global `Assets/<entity set>.<xml or json>`, beside `customizations.xml` in the solution zip. The component instances of a child component type are written the same way inside the folder of their parent component instance; a one-to-one child has no folder of its own | Documentation of the same layout with children, for custom APIs: [create a custom API with solution files](https://learn.microsoft.com/power-apps/developer/data-platform/create-custom-api-solution#step-2-add-the-definition-of-the-custom-api). Observed for Individual and Global: fixture `tests/TALXIS.Platform.Metadata.Tests/TestData/SolutionAwareDataWorkspace`; the rest is observed |
| F07 | A many-to-many relationship between two solution-aware entities has a solution-aware intersect entity. Each association is a component instance of that intersect entity, exported like other configured component instances, and keyed by its two lookups. A lookup from one configured component instance to another is written as the other's export key, so it resolves in another environment | Documentation of a lookup written as an export key, for custom APIs: [create a custom API with solution files](https://learn.microsoft.com/power-apps/developer/data-platform/create-custom-api-solution#set-a-relation-to-a-plug-in-type-optional); the rest is observed |
| F08 | A solution zip holds `solution.xml`, `customizations.xml` and `[Content_Types].xml` at its root, and a file for each binary or file-backed component instance. SolutionPackager moves the component instances of each component type it knows out of `customizations.xml` into files of their own. What remains goes to `Other/Customizations.xml` unchanged. A file of the solution zip that no component type claims is extracted unchanged at its path. Packing adds such files back, except those under `bin` and `obj` | Documentation for the three files at the root: [error codes](https://learn.microsoft.com/power-apps/developer/data-platform/reference/web-service-error-codes#microsoft-dataverse-errors) (`0x80048060`); that SolutionPackager splits a solution zip into files: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool); the rest is assumed |
| F09 | In `customizations.xml`, the component instances of one component type sit in one XML element under the root XML element `ImportExportXml`, named as [the table](#where-solutionpackager-puts-each-component-type) says. Other XML elements there, such as `Languages`, hold no component instances | Documentation: [customization solutions file schema](https://learn.microsoft.com/power-apps/developer/data-platform/customization-solutions-file-schema); `Maps` is observed; `serviceplans` and `serviceplanappmodulesset` are assumed |
| F10 | Some component types keep all their component instances in one file, such as the sitemap in `Other/SiteMap.xml` ([the table](#where-solutionpackager-puts-each-component-type)) | Assumed |
| F11 | Most other component types keep one file for each component instance in a folder of their own. The file is named after the component instance's name, with characters that a file name can't hold replaced, or after its id where it has no name. Environment variables, records of `environmentvariabledefinition`, are stored as configured component types are (F05), though their component type code is fixed | Assumed; environment variables are observed |
| F12 | An entity is a folder `Entities/<schema name>` that holds `Entity.xml`, its ribbon changes, forms, views and charts. An app module and its sitemap have a folder each ([the table](#where-solutionpackager-puts-each-component-type)) | Documentation for `Entity.xml`, `RibbonDiff.xml` and forms: [code components ALM](https://learn.microsoft.com/power-apps/developer/component-framework/code-components-alm#using-solutionpackager-with-code-components); that an entity carries its forms, views, charts and ribbon changes: [customization solutions file schema](https://learn.microsoft.com/power-apps/developer/data-platform/customization-solutions-file-schema); the other folder names are assumed |
| F13 | A code component, a web resource, a plug-in assembly, a report and a workflow keep their content as it is, such as a script, an assembly or the XAML of a workflow. A `.data.xml` file beside it describes it for packing | Documentation for code components: [code components ALM](https://learn.microsoft.com/power-apps/developer/component-framework/code-components-alm#using-solutionpackager-with-code-components); the other component types are assumed |
| F14 | `Other/Relationships.xml` lists the names of the solution's relationships, and `Other/Relationships/<entity>.xml` holds the relationships of each entity. Packing fails when two relationships have the same name | Assumed |
| F15 | Each component type is identified by the XML element or XML attribute that the last column of [the table](#where-solutionpackager-puts-each-component-type) names | Documentation for workflows, plug-in assemblies and steps, security roles, field security profiles, web resources, reports, dashboards, dialogs, entity maps and relationships: [customization solutions file schema](https://learn.microsoft.com/power-apps/developer/data-platform/customization-solutions-file-schema); the rest is assumed |
| F16 | A file of its own declares on its root XML element the namespaces that `customizations.xml` declares, such as `xmlns:xsi`. Packing moves the declarations back to the root of `customizations.xml` | Assumed |
| F17 | For an XML element of `customizations.xml` that SolutionPackager doesn't know and whose first child has a name, it makes a folder named after the XML element, with a file `<name>.meta.xml` for each child. The name is the first found of `<Name>`, `@Name`, `<SchemaName>`, `<name>`, `@name` and `<schemaName>`, where `@` marks an XML attribute, or else a hash of the child's content. An unknown XML element whose first child has no name stays in `Other/Customizations.xml` | Assumed |
| F18 | With `/packagetype:Both`, SolutionPackager extracts the unmanaged and the managed solution zip of one solution into one folder and keeps their differences. Packing that folder makes either solution zip, or both. Packing it without `/packagetype` makes only the unmanaged solution zip | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#managed-and-unmanaged-solutions) |
| F19 | Where the two differ, such a folder holds a second file with the suffix `_managed`, such as `Other/Solution_managed.xml` and `Other/SiteMap_managed.xml`. This happens for the solution manifest, the files of an entity, the sitemap, app modules and app module sitemaps. Packing the managed solution zip takes the `_managed` file where one exists. The option `useUnmanagedFileForMissingManaged` of `pac solution pack` packs the managed solution zip from the unmanaged file where there is no `_managed` one, for forms, app modules and app module sitemaps | Documentation for the option: [pac solution pack](https://learn.microsoft.com/power-platform/developer/cli/reference/solution#pac-solution-pack); the list of `_managed` files is assumed |
| F20 | `/localize` writes one RESX file for each language, `Resources/<language code>/resources.<language code>.resx`, and `/sourceLoc` writes a template, `Resources/template_resources.resx`. The labels of configured component types stay in their XML files | Documentation that `/sourceLoc` writes a template: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#solutionpackager-command-line-arguments); the file names and configured component types are assumed |
| F21 | With `/map`, packing reads each file that matches a directive from another location, such as a plug-in assembly from its build output. Extract does not write such a file, so the folder in source control lacks it. A directive maps a folder to a folder, a file to a file, or a file name pattern to a path. An earlier directive wins. A matched file found in no location fails the command | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#use-the-map-command-argument) |
| F22 | The YAML source control format holds `solutions/<unique name>/solution.yml` in place of `Solution.xml`, and the publisher in `publishers/<unique name>/publisher.yml`. Each solution's `solutioncomponents.yml` lists the paths of its component instances, so several solutions share one folder. Folders of component types are lower case, such as `entities/<entity>/formxml`, with a file for each subcomponent, attributes included. Environment variable values are one file, `environment_variable_values.json`. SolutionPackager converts XML files to YAML and back | Documentation: [YAML source control format](https://learn.microsoft.com/power-platform/alm/solution-source-control-yaml-format) |
| F23 | An exported solution numbers the date and time behavior of an attribute 1 user local, 2 date only, 3 time zone independent | Observed |
| F24 | The `<key>` folder of F05 is named after the export key values of the component instance, escaped for a path. An export key of two attributes is written as `name=value` pairs, sorted by name and joined by commas. Without an export key, the primary key names the folder | Documentation of a folder named after a unique name, for custom APIs: [create a custom API with solution files](https://learn.microsoft.com/power-apps/developer/data-platform/create-custom-api-solution#step-2-add-the-definition-of-the-custom-api); the rest is observed |
| F25 | A component instance of a configured component type is an XML element named after the logical name of its entity: the root XML element of its file, or, with file scope None, a child of an XML element named after the entity set. Its export key values, or its primary key, are XML attributes; every other attribute is a child XML element named after it ([B04](writing-back.md#how-dataverse-does-it)). A component instance of a child entity is nested in its parent's | Observed |
| F26 | A component instance of a configured component type that a managed solution deletes is exported with only its export key values and a deleted state. A managed component instance of a protected solution is exported with its export key values only | Observed |
| F27 | A file attribute of a configured component type writes its file to `<attribute logical name>/<file name>` in the folder of the component instance. Its XML element holds the file name and a `mimetype` XML attribute. An attribute exported as a file ([F06](../metadata/configured-component-types.md#how-dataverse-does-it)) is written to `<attribute logical name><file extension>` in the same folder, decoded from Base64 or as UTF-8 text. For a one-to-one child, the file name starts with its entity's logical name. Both need file scope Individual | Observed |
| F28 | Each solution folder of the YAML format also holds `rootcomponents.yml` and `missingdependencies.yml`. Canvas apps (`.msapp`) and cloud flows exist only in this format. A component instance listed in `rootcomponents.yml` without its files is left out of the solution zip that packing makes, with only a warning | Documentation: [YAML source control format](https://learn.microsoft.com/power-platform/alm/solution-source-control-yaml-format) |
| F29 | Source files from which managed solution zips are packed can hold a form only as its `_managed` file: whole where the form has no managed layer beneath, a difference otherwise. An extract of both kinds made while an unmanaged export still wrote such a form whole holds it twice: whole in the file without the suffix, the difference in the `_managed` file | Observed |
| F30 | SolutionPackager turns no solution zip into one of the other kind; only an import into Dataverse and an export of the other kind can. It packs either kind from one folder: `/packagetype` chooses. A solution project chooses with `SolutionPackageType`, or else by its build configuration, Debug unmanaged and Release managed | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#managed-and-unmanaged-solutions), [solution projects](https://learn.microsoft.com/power-platform/alm/component-framework#package-and-deploy-a-code-component) |
| F31 | `Managed` in `Other/Solution.xml` is 0 for an unmanaged solution and 1 for a managed one. SolutionPackager packs a managed solution zip from source files whose `Solution.xml` says 2. With 0 it complains | Observed |
| F32 | SolutionPackager packs an unmanaged solution zip from a folder that holds a form only as its `_managed` file without an error, and leaves the form out: the zip holds an empty `FormXml` XML element. With `Managed` 1 in `Other/Solution.xml`, the unmanaged pack fails with exit code 2 and no message | Observed: recording of 9.2.26112, 2026-12, SolutionPackager run through txc |

## Acceptance

- For every built-in component type, reading a solution, discarding the text snapshots, writing and reading again gives
  equal metadata
- A solution extracted with `/localize` loads with the same labels as the same solution extracted without it
- The same solution read from a solution zip and from a SolutionPackager folder gives equal metadata
- A component instance created in memory is written where SolutionPackager's extract would put it, in its shape, folder
  and file name
- A folder extracted with `/packagetype:Both` loads as the managed solution from its `_managed` files where they exist,
  and as the unmanaged solution from its other files. A form loads once, from its `_managed` file (FM-12)
- Source files with one file for each form pack into a managed and an unmanaged solution zip, with no file changed
  between builds. Dataverse imports both
- The component instances of one configured component type load with equal metadata from file scope None, Individual and
  Global

## Related

- [Writing back](writing-back.md): which files a change writes
- [Metadata sources](metadata-sources.md): file sets, and where else metadata comes from
- [Component types](../metadata/component-types.md): the component type definition that drives the generic reader and
  writer
- [Configured component types](../metadata/configured-component-types.md): the settings that decide where their
  component instances are written
- [Labels](../metadata/labels.md): labels in every language
- [Validation rules](../checking/validation-rules.md): the warning for a file the kernel does not know
- [Principles](../principles.md): code works on metadata, not on files
