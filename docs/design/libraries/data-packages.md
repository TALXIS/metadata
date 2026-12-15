# Data packages library

A [data package](../../platform/glossary.md#code-structure) is the pair of files that Dataverse's Configuration
Migration tool imports and exports. `data_schema.xml` declares the entities, their attributes and how a record is
matched; `data.xml` holds the records. Records that every environment needs move with a deployment in a data package
([CT-11](../metadata/component-types.md#ct-11)). The data packages library reads, writes and checks data packages, so a
mistake shows in the build, not halfway through an import.

## Example

A team builds a support desk. It ships its default checklists as records of the entity `sd_checklist` in a data package,
with five records that have fixed ids. A developer renames the attribute `sd_order` to `sd_sequence` in the solution.
The check against the effective metadata then reports TXM028, an error: the data package still declares `sd_order`,
which `sd_checklist` no longer has.

## How it works

### Reading and writing

The library reads a data package into C# classes and writes it back. The caller passes the files. Writing changes only
what changed and keeps XML attributes that the library has no property for. Some of them are read by the TALXIS
importer, such as `guidswap`. The TALXIS importer imports data packages as the tool does, with a few additions to its
format.

The library can make the schema entry of an entity from the effective metadata. Several data packages can be merged into
one, such as the data of several solutions for one deployment. A merge compares entity, field and relationship
declarations, field values, `newId` and associations.

### Checking

The checks follow what the Configuration Migration tool does on import. Checks of the schema and the data on their own
have the codes TXM006 to TXM026. The data, `data.xml`, is checked against the schema, `data_schema.xml`, after the
schema has been checked on its own. Checks against the [effective metadata](../layering/effective-metadata.md) of the
workspace the data package goes into have TXM027 to TXM036.

The checks against the effective metadata handle these situations:

| Situation | How the checks treat it |
|---|---|
| The workspace doesn't cover an entity | A finding that may only mean the metadata lacks it is a warning of incomplete [coverage](../loading-and-saving/workspace.md#coverage). It is an error only where coverage is complete, as with a live environment |
| A solution includes an entity without all its attributes: a partial entity | The attributes the metadata lacks are reported once for the entity, leaving out its primary key and the system attributes every entity has |
| System entities that every export points to, such as `systemuser`, `team` and `businessunit` | They come from Dataverse's [reference solution nupkgs](../loading-and-saving/solution-nupkgs.md), like any other entity |
| Data the schema doesn't declare | Reported once as dropped (TXM012), and not checked further, since the import skips it (CM07) |
| The FetchXML filter of a schema entity | The [query library's](query.md) checks, with its codes, as warnings |

Each check against the effective metadata has a code of its own:

| Code | Severity | Reports |
|---|---|---|
| TXM027 | Incomplete coverage; an error when the entity accepts no import | A schema entity that the metadata lacks, or one the tool hides because it can't be imported |
| TXM028 | Error; incomplete coverage on a partial entity | A schema field that is not an attribute of its entity |
| TXM029 | Error | A field whose attribute type differs from the tool's for the attribute. On an attribute the tool exports as `unknown`, every attribute type differs (CM09) |
| TXM030 | Error; incomplete coverage when no relationship matches on a partial entity | A many-to-many entry on another entity than the first of its relationship, or not named exactly as its intersect entity, letter case included (CM08) |
| TXM031 | Warning | A `primaryidfield` or `primarynamefield` that names another attribute than the entity's primary ones |
| TXM032 | Warning | A `lookupType` entity that the lookup attribute can't point to |
| TXM033 | Warning | An N:1 entry that the metadata lacks, or has on another entity or with other attributes |
| TXM034 | Warning | An attribute whose values the import drops: valid neither for create nor for update, or computed by Dataverse. Importers set `createdby` and `modifiedby`, so those pass |
| TXM035 | Warning | A value in `data.xml` that is not an option of its option set, state or status attribute |
| TXM036 | Incomplete coverage | A lookup in `data.xml` to an entity that neither the metadata nor the data package holds |

## Rules

- <a id="dpk-1"></a>DPK-1 DO check a data package as the Configuration Migration tool imports it: report what the import
  would reject, drop or change, and nothing else. A finding the import would never hit is noise, and a missed one fails
  the deployment
- <a id="dpk-2"></a>DPK-2 DO NOT search for data packages or connect to an environment in the library. The caller passes
  the files, so the same library serves a build, an editor and the backend
- <a id="dpk-3"></a>DPK-3 DO write back only what changed in a data package, and keep the rest of its files byte for
  byte. A diff then shows only the change
- <a id="dpk-4"></a>DPK-4 DO keep the XML attributes that the library has no property for, and write them back, also in
  a merged or a new data package. Other importers read them, and dropping one silently changes what they import
- <a id="dpk-5"></a>DPK-5 DO keep the fields an entity's schema entry already declares when the entry is made again from
  the metadata. Hand edits would otherwise be lost at every refresh
- <a id="dpk-6"></a>DPK-6 DO leave out of a schema made from the metadata each attribute the tool can't migrate, such as
  a bigint attribute, and say why. The import would fail on it (CM06)
- <a id="dpk-7"></a>DPK-7 DO let the first data package win in a merge, and report every difference that the import
  would notice. A difference reported nowhere shows up only as a changed record after the import
- <a id="dpk-8"></a>DPK-8 DO give every record a fixed id, set both on the record and in its primary key field. The
  import takes the id from that field (CM05), and a new id on every build creates the records again instead of updating
  them
- <a id="dpk-9"></a>DPK-9 DO NOT check an attribute that Dataverse derives from another one, whose `AttributeOf` is set.
  Solutions leave such attributes out (CM10), so every lookup would raise a false finding
- <a id="dpk-10"></a>DPK-10 DO NOT check the values of an entity marked `renderliquid="true"`. They may be Liquid
  templates, which the TALXIS importer renders only at import
- <a id="dpk-11"></a>DPK-11 DO report a finding on a schema's FetchXML filter as a warning. The tool reads the filter
  only when it exports (CM03, CM04), so a mistake there doesn't fail an import

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| CM01 | `pac data` exports and imports data packages, and Package Deployer imports them together with solution zips | Documentation: [pac data](https://learn.microsoft.com/power-platform/developer/cli/reference/data), [Configuration Migration tool](https://learn.microsoft.com/power-platform/admin/manage-configuration-data) |
| CM02 | The schema names, for each entity, the attributes that match an imported record with an existing one. A match is updated; otherwise a record is created | Documentation: [Configuration Migration tool](https://learn.microsoft.com/power-platform/admin/manage-configuration-data) |
| CM03 | A schema entity can carry a FetchXML filter, which selects the records an export takes | Documentation: [filter records](https://learn.microsoft.com/dynamics365/customer-service/administer/use-fetchxml-filter-records) |
| CM04 | The import doesn't read the filter | Assumed |
| CM05 | The import takes a record's id from its primary key field in `data.xml`, and creates a new id when the field is empty | Assumed |
| CM06 | The tool can't migrate bigint attributes, and declares file attributes as `filedata` | Assumed |
| CM07 | The import skips data that the schema doesn't declare | Assumed |
| CM08 | The tool compares the name of the intersect entity in a many-to-many entry exactly, letter case included | Assumed |
| CM09 | The tool exports virtual, managed property and calendar rules attributes as `unknown` | Assumed |
| CM10 | Dataverse adds attributes that extend another one, such as a lookup's `…name` and `…yominame` and a rollup's `…_date` and `…_state`. Their `AttributeOf` names the attribute they extend. Solutions don't contain them, nor a lookup's `…type` | Documentation: [AttributeOf](https://learn.microsoft.com/dotnet/api/microsoft.xrm.sdk.metadata.attributemetadata.attributeof), [rollup attributes](https://learn.microsoft.com/power-apps/developer/data-platform/specialized-columns#rollup-columns). That solutions leave them out is assumed |

## Acceptance

- A data package read and written back with no change has no changed byte
- An XML attribute that the library doesn't know survives a merge and a write
- A solution includes `sd_ticket` without all its attributes. A data package then gets no error for an attribute of
  `sd_ticket` that the workspace doesn't cover
- The order in which the solutions of a workspace are loaded doesn't change any finding
- Each finding matches a value that a recorded import into Dataverse rejected, dropped or changed. The recording shows
  none that the checks missed

## Related

- [Component types](../metadata/component-types.md): what is records of an entity rather than a component type
- [Workspace](../loading-and-saving/workspace.md): coverage and reference solution nupkgs
- [Effective metadata](../layering/effective-metadata.md): the metadata the checks read
- [Query library](query.md): the checks of FetchXML filters
- [Validation rules](../checking/validation-rules.md): how the checks run in workspace validation
