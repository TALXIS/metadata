# Lifecycle plug-ins

Code can run while Dataverse imports, exports or uninstalls a component instance of a
[configured component type](configured-component-types.md). This topic says where such code can hook in, and what it can
and can't do.

## How it works

For each component instance, Dataverse runs a [lifecycle message](../../platform/glossary.md#lifecycle-message) when an
import writes it, an export reads it, or an uninstall removes it ([T10](#how-dataverse-does-it)).

| Hook | Runs | Can | Can't |
|---|---|---|---|
| A plug-in on a lifecycle message | For each component instance an import, an export or an uninstall touches | Check values and set defaults in PreOperation, notify an external service in PostOperation (CC08) | Replace Dataverse's own write, choose the solution layer it writes, merge solution layers (CC09, [T16](../metadata/subcomponents.md#how-dataverse-does-it)) |
| A plug-in on the entity's Create, Update, Delete, Associate or Disassociate | On every write, those of imports and uninstalls included (CC07) | What a plug-in on any entity can | Run for an intersect entity's Create, Update or Delete (CC07) |
| A validation rule of the kernel, or a JSON schema the frontend ships | At build and on each edit, before any import | Find values that Dataverse's import lets through ([Y02](../checking/validation-rules.md#how-dataverse-does-it), [VR-6](../checking/validation-rules.md#vr-6), [ACT-4](../metadata/adding-a-component-type.md#act-4)) | Run in an environment |

The lifecycle messages are private, so plug-in registration tools don't offer them (CC06).

## Rules

- <a id="ccl-1"></a>CCL-1 DO NOT rely on a plug-in for the content or the solution layers of a component instance. The
  kernel runs no plug-in, and a third party can't register on the lifecycle messages (CC06)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| T10 | Dataverse imports, exports and uninstalls each component instance of a configured component type through messages of their own, so plug-ins registered on them run for every component instance ([CC06 to CC09](#how-dataverse-does-it)). An import creates, updates or associates; an uninstall deletes, updates or disassociates; an export reads. A failure in one fails the whole import | Observed |
| CC06 | The three lifecycle messages of [T10](#how-dataverse-does-it), `ImportComponent`, `ExportComponent` and `UninstallComponent`, are private (`isprivate` of `sdkmessage`), so plug-in registration tools don't list them. No supported way lets a third party register a plug-in on them in Dataverse online | Documentation for `isprivate`: [sdkmessage](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/sdkmessage#writable-columns-attributes). Observed that they exist and are private: recording of 9.2.26112, 2026-12. Assumed for Dataverse online |
| CC07 | The lifecycle messages write through the entity's own Create, Update, Delete, Associate and Disassociate, so plug-ins registered on those run during an import or an uninstall too. An intersect entity has no message filters for Create, Update and Delete | Observed |
| CC08 | A plug-in step on a lifecycle message takes the pipeline stage PreValidation, PreOperation or PostOperation; MainOperation is internal. An import can fail after a plug-in ran for one component instance, so an external service learns of it safely only after the whole import | Documentation for the pipeline stages: [event execution pipeline](https://learn.microsoft.com/power-apps/developer/data-platform/event-framework#event-execution-pipeline); the rest is observed |
| CC09 | A plug-in on a lifecycle message runs before or after Dataverse's own write. Nothing lets it replace that write, or choose the solution layer that the write lands in | Observed |

## Related

- [Configured component types](configured-component-types.md): the entity and the records that make one
- [Validation rules](../checking/validation-rules.md): checks that run before any import
- [Solution operations](../changing/solution-operations.md): import, export and uninstall
