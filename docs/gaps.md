# Gaps

Gaps are what the design asks for and the code doesn't do, by milestone of the [roadmap](roadmap.md). The design
documents carry no status, so this is the one document that describes the code as it is.

Each row links the rule it misses, or a row under "How Dataverse does it" in a topic, and doesn't repeat it. The Code
column says what the code does instead. [GAP-1](contributing/design-gaps-and-roadmap.md#gap-1) to
[GAP-4](contributing/design-gaps-and-roadmap.md#gap-4), [RUL-3](contributing/writing-a-rule.md#rul-3) and
[RUL-4](contributing/writing-a-rule.md#rul-4) are the rules for this file.

## 1. Metadata without files

| Id | Design | Code |
|---|---|---|
| G101 | [CT-1](design/metadata/component-types.md#ct-1), [CT-10](design/metadata/component-types.md#ct-10) | A component type is identified by a Dataverse component type code. `ComponentDefinitionRegistry` is static; the reader and the writer do not consult it |
| G102 | The workspace is in the core package; [NP-6](design/structure/nupkgs.md#np-6), [FM-2](design/formats/format-packages.md#fm-2) | `Workspace` is in `TALXIS.Platform.Metadata.Serialization.Xml` and holds the original documents and a root path |
| G103 | [FM-6](design/formats/format-packages.md#fm-6) | One way in: `XmlWorkspaceReader.Load(path)`, from disk |
| G104 | [FM-1](design/formats/format-packages.md#fm-1) | The writer needs the original documents. It does not write a form, view, workflow, app module or sitemap created in memory, and it drops an attribute added to a loaded entity |
| G105 | [WB-1](design/formats/writing-back.md#wb-1) | Every file is written on save |
| G106 | Forms, sitemaps, app modules and ribbons: [CE-1](design/metadata/component-elements.md#ce-1), [CE-4](design/metadata/component-elements.md#ce-4), [CI-4](design/metadata/component-instances.md#ci-4) | An untyped tree of nodes. No identity and no address for a component element |
| G107 | Public C# type names as the [glossary](platform/glossary.md) gives them: `ComponentTypeDefinition` and its registry, `ComponentTypeCode` in the Dataverse runtime profile ([CT-2](design/metadata/component-types.md#ct-2)), `ComponentContribution`, `MetadataDelta`, and `Diagnostic` for every result of a check ([DG-2](design/checking/diagnostics.md#dg-2)) | `ComponentDefinition`, `ComponentDefinitionRegistry`, `ComponentSourceSnapshot` and `LayerComponentDescriptor` are in `eng/GlossaryBaseline.txt`. The enum `ComponentType` holds component type codes. Checks return `ValidationResult`, `FlowDiagnostic` and `CmtFindings` beside `Diagnostic`. The component instance id is `ComponentIdentity.ObjectId`, not `ComponentId`. `DataverseSystemColumns` and `CmtSystemTables` use the UI's names for system attributes and system entities |
| G108 | [FM-6](design/formats/format-packages.md#fm-6), for the validation API | `WorkspaceValidator.ValidateDirectory` and `ValidateRelationships`, `SolutionValidator.Validate` and `GuidValidator.ValidateDirectory` take only a directory path |
| G109 | [DVA-1](design/libraries/dataverse-access-library.md#dva-1) | None in this repository. TALXIS/cli holds the code that signs in to Dataverse and talks with it, and shares it with no other process host |
| G110 | [CI-9](design/metadata/component-instances.md#ci-9) | TALXIS/sdk's `EnsureWebResourceDataXml` and `EnsurePluginAssemblyDataXml` write a random id (`Guid.NewGuid()`) into a data file they add, so a build from source files without that file mints another. Plug-in step ids are derived (`DeterministicGuid`) |

## 2. Whole-workload workspace

| Id | Design | Code |
|---|---|---|
| G201 | [WSD-1](design/workspace/workspace-dependencies.md#wsd-1), [SLO-3](design/layering/solution-layer-order.md#slo-3) | `LoadMany` takes folders and an order chosen by the caller |
| G202 | The solution zip is a [format](design/formats/solution-formats.md#solution-formats) | `Packaging` runs the SolutionPackager tool. No reader of its own |
| G203 | [WSD-4](design/workspace/workspace-dependencies.md#wsd-4) | Hard-coded lists of system entities and attributes |
| G204 | [CAP-1](design/workspace/captures-of-environments.md#cap-1), [CAP-3](design/workspace/captures-of-environments.md#cap-3) | None |
| G205 | [EM-1](design/layering/effective-metadata.md#em-1), [WB-5](design/formats/writing-back.md#wb-5) | No shared effective metadata. Validation combines the copies of an entity in the internal `WorkspaceEntityMetadataProvider`, the component instance lists keep the copy loaded last, and `SolutionLayerManager.Resolve` has no caller |
| G206 | Read-only ([EM-4](design/layering/effective-metadata.md#em-4)), versioned ([MV-1](design/versions/metadata-versions.md#mv-1)), explained ([EM-5](design/layering/effective-metadata.md#em-5)) and covered ([COV-1](design/workspace/what-a-workspace-can-answer.md#cov-1)) | None of the four |
| G207 | [DP-1](design/dependencies/dependency-graph.md#dp-1); a validation rule reports each reference that resolves to nothing. Each row below names a reference that [Dataverse tracks](design/platform-component-types/tracked-dependencies.md#how-dataverse-does-it) | The kernel extracts no reference. A control binding to an attribute that does not exist passes validation |
| D08 | [Tracked dependencies](design/platform-component-types/tracked-dependencies.md#how-dataverse-does-it) | None |
| D09 | [Tracked dependencies](design/platform-component-types/tracked-dependencies.md#how-dataverse-does-it) | None |
| D10 | [Tracked dependencies](design/platform-component-types/tracked-dependencies.md#how-dataverse-does-it) | None |
| G208 | [FM-9](design/formats/format-packages.md#fm-9), [VR-6](design/checking/validation-rules.md#vr-6) | Files of component instances of a configured component type pass validation, and the writer writes them back as text |
| G209 | [PR-1](design/principles.md#pr-1): solution layers and merging as Dataverse does them | Each row below names a behavior under "How Dataverse does it" in [Solution layers](design/layering/solution-layers.md#how-dataverse-does-it), [Solution layer order](design/layering/solution-layer-order.md#how-dataverse-does-it), [Merging](design/layering/merging.md#how-dataverse-does-it), [Form differences](design/platform-component-types/form-differences.md#how-dataverse-does-it), [Form merging](design/platform-component-types/form-merging.md#how-dataverse-does-it), [Option sets](design/platform-component-types/option-sets.md#how-dataverse-does-it) or another topic |
| L03 | [Solution layer order](design/layering/solution-layer-order.md#how-dataverse-does-it) | No notion of a patch |
| L04 | [Solution layer order](design/layering/solution-layer-order.md#how-dataverse-does-it) | No notion of a pending upgrade |
| L05 | [Solution layer order](design/layering/solution-layer-order.md#how-dataverse-does-it) | A second import adds a second solution layer, at the order number the caller passes |
| L06 | [Solution layer order](design/layering/solution-layer-order.md#how-dataverse-does-it) | None |
| L09 | [Solution layers](design/layering/solution-layers.md#how-dataverse-does-it) | Each unmanaged solution project is loaded as a separate copy of the unmanaged layer. For a top-wins component type the highest order number wins. For a merged component type a later whole form is read as a difference (M20) |
| L12 | [Solution layers](design/layering/solution-layers.md#how-dataverse-does-it) | A solution layer holds a whole component instance or a difference tree |
| L13 | [Solution operations](design/changing/solution-operations.md#how-dataverse-does-it) | `ComponentState` exists. No format reader sets it |
| L21 | [Draft, saved and published](design/versions/draft-saved-and-published.md#how-dataverse-does-it), [PUB-3](design/versions/draft-saved-and-published.md#pub-3) | `LayerStack.ResolveTopWins` returns nothing when the top solution layer is unpublished, instead of the published state beneath. Nothing asks for the unpublished state |
| R03 | [Option sets](design/platform-component-types/option-sets.md#how-dataverse-does-it) | An option set is top wins |
| R05 | [Security roles](design/platform-component-types/security-roles.md#how-dataverse-does-it) | Every security role is top wins |
| R06 | [Labels](design/metadata/labels.md#how-dataverse-does-it) | Labels travel with their component instance |
| R07 | [Labels](design/metadata/labels.md#how-dataverse-does-it) | None |
| R08 | [App modules](design/platform-component-types/app-modules.md#how-dataverse-does-it), [APM-1](design/platform-component-types/app-modules.md#apm-1) | `AppModuleMerger` takes the list of component instances of the top solution layer, or of the lowest when the top has none, instead of adding the lists of every solution layer |
| R02 | [Ribbons](design/platform-component-types/ribbons.md#how-dataverse-does-it), [RIB-1](design/platform-component-types/ribbons.md#rib-1) | `RibbonMerger` merges the `RibbonDiffXml` of every solution layer into one tree with `TreeMergeEngine`, instead of resolving each part of the ribbon customization from its own solution layers |
| M02 | [Form differences](design/platform-component-types/form-differences.md#how-dataverse-does-it) | A single sibling of the same XML element name is matched without comparing identity keys. A target whose identity key value matches nothing falls back to its `name` XML attribute, its ordinal and its position: removing an unknown tab removes the only tab |
| M04 | [Form differences](design/platform-component-types/form-differences.md#how-dataverse-does-it) | Compared as text. A miss then falls on the first sibling |
| M05 | [Form differences](design/platform-component-types/form-differences.md#how-dataverse-does-it) | Compared as text, with case. A single sibling of the same XML element name is matched before its identity key is looked at (M02) |
| M06 | [Form differences](design/platform-component-types/form-differences.md#how-dataverse-does-it) | `ElementMatchKeyRegistry` falls back from `id` to `name` and `ordinalvalue` for tabs and sections, to `ordinalvalue` for cells and form columns, and to `datafieldname` for a control binding. Labels and sitemap titles have no identity key and match by position: changing the label of one language overwrites another. A handler matches by library name and function name, a library by its name, an event by `name`, `application` and `attribute` |
| M07 | [Form differences](design/platform-component-types/form-differences.md#how-dataverse-does-it) | A cell is matched within its form row, a form row by position |
| M08 | [Form differences](design/platform-component-types/form-differences.md#how-dataverse-does-it) | Matched by position |
| M11 | [Form differences](design/platform-component-types/form-differences.md#how-dataverse-does-it) | The node appears twice |
| M12 | [Form merging](design/platform-component-types/form-merging.md#how-dataverse-does-it) | None |
| M13 | [Form merging](design/platform-component-types/form-merging.md#how-dataverse-does-it) | A node without a match is dropped with everything beneath it |
| M14 | [Form differences](design/platform-component-types/form-differences.md#how-dataverse-does-it) | `ComputeDiff` writes no ordinal |
| M15 | [Form differences](design/platform-component-types/form-differences.md#how-dataverse-does-it) | None |
| M16 | [Form differences](design/platform-component-types/form-differences.md#how-dataverse-does-it) | Children with an ordinal sort before all children without one. A section added at ordinal 1 lands before the existing section. Cells sort by the whole ordinal |
| M17 | [Form differences](design/platform-component-types/form-differences.md#how-dataverse-does-it) | `ordinalvalue` stays on the merged node. `TreeMergeEngine` lays out no form rows and reads no `colspan` or `rowspan` |
| M18 | [Form differences](design/platform-component-types/form-differences.md#how-dataverse-does-it) | The lowest solution layer is taken as whole, every other as a difference |
| M19 | [Form merging](design/platform-component-types/form-merging.md#how-dataverse-does-it) | None |
| M20 | [Form merging](design/platform-component-types/form-merging.md#how-dataverse-does-it) | A whole form without marks above the lowest solution layer changes nothing |
| M21 | [Form differences in a workspace](design/platform-component-types/form-differences-in-a-workspace.md#how-dataverse-does-it) | `ComputeDiff` takes two trees. Nothing calls it with the solution layers beneath |
| M22 | [Form differences in a workspace](design/platform-component-types/form-differences-in-a-workspace.md#how-dataverse-does-it) | `ComputeDiff` reports an unchanged label as added and removed, and one added form row as two added and one removed |
| M26 | [O08](design/changing/solution-operations.md#how-dataverse-does-it): the exception for merged component types | No import options |
| M27 | [Form merging](design/platform-component-types/form-merging.md#how-dataverse-does-it) | The order of forms is not modeled |
| M40 | [Form differences](design/platform-component-types/form-differences.md#how-dataverse-does-it) | None. `TreeMergeEngine.Merge` gives the form beneath no ordinals, so a cell of the difference sorts against cells without one (M16) |
| T03 | [Merging](design/layering/merging.md#how-dataverse-does-it) | None |
| T04 | [Configured component types](design/configured-component-types/configured-component-types.md#how-dataverse-does-it) | None |
| G210 | [DVB-3](contributing/recording-dataverse-behavior.md#dvb-3) | No row under "How Dataverse does it" names a recording |
| G211 | Data package checks take coverage from the workspace ([data packages library](design/libraries/data-package-checks.md#data-package-checks)) | The caller sets the severity of findings on unknown metadata (`IncompleteMetadataSeverity`), and an entity without its primary key attribute counts as partial |
| G212 | [DPK-12](design/libraries/data-packages-library.md#dpk-12) | `CmtSchemaBuilder.ResolveImportOrder` puts each entity after the entities it looks up, but a caller's `manualOrder` wins over a lookup |
| G213 | [FDW-5](design/platform-component-types/form-differences-in-a-workspace.md#fdw-5), [FDW-6](design/platform-component-types/form-differences-in-a-workspace.md#fdw-6) | None. A difference in the lowest solution layer is read as the whole form (M18), so a difference with nothing beneath goes unreported |
| G214 | [PRJ-1](design/layering/as-developed-and-as-installed.md#prj-1), [PRJ-3](design/layering/as-developed-and-as-installed.md#prj-3), [L22](design/layering/solution-layer-order.md#how-dataverse-does-it) | `Workspace.RegisterSolutionSource` loads a solution project as a managed layer when `Solution.IsManaged`, which is true for every `Managed` value but 0, and as a copy of the unmanaged layer otherwise. No projection has a target solution. Nothing reads the `ImportConfig.xml` of a PD package; the caller passes the order (G201) |
| G215 | [ACT-4](design/metadata/adding-a-component-type.md#act-4): a composite definition held as a component instance is checked against its composite's JSON schema | None. `JsonValidator` checks JSON files only against schemas embedded in the kernel, such as `Flow.schema.json` |
| G216 | [T17](design/metadata/subcomponents.md#how-dataverse-does-it): each child of a parent-child configured component type has solution layers of its own | Each XML file of a configured component type is loaded as a `GenericComponentMetadata` named by its root XML element, with its content as text (`LoadGenericComponentFile`). Nothing relates a child to its parent |
| G217 | [CCT-1](design/configured-component-types/configured-component-types.md#cct-1), [CT-3](design/metadata/component-types.md#ct-3) | Nothing builds a component type definition from a solution. `IsSolutionAware` and `IsExportKey` in `Entity.xml` are checked against `Entity.xsd` and not read into `EntityMetadata`. `Assets/solutioncomponentconfigurations.xml` is checked against `SolutionComponentConfiguration.xsd` and kept as a `GenericComponentMetadata`. No reader sets `ExportKeyAttributes` or `HasExportKey` of `ComponentDefinition` |
| G218 | [CCT-2](design/configured-component-types/configured-component-types.md#cct-2), [CCT-3](design/configured-component-types/configured-component-types.md#cct-3) | `LoadGenericComponentFile` takes the id of a component instance from an `id` XML attribute or a child XML element whose name ends in `Id`, never from the export key. It resolves no lookup between component instances. With file scope None, the component instances stay inside `Other/Customizations.xml`, loaded as one generic file |
| G219 | [F05](design/configured-component-types/exported-files.md#how-dataverse-does-it) and [F27](design/configured-component-types/exported-files.md#how-dataverse-does-it): file format JSON, file attributes and attributes exported as files | Only `*.xml` files are loaded. A JSON file of a component instance and the file of an attribute are copied unread when a solution is written to another folder (`XmlWorkspaceWriter.WriteSolution`). `JsonValidator` checks a JSON file only against the schemas embedded in the kernel (G215) |
| G220 | [LST-1](platform/local-development/where-local-state-lives.md#lst-1), [LST-2](platform/local-development/where-local-state-lives.md#lst-2), [CAP-4](design/workspace/captures-of-environments.md#cap-4), [CAP-5](design/workspace/captures-of-environments.md#cap-5): captures kept in a temporary folder and filled in when a lookup answers unknown | None. Nothing reads a live environment (G204) |
| G221 | [DSN-1](design/workspace/dataverses-own-solutions.md#dsn-1), [DSN-2](design/workspace/dataverses-own-solutions.md#dsn-2) | None. No metadata-only solution nupkg of Dataverse's own solutions exists, and the kernel uses hard-coded lists instead (G203) |

## 3. Feedback on edit

| Id | Design | Code |
|---|---|---|
| G301 | [MV-1](design/versions/metadata-versions.md#mv-1), [MV-2](design/versions/metadata-versions.md#mv-2), [MV-4](design/versions/metadata-versions.md#mv-4), [MV-6](design/versions/metadata-versions.md#mv-6), [MV-13](design/versions/metadata-versions.md#mv-13), [MV-14](design/versions/metadata-versions.md#mv-14), [CI-7](design/metadata/component-instances.md#ci-7) | Mutable metadata with public setters, full reload, linear lookups, no change tracking |
| G302 | [CMP-1](design/versions/comparing-states.md#cmp-1), [DLT-1](design/changing/delta-solutions.md#dlt-1), [CMP-2](design/versions/comparing-states.md#cmp-2), [CMP-3](design/versions/comparing-states.md#cmp-3) | None |
| G303 | The API package for language features ([language server](design/apis-and-tools/language-server.md)) | None |
| G304 | [WE-1](design/changing/workspace-edits.md#we-1), [LS-3](design/apis-and-tools/language-server.md#ls-3) | None |
| G305 | [PF-1](design/structure/performance.md#pf-1), [PF-5](design/structure/performance.md#pf-5), [PF-6](design/structure/performance.md#pf-6), [VR-3](design/checking/validation-rules.md#vr-3), [VR-8](design/checking/validation-rules.md#vr-8): from a change to its diagnostics within the budget | Validation compiles the set of XML schemas on every call and opens each file several times. `WorkspaceValidator.ValidateDirectory` runs every check over the whole folder on each call, and nothing records what a check reads |
| G308 | [PF-1](design/structure/performance.md#pf-1) on the [large workspace](design/structure/performance.md#budgets), with no parsed document kept ([FM-2](design/formats/format-packages.md#fm-2), [FM-16](design/formats/format-packages.md#fm-16)) | Measured on 2026-12-15 on a larger workspace that loads Dataverse's own solutions ([WSD-4](design/workspace/workspace-dependencies.md#wsd-4)): about 49,000 component instances, 102,000 with web resources, plug-in steps and workflows, as a development environment holds them. Against the budgets of 1 s: cold load 7.0 s, 22.5 s with every solution; warm load 3.7 s and 21 s; warm full validation 11.6 s and 44 s. Retained memory 634 MB and 946 MB, of which about 545 MB are the parsed XML documents kept for every file, Dataverse's own solutions included, against 2 KB per component instance. A native AOT build loads in 4.3 s. The browser build of a typical solution is 3.6 MB compressed, 7.0 MB with AOT, against about 8 MB with AOT |
| G306 | [DG-1](design/checking/diagnostics.md#dg-1) in the [query library](design/libraries/query-library.md#reading) | A position marks only where an XML element or XML attribute starts |
| G307 | A [change feed](design/versions/change-feed.md#the-change-feed) that the backend's data service and a program that caches metadata rely on ([MV-1](design/versions/metadata-versions.md#mv-1)) | None |
| G309 | [ORG-2](design/metadata/origin-of-a-component-instance.md#org-2) | `MetadataBase.Source` holds a `SourceLocation` with a file path, a line and a column, which the readers set |
| G310 | [MV-15](design/versions/metadata-versions.md#mv-15), [FM-15](design/formats/format-packages.md#fm-15) | None. `XmlWorkspaceReader.Load` reads folders from disk by path (G103), and a change is a full reload (G301) |
| G311 | [CF-1](design/versions/change-feed.md#cf-1), [CF-2](design/versions/change-feed.md#cf-2), [PUB-1](design/versions/draft-saved-and-published.md#pub-1), [PUB-2](design/versions/draft-saved-and-published.md#pub-2): drafts, saved changes and the published metadata version | None. No change feed (G307) |
| G312 | [WE-7](design/changing/workspace-edits.md#we-7) to [WE-9](design/changing/workspace-edits.md#we-9), [LS-6](design/apis-and-tools/language-server.md#ls-6), [LS-7](design/apis-and-tools/language-server.md#ls-7) | None. No workspace edit (G304) and no language server (G303) |
| G313 | [PF-7](design/structure/performance.md#pf-7), [PRT-3](design/structure/supported-runtimes.md#prt-3) | No API of the kernel takes a `CancellationToken` or yields |
| G314 | [SYN-4](platform/local-development/syncing-with-a-development-environment.md#syn-4), [SYN-5](platform/local-development/syncing-with-a-development-environment.md#syn-5), [LST-3](platform/local-development/where-local-state-lives.md#lst-3), [SYN-6](platform/local-development/syncing-with-a-development-environment.md#syn-6) | None. Nothing delivers to or pulls from a development environment (G302) |
| G315 | [FOL-1](platform/local-development/following-workspace-files.md#fol-1) to [FOL-5](platform/local-development/following-workspace-files.md#fol-5): a process host follows the files that change outside it | None. No process host keeps a workspace loaded, and a change is a full reload (G301, G310) |
| G316 | [CMC-1](design/versions/compiled-content.md#cmc-1), [CMC-2](design/versions/compiled-content.md#cmc-2), [CMC-3](design/versions/compiled-content.md#cmc-3): build output and compiled content | None. `XmlWorkspaceReader` reads the data file of a web resource or a plug-in assembly, keeps its `FileName`, and reads no content |
| G317 | [DG-8](design/checking/diagnostics.md#dg-8) | TALXIS/sdk's target `_ValidateSolutionBeforePackage` validates the build's copy of the source files, and its diagnostics name the copy's files |
| G318 | [ETS-1](platform/local-development/from-edit-to-screen.md#ets-1) to [ETS-3](platform/local-development/from-edit-to-screen.md#ets-3): changes in a running development environment | None. No change feed (G307) |

## 4. Offline loop

| Id | Design | Code |
|---|---|---|
| G401 | [CLS-7](design/metadata/component-types-in-csharp.md#cls-7), for the component instances a workload consists of | `Add*` and `Remove*` on the workspace and a few helpers. No workspace edit for forms, views, app modules, sitemaps, security roles or plug-in steps |
| G402 | [CG-1](design/apis-and-tools/code-generation.md#cg-1) | None |
| G403 | [MA-1](design/apis-and-tools/metadata-api.md#ma-1), in the metadata API package | None. The entity, attribute and relationship C# classes have no `MetadataId`, no `ObjectTypeCode`, no alternate keys and no managed properties |
| G404 | [Solution messages](design/apis-and-tools/solution-messages.md): import and uninstall of a solution zip | None |
| G405 | [MA-5](design/apis-and-tools/metadata-api.md#ma-5): the app module with its sitemap, forms, saved queries, control manifests and commands | None. `layoutjson` is not produced from `layoutxml`; that Dataverse's UI reads it is assumed ([A07](design/apis-and-tools/metadata-api.md#how-dataverse-does-it)) |
| G406 | [TGT-5](design/changing/target-solution.md#tgt-5), [TGT-4](design/changing/target-solution.md#tgt-4): a difference where a managed layer lies beneath, the whole source otherwise | No workspace edit for forms, sitemaps or app modules (G401). Nothing tells a component instance that the target solution creates from one with a managed layer beneath |
| G407 | [TGT-1](design/changing/target-solution.md#tgt-1), [TGT-3](design/changing/target-solution.md#tgt-3) | No change carries a target solution. `XmlWorkspaceWriter.Write` writes a workspace of one solution without naming it, and `WriteSolution` takes a name only where several are loaded |
| G408 | [MA-3](design/apis-and-tools/metadata-api.md#ma-3): the browser build answers the metadata API | Core and `TALXIS.Platform.Metadata.Serialization.Xml` run in a browser. The reader takes only a path |
| G409 | [RUN-1](platform/local-development/running-the-local-stack.md#run-1) to [RUN-5](platform/local-development/running-the-local-stack.md#run-5), [BCP-1](platform/local-development/building-code-projects.md#bcp-1), [BCP-2](platform/local-development/building-code-projects.md#bcp-2), [RUN-6](platform/local-development/running-the-local-stack.md#run-6) to [RUN-9](platform/local-development/running-the-local-stack.md#run-9), [DBG-1](platform/local-development/debugging-and-tracing.md#dbg-1), [INS-1](platform/local-development/parallel-instances-and-ports.md#ins-1) to [INS-3](platform/local-development/parallel-instances-and-ports.md#ins-3): the command line as the entry point to a local environment, in-process or out of process, its development loop and its instances | None. TALXIS/cli has no command that starts, stops or restores a local environment |
| G410 | [BST-1](design/apis-and-tools/build-steps.md#bst-1): the build's changes to metadata as kernel steps | None in this repository. TALXIS/sdk's MSBuild tasks, such as `PatchSolutionXml`, `ApplyVersionNumber`, `ApplyPluginVersionNumberInSolution` and `EnsureAllCustomizationsNodes`, change the build's copy of the source files. Microsoft's task `ProcessCdsProjectReferencesOutputs` adds a code component's root component there |
| G411 | [BCP-3](platform/local-development/building-code-projects.md#bcp-3), [RUN-9](platform/local-development/running-the-local-stack.md#run-9), [DBG-2](platform/local-development/debugging-and-tracing.md#dbg-2) | In TALXIS/templates, the code app template's `dev` script starts Vite with Microsoft's `@microsoft/power-apps-vite`. The code component template's `start` runs `pcf-scripts start`, Microsoft's test harness, and `pcf-scripts` 1.51.1 writes a development bundle with no source map |

## 5. Solution lifecycle

| Id | Design | Code |
|---|---|---|
| G501 | [PR-1](design/principles.md#pr-1): managed properties, install, update, upgrade, patch and uninstall as Dataverse does them | Each row below names a behavior under "How Dataverse does it" in [Managed properties](design/layering/managed-properties.md#how-dataverse-does-it), [Solution operations](design/changing/solution-operations.md#how-dataverse-does-it), [State of an environment](design/changing/state-of-an-environment.md#how-dataverse-does-it), [Dependency graph](design/dependencies/dependency-graph.md#how-dataverse-does-it), [Dependencies between solutions](design/dependencies/dependencies-between-solutions.md#how-dataverse-does-it) or [Tracked dependencies](design/platform-component-types/tracked-dependencies.md#how-dataverse-does-it) |
| P01 | [Managed properties](design/layering/managed-properties.md#how-dataverse-does-it) | The format package reads `IsCustomizable` for some component types and writes it back. Nothing applies it |
| P03 | [Managed properties](design/layering/managed-properties.md#how-dataverse-does-it) | None |
| P04 | [Managed properties](design/layering/managed-properties.md#how-dataverse-does-it) | None |
| O02 | [Solution operations](design/changing/solution-operations.md#how-dataverse-does-it) | A second import of a solution adds a second solution layer |
| O03 | [Solution operations](design/changing/solution-operations.md#how-dataverse-does-it) | None |
| O04 | [Solution operations](design/changing/solution-operations.md#how-dataverse-does-it) | None |
| O05 | [Solution operations](design/changing/solution-operations.md#how-dataverse-does-it) | None |
| O06 | [Solution operations](design/changing/solution-operations.md#how-dataverse-does-it) | None |
| O07 | [Solution operations](design/changing/solution-operations.md#how-dataverse-does-it) | None |
| O08 | [Solution operations](design/changing/solution-operations.md#how-dataverse-does-it) | None |
| O09 | [Solution operations](design/changing/solution-operations.md#how-dataverse-does-it) | None |
| O10 | [Solution operations](design/changing/solution-operations.md#how-dataverse-does-it) | L13 |
| O14 | [Solution operations](design/changing/solution-operations.md#how-dataverse-does-it) | Solution layers are added one component instance after another |
| O15 | [The state of an environment](design/changing/state-of-an-environment.md#how-dataverse-does-it) | None |
| D01 | [Dependency graph](design/dependencies/dependency-graph.md#how-dataverse-does-it) | The kernel holds no dependency |
| D02 | [Dependencies between solutions](design/dependencies/dependencies-between-solutions.md#how-dataverse-does-it), [DPS-4](design/dependencies/dependencies-between-solutions.md#dps-4) | `Workspace.RemoveSolution` removes solution layers with no check |
| D03 | [Dependencies between solutions](design/dependencies/dependencies-between-solutions.md#how-dataverse-does-it) | A solution manifest that the kernel creates gets an empty `MissingDependencies` |
| D04 | [Dependencies between solutions](design/dependencies/dependencies-between-solutions.md#how-dataverse-does-it) | None |
| D05 | [Dependency graph](design/dependencies/dependency-graph.md#how-dataverse-does-it) | None |
| D06 | [Dependencies between solutions](design/dependencies/dependencies-between-solutions.md#how-dataverse-does-it) | None |
| G502 | The difference between two solution versions of the same solution ([solution operations](design/changing/solution-operations.md#how-it-works)) | None |
| G503 | [SM-1](design/apis-and-tools/solution-messages.md#sm-1), [SM-2](design/apis-and-tools/solution-messages.md#sm-2), [SM-4](design/apis-and-tools/solution-messages.md#sm-4): the full set of solution messages, and export | None |
| G504 | [SM-3](design/apis-and-tools/solution-messages.md#sm-3) | The data package of a deployment is read, checked and built ([data packages library](design/libraries/data-packages-library.md)). Nothing represents the sequence of messages |
| G505 | Soft deletes ([DEL-2](design/layering/uninstalling-and-deleting.md#del-2), [L26 to L28](design/layering/uninstalling-and-deleting.md#how-dataverse-does-it)), soft dependencies ([DP-10](design/dependencies/dependency-graph.md#dp-10), [D23](design/dependencies/dependency-graph.md#how-dataverse-does-it)) and the uninstall of a child's solution layers ([L24](design/layering/uninstalling-and-deleting.md#how-dataverse-does-it)) | None. `ComponentState` has `Delete`, and the mergers skip a deleted solution layer. Nothing reads `issoftdeleteenabled` or a `solutioncomponentrelationshipconfiguration` |
| G506 | [SL-11](design/layering/solution-layers.md#sl-11): an attribute marked not layered | None. Every attribute of a component instance is held in each solution layer |

## 6. Metadata as a service

| Id | Design | Code |
|---|---|---|
| G602 | [Metadata snapshots](design/formats/metadata-snapshots.md) for a fast start | None |
| G604 | Metadata snapshots in static storage, read by the kernel in the browser, progressively or completely ([metadata snapshots](design/formats/metadata-snapshots.md)) | None |

## 7. Workload contract

| Id | Design | Code |
|---|---|---|
| G701 | [WC-2](design/apis-and-tools/workload-contract.md#wc-2): declarative business rules with one meaning for every caller | Nothing represents a declarative business rule |
| G702 | [PSN-1](design/metadata/behavior-and-presentation.md#psn-1): behavior told apart from presentation in forms, views and commands | Nothing tells behavior from presentation |
| G703 | The API package for the [workload contract](design/apis-and-tools/workload-contract.md) | None |

## 8. Deployed metadata and user layers

| Id | Design | Code |
|---|---|---|
| G801 | [UL-8](design/layering/user-layers.md#ul-8), [UL-10](design/layering/user-layers.md#ul-10) | `SolutionLayerKind` is an enumeration of four kinds |
| G802 | [ULC-1](design/layering/what-a-user-layer-may-change.md#ulc-1) | None |

## 9. Additional formats and runtimes

| Id | Design | Code |
|---|---|---|
| G901 | [PR-7](design/principles.md#pr-7), [PR-8](design/principles.md#pr-8): a second format and a runtime profile for a second runtime, added without a change to the core package | Blocked by G101 to G104 |
| G902 | [EX-1](design/structure/extensions.md#ex-1), [EX-2](design/structure/extensions.md#ex-2) | No entry point and no generator: the validation rules, formats and component type definitions are fixed in code |

## SolutionPackager format

Defects in reading and writing that belong to no milestone.

| Id | Design | Code |
|---|---|---|
| G011 | The date and time behavior of an attribute is read as exported solutions number it ([F23](design/formats/solution-formats.md#how-dataverse-does-it)) | The reader takes 1 as date only, 2 as time zone independent and 3 as user local. The writer mirrors it |
| G012 | [FM-11](design/formats/format-packages.md#fm-11): the reader reads the flags of a view | `IsQuickFindQuery` and `IsPrivate` are C# properties of the view class. Nothing sets them |
| G013 | [MA-2](design/apis-and-tools/metadata-api.md#ma-2): a lookup attribute knows its target entities | `Targets` is a C# property of the lookup attribute class and the reader does not set it. A resolver from relationships exists inside `TALXIS.Platform.Metadata.DataMigration` only |
| G014 | [FM-3](design/formats/format-packages.md#fm-3) | The writer rebuilds the root components of the manifest: it adds an omitted `behavior` XML attribute and drops XML attributes that no C# property holds. A file in another encoding is written as UTF-8 |
| G015 | [DG-1](design/checking/diagnostics.md#dg-1), for the FetchXML of a view in every form the view file holds the query in | In escaped text the column is off by the characters that the escapes before it add (`SavedQueryValidator`) |
| G016 | Workflows, plug-in assemblies and environment variables are stored where SolutionPackager stores them ([F05](design/configured-component-types/exported-files.md#how-dataverse-does-it), [F11, F13](design/formats/solutionpackager-layout.md#how-dataverse-does-it)) | `ComponentDefinitionRegistry` registers `Workflows/Workflows.xml`, `PluginAssemblies/PluginAssemblies.xml` and `EnvironmentVariables/<name>.xml`. The fixture `SampleWorkspace` uses `EnvironmentVariableDefinitions/<name>.xml` |
| G017 | [MUB-1](design/formats/managed-and-unmanaged-builds.md#mub-1), [WB-9](design/formats/writing-back.md#wb-9) | The reader takes a form, an app module or a sitemap from its `_managed` file where one exists, and skips the other file without a diagnostic. The writer writes back only the file it read, and writes no new form (G104) |
| G018 | [MUB-2](design/formats/managed-and-unmanaged-builds.md#mub-2), [MUB-3](design/formats/managed-and-unmanaged-builds.md#mub-3), [F32](design/formats/managed-and-unmanaged-builds.md#how-dataverse-does-it) | `SolutionPackagerService.Pack` packs the kind that `SolutionPackagerOptions.Managed` gives, from the source folder as it is, and passes `UseUnmanagedFileForMissingManaged` only when the caller sets it. An unmanaged pack of source files that hold forms only as `_managed` files leaves those forms out |

## Code rules

Checks of the build that belong to no milestone.

| Id | Design | Code |
|---|---|---|
| G001 | The build checks tiers, banned dependencies and duplication ([enforcement](code-rules/enforcement.md)) | `TALXIS.Platform.Metadata.Query` has a banned symbol list. No tier check, no duplication check, no architecture test |
| G002 | The public API is recorded and a change to it is visible in review ([code rules](code-rules/public-api.md#public-api)) | Recorded for `TALXIS.Platform.Metadata.Query` only |
| G003 | [NP-9](design/structure/nupkgs.md#np-9) | `TALXIS.Platform.Metadata.Packaging` targets net10.0 only; it runs the SolutionPackager tool (G202) |
| G004 | [PR-12](design/principles.md#pr-12): no tier references the query library or the data packages library, and their validation rules join as an extension's do ([nupkgs](design/structure/nupkgs.md#libraries-beside-the-tiers)) | `TALXIS.Platform.Metadata.Validation` references both and holds `SavedQueryValidator` and the CMT validators |
| G005 | No production assembly sees the internals of another ([API-9](code-rules/public-api.md#api-9)) | `TALXIS.Platform.Metadata.DataMigration` gives `InternalsVisibleTo` to `TALXIS.Platform.Metadata.Validation` |
| G006 | Continuous integration checks the line length, the links and the status words of documents ([review](contributing/reviewing-pull-requests.md#pull-requests-that-change-documents), [GAP-1](contributing/design-gaps-and-roadmap.md#gap-1), [STY-5](contributing/writing-style.md#sty-5), [WD-19](contributing/writing-a-page.md#wd-19)) | The build runs only the glossary's analyzer on documents (TXA003). `build-and-test.yml` runs no other check of documents |
