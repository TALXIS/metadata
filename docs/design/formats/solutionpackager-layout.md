# SolutionPackager layout

SolutionPackager unpacks a [solution zip](../../platform/glossary.md#code-structure) into a folder of XML files, the
[format](solution-formats.md#solution-formats) of every solution kept in source control. Each component type has its
place in that folder.

## How it works

### The SolutionPackager folder

The SolutionPackager format package reads and writes the folder as SolutionPackager extracts it (F08 to F17, F20, F21,
[F05](../configured-component-types/exported-files.md#how-dataverse-does-it),
[F18](managed-and-unmanaged-builds.md#how-dataverse-does-it),
[F19](managed-and-unmanaged-builds.md#how-dataverse-does-it),
[F24](../configured-component-types/exported-files.md#how-dataverse-does-it),
[F25](../configured-component-types/exported-files.md#how-dataverse-does-it),
[F26](../configured-component-types/exported-files.md#how-dataverse-does-it),
[F27](../configured-component-types/exported-files.md#how-dataverse-does-it)). Each component type definition names the
XML element in `customizations.xml`, the folder, the file name pattern and one of four shapes:

| Shape | Example from the support desk |
|---|---|
| One file for all component instances (F10) | `Other/SiteMap.xml` |
| One file for each component instance (F11) | `OptionSets/sd_prioritylevel.xml` |
| A folder for each component instance, with files for its subcomponents (F12) | `Entities/sd_ticket/Entity.xml`, and the main form of tickets in `Entities/sd_ticket/FormXml/main` |
| A content file beside a data file (F13) | `WebResources/sd_/scripts/ticket.js` beside `ticket.js.data.xml` |

The generic reader and writer serve the first two shapes and the layout of
[configured component types](../configured-component-types/exported-files.md#where-the-files-lie). The other two shapes
need overrides ([FM-10](format-packages.md#fm-10)).

SolutionPackager leaves some content as it is. An XML element that it can't split stays in `Other/Customizations.xml`,
and a file that no component type claims keeps its path (F08, F17). A folder may lack files that `/map` supplies when it
is packed (F21). Source files can also lack the content of a web resource, a plug-in assembly or a code component, which
[build output](../versions/compiled-content.md#build-output) then supplies.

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
| Environment variable (`environmentvariabledefinition`) | | `environmentvariabledefinitions/<schema name>/environmentvariabledefinition.xml` ([F05](../configured-component-types/exported-files.md#how-dataverse-does-it)) | Schema name |
| Others with a folder of their own | | `EntityPrivileges`, `MobileOfflineProfiles`, `SyncAttributeMappingProfiles`, `TeamTemplates`, `InteractionCentricDashboards`, `EntityDataProviders`, `EntityDataSources`, `WebWizards`, `ComplexControls`, `Connectors`, `ChannelAccess/Profiles`, `ChannelAccess/ProfileRules` | Name, or id where it has none |

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| F02 | SolutionPackager's `/localize` option extracts all string resources into RESX files, and merges them back on pack | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#solutionpackager-command-line-arguments) |
| F03 | With `/localize`, the XML files still hold every label inline | Assumed |
| F08 | A solution zip holds `solution.xml`, `customizations.xml` and `[Content_Types].xml` at its root, and a file for each binary or file-backed component instance. SolutionPackager moves the component instances of each component type it knows out of `customizations.xml` into files of their own. What remains goes to `Other/Customizations.xml` unchanged. A file of the solution zip that no component type claims is extracted unchanged at its path. Packing adds such files back, except those under `bin` and `obj` | Documentation for the three files at the root: [error codes](https://learn.microsoft.com/power-apps/developer/data-platform/reference/web-service-error-codes#microsoft-dataverse-errors) (`0x80048060`); that SolutionPackager splits a solution zip into files: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool); the rest is assumed |
| F09 | In `customizations.xml`, the component instances of one component type sit in one XML element under the root XML element `ImportExportXml`, named as [the table](#where-solutionpackager-puts-each-component-type) says. Other XML elements there, such as `Languages`, hold no component instances | Documentation: [customization solutions file schema](https://learn.microsoft.com/power-apps/developer/data-platform/customization-solutions-file-schema); `Maps` is observed; `serviceplans` and `serviceplanappmodulesset` are assumed |
| F10 | Some component types keep all their component instances in one file, such as the sitemap in `Other/SiteMap.xml` ([the table](#where-solutionpackager-puts-each-component-type)) | Assumed |
| F11 | Most other component types keep one file for each component instance in a folder of their own. The file is named after the component instance's name, with characters that a file name can't hold replaced, or after its id where it has no name. Environment variables, records of `environmentvariabledefinition`, are stored as configured component types are ([F05](../configured-component-types/exported-files.md#how-dataverse-does-it)), though their component type code is fixed | Assumed; environment variables are observed |
| F12 | An entity is a folder `Entities/<schema name>` that holds `Entity.xml`, its ribbon changes, forms, views and charts. An app module and its sitemap have a folder each ([the table](#where-solutionpackager-puts-each-component-type)) | Documentation for `Entity.xml`, `RibbonDiff.xml` and forms: [code components ALM](https://learn.microsoft.com/power-apps/developer/component-framework/code-components-alm#using-solutionpackager-with-code-components); that an entity carries its forms, views, charts and ribbon changes: [customization solutions file schema](https://learn.microsoft.com/power-apps/developer/data-platform/customization-solutions-file-schema); the other folder names are assumed |
| F13 | A code component, a web resource, a plug-in assembly, a report and a workflow keep their content as it is, such as a script, an assembly or the XAML of a workflow. A `.data.xml` file beside it describes it for packing | Documentation for code components: [code components ALM](https://learn.microsoft.com/power-apps/developer/component-framework/code-components-alm#using-solutionpackager-with-code-components); the other component types are assumed |
| F14 | `Other/Relationships.xml` lists the names of the solution's relationships, and `Other/Relationships/<entity>.xml` holds the relationships of each entity. Packing fails when two relationships have the same name | Assumed |
| F15 | Each component type is identified by the XML element or XML attribute that the last column of [the table](#where-solutionpackager-puts-each-component-type) names | Documentation for workflows, plug-in assemblies and steps, security roles, field security profiles, web resources, reports, dashboards, dialogs, entity maps and relationships: [customization solutions file schema](https://learn.microsoft.com/power-apps/developer/data-platform/customization-solutions-file-schema); the rest is assumed |
| F16 | A file of its own declares on its root XML element the namespaces that `customizations.xml` declares, such as `xmlns:xsi`. Packing moves the declarations back to the root of `customizations.xml` | Assumed |
| F17 | For an XML element of `customizations.xml` that SolutionPackager doesn't know and whose first child has a name, it makes a folder named after the XML element, with a file `<name>.meta.xml` for each child. The name is the first found of `<Name>`, `@Name`, `<SchemaName>`, `<name>`, `@name` and `<schemaName>`, where `@` marks an XML attribute, or else a hash of the child's content. An unknown XML element whose first child has no name stays in `Other/Customizations.xml` | Assumed |
| F20 | `/localize` writes one RESX file for each language, `Resources/<language code>/resources.<language code>.resx`, and `/sourceLoc` writes a template, `Resources/template_resources.resx`. The labels of configured component types stay in their XML files | Documentation that `/sourceLoc` writes a template: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#solutionpackager-command-line-arguments); the file names and configured component types are assumed |
| F21 | With `/map`, packing reads each file that matches a directive from another location, such as a plug-in assembly from its build output. Extract does not write such a file, so the folder in source control lacks it. A directive maps a folder to a folder, a file to a file, or a file name pattern to a path. An earlier directive wins. A matched file found in no location fails the command | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#use-the-map-command-argument) |

## Acceptance

- A component instance created in memory is written where SolutionPackager's extract would put it, in its shape, folder
  and file name

## Related

- [Format packages](format-packages.md): what the format package of this layout must keep
- [Managed and unmanaged builds](managed-and-unmanaged-builds.md#managed-and-unmanaged-builds): the `_managed` files
- [Exported files](../configured-component-types/exported-files.md#where-the-files-lie): where an export writes
  configured component types
- [Writing back](writing-back.md): the order and the files that a write keeps as SolutionPackager writes them
- [Component types](../metadata/component-types.md): the component type definition that names the folder
