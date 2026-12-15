# Solution layers

A [solution layer](../../platform/glossary.md#layers) is what one solution says about one
[component instance](../../platform/glossary.md#solutions-and-metadata). Several solutions can change the same entity,
form or view. Dataverse stacks their solution layers, one stack for each component instance, and [merging](merging.md)
turns each stack into what users see. The kernel stacks solution layers exactly as Dataverse does, so that a workspace
shows what an environment would show.

## Example

A team builds a support desk in two solutions. `SupportDesk` creates the entity `sd_ticket` and its attribute
`sd_priority`. `SupportDeskSla`, installed later, changes that attribute. In another team's development environment both
are installed as managed, and a developer there changes `sd_priority` directly. The attribute then has this stack:

| Position | Solution layer | Requirement level of `sd_priority` |
|---|---|---|
| Top | The unmanaged layer, which Dataverse shows as Active | `ApplicationRequired` |
| Middle | The managed layer of `SupportDeskSla` | `Recommended` |
| Bottom | The managed layer of `SupportDesk` | `None` |

The attribute is required, because the top solution layer wins for attributes. Removing the unmanaged layer, with
Dataverse's command Remove active customizations, makes it recommended. Uninstalling `SupportDeskSla` then makes it
optional. The entity `sd_ticket` has a stack of its own, which holds only the managed layer of `SupportDesk`.

## How it works

### Kinds of solution layer, and whose they are

Dataverse names a solution layer by how it was imported: managed or unmanaged. The kernel also names it by whose it is,
seen from the [environment owner](../../platform/glossary.md#environments). The
[glossary](../../platform/glossary.md#layers) defines both sets of names.

| Position | Dataverse's kind | Whose it can be |
|---|---|---|
| Top | The unmanaged layer: one for all unmanaged solutions and direct changes. Dataverse shows it as Active | A customer layer, where a workload is developed |
| Middle | One managed layer for each managed solution, a later one above an earlier one | A vendor layer, from Microsoft or an independent software vendor, or a customer layer, where a workload is installed |
| Bottom | The system layer: what Dataverse itself defines | The runtime's own |

User layers sit above the unmanaged layer. A user or a team owns each of them, and they are data, not solutions
([user layers](user-layers.md)).

### The order of solution layers in a workspace

In an environment, the order of managed layers is the history of its imports. A workspace has no history, so the kernel
derives the order from what decides it in an environment:

| Input | Effect on the order |
|---|---|
| Dependencies | A solution sits above the solutions it depends on |
| A [PD package](../../platform/glossary.md#code-structure) | Its solutions stack in the order it installs them |
| An environment read as a [metadata source](../../platform/glossary.md#solutions-and-metadata) | The order it recorded |

Dataverse has more inputs than import order. A patch stays with its parent solution, a pending upgrade sits above its
base solution, and an import can ask for a place with `LayerDesiredOrder`. An order that an environment recorded already
includes them.

### As developed and as installed

A solution is unmanaged where it is developed and managed where it is installed. The kernel computes both projections
from the same contributions: what the solution's files say about each component instance.

| Projection | Solution layers |
|---|---|
| As developed | Reference solutions, which the workspace depends on but does not build, are managed layers. The solutions being built share the unmanaged layer, and each solution project keeps its own copy of its component instances |
| As installed | Every solution is a managed layer, in import order |

An environment holds one copy of each component instance in its unmanaged layer. So two solution projects whose copies
of one component instance disagree get a [diagnostic](../../platform/glossary.md#solutions-and-metadata).

### One stack for each component instance

Dataverse keeps the solution layers of each component instance apart: those of an entity, and those of each of its
parts. The parts of an entity are its attributes, relationships, alternate keys, forms and views. A solution can include
an entity with only some of its attributes, or with none. The kernel therefore assembles the effective entity from
several stacks. Its own properties come from the entity's stack, and each part comes from the part's own stack.

### What a solution layer holds

Each solution layer holds all properties of its component instance and marks the ones its solution changed, as
Dataverse's view of solution layers shows them. The marks let the [effective metadata](effective-metadata.md) explain
which solution set a value.

## Rules

- <a id="sl-1"></a>SL-1 DO keep one stack of solution layers for each component instance, and assemble an entity from
  its own stack and the stacks of its parts. Otherwise a solution that includes only some attributes of an entity
  removes the others
- <a id="sl-2"></a>SL-2 DO put every solution being built into one shared unmanaged layer, and report copies of one
  component instance that disagree. An environment holds only one copy, so whichever solution was imported last would
  silently decide
- <a id="sl-3"></a>SL-3 DO derive the order of solution layers from dependencies, from the order a PD package states and
  from the order an environment recorded. Any other order gives effective metadata that no environment shows
- <a id="sl-4"></a>SL-4 DO report two solutions whose order nothing fixes when the effective metadata depends on that
  order, and pick no order. A guessed order is a precedence rule that Dataverse doesn't have
- <a id="sl-5"></a>SL-5 DO NOT let a consumer choose the solutions of a workspace or their order. A test may state them.
  Two consumers that chose differently would see different effective metadata for the same workspace
- <a id="sl-6"></a>SL-6 DO stack a patch with its parent solution, and a pending upgrade above its base solution and its
  patches. Stacking by import order alone puts a late patch above solutions installed after its parent
- <a id="sl-7"></a>SL-7 DO keep a solution's managed layer in its place when an update replaces the solution. Moving it
  to the top would let it win over solutions installed after it
- <a id="sl-8"></a>SL-8 DO compute the as-developed and the as-installed projections of a solution from the same
  contributions. Two sources drift apart, and the installed solution would then differ from the one developers tested
- <a id="sl-9"></a>SL-9 DO mark in each solution layer which properties its solution changed, beside all properties.
  Without the marks nobody can tell which solution set a value

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| L01 | A component instance has a stack of solution layers: the system layer at the bottom, managed layers above it, one unmanaged layer on top | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm) |
| L02 | A managed solution installed later sits above those installed before | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm) |
| L03 | A patch sits on the solution layer of its parent solution, below solutions installed after the parent | Documentation: [layering within a managed solution](https://learn.microsoft.com/power-platform/alm/solution-layers-alm#layering-within-a-managed-solution), [patches](https://learn.microsoft.com/power-platform/alm/create-patches-simplify-solution-updates) |
| L04 | A pending upgrade, the solution with the suffix `_Upgrade`, sits above its base solution and its patches | Documentation: [layering within a managed solution](https://learn.microsoft.com/power-platform/alm/solution-layers-alm#layering-within-a-managed-solution) |
| L05 | An update keeps the managed layer of the solution in its place | Assumed |
| L06 | An import can ask for the place of its managed layer with `LayerDesiredOrder`. Learn marks it for internal use, and only allow-listed solutions and publishers may use it | Documentation: [LayerDesiredOrder](https://learn.microsoft.com/dotnet/api/microsoft.crm.sdk.messages.importsolutionrequest.layerdesiredorder), [error codes](https://learn.microsoft.com/power-apps/developer/data-platform/reference/web-service-error-codes) |
| L07 | Whether the publisher of a solution affects the place of its managed layer | Open: not documented, and no recording |
| L09 | All unmanaged solutions and direct changes share one unmanaged layer | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm) |
| L10 | Each component instance has its own solution layers: the attributes, forms, views and relationships of an entity have stacks of their own | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm) |
| L12 | Dataverse's view of a solution layer shows the properties its solution changed, apart from all properties | Documentation: [view the solution layers](https://learn.microsoft.com/power-apps/maker/data-platform/solution-layers#view-the-solution-layers-for-a-component) |
| L14 | Dataverse's UI shows the unmanaged layer as Active, on top of the managed layers. The Active solution holds the unmanaged changes of an environment | Documentation: [view the solution layers](https://learn.microsoft.com/power-apps/maker/data-platform/solution-layers#view-the-solution-layers-for-a-component), [missing dependencies](https://learn.microsoft.com/troubleshoot/power-platform/dataverse/working-with-solutions/missing-dependency-on-solution-import) |
| L15 | Dependencies between managed solutions, as well as import order, influence the order of their managed layers | Documentation: [implementation guide](https://learn.microsoft.com/dynamics365/guidance/implementation-guide/application-lifecycle-management-product#customer-engagement-apps) |
| L16 | Every solution-aware entity has the attributes `solutionid` and `overwritetime`, beside `componentstate` ([L13](../changing/solution-operations.md#how-dataverse-does-it)). Learn marks all three for internal use | Documentation: [savedquery](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/savedquery#read-only-columns-attributes) |
| L17 | A component instance has one record for each of its solution layers, told apart by `solutionid`. The record in effect is the top one whose `componentstate` is not deleted | Assumed |

## Acceptance

- The effective entity has the attributes of every solution that adds one, even when a solution above it includes the
  entity without them
- Two solution projects that hold different copies of one form get a diagnostic that names both
- A workspace whose effective metadata depends on the order of two unordered solutions gets a diagnostic that names both
  solutions
- For the recorded fixtures, each component instance has the stack, in the order, that `msdyn_componentlayer` reports in
  the environment

## Related

- [Merging](merging.md): how a stack becomes one component instance
- [Form and sitemap differences](form-and-sitemap-differences.md): how a managed layer stores its changes to a form
- [User layers](user-layers.md): what users and teams change for themselves, above the solution layers
- [Effective metadata](effective-metadata.md): the result of resolving every stack
- [Solution operations](../changing/solution-operations.md): how import, update, upgrade and uninstall change the stacks
- [Workspace](../loading-and-saving/workspace.md): solutions being built and reference solutions
