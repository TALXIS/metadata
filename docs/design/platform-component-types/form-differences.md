# Form differences

A solution that changes a form over a [managed layer](../../platform/glossary.md#layers) carries only its difference.
The difference holds what the solution adds, changes or removes. This topic covers the marks and ordinals in it, and how
they match and place the parts of a form. Of the
[platform component types](../../platform/glossary.md#platform-component-type), only forms,
[sitemaps](sitemap-differences.md) and [app modules](app-modules.md) are exported as a difference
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

### Matching nodes

A node is matched by its [identity key](../../platform/glossary.md#solutions-and-metadata) alone, among the siblings of
its XML element name, as every [component element](../metadata/component-elements.md) is (M06). A tab without `id`
matches only when it is the only tab on each side, whatever its `name` (M08). A node moved to another parent is removed
from one parent and added to the other (M03).

### Placing nodes

Ordinals place nodes. Dataverse stamps them on the form when it computes a difference (M14), and on the form beneath
before it merges one (M40). It sorts siblings by them after the merge (M16), drops them, and lays out the cells in form
rows again (M17). Two solutions that add a tab at the same ordinal can cause a merge conflict (M33).

## Rules

- <a id="fd-1"></a>FD-1 DO match a node only by its identity key (M06), among the siblings of its XML element name under
  its matched parent (M03). Never fall back to `name` or to a position: positions shift between solution layers
- <a id="fd-2"></a>FD-2 DO report a mark whose node is not in the form or sitemap beneath, and apply it to nothing
  (M02). A neighboring node would otherwise take the change
- <a id="fd-12"></a>FD-12 DO write a node marked `Modified` as a managed export does (M42): every XML attribute it has
  in effect (M09), a changed label marked `Added`, a changed control binding whole, and nothing that it doesn't change
  (M44)
- <a id="fd-14"></a>FD-14 DO read an empty label of a cell in a managed difference as the current display name of the
  cell's attribute, and write a label equal to that display name as empty, as a managed export does (M43, M46)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| M02 | A mark applies to the node it identifies and to no other. A mark whose node is not beneath changes nothing, except its added descendants, which [M13](form-merging.md#how-dataverse-does-it) places | Observed |
| M03 | A node is matched among the siblings of the same XML element name under a parent already matched. A node moved to another parent is removed from one and added to the other | Observed |
| M04 | An identity key value that is a GUID matches whatever its case and braces | Observed |
| M05 | An identity key value that is not a GUID matches exactly, with case | Observed |
| M06 | Identity keys: tab, section, cell, form column and control binding `id`; label `languagecode`; form library `libraryUniqueId`; event handler `handlerUniqueId`; event `name`, `attribute`, `control` and `relationship` together; control description `forControl`; sitemap area, group and subarea `Id`; sitemap title and description `LCID`; query string parameter `name`; tab header and tab footer their XML element name; any other node `id`. A node without its identity key is matched neither by `name` nor by its position. Which of these XML attributes are optional is [X01](../metadata/component-elements.md#how-dataverse-does-it) and M30 | Observed |
| M07 | A form row has no identity key. A cell is matched by its identity key across all form rows of its section | Observed |
| M08 | Of several siblings of one XML element name without an identity key, none is tracked: a difference neither adds nor removes them. A single one on each side is matched | Observed |
| M09 | A node marked modified replaces the XML attributes of the node beneath with its own: one it does not carry, such as `visible`, `rowspan` or `colspan`, is lost. Children beneath that the difference does not mention are kept, and a matched child follows the same rules. A node without a mark keeps the XML attributes of the node beneath | Observed |
| M10 | A removed node carries its XML attributes and no children. Merging it drops the node beneath with everything below it | Observed; a removed cell: recording of 9.2.26112, 2026-12 |
| M11 | A node added where a node of the same identity exists replaces the XML attributes of that node and adds its children to it | Observed |
| M14 | Before Dataverse computes a difference, tabs, sections, event handlers and the component elements of a sitemap get their position among siblings as an ordinal, and a cell its place in the grid as M40 computes it. A form column gets its position as its `id` | Observed; cells and form columns: recording of 9.2.26112, 2026-12 |
| M15 | A node whose position alone changed is marked modified. Moving one cell can change the ordinal of every cell in its section, and so mark them all | Observed; a moved cell: recording of 9.2.26112, 2026-12 |
| M16 | After a merge, tabs, sections and event handlers are sorted by ordinal, and cells by ordinal modulo 10000. At the same ordinal a node of the difference goes before a node without a mark | Observed |
| M17 | The merged form carries no ordinals and no marks. Its cells are laid out in form rows again from each cell's `colspan` and `rowspan`, 1 where a cell has none | Observed |
| M18 | A form is whole when it carries no `solutionaction` XML attribute. A form that carries one is a difference | Documentation: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#full-and-differential-form-xml) |
| M30 | In FormXml a label's `languagecode`, a form library's `libraryUniqueId` and an event handler's `handlerUniqueId` are required | Documentation: [Form XML schema](https://learn.microsoft.com/power-apps/developer/model-driven-apps/form-xml-schema), mirrored in `src/TALXIS.Platform.Metadata.Validation/Schemas/Form.xsd` |
| M33 | Two solutions that add a component element, such as a tab, at the same ordinal can cause a merge conflict | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#identifying-and-resolving-form-merge-conflicts) |
| M35 | A form whose tabs, sections or cells carry ordinals is a difference too | Observed |
| M40 | Before a merge, the cells of the form beneath get ordinals from its layout: 10000 × (column + 1) + n, where n numbers the cells of the section in order. The column is the cell's place in the layout: a cell that spans form rows pushes the cells of those form rows into the next column. The ordinals of the difference are taken as exported | Observed; the layout columns: recording of 9.2.26112, 2026-12 |
| M41 | An exported difference holds the path to each marked node: its tab, form column and section with their XML attributes and ordinals, and its form row. None of them carries labels or a mark | Observed: recording of 9.2.26112, 2026-12 |
| M42 | A cell marked modified carries every XML attribute of the cell, such as `id`, `visible`, `rowspan`, `colspan`, `showlabel` and `ordinalvalue`. It carries its control binding, whole and marked modified, only where the control binding changed. A changed label is written marked added. Of the labels that didn't change, a managed export writes none, and an unmanaged export writes each marked modified | Observed: recordings of 9.2.26112, 2026-12 |
| M43 | An added cell carries its labels and its control binding. A managed export empties the `description` of a label that equals the display name of the cell's attribute, and keeps a label that differs | Observed: recordings of 9.2.26112, 2026-12 |
| M44 | A label in a difference replaces the label beneath. A label written for a node that the difference doesn't change hides every later update of that label beneath | Observed |
| M46 | An empty label of a cell in a managed difference stands for the display name of the cell's attribute. The managed layer holds no label for the cell, and the form in effect and Unified Interface show the attribute's current display name, following a rename. A label that differs from the display name stays fixed text | Observed: recordings of 9.2.26112, 2026-12 |

## Acceptance

- A tab marked modified that carries `name` but no `id` changes nothing in a form with two tabs

## Related

- [Form merging](form-merging.md): how differences combine into the form in effect
- [Form differences in a workspace](form-differences-in-a-workspace.md): when the kernel computes and writes a
  difference
- [Sitemap differences](sitemap-differences.md): the same marks on a sitemap
- [Component elements](../metadata/component-elements.md): identity keys and addresses
- [User layers](../layering/user-layers.md): personal changes held as differences of the same kind
