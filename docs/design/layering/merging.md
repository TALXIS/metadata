# Merging

Merging decides what one component instance looks like when several [solution layers](../../platform/glossary.md#layers)
hold it, whatever its component type. Its component type definition names how, as a
[layer merge behavior](../../platform/glossary.md#layers). The top solution layer wins, the solution layers are merged,
or a rule of its own applies.

## Example

In the [support desk](../purpose.md#example), the solutions `SupportDesk` and `SupportDeskSla`, installed in that order,
both hold four component instances:

| Component instance | Layer merge behavior | `SupportDesk` | `SupportDeskSla` | Effective |
|---|---|---|---|---|
| The [escalation plan](../metadata/configured-component-types.md#example), a component instance of a [configured component type](../../platform/glossary.md#configured-component-type) | Top wins | Escalate after 8 hours | Escalate after 4 hours | After 4 hours |
| The view "Active tickets" | Top wins | Columns title and priority | Columns title, priority and due date | The view of `SupportDeskSla` |
| The main form of tickets | Merged | Tab "General" with section "Details" | Adds section "SLA" to tab "General" | Both sections |
| The global option set `sd_prioritylevel` | Combined options | Low, Normal, High | Adds Critical | All four options |

Uninstalling `SupportDeskSla` brings back 8 hours and the view with two columns, removes the section "SLA", and leaves
three options.

## How it works

### Layer merge behaviors

The component type definition of each component type names its layer merge behavior
([CT-16](../metadata/component-types.md#ct-16)). Top wins takes the top solution layer whole. Merged applies the changes
of each solution layer over what the solution layers beneath merge to. A rule of its own holds for one component type.
The layer merge behavior also decides what an export writes for a component instance with a
[managed layer](../../platform/glossary.md#layers) beneath (R12):

| Layer merge behavior | Component types | Exported over a managed layer as | Rule |
|---|---|---|---|
| Top wins | Every component type not listed below | The whole component instance; an entity as a shell or with the parts the solution includes ([O12](../changing/solution-operations.md#how-dataverse-does-it)) | [MG-1](#mg-1) |
| Merged | Forms, sitemaps | A difference ([form and sitemap differences](form-and-sitemap-differences.md#when-differences-are-computed-and-applied)) | [Form and sitemap differences](form-and-sitemap-differences.md) |
| Merged | App modules | A difference, as managed and as unmanaged (R13) | [MG-5](#mg-5) |
| Merged | Ribbons | Only its changes, such as custom actions and hidden actions | [MG-6](#mg-6) |
| Combined options | Option sets | The whole option set | [MG-2](#mg-2) |
| By kind of role | Security roles | The whole security role | [MG-3](#mg-3) |
| By language | Labels | With their component instance | [Labels](../metadata/labels.md) |

### How the kinds of component types merge

| [Kind](../metadata/component-types.md#kinds-of-component-types) | Layer merge behavior |
|---|---|
| [Platform component types](../../platform/glossary.md#platform-component-type) | Forms, sitemaps, app modules, ribbons, option sets and security roles merge or have rules of their own, fixed in Dataverse's server code (T07). The rest take the top solution layer |
| [Transitional](../../platform/glossary.md#transitional-component-type) and configured component types | Top wins. No setting and no extension point merges the parts of a record (T03, [T16](../metadata/component-types.md#how-dataverse-does-it)). A part that needs solution layers of its own is a child of a parent-child relationship, resolved from its own stack ([T17](../metadata/component-types.md#how-dataverse-does-it)) |

## Rules

- <a id="mg-1"></a>MG-1 DO use top wins for every component type that [Layer merge behaviors](#layer-merge-behaviors)
  doesn't list, configured component types included (T03, T07)
- <a id="mg-2"></a>MG-2 DO combine the options of an option set from every managed layer, and restore the options
  beneath when a solution is uninstalled (R03)
- <a id="mg-3"></a>MG-3 DO let an import replace a custom security role (R04). For a predefined one, drop the privileges
  added by hand and keep the changed privilege levels (R05)
- <a id="mg-4"></a>MG-4 DO leave merged component instances out of Overwrite Customizations, which removes the
  unmanaged changes to the component instances of the imported solution
  ([O08](../changing/solution-operations.md#how-dataverse-does-it))
- <a id="mg-5"></a>MG-5 DO merge the solution layers of an app module by the component instances that each lists (R08)
- <a id="mg-6"></a>MG-6 DO resolve each part of a ribbon customization from its own solution layers, top wins (R02)

## How Dataverse does it

| Id | Behavior | [Evidence](../principles.md#evidence) |
|---|---|---|
| T03 | The top solution layer of a component instance of a configured component type wins | Observed |
| T07 | App modules, forms and sitemaps merge the changes of every solution layer, and ribbons merge too (R02). Option sets and security roles have rules of their own (R03 to R05). Every other component type takes its top solution layer | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm#merge-behavior), [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged) |
| R02 | Ribbons merge. Each part of a ribbon customization, such as a custom action, a hidden action, a command, a rule or a context group, is a component instance with its own solution layers, and its top solution layer is in effect. Managed layers of publishers other than Microsoft go above Microsoft's. The ribbon is recalculated from the lowest solution layer up, the unmanaged layer last. A hidden action has no inverse: only a new solution version of the solution that added it removes it, never a patch | Documentation: [solution layers of a command](https://learn.microsoft.com/troubleshoot/power-platform/power-apps/create-and-use-apps/ribbon-issues-button-visible#determine-why-a-button-is-visible), [hide custom actions](https://learn.microsoft.com/power-apps/developer/model-driven-apps/define-custom-actions-modify-ribbon#types-of-custom-actions), [introduction to solutions](https://learn.microsoft.com/dynamics365/customerengagement/on-premises/developer/introduction-solutions#conflict-resolution) and the ribbon component types in [solutioncomponent](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponent) |
| R03 | Every option that a managed solution gives an option set is available. Uninstalling the solution returns the options to their original state | Documentation: [merge](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-choice-columns-options) |
| R04 | An import replaces the privileges of a custom security role with those of the imported solution | Documentation: [merge](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#replace-behavior-for-custom-security-roles) |
| R05 | An import of a predefined security role removes the privileges added by hand and keeps the changed privilege levels | Documentation: [merge](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-behavior-for-predefined-security-roles) |
| R08 | An app module merges by the component instances it lists. A managed layer adds the component instances it lists to those of the solution layer beneath. A component instance that the solution layer beneath lists and the incoming solution lacks stays in an update, and an upgrade removes it. After a managed import, the unmanaged changes to the list are applied again on top. An unmanaged import, and the import that creates an app module, need the whole app module, not a difference | Observed |
| R12 | An export writes a difference against the managed layers beneath only for forms, sitemaps and app modules. It writes every other component type whole: an entity as a shell or with the parts the solution includes (O12). A ribbon customization holds only changes, such as custom actions and hidden actions, which apply over the ribbon that Dataverse defines | Documentation for forms: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#full-and-differential-form-xml); for sitemaps: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-navigation-sitemap-customizations); for ribbons: [where ribbons are defined](https://learn.microsoft.com/power-apps/developer/model-driven-apps/ribbons-available#ribbon-definitions); the rest is observed. Observed for a form over a managed form: recording of 9.2.26112, 2026-12 |
| R13 | An export of an app module with a managed layer beneath writes the same difference as managed and as unmanaged. Its XML attributes and names are written whole. Of its list, only the component instances that the unmanaged layer adds or removes are written, marked `solutionaction` `Added` or `Removed`. Security roles and settings that didn't change are left out. Without a managed layer beneath, the app module is written whole | Observed: recording of 9.2.26112, 2026-12 |
| R14 | Whether an export writes an entity added to an app module over a managed layer; a recording left it out | Open: a recording decides |

## Acceptance

- Installing `SupportDeskSla` over `SupportDesk` gives the effective component instances of the example. Uninstalling it
  gives back those of `SupportDesk`
- An update of an app module keeps a component instance that the new solution version no longer lists. An upgrade
  removes it
- App modules and ribbons resolve as fixtures recorded from an environment say they do

## Related

- [Solution layers](solution-layers.md): the stacks that merging resolves
- [Form and sitemap differences](form-and-sitemap-differences.md): how forms and sitemaps merge
- [Component types](../metadata/component-types.md): the component type definition that names the layer merge behavior
- [Labels](../metadata/labels.md): solution layers for each label
- [Solution operations](../changing/solution-operations.md): Overwrite Customizations for top-wins component types
