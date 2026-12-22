# As developed and as installed

A solution is unmanaged where it is developed and managed where it is installed. A projection says which solution layers
the solutions of a workspace have in one of the two.

## How it works

Each solution of several has a development environment of its own, where the solutions beneath it are installed as
managed (L23). The kernel computes both projections:

| Projection | Solution layers |
|---|---|
| As developed, for a [target solution](../../platform/glossary.md#solutions-and-metadata) | The target solution is the unmanaged layer. Every solution beneath it in the [order of solution layers](solution-layer-order.md#how-it-works) is a managed layer, a solution being built included. Solutions above it are left out. In the [support desk](../purpose.md#example), for the target `SupportDeskUI`: `SupportDeskData` and `SupportDeskLogic` managed, `SupportDeskUI` unmanaged |
| As installed | Every solution is a managed layer, in import order. A difference stays a difference, as in the managed solution zip that the build packs |

## Rules

- <a id="prj-1"></a>PRJ-1 DO make only the target solution the unmanaged layer of the as-developed projection, never
  several solutions being built together. In one unmanaged layer nothing has a managed layer beneath, so every solution
  would hold a merged component instance whole ([L09](solution-layers.md#how-dataverse-does-it),
  [L29](solution-layers.md#how-dataverse-does-it), [R12](merging.md#how-dataverse-does-it),
  [M36](../platform-component-types/form-differences-in-a-workspace.md#how-dataverse-does-it))
- <a id="prj-2"></a>PRJ-2 DO compute the as-developed and the as-installed projections of a solution from the same
  contributions. The installed solution would otherwise differ from the one developers tested
- <a id="prj-3"></a>PRJ-3 DO decide from the projection whether a solution being built is a managed or an
  unmanaged layer. Never take it from `Managed` in its `Other/Solution.xml`, which is 2 in source files that build both
  ([F31](../formats/managed-and-unmanaged-builds.md#how-dataverse-does-it))

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| L23 | With several solutions, each is developed in a development environment of its own. The solutions it builds on are exported as managed and installed there first, and it is the unmanaged solution on top. Test and production import the managed solutions in the same order | Documentation: [organize your solutions](https://learn.microsoft.com/power-platform/alm/organize-solutions#multiple-solutions-with-multiple-dedicated-development-environments) |

## Acceptance

- For the target `SupportDeskData`, the main form of tickets is the empty form of `SupportDeskData`. As installed, it is
  that form with the difference of `SupportDeskUI` applied

## Related

- [Solution layer order](solution-layer-order.md): which solutions lie beneath the target solution
- [The target solution](../changing/target-solution.md): what a workspace edit writes, given the as-developed projection
- [Form differences in a workspace](../platform-component-types/form-differences-in-a-workspace.md): forms held whole or
  as differences
- [Managed and unmanaged builds](../formats/managed-and-unmanaged-builds.md): the solution zips that a build packs
- [Solution layers](solution-layers.md): managed layers and the unmanaged layer
