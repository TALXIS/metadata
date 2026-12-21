# Form, sitemap and app module differences

A solution that changes a form, a sitemap or an app module over a [managed layer](../../platform/glossary.md#layers)
carries only its difference. The difference holds what the solution adds, changes or removes. Dataverse computes the
difference when it exports the solution, against the [solution layers](../../platform/glossary.md#layers) beneath, and
applies it when it imports the solution. A form, sitemap or app module with no managed layer beneath is exported whole.
No other [platform component type](../../platform/glossary.md#platform-component-type) is exported as a difference
([R12](../layering/merging.md#how-dataverse-does-it)).

## Example

In the [support desk](../purpose.md#example), `SupportDesk` adds a section "Tickets" to the main form of contacts, which
Dataverse's [system layer](../../platform/glossary.md#layers) defines. Exported as managed or as unmanaged, the solution
holds this difference, shortened:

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
| Difference | A form or a sitemap whose nodes carry marks (M18), or a form whose nodes carry ordinals (M35). Any other form is whole |
| Mark | The XML attribute `solutionaction` of a node: `Added`, `Modified` or `Removed`. A node without a mark is only the path to a marked node |
| Ordinal | The XML attribute `ordinalvalue`, which places a node among its siblings |

### When differences are computed and applied

| Step | Effect |
|---|---|
| Exporting a form, as managed or as unmanaged | Writes the difference between the form in effect and the form the managed layers beneath merge to (M19, M21, M22, M38), in the shape of M41 to M43. With no managed layer beneath, writes the whole form (M36) |
| Exporting a sitemap, as managed or as unmanaged | Writes the difference, as for a form, in the shape of M37 (M28). With no managed layer beneath, writes the whole sitemap |
| Installing as managed | Applies the difference to the form the environment has (M01). A difference for a form the environment lacks fails the import (M31) |
| Importing as unmanaged | Replaces the target's own unmanaged changes to the form with what the import holds, a difference merged over the managed layers or a whole form (M19) |
| Installing a patch | Applies the patch as M32 says |
| Changing a solution layer | Merges the solution layers above it onto it again (M23) |
| Uninstalling | Removes what that solution added, and nothing else (M25) |
| Reading an unmanaged solution | Gives the contribution that [FD-6](#fd-6) computes |
| Reading source files | Takes a form, a sitemap or an app module from its `_managed` file where one exists, which holds the whole component instance or its difference ([managed and unmanaged builds](../loading-and-saving/formats.md#managed-and-unmanaged-builds)) |

### Matching nodes

A node is matched by its [identity key](../../platform/glossary.md#solutions-and-metadata) alone, among the siblings of
its XML element name, as every [component element](../metadata/component-elements.md) is (M06). A tab without `id`
matches only when it is the only tab on each side, whatever its `name` (M08). A node moved to another parent is removed
from one parent and added to the other (M03).

### Placing nodes

Ordinals place nodes. Dataverse stamps them on the form when it computes a difference (M14), and on the form beneath
before it merges one (M40). It sorts siblings by them after the merge (M16), drops them, and lays out the cells in form
rows again (M17). Two solutions that add a tab at the same ordinal can cause a merge conflict (M33).

### In a workspace

A [solution being built](../../platform/glossary.md#solution-being-built) holds a difference where a form or a sitemap
has a managed layer beneath in its
[as-developed projection](../layering/solution-layers.md#as-developed-and-as-installed). A solution beneath it, another
solution being built included, created or changed the form
([workspace edits](../changing/workspace-edits.md#whole-component-instances-and-differences)). In the
[support desk](../purpose.md#example), `SupportDeskData` creates the main form of tickets empty, and `SupportDeskUI`
holds the difference that adds its tabs (M39). The difference stays one in the source files and in the managed solution
zip that the build packs. An environment then merges it on import over the same managed layers that the workspace merges
it over.

### App modules

An app module lists the component instances it includes, its sitemap among them
([D17](tracked-dependencies.md#how-dataverse-does-it)). Its solution layers merge by that list, not node by node: each
managed layer adds to the list beneath (R08). An export over a managed layer writes only what the unmanaged layer adds
to the list or removes from it, with marks (R13, R14). The sitemap of an app module is a component instance of its own,
exported over a managed layer as a sitemap difference (M37).

## Rules

- <a id="fd-1"></a>FD-1 DO match a node only by its identity key (M06), among the siblings of its XML element name under
  its matched parent (M03). Never fall back to `name` or to a position: positions shift between solution layers
- <a id="fd-2"></a>FD-2 DO report a mark whose node is not in the form or sitemap beneath, and apply it to nothing
  (M02). A neighboring node would otherwise take the change
- <a id="fd-3"></a>FD-3 DO merge the unmanaged layer of a form over its managed layers section by section (M20)
- <a id="fd-4"></a>FD-4 DO put the component elements of a form that can't be merged on a conflicts tab (M12, M13), and
  report each one
- <a id="fd-5"></a>FD-5 DO put a new visible component element of a sitemap at the bottom of its parent
  component element (M29). A person moves it by editing the sitemap in the unmanaged layer
- <a id="fd-6"></a>FD-6 DO compute the contribution of an unmanaged solution as the difference from what lies beneath,
  where its source files hold a whole form or sitemap. Only the difference says what the solution changes
- <a id="fd-7"></a>FD-7 DO make computing and applying exact inverses: applying the computed difference to the form
  beneath gives back the form it was computed from
- <a id="fd-8"></a>FD-8 DO compute the difference of a solution being built against the form or sitemap that the
  managed layers beneath merge to in the as-developed projection (M21), with the ordinals and marks of M09 to M15
- <a id="fd-9"></a>FD-9 DO write a difference that the source files hold back as a difference, never as the whole form
  or sitemap. A managed import of the whole form can't remove what lies beneath (M34)
- <a id="fd-10"></a>FD-10 DO report a difference whose form or sitemap no solution layer beneath holds. Its import fails
  (M31)
- <a id="fd-11"></a>FD-11 DO delete the file of a form whose difference becomes empty. The next export leaves the form
  out (M38)
- <a id="fd-12"></a>FD-12 DO write a node marked `Modified` as a managed export does (M42): every XML attribute it has
  in effect (M09), a changed label marked `Added`, a changed control binding whole, and nothing that it doesn't change
  (M44)
- <a id="fd-13"></a>FD-13 DO merge the solution layers of an app module by the component instances that each lists (R08)
- <a id="fd-14"></a>FD-14 DO read an empty label of a cell in a managed difference as the current display name of the
  cell's attribute, and write a label equal to that display name as empty, as a managed export does (M43, M46)

## How Dataverse does it

| Id | Behavior | [Evidence](../principles.md#evidence) |
|---|---|---|
| M01 | A managed solution that changes a form with a managed layer beneath holds only its differences. Installing it merges them into the form of the solution layers beneath | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations) |
| M02 | A mark applies to the node it identifies and to no other. A mark whose node is not beneath changes nothing, except its added descendants, which M13 places | Observed |
| M03 | A node is matched among the siblings of the same XML element name under a parent already matched. A node moved to another parent is removed from one and added to the other | Observed |
| M04 | An identity key value that is a GUID matches whatever its case and braces | Observed |
| M05 | An identity key value that is not a GUID matches exactly, with case | Observed |
| M06 | Identity keys: tab, section, cell, form column and control binding `id`; label `languagecode`; form library `libraryUniqueId`; event handler `handlerUniqueId`; event `name`, `attribute`, `control` and `relationship` together; control description `forControl`; sitemap area, group and subarea `Id`; sitemap title and description `LCID`; query string parameter `name`; tab header and tab footer their XML element name; any other node `id`. A node without its identity key is matched neither by `name` nor by its position. Which of these XML attributes are optional is [X01](../metadata/component-elements.md#how-dataverse-does-it) and M30 | Observed |
| M07 | A form row has no identity key. A cell is matched by its identity key across all form rows of its section | Observed |
| M08 | Of several siblings of one XML element name without an identity key, none is tracked: a difference neither adds nor removes them. A single one on each side is matched | Observed |
| M09 | A node marked modified replaces the XML attributes of the node beneath with its own: one it does not carry, such as `visible`, `rowspan` or `colspan`, is lost. Children beneath that the difference does not mention are kept, and a matched child follows the same rules. A node without a mark keeps the XML attributes of the node beneath | Observed |
| M10 | A removed node carries its XML attributes and no children. Merging it drops the node beneath with everything below it | Observed; a removed cell: recording of 9.2.26112, 2026-12 |
| M11 | A node added where a node of the same identity exists replaces the XML attributes of that node and adds its children to it | Observed |
| M12 | Component elements of a form that cannot be merged go to a tab that Dataverse adds, "Conflicts Tab" | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#identifying-and-resolving-form-merge-conflicts) |
| M13 | The conflicts tab takes added sections and cells whose parent is gone. A modified node whose node beneath is gone is dropped, and its added descendants are kept. Other orphans are dropped | Observed |
| M14 | Before Dataverse computes a difference, tabs, sections, event handlers and the component elements of a sitemap get their position among siblings as an ordinal, and a cell its place in the grid as M40 computes it. A form column gets its position as its `id` | Observed; cells and form columns: recording of 9.2.26112, 2026-12 |
| M15 | A node whose position alone changed is marked modified. Moving one cell can change the ordinal of every cell in its section, and so mark them all | Observed; a moved cell: recording of 9.2.26112, 2026-12 |
| M16 | After a merge, tabs, sections and event handlers are sorted by ordinal, and cells by ordinal modulo 10000. At the same ordinal a node of the difference goes before a node without a mark | Observed |
| M17 | The merged form carries no ordinals and no marks. Its cells are laid out in form rows again from each cell's `colspan` and `rowspan`, 1 where a cell has none | Observed |
| M18 | A form is whole when it carries no `solutionaction` XML attribute. A form that carries one is a difference | Documentation: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#full-and-differential-form-xml) |
| M19 | An unmanaged export of a form that is managed beneath writes a difference. Learn says that an unmanaged import of the difference merges it with the target's own unmanaged changes. A recording saw the import replace them instead: the form then held the managed layers merged with the difference only, and the target's own cells and section were gone. An unmanaged import of a whole form replaces the form of the unmanaged layer | Documentation: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#maintaining-unmanaged-solutions-and-customizations-for-an-existing-form-across-multiple-development-environments). Observed for the export, and for the replacement on import without Overwrite Customizations: recording of 9.2.26112, 2026-12. The documentation says it merges |
| M20 | The form in effect is the form of the unmanaged layer merged over the managed layers beneath it, section by section. An unmanaged change to a section conceals managed changes to that section, later updates included | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations) |
| M21 | The difference of a managed layer is taken against the form that the managed layers beneath it merge to | Documentation: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#full-and-differential-form-xml), [FAQ on `solutionaction`](https://learn.microsoft.com/power-apps/maker/model-driven-apps/model-app-faq) |
| M22 | An exported difference holds only what changed. A node added and removed again in the same unmanaged layer is not in it | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations), [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#customizing-an-existing-managed-form-and-maintaining-it-using-multiple-managed-solutions) |
| M23 | When a solution layer changes, the solution layers above it are merged onto it again | Documentation: [introduction to solutions](https://learn.microsoft.com/dynamics365/customerengagement/on-premises/developer/introduction-solutions#conflict-resolution) |
| M25 | Uninstalling a managed solution removes only the component elements of a form that it brought | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations) |
| M27 | The new forms of an entity are interleaved with the existing ones in its list of forms | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations) |
| M28 | Sitemap differences hold changed, moved, added and removed component elements | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-navigation-sitemap-customizations) |
| M29 | A new visible component element of a sitemap goes to the bottom of its parent component element | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-navigation-sitemap-customizations) |
| M30 | In FormXml a label's `languagecode`, a form library's `libraryUniqueId` and an event handler's `handlerUniqueId` are required | Documentation: [Form XML schema](https://learn.microsoft.com/power-apps/developer/model-driven-apps/form-xml-schema), mirrored in `src/TALXIS.Platform.Metadata.Validation/Schemas/Form.xsd` |
| M31 | Importing a difference for a form that the environment does not have fails: "full formXml is expected to create a form" | Documentation: [troubleshooting](https://learn.microsoft.com/troubleshoot/power-platform/dataverse/working-with-solutions/full-formxml-expected-to-create-form-error) |
| M32 | A patch whose form is whole is compared with the managed layer of its parent solution, ignoring earlier patches: a node of that managed layer which the patch lacks is removed, and a node that a patch adds can't be removed by a later patch. A patch whose form is a difference removes nothing | Documentation: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#creating-a-new-form-and-making-customizations-using-patches-and-upgrades), [patches over a managed form](https://learn.microsoft.com/power-platform/alm/form-alm#customizing-an-existing-managed-form-and-maintaining-it-using-patches-and-upgrades) |
| M33 | Two solutions that add a component element, such as a tab, at the same ordinal can cause a merge conflict | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#identifying-and-resolving-form-merge-conflicts) |
| M34 | A managed solution that carries a whole form for a form another solution created can't remove anything from that form | Documentation: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#unhealthy-example-for-this-scenario) |
| M35 | A form whose tabs, sections or cells carry ordinals is a difference too | Observed |
| M36 | A form with no managed layer beneath, such as one created in the environment that exports it, is exported whole, as managed and as unmanaged. Every solution exported from that environment holds it whole | Documentation: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#full-formxml) |
| M37 | An export of an app module's sitemap with a managed layer beneath writes a difference, the same as managed and as unmanaged. It holds the area and group on the path to each marked node with their ordinals and without titles, and each added node with its titles. The XML attributes and names of the sitemap itself are always written | Observed: recording of 9.2.26112, 2026-12. The documentation says that an unmanaged export holds every component element of the sitemap in effect: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-navigation-sitemap-customizations) |
| M38 | An export writes only the forms and sitemaps that have an unmanaged layer. It leaves out a form whose difference is empty, unless its activation state changed; that form carries an empty `form` XML element. The managed and the unmanaged export of a form with a managed layer beneath hold the same marks and ordinals, and differ in labels (M42, M43) | Observed; labels: recording of 9.2.26112, 2026-12 |
| M39 | Only the solution that creates a form, with its patches and upgrades, should hold the whole form. Every other solution that changes the form should hold a difference | Documentation: [form ALM recommendations](https://learn.microsoft.com/power-platform/alm/form-alm-recommendations) |
| M40 | Before a merge, the cells of the form beneath get ordinals from its layout: 10000 × (column + 1) + n, where n numbers the cells of the section in order. The column is the cell's place in the layout: a cell that spans form rows pushes the cells of those form rows into the next column. The ordinals of the difference are taken as exported | Observed; the layout columns: recording of 9.2.26112, 2026-12 |
| M41 | An exported difference holds the path to each marked node: its tab, form column and section with their XML attributes and ordinals, and its form row. None of them carries labels or a mark | Observed: recording of 9.2.26112, 2026-12 |
| M42 | A cell marked modified carries every XML attribute of the cell, such as `id`, `visible`, `rowspan`, `colspan`, `showlabel` and `ordinalvalue`. It carries its control binding, whole and marked modified, only where the control binding changed. A changed label is written marked added. Of the labels that didn't change, a managed export writes none, and an unmanaged export writes each marked modified | Observed: recordings of 9.2.26112, 2026-12 |
| M43 | An added cell carries its labels and its control binding. A managed export empties the `description` of a label that equals the display name of the cell's attribute, and keeps a label that differs | Observed: recordings of 9.2.26112, 2026-12 |
| M44 | A label in a difference replaces the label beneath. A label written for a node that the difference doesn't change hides every later update of that label beneath | Observed |
| M45 | Marks in the form of the solution that created it make Dataverse add the conflicts tab (M12) when it imports the form over an existing one. Where the form doesn't exist, the import fails (M31) | Observed |
| M46 | An empty label of a cell in a managed difference stands for the display name of the cell's attribute. The managed layer holds no label for the cell, and the form in effect and Unified Interface show the attribute's current display name, following a rename. A label that differs from the display name stays fixed text | Observed: recordings of 9.2.26112, 2026-12 |
| R08 | An app module merges by the component instances it lists. A managed layer adds the component instances it lists to those of the solution layer beneath. A component instance that the solution layer beneath lists and the incoming solution lacks stays in an update, and an upgrade removes it. After a managed import, the unmanaged changes to the list are applied again on top. An unmanaged import of a difference over a managed app module merges it on top, and once the app module is published it lists the component instances of both. The import that creates an app module needs the whole app module | Observed; the unmanaged import of a difference: recording of 9.2.26112, 2026-12 |
| R13 | An export of an app module with a managed layer beneath writes the same difference as managed and as unmanaged. Its XML attributes and names are written whole. Of its list, only the component instances that the unmanaged layer adds or removes are written, marked `solutionaction` `Added` or `Removed`. Security roles and settings that didn't change are left out. Without a managed layer beneath, the app module is written whole | Observed: recording of 9.2.26112, 2026-12 |
| R14 | Whether an export writes an entity added to an app module over a managed layer; a recording left it out | Open: a recording decides |

## Acceptance

- Applying the difference of a fixture recorded from an environment gives the form or sitemap the environment shows
- Computing the difference between the two forms of such a fixture gives the recorded difference
- A tab marked modified that carries `name` but no `id` changes nothing in a form with two tabs
- Installing a managed solution and uninstalling it again leaves the form as it was
- A patch whose form is whole removes a node of its parent solution's managed layer that the patch lacks. A patch whose
  form is a difference removes nothing
- An unmanaged import of a difference over a form with unmanaged changes gives the form that a recording of the same
  import shows
- An update of an app module keeps a component instance that the new solution version no longer lists. An upgrade
  removes it
- App modules resolve as fixtures recorded from an environment say they do

## Related

- [Merging](../layering/merging.md): which component types merge their solution layers, and how
- [Option sets, security roles and ribbons](option-sets-security-roles-and-ribbons.md): the other platform
  component types with layer merge behaviors of their own
- [Component elements](../metadata/component-elements.md): identity keys and addresses
- [Solution layers](../layering/solution-layers.md): how the solution layers of a component instance stack
- [Solution operations](../changing/solution-operations.md): export, install, patch and uninstall
- [Workspace edits](../changing/workspace-edits.md): when a workspace edit writes a difference
- [User layers](../layering/user-layers.md): personal changes held as differences of the same kind
