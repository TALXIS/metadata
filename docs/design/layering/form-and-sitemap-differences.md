# Form and sitemap differences

A managed solution that changes a form or a sitemap it did not create carries only its difference: what it adds, changes
or removes. Dataverse computes that difference when it exports the solution as managed. It applies the difference to the
form in the [solution layers](../../platform/glossary.md#layers) beneath when it installs the solution.

The kernel computes and applies differences exactly as Dataverse does. A form the kernel resolves then matches what an
environment shows, and a managed solution the kernel writes matches what Dataverse exports.

## Example

A team builds a support desk. Its solution adds a section "Tickets" to the main form of contacts, which Dataverse's
[system layer](../../platform/glossary.md#layers) defines. Exported as managed, the solution holds this difference,
shortened:

```xml
<tab id="{…}">
  <columns><column><sections>
    <section id="{…}" name="sd_tickets" solutionaction="Added" ordinalvalue="3">…</section>
  </sections></column></columns>
</tab>
```

The tab carries no mark: it is only the path to the section. Installing the solution adds the section to that tab, at
the place its ordinal gives. Uninstalling the solution removes that section and nothing else.

## How it works

### Marks and ordinals

| Term | Meaning in this topic |
|---|---|
| Node | An XML element of a form or a sitemap |
| Difference | A form or a sitemap whose nodes carry marks. A form without any mark is whole (M18) |
| Mark | The XML attribute `solutionaction` of a node: `Added`, `Modified` or `Removed`. A node without a mark is only the path to a marked node |
| Ordinal | The XML attribute `ordinalvalue`, which places a node among its siblings |

### When differences are computed and applied

| Step | Effect |
|---|---|
| Exporting as managed | Computes the difference between the form in the solution and the form the managed layers beneath it merge to (M21, M22) |
| Installing | Applies the difference to the form the environment has (M01). A difference for a form the environment lacks fails the import (M31) |
| Installing a patch | Applies only what the difference adds: a removal in a patch has no effect (M32) |
| Uninstalling | Removes what that solution added, and nothing else (M25) |
| Reading an unmanaged solution | Computes, where the source files hold a whole form, the difference from what lies beneath ([FD-6](#fd-6)) |
| Reading a folder extracted as both managed and unmanaged | Takes the managed solution's forms and sitemap, each of which may be a difference, from the `_managed` files where they exist ([F19](../loading-and-saving/formats.md#how-dataverse-does-it)) |

Computing a difference and applying it are exact inverses. The kernel needs both directions to resolve solution layers
and to write a managed solution. Computing also says what an edit adds to the solution being edited, when the form came
from a solution beneath.

### Matching nodes

A node of a difference is matched among the siblings of the same XML element name under its matched parent (M03). Among
those siblings its [identity key](../../platform/glossary.md#solutions-and-metadata) decides, as for every
[component element](../metadata/component-elements.md). A node moved to another parent is therefore removed from one
parent and added to the other.

The identity keys Dataverse matches by are listed in M06. The Form XML schema makes a tab's `id`, a GUID, optional, and
its `name`, a string, too (M30). A tab without `id` is identified by its `name`. A tab with neither has only an address:
its position among the tabs of its form. A difference matches such a tab only when it is the only tab on each side
(M08).

### Placing nodes

Before Dataverse computes a difference, it numbers tabs, sections, event handlers and the component elements of a
sitemap by position, as ordinals (M14). After a merge, siblings are sorted by ordinal, and the merged form carries no
ordinal and no mark (M16, M17). Two solutions that add a tab at the same ordinal can cause a merge conflict (M33).

A new visible component element of a sitemap goes to the bottom of its parent component element (M29). A person places
it elsewhere by editing the sitemap in the [unmanaged layer](../../platform/glossary.md#layers).

### Forms merge section by section

An unmanaged change to a section conceals what the managed layers do to that section, later updates included (M24).
Sections that the unmanaged layer did not change keep receiving those updates. A component element that cannot be merged
goes to a tab that Dataverse adds, "Conflicts Tab", for a person to place (M12, M13).

## Rules

- <a id="fd-1"></a>FD-1 DO match a node by its identity key, not its position, among the siblings of its XML element
  name under its matched parent. Positions shift between solution layers, so a match by position changes a node the
  solution never touched
- <a id="fd-2"></a>FD-2 DO report a mark whose node is not in the form or sitemap beneath, and apply it to nothing. A
  neighboring node would otherwise take the change, and nobody would learn that the difference no longer fits
- <a id="fd-3"></a>FD-3 DO merge forms section by section: an unmanaged change to a section conceals what the
  managed layers do to that section, later updates included. A finer merge shows managed changes that Dataverse hides,
  so the form differs from the environment's
- <a id="fd-4"></a>FD-4 DO put the component elements of a form that cannot be merged on a conflicts tab, as Dataverse
  does, and report each one. Dropping them loses what a solution brought
- <a id="fd-5"></a>FD-5 DO put a new visible component element of a sitemap at the bottom of its parent
  component element. Dataverse always does so (M29), and a sitemap placed otherwise differs from the environment's
- <a id="fd-6"></a>FD-6 DO compute the contribution of an unmanaged solution as the difference from what lies beneath,
  where its source files hold a whole form or sitemap. Only that difference says what the solution changes, which a
  managed export writes and a merge applies
- <a id="fd-7"></a>FD-7 DO make computing and applying exact inverses: applying the computed difference to the form
  beneath gives back the form it was computed from. Otherwise a round trip through a managed solution changes the form

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| M01 | A managed solution holds only the differences of a form. Installing it merges them into the form of the solution layers beneath | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations) |
| M02 | A mark applies to the node it identifies and to no other. A mark whose node is not beneath changes nothing | Assumed |
| M03 | A node is matched among the siblings of the same XML element name under a parent already matched. A node moved to another parent is removed from one and added to the other | Assumed |
| M04 | An identity key value that is a GUID matches whatever its case and braces | Assumed |
| M05 | An identity key value that is not a GUID matches exactly, with case | Assumed |
| M06 | Identity keys: tab and section `id`, then `name`; cell, form column and control binding `id`; label `languagecode`; form library `libraryUniqueId`; event handler `handlerUniqueId`; event `name`, `attribute`, `control` and `relationship` together; control description `forControl`; sitemap area, group and subarea `Id`; sitemap title and description `LCID`. Which of these XML attributes are optional is M30 | Assumed |
| M07 | A form row has no identity key. A cell is matched by its identity key across all form rows of its section | Assumed |
| M08 | Of several siblings of one XML element name without an identity key, none is tracked: a difference neither adds nor removes them. A single one on each side is matched | Assumed |
| M09 | A modified node carries every XML attribute of the node. An XML attribute it does not carry is removed | Assumed |
| M10 | A removed node carries its XML attributes and no children | Assumed |
| M11 | A node added where a node of the same identity exists replaces the XML attributes of that node and adds its children to it | Assumed |
| M12 | Component elements of a form that cannot be merged go to a tab that Dataverse adds, "Conflicts Tab" | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#identifying-and-resolving-form-merge-conflicts) |
| M13 | The conflicts tab takes added sections and cells whose parent is gone. A modified node whose node beneath is gone is dropped, and its added descendants are kept. Other orphans are dropped | Assumed |
| M14 | Before Dataverse computes a difference, tabs, sections, event handlers and the component elements of a sitemap get their position among siblings as an ordinal, and a cell its place in the grid | Assumed |
| M15 | A node whose position alone changed is marked modified | Assumed |
| M16 | After a merge, siblings are sorted by ordinal. At the same ordinal a node of the difference goes before a node without a mark | Assumed |
| M17 | The merged form carries no ordinals and no marks | Assumed |
| M18 | A form is whole when it carries no `solutionaction` XML attribute. A form that carries one is a difference | Documentation: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#full-and-differential-form-xml) |
| M19 | An unmanaged import takes whole forms only | Open: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#full-and-differential-form-xml) says a customized managed form always exports as a difference, which an unmanaged solution would then carry |
| M20 | The form of the unmanaged layer, merged over the managed layers beneath it section by section (M24), is the form in effect | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations) |
| M21 | The difference of a managed layer is taken against the form that the managed layers beneath it merge to | Documentation: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#full-and-differential-form-xml), [FAQ on `solutionaction`](https://learn.microsoft.com/power-apps/maker/model-driven-apps/model-app-faq) |
| M22 | An exported difference holds only what changed. A node added and removed again in the same unmanaged layer is not in it | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations), [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#customizing-an-existing-managed-form-and-maintaining-it-using-multiple-managed-solutions) |
| M23 | When a solution layer changes, the solution layers above it are merged onto it again | Assumed |
| M24 | Form merge is section by section. An unmanaged change to a section conceals managed changes to that section, later updates included | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations) |
| M25 | Uninstalling a managed solution removes only the component elements of a form that it brought | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations) |
| M27 | The new forms of an entity are interleaved with the existing ones in its list of forms | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations) |
| M28 | Sitemap differences hold changed, moved, added and removed component elements | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-navigation-sitemap-customizations) |
| M29 | A new visible component element of a sitemap goes to the bottom of its parent component element | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-navigation-sitemap-customizations) |
| M30 | In FormXml a tab's and a section's `id` is an optional GUID and their `name` an optional string. A cell's `id` is an optional GUID. A label's `languagecode`, a form library's `libraryUniqueId` and an event handler's `handlerUniqueId` are required | Documentation: [Form XML schema](https://learn.microsoft.com/power-apps/developer/model-driven-apps/form-xml-schema), mirrored in `src/TALXIS.Platform.Metadata.Validation/Schemas/Form.xsd` |
| M31 | Importing a difference for a form that the environment does not have fails: "full formXml is expected to create a form" | Documentation: [troubleshooting](https://learn.microsoft.com/troubleshoot/power-platform/dataverse/working-with-solutions/full-formxml-expected-to-create-form-error) |
| M32 | A patch only adds to a form: a removal in its difference has no effect | Documentation: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#customizing-an-existing-managed-form-and-maintaining-it-using-patches-and-upgrades) |
| M33 | Two solutions that add a component element, such as a tab, at the same ordinal can cause a merge conflict | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#identifying-and-resolving-form-merge-conflicts) |

## Acceptance

- Applying the difference of a fixture recorded from an environment gives the form or sitemap the environment shows
- Computing the difference between the two forms of such a fixture gives the recorded difference
- Forms and sitemaps resolve as fixtures recorded from an environment say they do
- A mark whose node is not in the form beneath changes nothing and produces a diagnostic
- A tab without `id` is matched by its `name`; two tabs without either are neither added nor removed by a difference
- Installing a managed solution and uninstalling it again leaves the form as it was
- Component elements that cannot be merged appear on a conflicts tab, each with a diagnostic

## Related

- [Merging](merging.md): which component types merge their solution layers, and how
- [Component elements](../metadata/component-elements.md): identity keys and addresses
- [Solution layers](solution-layers.md): how the solution layers of a component instance stack
- [Solution operations](../changing/solution-operations.md): export, install, patch and uninstall
- [User layers](user-layers.md): personal changes held as differences of the same kind
