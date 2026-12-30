# Solution messages

Solution messages are Dataverse's requests for the life of a
[solution](../../platform/glossary.md#solutions-and-metadata): import, upgrade, uninstall, export, publish and the
dependency queries. The kernel answers them in an [API package](../../platform/glossary.md#behind-the-apis) that applies
[solution operations](../changing/solution-operations.md) to the state of an environment. A local environment of the
backend uses it to take a solution the way a Dataverse environment does.

## Example

In the [support desk](../purpose.md#example), a pipeline imports the solution zip into a local environment with
`ImportSolution` and an `ImportJobId`. The `importjob` record then holds a result for each component instance, as on
Dataverse, and the metadata API lists `sd_ticket`. Deleting the `solution` record uninstalls the solution, and
`sd_ticket` is gone.

## How it works

### The messages

| Purpose | Message |
|---|---|
| Import, as an install or an update | `ImportSolution` |
| Import a holding solution, which waits beside the installed one, then apply the upgrade | `ImportSolution` with `HoldingSolution`, then `DeleteAndPromote` or `DeleteAndPromoteAsync` |
| Upgrade in one step | `StageAndUpgrade` |
| Learn what a solution contains and which dependencies it lacks, without importing it | `StageSolution` |
| Import or upgrade as a background job, tracked by an `asyncoperation` record | `ImportSolutionAsync`, `StageAndUpgradeAsync` |
| Read the result of an import as a formatted log | `RetrieveFormattedImportJobResults` |
| Uninstall | Delete of the `solution` record, or `UninstallSolutionAsync` as a background job |
| Add a component instance to an unmanaged solution, or remove it | `AddSolutionComponent`, `RemoveSolutionComponent` |
| Remove the unmanaged layer of one component instance | `RemoveActiveCustomizations` (S13) |
| Create a patch, or roll patches up into a new solution version | `CloneAsPatch`, `CloneAsSolution` |
| Export an unmanaged solution as managed or unmanaged | `ExportSolution`, or `ExportSolutionAsync` with `DownloadSolutionExportData` |
| Publish customizations | `PublishXml`, `PublishAllXml` |
| Dependency queries | `RetrieveDependentComponents`, `RetrieveRequiredComponents`, `RetrieveDependenciesForDelete`, `RetrieveDependenciesForUninstall`, `RetrieveMissingDependencies`, `RetrieveMissingComponents` |

The parameters of an import are Dataverse's (S12), and so is what `StageSolution` returns (S03).

### Protocols

The API package holds no protocol. A [protocol binding](../../platform/glossary.md#behind-the-apis) receives Dataverse's
Web API or its organization service and calls the API package with the message.

### Results and refusals

The API package keeps the results of a message in the
[state of the environment](../changing/state-of-an-environment.md#the-state-of-an-environment). The program that hosts
the API package projects that state as Dataverse's records, such as `importjob` and `solutioncomponent`.

A message is refused when its solution operation is refused, for the causes that
[solution operations](../changing/solution-operations.md) lists. The error codes are Dataverse's (S07 to S09, S11).

## Rules

- <a id="sm-1"></a>SM-1 DO answer in Dataverse's shapes, and keep what Dataverse's records show: import job results by
  component instance, the component instances of each solution, the solution history
- <a id="sm-2"></a>SM-2 DO refuse with the error code Dataverse documents for the cause, such as `0x8004F042` for a
  patch that is already installed (S07, S11)
- <a id="sm-3"></a>SM-3 DO describe deploying a PD package as its solution messages in order, each with
  Package Deployer's decision: skip, update or upgrade (S06). The kernel runs neither Package Deployer nor the code of
  the PD package
- <a id="sm-4"></a>SM-4 DO write an exported solution through the solution zip format package. A second writer of
  solution zips in the API package would drift from the first

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| S02 | `ImportSolution` with `HoldingSolution` imports a holding solution staged for upgrade. `DeleteAndPromote` then deletes the base solution with its patches and renames the holding solution. `StageAndUpgrade` does both in one message, and no longer creates a holding solution named with the suffix `_Upgrade` | Documentation: [DeleteAndPromoteRequest](https://learn.microsoft.com/dotnet/api/microsoft.crm.sdk.messages.deleteandpromoterequest), [StageAndUpgradeRequest](https://learn.microsoft.com/dotnet/api/microsoft.crm.sdk.messages.stageandupgraderequest), [apply the upgrade](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions#apply-the-upgrade-or-update-in-the-target-environment) |
| S03 | `StageSolution` validates a solution without applying it. It returns the validation results, a `StageSolutionUploadId` for `ImportSolutionAsync`, the details of the solution and of its component instances, and the dependencies it lacks | Documentation: [staging a solution](https://learn.microsoft.com/power-platform/alm/solution-async#staging-a-solution) |
| S04 | Deleting the `solution` record uninstalls the solution | Documentation: [delete a solution](https://learn.microsoft.com/power-platform/alm/solution-api#delete-a-solution) |
| S05 | An import with an import job id leaves an `importjob` record. Its `progress` is a percentage, and its `data` is an XML document with the root XML element `importexportxml`. A `solutionManifests` XML element holds a `solutionManifest` for the solution, with `UniqueName`, `Version` and a `result` XML element. Each processed component instance, such as an `optionSet` under `optionSets`, gets a `result` XML element whose XML attribute `result` is `success`, `warning` or `failure`, with `errorcode` and `errortext` | Documentation: [tracking import success](https://learn.microsoft.com/power-platform/alm/solution-api#tracking-import-success) for `solutionManifest`, `UniqueName`, `result` and `optionSets`. Observed for the root XML element, the values of `result` and the other XML elements |
| S06 | Package Deployer decides for each solution of a PD package before importing it. It skips a solution whose solution version equals or is lower than the installed one, and logs this as information only. A higher solution version is imported, as an upgrade by default. Code in the PD package can change the decision, but can't force a lower solution version in | Documentation: [ImportAction](https://learn.microsoft.com/dotnet/api/microsoft.xrm.tooling.packagedeployment.crmpackageextentionbase.importaction), [add custom code](https://learn.microsoft.com/power-platform/alm/package-deployer-tool#add-custom-code). Observed: [Package Deployer, solutions and data migrations](https://blog.networg.com/package-deployer-solutions-data-migrations/) |
| S07 | Importing a patch whose solution version is already installed fails with error code `0x8004F042` | Documentation: [error code 8004F042](https://learn.microsoft.com/troubleshoot/power-platform/dataverse/working-with-solutions/error-code-8004f042-occurs) |
| S08 | An upgrade, staged or in one step, needs a higher solution version than the installed one. Otherwise the import fails with `0x80048541` | Documentation: [web service error codes](https://learn.microsoft.com/power-apps/developer/data-platform/reference/web-service-error-codes) |
| S09 | An unmanaged solution zip can't update a solution installed as managed, and fails with `0x80048041`. A managed one can't update a solution installed as unmanaged, and fails with `0x80048040` | Documentation: [web service error codes](https://learn.microsoft.com/power-apps/developer/data-platform/reference/web-service-error-codes) |
| S10 | `ImportSolutionAsync` returns an `AsyncOperationId` and an `ImportJobKey`. The `asyncoperation` record shows when the import ends and whether it failed, and `RetrieveFormattedImportJobResults` returns the log of the import job. `ExportSolutionAsync` works the same way, and `DownloadSolutionExportData` returns the solution zip. The caller may pass an import job id of its own | Documentation: [asynchronous import and export](https://learn.microsoft.com/power-platform/alm/solution-async). Observed for an import job id of the caller's own |
| S11 | A refused solution operation fails with the error code Learn lists for its cause, beside those of S07 to S09: `0x8004801D` ImportMissingDependenciesError, `0x80048034` ImportDependencySolutionError, `0x8004801F` ImportMissingComponent, `0x8004801C` ImportWrongPublisherError, `0x8004F016` CannotOverwriteActiveComponent, `0x8004F01D` CannotUninstallWithDependencies, `0x8004F01F` CannotDeleteInUseComponent, `0x8004F020` CannotUninstallReferencedProtectedSolution, `0x8004F086` PendingUpgradeExists, `0x80048540` PatchMissingBase, `0x8004801E` ImportGenericError, `0x80048033` ImportSolutionError | Documentation: [web service error codes](https://learn.microsoft.com/power-apps/developer/data-platform/reference/web-service-error-codes) |
| S12 | `ImportSolution` takes the solution zip, `OverwriteUnmanagedCustomizations`, `PublishWorkflows`, an `ImportJobId` and `HoldingSolution`. `ImportSolutionAsync` adds two. `ComponentParameters` override values of component instances in the solution, such as the connection of a connection reference. `SolutionParameters` can carry the `StageSolutionUploadId` of a staged solution | Documentation: [ImportSolutionRequest](https://learn.microsoft.com/dotnet/api/microsoft.crm.sdk.messages.importsolutionrequest), [solution import](https://learn.microsoft.com/power-platform/alm/solution-async#solution-import) |
| S13 | `RemoveActiveCustomizations` takes the name of a component type, such as `Attribute`, and a component instance id, and removes the unmanaged layer of that component instance | Documentation: [a call of the Web API function](https://learn.microsoft.com/troubleshoot/dynamics-365/customer-service/service-level-agreements/service-anchor-installation-fails-after-ol-migration) |

## Acceptance

- With no process, the API package imports the solution zip of the support desk into the state of an environment through
  `ImportSolution`. A delete of its `solution` record uninstalls it. The metadata API lists `sd_ticket` after the import
  and not after the uninstall
- An unmanaged solution exported after its import holds the same component instances, with the same values, as the
  solution that was imported

## Related

- [Solution operations](../changing/solution-operations.md): what each operation does to the solution layers, and why it
  is refused
- [Dependency graph](../dependencies/dependency-graph.md): what the dependency queries answer from
- [Solution formats](../formats/solution-formats.md): the solution zip format that reads imports and writes exports
- [Metadata API](metadata-api.md): what an environment reports after a message
- [Lifecycle plug-ins](../configured-component-types/lifecycle-plug-ins.md#how-dataverse-does-it): T10, the messages
  Dataverse runs for each component instance of a configured component type during an import, an export or an uninstall
- [Deploying solutions and PD packages](https://github.com/TALXIS/cli/blob/master/docs/design/environments/deploying-solutions-and-pd-packages.md)
  in TALXIS/cli: what runs Package Deployer, and with it the code of the PD package
- TALXIS/backend: the protocol bindings and the local environment that call this API package
