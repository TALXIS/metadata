# Data packages library

A [data package](../../platform/glossary.md#code-structure) is the pair of files that Dataverse's Configuration
Migration tool imports and exports. `data_schema.xml` declares the entities, their attributes and how a record is
matched. `data.xml` holds the records. Records that every environment needs move with a deployment in a data package
([CT-12](../metadata/component-types.md#ct-12)). The data packages library reads, writes and checks data packages, so a
mistake shows in the build, not halfway through an import.

## Example

In the [support desk](../purpose.md#example), the default checklists are records of the entity `sd_checklist`, shipped
in a data package with five records that have fixed ids. A developer renames the attribute `sd_order` to `sd_sequence`
in the solution. The check against the effective metadata then reports TXM028, an error: the data package still declares
`sd_order`, which `sd_checklist` no longer has.

## How it works

### Reading and writing

The library reads a data package into C# classes and writes it back. The caller passes the files. Some XML attributes
that the library has no property for are read by the [TALXIS importer](../../platform/glossary.md#talxis-importer), such
as `guidswap`.

The library can make the schema entry of an entity from the effective metadata. Several data packages can be merged into
one, such as the data of several solutions for one deployment. A merge compares entity, field and relationship
declarations, field values, `newId` and associations.

### Checking

Checks of the schema and the data on their own have the codes TXM006 to TXM026. The data, `data.xml`, is checked against
the schema, `data_schema.xml`, after the schema has been checked on its own. Checks against the
[effective metadata](../layering/effective-metadata.md) of the workspace the data package goes into have TXM027 to
TXM036.

The checks against the effective metadata handle these situations:

| Situation | How the checks treat it |
|---|---|
| The workspace doesn't cover an entity | A finding that may only mean the metadata lacks it is a warning of incomplete [coverage](../loading-and-saving/workspace.md#coverage). It is an error only where coverage is complete, as with a live environment |
| A solution includes an entity without all its attributes: a partial entity | The attributes the metadata lacks are reported once for the entity, leaving out its primary key and the system attributes every entity has |
| System entities that every export points to, such as `systemuser`, `team` and `businessunit` | They come from Dataverse's [metadata-only solution nupkgs](../loading-and-saving/solution-nupkgs.md), like any other entity |
| Data the schema doesn't declare | Reported once as dropped (TXM012), and not checked further, since the import skips it (CM07) |
| The FetchXML filter of a schema entity | The [query library's](query.md) checks, with its codes, as warnings |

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

- <a id="dpk-1"></a>DPK-1 DO report what the Configuration Migration tool's import of a data package would reject, drop
  or change, and nothing else. A finding the import would never hit is noise
- <a id="dpk-2"></a>DPK-2 DO NOT search for data packages or connect to an environment in the library
- <a id="dpk-3"></a>DPK-3 DO write back only what changed in a data package, and keep the rest of its files byte for
  byte
- <a id="dpk-4"></a>DPK-4 DO write back the XML attributes that the library has no property for, also into a merged or a
  new data package. Other importers read them
- <a id="dpk-5"></a>DPK-5 DO keep the fields an entity's schema entry already declares when the entry is made again from
  the metadata. Hand edits would otherwise be lost at every refresh
- <a id="dpk-6"></a>DPK-6 DO leave out each attribute the tool can't migrate, such as a bigint attribute, when making a
  schema from the metadata, and say why. The import would fail on it (CM06)
- <a id="dpk-7"></a>DPK-7 DO let the first data package win in a merge, and report every difference that the import
  would notice. A difference reported nowhere shows up only as a changed record after the import
- <a id="dpk-8"></a>DPK-8 DO give every record a fixed id, set both on the record and in its primary key field. With a
  new id on every build, the import creates the records again instead of updating them (CM02, CM05)
- <a id="dpk-9"></a>DPK-9 DO NOT check an attribute that Dataverse derives from another one, whose `AttributeOf` is set.
  Solutions leave such attributes out (CM10), so every lookup would raise a false finding
- <a id="dpk-10"></a>DPK-10 DO NOT check the values of an entity marked `renderliquid="true"`. They may be Liquid
  templates, which the TALXIS importer renders only at import
- <a id="dpk-11"></a>DPK-11 DO report a finding on a schema's FetchXML filter as a warning. The tool reads the filter
  only when it exports (CM03, CM04)
- <a id="dpk-12"></a>DPK-12 DO order the entities of a data package that the library writes so that each comes after the
  entities it looks up. Fewer records then wait for a later pass of the import (CM12)

## How Dataverse does it

| Id | Behavior | [Evidence](../principles.md#evidence) |
|---|---|---|
| CM01 | `pac data` exports and imports data packages, and Package Deployer imports them together with solution zips | Documentation: [pac data](https://learn.microsoft.com/power-platform/developer/cli/reference/data), [Configuration Migration tool](https://learn.microsoft.com/power-platform/admin/manage-configuration-data) |
| CM02 | The import first looks for a record with the id from `data.xml`, and updates it. Without one, it matches on the compare fields that the schema names, or on the primary name field when the schema names none. A match is updated; otherwise the record is created | Documentation for compare fields and the primary name field: [Configuration Migration tool](https://learn.microsoft.com/power-platform/admin/manage-configuration-data); that the id comes first is observed |
| CM03 | A schema entity can carry a FetchXML filter, which selects the records an export takes | Documentation: [filter records](https://learn.microsoft.com/dynamics365/customer-service/administer/use-fetchxml-filter-records) |
| CM04 | The import doesn't read the filter | Observed |
| CM05 | A created record keeps the id from `data.xml`, so a second import of the same data updates it | Observed |
| CM06 | The tool can't migrate bigint attributes, and declares file attributes as `filedata` | Assumed |
| CM07 | The import skips data that the schema doesn't declare | Assumed |
| CM08 | The tool compares the name of the intersect entity in a many-to-many entry exactly, letter case included | Observed |
| CM09 | The tool exports virtual, managed property and calendar rules attributes as `unknown` | Assumed |
| CM10 | Dataverse adds attributes that extend another one, such as a lookup's `…name` and `…yominame` and a rollup's `…_date` and `…_state`. Their `AttributeOf` names the attribute they extend. Solutions don't contain them, nor a lookup's `…type` | Documentation: [AttributeOf](https://learn.microsoft.com/dotnet/api/microsoft.xrm.sdk.metadata.attributemetadata.attributeof), [rollup attributes](https://learn.microsoft.com/power-apps/developer/data-platform/specialized-columns#rollup-columns). That solutions leave them out is assumed |
| CM11 | The import refuses the whole data package when the target lacks an entity or a field that the schema declares | Observed |
| CM12 | The import never imports `role` records, and needs a user map for `systemuser` records. It imports the entities in a fixed order, then retries the records whose lookups did not resolve in the first pass, then associates many-to-many records. It sets `statecode` and `statuscode` apart from create and update | Documentation that the import runs in passes: [import configuration data](https://learn.microsoft.com/power-platform/admin/import-configuration-data); the rest is observed |
| CM13 | A schema can tell the import not to update existing records, to disable plug-ins during the import, and to move date and time values forward for demo data | Documentation: [create a schema](https://learn.microsoft.com/power-platform/admin/create-schema-export-configuration-data), [date settings for demo data](https://learn.microsoft.com/power-platform/admin/configure-date-settings-for-demo-data), [do not update existing records](https://learn.microsoft.com/dynamics365/customer-service/administer/migrate-record-routing-config-using-solutions#migrate-configuration-for-record-queues) |

## Acceptance

- A solution includes `sd_ticket` without all its attributes. A data package then gets no error for an attribute of
  `sd_ticket` that the workspace doesn't cover
- The order in which the solutions of a workspace are loaded doesn't change any finding
- Each finding matches a value that a recorded import into Dataverse rejected, dropped or changed. The recording shows
  none that the checks missed

## Related

- [Component types](../metadata/component-types.md): what is records of an entity rather than a component type
- [Workspace](../loading-and-saving/workspace.md): coverage and metadata-only solution nupkgs
- [Effective metadata](../layering/effective-metadata.md): the metadata the checks read
- [Query library](query.md): the checks of FetchXML filters
- [Validation rules](../checking/validation-rules.md): how the checks run in workspace validation
