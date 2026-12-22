# Data packages library

A [data package](../../platform/glossary.md#code-structure) is the pair of files that Dataverse's Configuration
Migration tool imports and exports. `data_schema.xml` declares the entities, their attributes and how a record is
matched. `data.xml` holds the records. Records that every environment needs move with a deployment in a data package
([ACT-2](../metadata/adding-a-component-type.md#act-2)). The data packages library reads, writes and checks
data packages, so a mistake shows in the build, not halfway through an import.

## How it works

The library reads a data package into C# classes and writes it back. The caller passes the files. Some XML attributes
that the library has no property for are read by the [TALXIS importer](../../platform/glossary.md#talxis-importer), such
as `guidswap`.

The library can make the schema entry of an entity from the effective metadata. Several data packages can be merged into
one, such as the data of several solutions for one deployment. A merge compares entity, field and relationship
declarations, field values, `newId` and associations.

## Rules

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
- <a id="dpk-12"></a>DPK-12 DO order the entities of a data package that the library writes so that each comes after the
  entities it looks up. Fewer records then wait for a later pass of the import (CM12)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| CM01 | `pac data` exports and imports data packages, and Package Deployer imports them together with solution zips | Documentation: [pac data](https://learn.microsoft.com/power-platform/developer/cli/reference/data), [Configuration Migration tool](https://learn.microsoft.com/power-platform/admin/manage-configuration-data) |
| CM02 | The import first looks for a record with the id from `data.xml`, and updates it. Without one, it matches on the compare fields that the schema names, or on the primary name field when the schema names none. A match is updated; otherwise the record is created | Documentation for compare fields and the primary name field: [Configuration Migration tool](https://learn.microsoft.com/power-platform/admin/manage-configuration-data); that the id comes first is observed |
| CM05 | A created record keeps the id from `data.xml`, so a second import of the same data updates it | Observed |
| CM06 | The tool can't migrate bigint attributes, and declares file attributes as `filedata` | Assumed |
| CM12 | The import never imports `role` records, and needs a user map for `systemuser` records. It imports the entities in a fixed order, then retries the records whose lookups did not resolve in the first pass, then associates many-to-many records. It sets `statecode` and `statuscode` apart from create and update | Documentation that the import runs in passes: [import configuration data](https://learn.microsoft.com/power-platform/admin/import-configuration-data); the rest is observed |
| CM13 | A schema can tell the import not to update existing records, to disable plug-ins during the import, and to move date and time values forward for demo data | Documentation: [create a schema](https://learn.microsoft.com/power-platform/admin/create-schema-export-configuration-data), [date settings for demo data](https://learn.microsoft.com/power-platform/admin/configure-date-settings-for-demo-data), [do not update existing records](https://learn.microsoft.com/dynamics365/customer-service/administer/migrate-record-routing-config-using-solutions#migrate-configuration-for-record-queues) |

## Related

- [Data package checks](data-package-checks.md#data-package-checks): what the library checks, and the code of each check
- [Adding a component type](../metadata/adding-a-component-type.md): what is records of an entity rather than a
  component type
- [Effective metadata](../layering/effective-metadata.md): the metadata a schema is made from
- [Query library](query-library.md): reads the FetchXML filters of a schema
- [Nupkgs](../structure/nupkgs.md#libraries-beside-the-tiers): libraries beside the tiers
