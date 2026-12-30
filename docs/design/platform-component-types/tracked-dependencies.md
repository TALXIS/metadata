# Tracked dependencies

Dataverse's server code tracks the [dependencies](../../platform/glossary.md#solutions-and-metadata) of each
[platform component type](../../platform/glossary.md#platform-component-type) from references fixed for that
component type, such as the attributes a form shows. The kernel derives the same dependencies from the same references.
What holds for every component type is in [dependency graph](../dependencies/dependency-graph.md), and what dependencies
prevent in [dependencies between solutions](../dependencies/dependencies-between-solutions.md).

## Example

In the [support desk](../purpose.md#example), the main form of tickets runs the script library `sd_/scripts/ticket.js`,
which loads `sd_/scripts/common.js`. Dataverse tracks these dependencies of the form (D07):

| The main form of tickets needs | Because |
|---|---|
| The entity `sd_ticket` | It is a form of that entity |
| The attribute `sd_priority` | A cell of the form shows it |
| The web resource `sd_/scripts/ticket.js` | It is a script library of the form |

Dataverse tracks no dependency of `ticket.js` on `common.js` (D19). A solution that leaves out `common.js` lists no
missing dependency for it.

## How it works

References are members of component instances
([dependencies](../dependencies/dependency-graph.md#between-component-instances)). The
[component type definition](../metadata/component-types.md#what-a-component-type-definition-says) of a component type
says which of its properties point at other component instances. For a platform component type, the rows below decide
which ones do. For a transitional or configured component type, a lookup between two records does
([kinds](../dependencies/dependency-graph.md#how-the-kinds-of-component-types-differ)).

## Rules

- <a id="td-1"></a>TD-1 DO derive the dependencies of a platform component type only from the references that Dataverse
  tracks for it (D07 to D17, D19)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| D07 | A form depends on its entity and on the attributes it shows. It also depends on the relationships of its lookups, the views of its subgrids and charts, its script libraries and its security roles | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components#dashboard-or-entity-form-systemform) |
| D08 | An attribute that uses a global option set depends on the option set | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components#option-set-optionset) |
| D09 | A ribbon and a sitemap depend on the web resources they name through `$webresource:` | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components) |
| D10 | A process depends on its entity and on every component instance it references | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components#process-workflow) |
| D11 | A view depends on its entity | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components#dashboard-or-entity-form-systemform) |
| D12 | A view depends on the attributes it shows and filters by | Documentation: [remove dependencies between columns and views](https://learn.microsoft.com/power-platform/alm/remove-field-view) |
| D13 | A relationship depends on both its entities: deleting an entity deletes its relationships | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components#entity-entity) |
| D14 | A subarea of a sitemap depends on the entity it opens | Assumed |
| D15 | Registering a plug-in for an event of an entity creates a published dependency on the entity | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components#plug-in-assembly-pluginassembly) |
| D16 | A plug-in step depends on its message and on its `plugintype`, which depends on its plug-in assembly | Assumed |
| D17 | An app module depends on the component instances it includes, its sitemap among them | Documentation: [removing dependencies](https://learn.microsoft.com/power-platform/alm/removing-dependencies), [remove dependencies between tables and app modules](https://learn.microsoft.com/power-platform/alm/remove-table-app) |
| D19 | Links between web resources are not tracked as dependencies. A dashboard has no internal dependency, and an entity form has one on its entity | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components) |

## Acceptance

- A solution adds a form to the system entity account, with a lookup to another vendor's entity. The dependency graph
  has an edge for each reference of the form that D07 lists

## Related

- [Dependency graph](../dependencies/dependency-graph.md): the dependencies of every component type, and what the graph
  is used for
- [Dependencies between solutions](../dependencies/dependencies-between-solutions.md): missing dependencies and refused
  removals
- [Component types](../metadata/component-types.md): the component type definition that names a component type's
  references
- [App modules](app-modules.md): the list of component instances of an app module
