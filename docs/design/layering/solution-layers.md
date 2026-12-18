# Solution layers

A [solution layer](../../platform/glossary.md#layers) is what one solution says about one
[component instance](../../platform/glossary.md#solutions-and-metadata). Several solutions can hold the same
component instance, whatever its component type. Dataverse stacks their solution layers, one stack for each
component instance, and [merging](merging.md) resolves each stack into what users see.

## Example

In the [support desk](../purpose.md#example), `SupportDesk` creates the attribute `sd_priority` and the
[escalation plan](../metadata/configured-component-types.md#example), a component instance of a
[configured component type](../../platform/glossary.md#configured-component-type). `SupportDeskSla`, installed later,
changes both. In another team's development environment both solutions are installed as managed, and a developer there
changes `sd_priority` directly:

| Solution layer, from the top | Requirement level of `sd_priority` | Time to escalate of the escalation plan |
|---|---|---|
| The unmanaged layer, which Dataverse shows as Active | `ApplicationRequired` | Not in this solution layer |
| The managed layer of `SupportDeskSla` | `Recommended` | 4 hours |
| The managed layer of `SupportDesk`, the base | `None` | 8 hours |

In each stack the top solution layer wins: the attribute is required, and the plan escalates after 4 hours. Removing the
unmanaged layer, with Dataverse's command Remove active customizations, makes the attribute recommended. Uninstalling
`SupportDeskSla` then makes it optional, and the plan escalates after 8 hours again.

## How it works

### The stack

| Part of the stack | What it is | Rows |
|---|---|---|
| System layer | The bottom: what the runtime builds in | L01 |
| Managed layers | One for each managed solution that holds the component instance, a later one above an earlier one | L02 |
| Base | The lowest managed layer. The publisher of its solution owns the component instance and its managed properties | L07 |
| Unmanaged layer | One for all unmanaged solutions and direct changes, shown as Active on top | L09, L14, L29 |
| Top | The highest solution layer, in effect as it is where the top solution layer wins ([merging](merging.md)) | L01 |
| [User layers](user-layers.md) | Above the solution layers: data, not solutions | |
| Vendor and customer layers | Names of a solution layer by whose it is, seen from the environment owner ([glossary](../../platform/glossary.md#layers)) | |

A component instance and each of its subcomponents have stacks of their own. An entity has one, and so has each of its
attributes, relationships, alternate keys, forms and views (L10). A solution can include a component instance with only
some of its subcomponents ([O12](../changing/solution-operations.md#how-dataverse-does-it)).

In Dataverse, a component instance has one record for each of its solution layers (L17). Each solution layer marks the
properties its solution changed (L12). An unmanaged change waits in an unpublished record until it is published (L21,
[EM-6](effective-metadata.md#em-6)).

### Removing and deleting

Removing the top solution layer brings the one beneath into effect
([L11](../changing/solution-operations.md#how-dataverse-does-it)). Removing the base deletes the component instance,
unless a managed layer of the same publisher lies above and becomes the base. A managed layer of another publisher
directly above the base blocks the removal (L07).

A deletion is a solution layer too, whose record marks the component instance deleted (L17). A soft delete is such a
deletion in a solution layer above the base, where the component type allows it (L26). A solution layer above it that
holds the component instance again brings it back (L27).

### The order of solution layers in a workspace

In an environment, an import places a new managed layer by the first rule of L18 that applies. A workspace has no such
history, so the kernel derives the order from what decides it in an environment:

| Input | Effect on the order |
|---|---|
| Dependencies | A solution sits above the solutions it depends on (L15) |
| A [PD package](../../platform/glossary.md#code-structure), the one the repository builds included | Its solutions stack in the order of its import configuration, `ImportConfig.xml` (L22) |
| Patches and pending upgrades | A patch stays with its parent solution. A pending upgrade sits above its base solution and its patches (L03, L04) |
| Updates and upgrades | The managed layer of the solution stays where it is (L05) |
| Publisher | Where the environment allows it, a solution sits directly above the top solution layer of its publisher (L18, L19) |
| An environment read as a [metadata source](../../platform/glossary.md#solutions-and-metadata) | The order it recorded, which includes the positions that imports requested with `LayerDesiredOrder` (L06, L20) |

### As developed and as installed

A solution is unmanaged where it is developed and managed where it is installed. Each solution of several has a
development environment of its own, where the solutions beneath it are installed as managed (L23). The kernel computes
both projections:

| Projection | Solution layers |
|---|---|
| As developed, for a [target solution](../../platform/glossary.md#solutions-and-metadata) | The target solution is the unmanaged layer. Every solution beneath it in the order above is a managed layer, a solution being built included. Solutions above it are left out. In the [support desk](../purpose.md#example), for the target `SupportDeskUI`: `SupportDeskData` and `SupportDeskLogic` managed, `SupportDeskUI` unmanaged |
| As installed | Every solution is a managed layer, in import order. A difference stays a difference, as in the managed solution zip that the build packs |

### How the kinds of component types carry the stack

Every [kind of component type](../metadata/component-types.md#kinds-of-component-types) has this stack. Transitional and
configured component types differ in these points:

| Aspect | Transitional and configured component types |
|---|---|
| A solution layer | One whole record of the component type's entity ([T16](../metadata/component-types.md#how-dataverse-does-it)) |
| Children of a parent-child relationship | Each stacks apart and has no base: its parent keeps it ([T17](../metadata/component-types.md#how-dataverse-does-it), L24) |
| Soft delete | Where the [settings](../metadata/configured-component-types.md#the-settings) enable it (L26) |
| An attribute marked not layered | One value that every solution layer shares ([T11](../metadata/component-types.md#how-dataverse-does-it)) |

## Rules

- <a id="sl-1"></a>SL-1 DO keep one stack of solution layers for each component instance. Assemble a component instance
  from its own stack and the stacks of its subcomponents, such as an entity with its attributes or a parent with its
  children
- <a id="sl-2"></a>SL-2 DO make only the target solution the unmanaged layer of the as-developed projection, never
  several solutions being built together. In one unmanaged layer nothing has a managed layer beneath, so every solution
  would hold a merged component instance whole (L09, L29, [R12](merging.md#how-dataverse-does-it),
  [M36](../platform-component-types/form-sitemap-and-app-module-differences.md#how-dataverse-does-it))
- <a id="sl-3"></a>SL-3 DO derive the order of managed layers from the inputs that
  [The order of solution layers in a workspace](#the-order-of-solution-layers-in-a-workspace) lists, and from nothing
  else
- <a id="sl-4"></a>SL-4 DO report two solutions whose order nothing fixes when the effective metadata depends on that
  order, and pick no order. A guessed order is a precedence rule that Dataverse doesn't have
- <a id="sl-5"></a>SL-5 DO NOT let a consumer choose the solutions of a workspace or their order. A test may state them
- <a id="sl-6"></a>SL-6 DO compute the as-developed and the as-installed projections of a solution from the same
  contributions. The installed solution would otherwise differ from the one developers tested
- <a id="sl-7"></a>SL-7 DO mark in each solution layer which properties its solution changed, beside all properties
  (L12). [EM-5](effective-metadata.md#em-5) explains values with these marks
- <a id="sl-8"></a>SL-8 DO hold a deletion as a solution layer that marks the component instance deleted (L17). While
  that solution layer is on top, the effective metadata lacks the component instance
- <a id="sl-9"></a>SL-9 DO decide from the projection whether a solution being built is a managed or an unmanaged layer.
  Never take it from `Managed` in its `Other/Solution.xml`, which is 2 in source files that build both
  ([F31](../loading-and-saving/formats.md#how-dataverse-does-it))
- <a id="sl-10"></a>SL-10 DO soft-delete a component instance only where its component type definition enables soft
  delete and its base belongs to another solution. Delete it for real otherwise (L26)
- <a id="sl-11"></a>SL-11 DO hold an attribute marked not layered once for the component instance, shared by all its
  solution layers. A change to it creates no unmanaged layer
  ([T11](../metadata/component-types.md#how-dataverse-does-it))

## How Dataverse does it

| Id | Behavior | [Evidence](../principles.md#evidence) |
|---|---|---|
| L01 | A component instance has a stack of solution layers: the system layer at the bottom, managed layers above it, one unmanaged layer on top | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm) |
| L02 | A managed solution installed later sits above those installed before | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm) |
| L03 | A patch sits on the solution layer of its parent solution, below solutions installed after the parent | Documentation: [layering within a managed solution](https://learn.microsoft.com/power-platform/alm/solution-layers-alm#layering-within-a-managed-solution), [patches](https://learn.microsoft.com/power-platform/alm/create-patches-simplify-solution-updates) |
| L04 | A pending upgrade, the solution with the suffix `_Upgrade`, sits above its base solution and its patches | Documentation: [layering within a managed solution](https://learn.microsoft.com/power-platform/alm/solution-layers-alm#layering-within-a-managed-solution) |
| L05 | An update or an upgrade of a solution changes its managed layer in place | Observed: [making solution imports fast](https://blog.networg.com/making-solution-imports-fast/) |
| L06 | An import can ask for the place of its managed layer with `LayerDesiredOrder`. Learn marks it for internal use, and only allow-listed solutions and publishers may use it | Documentation: [LayerDesiredOrder](https://learn.microsoft.com/dotnet/api/microsoft.crm.sdk.messages.importsolutionrequest.layerdesiredorder), [error codes](https://learn.microsoft.com/power-apps/developer/data-platform/reference/web-service-error-codes) |
| L07 | The publisher of the solution that holds the lowest managed layer of a component instance, its base, owns the component instance and its managed properties. When that solution is uninstalled and a managed layer of the same publisher lies above, that managed layer becomes the base and the component instance stays. A managed layer of another publisher directly above the base blocks an uninstall or upgrade that would delete the base. A child of a parent-child relationship is the exception (L24) | Documentation: [layering within a managed solution](https://learn.microsoft.com/power-platform/alm/solution-layers-alm#layering-within-a-managed-solution), [removing dependencies](https://learn.microsoft.com/power-platform/alm/removing-dependencies#example-scenarios), [shared component instance with several publishers](https://learn.microsoft.com/troubleshoot/power-platform/dataverse/working-with-solutions/multiple-publisher-shared-component-failure) |
| L09 | All unmanaged solutions and direct changes share one unmanaged layer | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm) |
| L10 | Each component instance has its own solution layers: the attributes, forms, views and relationships of an entity have stacks of their own | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm) |
| L12 | Dataverse's view of a solution layer shows the properties its solution changed, apart from all properties | Documentation: [view the solution layers](https://learn.microsoft.com/power-apps/maker/data-platform/solution-layers#view-the-solution-layers-for-a-component) |
| L14 | Dataverse's UI shows the unmanaged layer as Active, on top of the managed layers. The Active solution holds the unmanaged changes of an environment | Documentation: [view the solution layers](https://learn.microsoft.com/power-apps/maker/data-platform/solution-layers#view-the-solution-layers-for-a-component), [missing dependencies](https://learn.microsoft.com/troubleshoot/power-platform/dataverse/working-with-solutions/missing-dependency-on-solution-import) |
| L15 | Dependencies between managed solutions, as well as import order, influence the order of their managed layers | Documentation: [implementation guide](https://learn.microsoft.com/dynamics365/guidance/implementation-guide/application-lifecycle-management-product#customer-engagement-apps) |
| L16 | Every solution-aware entity has the attributes `solutionid`, `overwritetime`, `componentstate` ([L13](../changing/solution-operations.md#how-dataverse-does-it)), `componentidunique`, `ismanaged` and `supportingsolutionid`. Learn marks `overwritetime`, `componentstate`, `componentidunique` and `supportingsolutionid` for internal use | Documentation: [savedquery](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/savedquery#read-only-columns-attributes) |
| L17 | A component instance has one record for each of its solution layers, told apart by `solutionid` and ordered by `overwritetime`. The record in effect carries a fixed minimum date, and each record beneath carries the time a solution layer above covered it. When the record in effect is marked deleted, the component instance is deleted. The alternate keys of a solution-aware entity include `componentstate` and `overwritetime`, so the records of one component instance repeat its alternate key values | Observed |
| L18 | An import places a new managed layer by the first rule that applies. The solution's own managed layer is changed where it is. A patch or a pending upgrade goes directly above the solution layers of its parent solution. A requested position applies (L06, L20). Where the environment allows it, the managed layer goes directly above the top solution layer of a solution of the same publisher. Otherwise it goes on top of the managed layers, below the unmanaged layer | Observed |
| L19 | A new developer environment doesn't apply the publisher rule of L18: a managed layer of the publisher of the base went on top, above a managed layer of another publisher, not directly above the base | Observed: recording of 9.2.26112, 2026-12 |
| L20 | A requested position asks to go below or above named solutions, or to be the base. It can't name the unmanaged, default or basic solution, nor a solution with a pending upgrade. A request to go below can name only solutions of the same publisher | Observed |
| L21 | An unmanaged change to a publishable component instance is held as an unpublished record above the published one until it is published ([O10](../changing/solution-operations.md#how-dataverse-does-it), L13) | Observed |
| L22 | Package Deployer imports the solutions of a PD package in the order that its `ImportConfig.xml` lists them. `pac package add-solution` sets that place with `--import-order` | Documentation: [ALM with Package Deployer](https://learn.microsoft.com/power-platform/architecture/reference-architectures/implement-alm-approach#workflow), [`pac package add-solution`](https://learn.microsoft.com/power-platform/developer/cli/reference/package#pac-package-add-solution) |
| L23 | With several solutions, each is developed in a development environment of its own. The solutions it builds on are exported as managed and installed there first, and it is the unmanaged solution on top. Test and production import the managed solutions in the same order | Documentation: [organize your solutions](https://learn.microsoft.com/power-platform/alm/organize-solutions#multiple-solutions-with-multiple-dedicated-development-environments) |
| L24 | A child of a parent-child relationship ([T12](../metadata/component-types.md#how-dataverse-does-it)) has no base that owns it: its parent keeps it. While the parent exists, any solution layer of the child can be uninstalled, the lowest included | Observed |
| L25 | Uninstalling the base of a component instance keeps the component instance where a managed layer of the same publisher lies anywhere above. That managed layer becomes the base, beneath the managed layers of other publishers. Where it was the top, an unmanaged layer with its content appears on top, so what is in effect doesn't change. Whether import, export and upgrade decide by the top and the base alone is open | Observed for an uninstall: recording of 9.2.26112, 2026-12, a web resource under three managed layers. Open for import, export and upgrade |
| L26 | Where the `solutioncomponentconfiguration` of a configured component type enables soft delete (`issoftdeleteenabled`), deleting a component instance whose base belongs to another solution marks it deleted in the deleting solution's layer, and the effective metadata lacks it (L17). The delete is real where the base is unmanaged or belongs to the deleting solution. A child of a parent-child relationship is deleted for real when no other solution layer holds it | Documentation for the setting: [solutioncomponentconfiguration](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponentconfiguration#writable-columns-attributes); the rest is observed |
| L27 | A soft-deleted component instance returns when a solution layer above it holds the component instance again. In a solution file, a component instance without a state is published. Undeleting fails when a component instance it needs is gone | Observed |
| L28 | A soft delete doesn't reach the children of a component instance, except for a publishable component type ([O21](../changing/solution-operations.md#how-dataverse-does-it)), whose children are soft-deleted with it but not undeleted with it. Uninstalling the base solution deletes the component instance, even where a solution above soft-deleted it | Observed |
| L29 | Every unmanaged solution that contains a component instance exports the same unmanaged layer of it, with changes made through other unmanaged solutions | Observed: recording of 9.2.26112, 2026-12 |

## Acceptance

- The effective entity has the attributes of every solution that adds one, even when a solution above it includes the
  entity without them
- A patch of `SupportDesk` installed after `SupportDeskSla` sits below `SupportDeskSla` in every stack
- For the target `SupportDeskData`, the main form of tickets is the empty form of `SupportDeskData`. As installed, it is
  that form with the difference of `SupportDeskUI` applied
- Where soft delete is enabled, the escalation plan that `SupportDeskSla` deletes is gone until a solution above holds
  it again. Uninstalling `SupportDesk` deletes it for good (L28)
- For the recorded fixtures, each component instance has the stack, in the order, that `msdyn_componentlayer` reports in
  the environment

## Related

- [Merging](merging.md): how a stack becomes one component instance
- [Form, sitemap and app module differences](../platform-component-types/form-sitemap-and-app-module-differences.md):
  how a managed layer stores its changes to a form or a sitemap
- [User layers](user-layers.md): what users and teams change for themselves, above the solution layers
- [Effective metadata](effective-metadata.md): the result of resolving every stack
- [Solution operations](../changing/solution-operations.md): how import, update, upgrade and uninstall change the stacks
- [Workspace](../loading-and-saving/workspace.md): solutions being built and the solutions a workspace depends on
