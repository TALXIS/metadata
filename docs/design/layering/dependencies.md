# Dependencies

A [dependency](../../platform/glossary.md#solutions-and-metadata) is one component instance's need for another, whatever
their component types. A form needs the attributes it shows, and a child record of a
[configured component type](../../platform/glossary.md#configured-component-type) needs its parent. The kernel derives
dependencies from the references in the metadata. The dependencies show what a solution lacks, what may be removed and
what a change affects.

## Example

In the [support desk](../purpose.md#example), the component instances of `SupportDesk` need each other:

| Component instance | Needs |
|---|---|
| The main form of tickets | The entity `sd_ticket`, and the attribute `sd_priority` that it shows |
| The attribute `sd_priority` | The global option set `sd_prioritylevel` |
| The view "Active tickets" | The attribute `sd_priority`, which it filters by |
| The app module "Support desk" | The main form of tickets and the view "Active tickets" |
| A step of the [escalation plan](../metadata/configured-component-types.md#example), a component instance of a configured component type | The escalation plan, its parent in a parent-child relationship |

Deleting `sd_priority` is refused while the form and the view use it. A second solution that adds the form but doesn't
reference `SupportDesk` gets an error for `sd_priority`. Renaming `sd_priority` also renames it in an acceptance test
that names it.

## How it works

### Two graphs

Solutions declare references to the solutions they build on, and component instances depend on each other. The
references say which solutions are available. The dependencies between component instances say what is used.

### Between component instances

A component instance depends on another when it refers to it. References are members of component instances, so the
kernel builds the dependency graph from the [effective metadata](effective-metadata.md) and keeps it current with it.
The kinds of dependency follow Dataverse's: internal, published and unpublished (D01). Dataverse computes a dependency
between the top solution layers of the two component instances (D18).

### How the kinds of component types differ

| [Kind](../metadata/component-types.md#kinds-of-component-types) | What makes a dependency |
|---|---|
| [Platform component types](../../platform/glossary.md#platform-component-type) | The references that Dataverse tracks for each component type, such as the attributes a form shows (D07 to D17, D19) |
| [Transitional](../../platform/glossary.md#transitional-component-type) and configured component types | A lookup between two records of solution-aware entities (D20), written as export key values ([F07](../loading-and-saving/formats.md#how-dataverse-does-it)). A child needs its parent ([T12](../metadata/component-types.md#how-dataverse-does-it)). A relationship's configuration can make a dependency soft (D23) |

### Between solutions

A solution depends on another when one of its component instances needs a component instance that the other solution
provides. The kernel derives these dependencies between solutions. It compares them with what the solution declares: the
references of its solution project, and the missing dependencies in its manifest.

### References from outside a solution

Documents outside a solution refer to component instances too. An acceptance test names an app module, a tab or an
attribute. A script or a plug-in names an entity and its attributes. A description of a business process names the
component instances that carry it out.

Code outside the kernel finds each such reference in its document. It hands the kernel the document, the position and
the identity of the component instance, and the kernel resolves the reference against the effective metadata.

### Uses of the graph

| Use | What the graph answers |
|---|---|
| Missing dependencies | A reference that resolves to nothing, or to a solution that isn't referenced |
| Order | A solution can't be installed before what it needs |
| Removal | A component instance or a solution can't be removed while something depends on it |
| Impact | Everything that uses a component instance, across solutions, before it changes |
| Invalidation | What must be checked again after a change |
| Rename | Every reference that changes with the name of a component instance |

## Rules

- <a id="dp-1"></a>DP-1 DO build the dependency graph from the references in the metadata, never by searching text. A
  text search finds names in labels and comments, and misses references by GUID
- <a id="dp-2"></a>DP-2 DO report as an error a component instance that needs a component instance from a solution that
  its solution doesn't reference (D04)
- <a id="dp-3"></a>DP-3 DO report a cycle of references between solutions as an error
- <a id="dp-4"></a>DP-4 DO write the missing dependencies of a solution's manifest from the dependency graph (D03),
  leaving out the solution that defines a configured component type (D22)
- <a id="dp-5"></a>DP-5 DO refuse to remove a component instance or uninstall a solution while something outside it
  depends on it (D02)
- <a id="dp-6"></a>DP-6 DO report a reference from outside a solution that resolves to nothing as a diagnostic at its
  position in its document
- <a id="dp-7"></a>DP-7 DO include references from outside a solution in impact analysis and in renames
- <a id="dp-8"></a>DP-8 DO NOT make the kernel read the format of a document outside a solution. Each format would add a
  parser to the kernel
- <a id="dp-9"></a>DP-9 DO report a reference that resolves to nothing as an error, and one that the loaded metadata
  can't decide as incomplete coverage ([workspace](../loading-and-saving/workspace.md))
- <a id="dp-10"></a>DP-10 DO let a soft dependency block a real delete of the required component instance, never a soft
  delete (D23)

## How Dataverse does it

| Id | Behavior | [Evidence](../principles.md#evidence) |
|---|---|---|
| D01 | Dataverse tracks dependencies between component instances, of three kinds: internal, published and unpublished | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components) |
| D02 | A component instance can't be deleted while another depends on it | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components) |
| D03 | Export warns about component instances that a solution needs and doesn't contain. Its manifest lists each in `MissingDependencies`, with the required and the dependent component instance | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components), [missing dependencies](https://learn.microsoft.com/troubleshoot/power-platform/dataverse/working-with-solutions/missing-dependency-on-solution-import) |
| D04 | An import fails when a required component instance is neither in the solution nor in the target environment | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components) |
| D05 | A managed component instance depends only on managed component instances | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components) |
| D06 | A patch depends on its parent solution | Documentation: [patches](https://learn.microsoft.com/power-platform/alm/create-patches-simplify-solution-updates) |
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
| D18 | Dataverse computes dependencies only between the top solution layers of the required and the dependent component instance. Removing a dependency can therefore take changes to several solutions, from the top down | Documentation: [removing dependencies](https://learn.microsoft.com/power-platform/alm/removing-dependencies#layers-and-dependencies) |
| D19 | Links between web resources are not tracked as dependencies. A dashboard has no internal dependency, and an entity form has one on its entity | Documentation: [dependency tracking](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components) |
| D20 | A lookup from one record of a solution-aware entity to another is a dependency between the two component instances. The referenced one can't be deleted while the lookup holds | Observed |
| D21 | Adding a component instance to a solution with its required component instances ([AddSolutionComponentRequest](https://learn.microsoft.com/dotnet/api/microsoft.crm.sdk.messages.addsolutioncomponentrequest)) adds those that are unmanaged, and cascades through them. A managed required component instance becomes a missing dependency | Observed |
| D22 | A solution that holds component instances of a configured component type doesn't list the solution that defines the component type among its missing dependencies. That solution must be installed first | Observed |
| D23 | A relationship between two solution-aware entities can make the dependency of either side soft, through `primaryentitydependencytype` and `secondaryentitydependencytype` of its `solutioncomponentrelationshipconfiguration`. A soft dependency doesn't block a soft delete of the required component instance ([L26](solution-layers.md#how-dataverse-does-it)), only a real delete. Without that record, a parent-child relationship gives a soft dependency where the parent's component type enables soft delete, and every other relationship a hard one | Documentation for the setting: [solutioncomponentrelationshipconfiguration](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponentrelationshipconfiguration#writable-columns-attributes); the rest is observed |

## Acceptance

- A solution that adds a form to the system entity account, with a lookup to another vendor's entity, validates with
  every reference resolved. The dependency graph has an edge for each reference

## Related

- [Workspace](../loading-and-saving/workspace.md): the solutions a workspace loads, and coverage
- [Solution operations](../changing/solution-operations.md): import, upgrade and uninstall, which dependencies can
  refuse
- [Effective metadata](effective-metadata.md): the source of the dependency graph
- [Metadata versions](metadata-versions.md): which dependencies a change recomputes
- [Code generation](../serving/code-generation.md): code that refers to component instances
