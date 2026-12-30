# Sitemap differences

A solution that changes a sitemap over a [managed layer](../../platform/glossary.md#layers) carries only its difference,
as for a form. Its nodes carry the same [marks and ordinals](form-differences.md#marks-and-ordinals), and
[match](form-differences.md#matching-nodes) the same way. This topic covers what holds only for sitemaps.

## How it works

Exporting a sitemap, as managed or as unmanaged, writes the difference, as for a form, in the shape of M37 (M28). With
no managed layer beneath, it writes the whole sitemap. Dataverse computes the difference against the
[solution layers](../../platform/glossary.md#layers) beneath, and applies it when it imports the solution.
[Form merging](form-merging.md#how-it-works) says what a changed or an uninstalled solution layer does to the merge. A
[workspace](../../platform/glossary.md#workspace) computes and writes the difference as
[form differences in a workspace](form-differences-in-a-workspace.md) says.

## Rules

- <a id="smd-1"></a>SMD-1 DO put a new visible component element of a sitemap at the bottom of its parent
  component element (M29). A person moves it by editing the sitemap in the unmanaged layer

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| M28 | Sitemap differences hold changed, moved, added and removed component elements | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-navigation-sitemap-customizations) |
| M29 | A new visible component element of a sitemap goes to the bottom of its parent component element | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-navigation-sitemap-customizations) |
| M37 | An export of an app module's sitemap with a managed layer beneath writes a difference, the same as managed and as unmanaged. It holds the area and group on the path to each marked node with their ordinals and without titles, and each added node with its titles. The XML attributes and names of the sitemap itself are always written | Observed: recording of 9.2.26112, 2026-12. The documentation says that an unmanaged export holds every component element of the sitemap in effect: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-navigation-sitemap-customizations) |

## Related

- [Form differences](form-differences.md): marks, ordinals and identity keys, those of a sitemap included
- [Form merging](form-merging.md): how a merge applies a difference
- [App modules](app-modules.md): the component instances that an app module lists, its sitemap among them
- [Merging](../layering/merging.md): which component types merge their solution layers, and how
- [Component elements](../metadata/component-elements.md): how an area, a group or a subarea is identified
