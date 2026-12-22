# Metadata API

The [metadata API](../../platform/glossary.md#behind-the-apis) is the set of requests about entities, attributes,
relationships and option sets, such as `EntityDefinitions` in Dataverse's Web API. The kernel answers them in an
[API package](../../platform/glossary.md#behind-the-apis) of its own. A program written for Dataverse then reads
metadata from source files, from a live environment or from both, on a server or in a browser.

## Example

In the [support desk](../purpose.md#example), the frontend asks for the options of `sd_priority` as it would ask
Dataverse:

```
GET EntityDefinitions(LogicalName='sd_ticket')/Attributes/Microsoft.Dynamics.CRM.PicklistAttributeMetadata?$select=LogicalName&$expand=OptionSet
```

The metadata API package answers from the source files of the workspace, in Dataverse's shape. Nothing was imported.
When a developer changes the label of an option in a source file, the next answer shows the new label.

## How it works

### What it answers

The metadata API package answers from the [effective metadata](../../platform/glossary.md#solutions-and-metadata).

| Area | Content |
|---|---|
| Metadata entity sets | `EntityDefinitions` with attributes, alternate keys and relationships, `RelationshipDefinitions` and `GlobalOptionSetDefinitions`. Dataverse's property names, the derived metadata classes such as the subclasses of `AttributeMetadata`, and the query options Dataverse accepts on them |
| Metadata changes | `RetrieveMetadataChanges`: a query as an `EntityQueryExpression`, and what changed since a metadata version stamp ([change feed](../versions/change-feed.md)) |
| Component instance records | Records of the entities whose records are component instances, such as `systemform`, `savedquery`, `appmodule`, `sitemap` and `webresource`, with the attributes callers read. The metadata API package projects them, and the data API serves them |

### Queries

The [query library](../libraries/query-library.md) parses a metadata query, OData query options or an
`EntityQueryExpression`. The metadata API package evaluates it over the effective metadata.

### Where it runs

The metadata API package maps a request to an answer and holds no transport. A
[process host](../../platform/glossary.md#user-interface) supplies one: a local environment of the backend, or the
frontend's metadata provider in a browser
([interfaces between repositories](../../platform/interfaces-between-repositories.md#seams)).

## Rules

- <a id="ma-1"></a>MA-1 DO answer in the shapes of Dataverse's Web API: its entity set names, property names, derived
  metadata classes and query options
- <a id="ma-2"></a>MA-2 DO fill in the values Dataverse derives, such as `Targets` of a lookup attribute from its
  relationships (A06). A caller that derives them itself gets them wrong in its own way
- <a id="ma-3"></a>MA-3 DO evaluate metadata queries, both OData query options and `EntityQueryExpression`, in the
  metadata API package. In a browser there is no backend to evaluate them
- <a id="ma-4"></a>MA-4 DO put on every answer the metadata version stamp of the metadata version it comes from. A
  caller that caches metadata needs the stamp to ask what changed since
- <a id="ma-5"></a>MA-5 DO project component instances into records of their entities, with the attributes Dataverse's
  UI reads, such as `layoutjson` of a view (A07)
- <a id="ma-6"></a>MA-6 DO answer each label with its text in every language and with `UserLocalizedLabel` in the
  language of the caller (A09)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| A01 | The Web API serves metadata as the entity sets `EntityDefinitions`, `RelationshipDefinitions` and `GlobalOptionSetDefinitions`. Attributes are reached only through their entity | Documentation: [use the Web API with metadata](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/use-web-api-metadata) |
| A02 | A metadata query takes `$select` on any property and `$filter` on primitive and enumeration properties. It is never paged: the first answer holds every match | Documentation: [query metadata with the Web API](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/query-metadata-web-api) |
| A03 | The properties of a derived attribute type, such as the options of an option set attribute, need a cast to that attribute type. One query casts `Attributes` to one attribute type only | Documentation: [query the schema](https://learn.microsoft.com/power-apps/developer/data-platform/query-schema-definitions#evaluate-other-options-to-retrieve-schema-definitions) |
| A04 | `RetrieveMetadataChanges` takes its query as an `EntityQueryExpression`, an object form of the same query | Documentation: [query the schema](https://learn.microsoft.com/power-apps/developer/data-platform/query-schema-definitions#basic-retrievemetadatachanges-example) |
| A05 | Forms, views, app modules, sitemaps and web resources are records of `systemform`, `savedquery`, `appmodule`, `sitemap` and `webresource`, read through the data API | Documentation: [systemform](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/systemform) and its neighbors in the entity reference |
| A06 | A lookup attribute is created only together with its one-to-many relationships: one for a simple lookup, two for a customer lookup, one for each target of a multi-table lookup. A new relationship that names an existing multi-table lookup adds a target. `Targets` lists the referenced entities of those relationships | Documentation for the creation: [CreateAttributeRequest](https://learn.microsoft.com/dotnet/api/microsoft.xrm.sdk.messages.createattributerequest), [multi-table lookups](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/multitable-lookup). Assumed for `Targets` |
| A07 | Form and view records hold their layout twice: `formxml` and `formjson` of a form, `layoutxml` and `layoutjson` of a view. Dataverse computes a view's `layoutjson` from its `layoutxml`, its `fetchxml` and the entity's metadata, for records of `savedquery` and `userquery` alike. It derives a form's `formjson` from its `formxml`, and its UI reads the JSON | Observed for views. Assumed for forms and for the UI. Learn lists the attributes: [systemform](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/systemform), [savedquery](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/savedquery) |
| A08 | `GlobalOptionSetDefinitions` takes no `$filter`, so a global option set is read by its id or its name. `Attributes` can't be cast to `EnumAttributeMetadata`, while `RelationshipDefinitions` takes a cast to `OneToManyRelationshipMetadata`. A `$filter` reaches one level into a complex value, such as `CanCreateAttributes/Value`, and never into a `Label` | Documentation: [query metadata with the Web API](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/query-metadata-web-api) |
| A09 | A label holds `LocalizedLabels`, a text for each language, and `UserLocalizedLabel`, the text in the caller's language. `LabelLanguages` limits the texts returned to one language | Documentation: [labels](https://learn.microsoft.com/power-apps/developer/data-platform/customize-labels-support-multiple-languages), [limit languages returned](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/query-metadata-web-api#limit-languages-returned) |

## Acceptance

- A local environment answers the metadata API and the data API from the support desk's workspace. The frontend renders
  the app module "Support desk" from them, and no front end parses a solution file
- A changed label of `sd_priority` in a source file shows in the next answer within the budget of
  [performance](../structure/performance.md), without a restart
- In a browser with no backend, the frontend's metadata provider gets the answer to the query in the example

## Related

- [The change feed](../versions/change-feed.md): metadata version stamps, and what changed since one
- [Query library](../libraries/query-library.md): how a query is parsed
- [Supported runtimes](../structure/supported-runtimes.md): the browser build
- [User layers](../layering/user-layers.md#ul-8): why the kernel runs in a browser over Dataverse
- [Workload contract](workload-contract.md): what a caller may do, beyond the metadata
- [Metadata provider](https://github.com/TALXIS/frontend/blob/master/docs/design/data/metadata-provider.md#the-kernel-in-the-browser)
  in the frontend: what calls this API package in a browser
