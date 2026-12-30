# App modules

A solution that changes an app module over a [managed layer](../../platform/glossary.md#layers) carries only its
difference, which adds component instances to the app module or removes them. This topic covers what the difference
holds, and how the [solution layers](../../platform/glossary.md#layers) of an app module merge.

## How it works

An app module lists the component instances it includes, its sitemap among them
([D17](tracked-dependencies.md#how-dataverse-does-it)). Its solution layers merge by that list, not node by node: each
managed layer adds to the list beneath (R08). An export over a managed layer writes only what the unmanaged layer adds
to the list or removes from it, with marks (R13, R14). The sitemap of an app module is a component instance of its own,
exported over a managed layer as a sitemap difference ([M37](sitemap-differences.md#how-dataverse-does-it)).

## Rules

- <a id="apm-1"></a>APM-1 DO merge the solution layers of an app module by the component instances that each lists (R08)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| R08 | An app module merges by the component instances it lists. A managed layer adds the component instances it lists to those of the solution layer beneath. A component instance that the solution layer beneath lists and the incoming solution lacks stays in an update, and an upgrade removes it. After a managed import, the unmanaged changes to the list are applied again on top. An unmanaged import of a difference over a managed app module merges it on top, and once the app module is published it lists the component instances of both. The import that creates an app module needs the whole app module | Observed; the unmanaged import of a difference: recording of 9.2.26112, 2026-12 |
| R13 | An export of an app module with a managed layer beneath writes the same difference as managed and as unmanaged. Its XML attributes and names are written whole. Of its list, only the component instances that the unmanaged layer adds or removes are written, marked `solutionaction` `Added` or `Removed`. Security roles and settings that didn't change are left out. Without a managed layer beneath, the app module is written whole | Observed: recording of 9.2.26112, 2026-12 |
| R14 | Whether an export writes an entity added to an app module over a managed layer; a recording left it out | Open: a recording decides |

## Acceptance

- An update of an app module keeps a component instance that the new solution version no longer lists. An upgrade
  removes it
- App modules resolve as fixtures recorded from an environment say they do

## Related

- [Sitemap differences](sitemap-differences.md): what an export of an app module's sitemap holds
- [Form differences in a workspace](form-differences-in-a-workspace.md#when-a-difference-is-computed-or-read): the
  `_managed` file that an app module is read from too
- [Merging](../layering/merging.md): which component types merge their solution layers, and how
- [Tracked dependencies](tracked-dependencies.md): what an app module depends on
- [Solution operations](../changing/solution-operations.md): update and upgrade
