# Solution messages

Solution messages are Dataverse's requests for the life of a
[solution](../../platform/glossary.md#solutions-and-metadata): import, upgrade, uninstall, export, publish and the
dependency queries. The kernel answers them in an [API package](../../platform/glossary.md#behind-the-apis) that applies
[solution operations](../changing/solution-operations.md) to the state of an environment. A local environment of the
backend uses it to take a solution the way a Dataverse environment does.

## Example

A team builds a support desk. A pipeline imports its solution zip into a local environment with `ImportSolution` and an
`ImportJobId`. The `importjob` record then holds a result for each component instance, as on Dataverse, and the metadata
API lists `sd_ticket`. Deleting the `solution` record uninstalls the solution, and `sd_ticket` is gone.

## How it works

### The messages

| Purpose | Message |
|---|---|
| Import, as an install or an update | `ImportSolution` |
| Import a holding solution, which waits beside the installed one, then apply the upgrade | `ImportSolution` with `HoldingSolution`, then `DeleteAndPromote` |
| Upgrade in one step | `StageAndUpgrade` |
| Learn what a solution contains and which dependencies it lacks, without importing it | `StageSolution` |
| Uninstall | Delete of the `solution` record |
| Export an unmanaged solution as managed or unmanaged | `ExportSolution` |
| Publish customizations | `PublishXml`, `PublishAllXml` |
| Dependency queries | `RetrieveDependentComponents`, `RetrieveRequiredComponents`, `RetrieveDependenciesForDelete`, `RetrieveDependenciesForUninstall`, `RetrieveMissingDependencies` |

### One message, any protocol

A message is a name, its parameters and its response, whatever the protocol (S01). The API package holds no protocol. A
[protocol binding](../../platform/glossary.md#behind-the-apis) of the backend receives Dataverse's Web API or its
organization service and calls the API package. Existing tools need both: the SDK for .NET speaks the organization
service.

### Refusals

A message is refused when its solution operation is refused, for the causes that
[solution operations](../changing/solution-operations.md) lists. The answer then carries Dataverse's error code for that
cause.

## Rules

- <a id="sm-1"></a>SM-1 DO answer a message in Dataverse's shapes and leave Dataverse's records: an `importjob` with a
  result per component instance, `solutioncomponent` records and the solution history. Tools written for Dataverse then
  read the outcome unchanged
- <a id="sm-2"></a>SM-2 DO refuse with the error code Dataverse documents for the cause, such as `0x8004F042` for a
  patch whose solution version is already installed (S07). A caller that branches on the code then behaves as it does on
  Dataverse
- <a id="sm-3"></a>SM-3 DO process a PD package as its solution messages in its order, and skip, update or upgrade each
  solution as Package Deployer decides (S06). A deployment rehearsed locally then does what it will do on Dataverse
- <a id="sm-4"></a>SM-4 DO write an exported solution through the solution zip format package. A second writer of
  solution zips in the API package would drift from the first

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| S01 | Each operation of the organization service is a message with a name. The Web API exposes most messages as functions and actions, and the SDK for .NET calls the organization service | Documentation: [Web API and the organization service](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/overview#web-api-and-the-organization-service) |
| S02 | `ImportSolution` with `HoldingSolution` imports a holding solution staged for upgrade. `DeleteAndPromote` then deletes the base solution with its patches and renames the holding solution. `StageAndUpgrade` does both in one message | Documentation: [DeleteAndPromoteRequest](https://learn.microsoft.com/dotnet/api/microsoft.crm.sdk.messages.deleteandpromoterequest), [StageAndUpgradeRequest](https://learn.microsoft.com/dotnet/api/microsoft.crm.sdk.messages.stageandupgraderequest) |
| S03 | `StageSolution` validates a solution without applying it, and returns its component instances and the dependencies it lacks | Documentation: [staging a solution](https://learn.microsoft.com/power-platform/alm/solution-async#staging-a-solution) |
| S04 | Deleting the `solution` record uninstalls the solution | Documentation: [delete a solution](https://learn.microsoft.com/power-platform/alm/solution-api#delete-a-solution) |
| S05 | An import with an `ImportJobId` leaves an `importjob` record. Its `data` is XML with a result, an error code and an error text for each component instance | Documentation: [tracking import success](https://learn.microsoft.com/power-platform/alm/solution-api#tracking-import-success) |
| S06 | Package Deployer decides for each solution of a PD package whether to skip, update or upgrade it. Upgrade is the default, and code in the PD package can change the decision | Documentation: [Package Deployer, add custom code](https://learn.microsoft.com/power-platform/alm/package-deployer-tool#add-custom-code) |
| S07 | Importing a patch whose solution version is already installed fails with error code `0x8004F042` | Documentation: [error code 8004F042](https://learn.microsoft.com/troubleshoot/power-platform/dataverse/working-with-solutions/error-code-8004f042-occurs) |

## Acceptance

- The solution zip of the support desk is imported into a local environment through `ImportSolution` and uninstalled by
  deleting its `solution` record. The metadata API lists `sd_ticket` after the import and not after the uninstall
- An unmanaged solution exported after its import holds the same component instances, with the same values, as the
  solution that was imported
- An import of a patch that is already installed fails locally with `0x8004F042`, as on Dataverse
- A PD package imports its solutions in its order, and skips a solution when the PD package's code decides so

## Related

- [Solution operations](../changing/solution-operations.md): what each operation does to the solution layers, and why it
  is refused
- [Dependencies](../layering/dependencies.md): what the dependency queries answer from
- [Formats](../loading-and-saving/formats.md): the solution zip format that reads imports and writes exports
- [Metadata API](metadata-api.md): what an environment reports after a message
- TALXIS/backend: the protocol bindings and the local environment that call this API package
