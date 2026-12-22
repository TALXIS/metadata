# Data package checks

A [data package](../../platform/glossary.md#code-structure) holds a schema and records that Dataverse's Configuration
Migration tool imports. The [data packages library](data-packages-library.md) checks it on its own and against the
metadata it goes into, so a mistake shows in the build, not halfway through an import.

## Example

In the [support desk](../purpose.md#example), the default checklists are records of the entity `sd_checklist`, shipped
in a data package with five records that have fixed ids. A developer renames the attribute `sd_order` to `sd_sequence`
in the solution. The check against the effective metadata then reports TXM028, an error: the data package still declares
`sd_order`, which `sd_checklist` no longer has.

## How it works

Checks of the schema and the data on their own have the codes TXM006 to TXM026. The data, `data.xml`, is checked against
the schema, `data_schema.xml`, after the schema has been checked on its own. Checks against the
[effective metadata](../layering/effective-metadata.md) of the workspace the data package goes into have TXM027 to
TXM036.

The checks against the effective metadata handle these situations:

| Situation | How the checks treat it |
|---|---|
| The workspace doesn't cover an entity | A finding that may only mean the metadata lacks it is a warning of incomplete [coverage](../workspace/what-a-workspace-can-answer.md). It is an error only where coverage is complete, as with a live environment |
| A solution includes an entity without all its attributes: a partial entity | The attributes the metadata lacks are reported once for the entity, leaving out its primary key and the system attributes every entity has |
| System entities that every export points to, such as `systemuser`, `team` and `businessunit` | They come from Dataverse's [metadata-only solution nupkgs](../workspace/dataverses-own-solutions.md), like any other entity |
| Data the schema doesn't declare | Reported once as dropped (TXM012), and not checked further, since the import skips it (CM07) |
| The FetchXML filter of a schema entity | The [query library's](query-library.md) checks, with its codes, as warnings |

Each check against the effective metadata has a code of its own:

| Code | Severity | Reports |
|---|---|---|
| TXM027 | Incomplete coverage; an error when the entity accepts no import | A schema entity that the metadata lacks, or one the tool hides because it can't be imported (CM11) |
| TXM028 | Error; incomplete coverage on a partial entity | A schema field that is not an attribute of its entity (CM11) |
| TXM029 | Error | A field whose attribute type differs from the tool's for the attribute. On an attribute the tool exports as `unknown`, every attribute type differs (CM09) |
| TXM030 | Error; incomplete coverage when no relationship matches on a partial entity | A many-to-many entry on another entity than the first of its relationship, or not named exactly as its intersect entity, letter case included (CM08) |
| TXM031 | Warning | A `primaryidfield` or `primarynamefield` that names another attribute than the entity's primary ones |
| TXM032 | Warning | A `lookupType` entity that the lookup attribute can't point to |
| TXM033 | Warning | An N:1 entry that the metadata lacks, or has on another entity or with other attributes |
| TXM034 | Warning | An attribute whose values the import drops: valid neither for create nor for update, or computed by Dataverse. Importers set `createdby` and `modifiedby`, so those pass |
| TXM035 | Warning | A value in `data.xml` that is not an option of its option set, state or status attribute |
| TXM036 | Incomplete coverage | A lookup in `data.xml` to an entity that neither the metadata nor the data package holds |

## Rules

- <a id="dpc-1"></a>DPC-1 DO report what the Configuration Migration tool's import of a data package would reject, drop
  or change, and nothing else. A finding the import would never hit is noise
- <a id="dpc-2"></a>DPC-2 DO NOT check an attribute that Dataverse derives from another one, whose `AttributeOf` is set.
  Solutions leave such attributes out (CM10), so every lookup would raise a false finding
- <a id="dpc-3"></a>DPC-3 DO NOT check the values of an entity marked `renderliquid="true"`. They may be Liquid
  templates, which the [TALXIS importer](../../platform/glossary.md#talxis-importer) renders only at import
- <a id="dpc-4"></a>DPC-4 DO report a finding on a schema's FetchXML filter as a warning. The tool reads the filter only
  when it exports (CM03, CM04)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| CM03 | A schema entity can carry a FetchXML filter, which selects the records an export takes | Documentation: [filter records](https://learn.microsoft.com/dynamics365/customer-service/administer/use-fetchxml-filter-records) |
| CM04 | The import doesn't read the filter | Observed |
| CM07 | The import skips data that the schema doesn't declare | Assumed |
| CM08 | The tool compares the name of the intersect entity in a many-to-many entry exactly, letter case included | Observed |
| CM09 | The tool exports virtual, managed property and calendar rules attributes as `unknown` | Assumed |
| CM10 | Dataverse adds attributes that extend another one, such as a lookup's `…name` and `…yominame` and a rollup's `…_date` and `…_state`. Their `AttributeOf` names the attribute they extend. Solutions don't contain them, nor a lookup's `…type` | Documentation: [AttributeOf](https://learn.microsoft.com/dotnet/api/microsoft.xrm.sdk.metadata.attributemetadata.attributeof), [rollup attributes](https://learn.microsoft.com/power-apps/developer/data-platform/specialized-columns#rollup-columns). That solutions leave them out is assumed |
| CM11 | The import refuses the whole data package when the target lacks an entity or a field that the schema declares | Observed |

## Acceptance

- A solution includes `sd_ticket` without all its attributes. A data package then gets no error for an attribute of
  `sd_ticket` that the workspace doesn't cover
- The order in which the solutions of a workspace are loaded doesn't change any finding
- Each finding matches a value that a recorded import into Dataverse rejected, dropped or changed. The recording shows
  none that the checks missed

## Related

- [Data packages library](data-packages-library.md): how a data package is read, written and merged
- [What a workspace can answer](../workspace/what-a-workspace-can-answer.md): when a lookup answers unknown
- [Effective metadata](../layering/effective-metadata.md): the metadata the checks read
- [FetchXML checks](fetchxml-checks.md#fetchxml-checks): the checks of FetchXML filters
- [Validation rules](../checking/validation-rules.md): how the checks run in workspace validation
