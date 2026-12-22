# Merging

Merging decides what one component instance looks like when several [solution layers](../../platform/glossary.md#layers)
hold it, whatever its component type. Its component type definition names how, as a
[layer merge behavior](../../platform/glossary.md#layers). The top solution layer wins, the solution layers are merged,
or a rule of its own applies.

## Example

In the [support desk](../purpose.md#example), the solutions `SupportDesk` and `SupportDeskSla`, installed in that order,
both hold three component instances:

| Component instance | Layer merge behavior | `SupportDesk` | `SupportDeskSla` | Effective |
|---|---|---|---|---|
| The [gantt of tickets](../configured-component-types/configured-component-types.md#example), a component instance of a [configured component type](../../platform/glossary.md#configured-component-type) | Top wins | A bar ends at `sd_duedate` | A bar ends at `sd_resolveby` | A bar ends at `sd_resolveby` |
| The view "Active tickets" | Top wins | Columns title and priority | Columns title, priority and due date | The view of `SupportDeskSla` |
| The main form of tickets | Merged | Tab "General" with section "Details" | Adds section "SLA" to tab "General" | Both sections |

Uninstalling `SupportDeskSla` ends the bars at `sd_duedate` again, brings back the view with two columns and removes the
section "SLA".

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
| Merged | Forms, sitemaps | A difference ([when it is computed](../platform-component-types/form-differences-in-a-workspace.md#when-a-difference-is-computed-or-read)) | [Form merging](../platform-component-types/form-merging.md), [sitemap differences](../platform-component-types/sitemap-differences.md) |
| Merged | App modules | A difference, as managed and as unmanaged ([R13](../platform-component-types/app-modules.md#how-dataverse-does-it)) | [APM-1](../platform-component-types/app-modules.md#apm-1) |
| Merged | Ribbons | Only its changes, such as custom actions and hidden actions | [RIB-1](../platform-component-types/ribbons.md#rib-1) |
| Combined options | Option sets | The whole option set | [OPT-1](../platform-component-types/option-sets.md#opt-1) |
| By kind of role | Security roles | The whole security role | [ROL-1](../platform-component-types/security-roles.md#rol-1) |
| By language | Labels | With their component instance | [Labels](../metadata/labels.md) |

### How the kinds of component types merge

| [Kind](../metadata/kinds-of-component-types.md#kinds-of-component-types) | Layer merge behavior |
|---|---|
| [Platform component types](../../platform/glossary.md#platform-component-type) | Forms, sitemaps, app modules and ribbons merge, and option sets and security roles have rules of their own (T07, [platform component types](../README.md#platform-component-types)). Dataverse's server code fixes each of these. The rest take the top solution layer |
| [Transitional](../../platform/glossary.md#transitional-component-type) and configured component types | Top wins. No setting and no extension point merges the parts of a record (T03, [T16](../metadata/subcomponents.md#how-dataverse-does-it)). A part that needs solution layers of its own is a child of a parent-child relationship, resolved from its own stack ([T17](../metadata/subcomponents.md#how-dataverse-does-it)) |

## Rules

- <a id="mg-1"></a>MG-1 DO use top wins for every component type that [Layer merge behaviors](#layer-merge-behaviors)
  doesn't list, configured component types included (T03, T07)
- <a id="mg-2"></a>MG-2 DO leave merged component instances out of Overwrite Customizations, which removes the
  unmanaged changes to the component instances of the imported solution
  ([O08](../changing/solution-operations.md#how-dataverse-does-it))

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| T03 | The top solution layer of a component instance of a configured component type wins | Observed |
| T07 | App modules, forms and sitemaps merge the changes of every solution layer, and ribbons merge too ([R02](../platform-component-types/ribbons.md#how-dataverse-does-it)). Option sets and security roles have rules of their own ([R03](../platform-component-types/option-sets.md#how-dataverse-does-it), [R04](../platform-component-types/security-roles.md#how-dataverse-does-it), [R05](../platform-component-types/security-roles.md#how-dataverse-does-it)). Every other component type takes its top solution layer | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm#merge-behavior), [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged) |
| R12 | An export writes a difference against the managed layers beneath only for forms, sitemaps and app modules. It writes every other component type whole: an entity as a shell or with the parts the solution includes ([O12](../changing/solution-operations.md#how-dataverse-does-it)). A ribbon customization holds only changes, such as custom actions and hidden actions, which apply over the ribbon that Dataverse defines | Documentation for forms: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#full-and-differential-form-xml); for sitemaps: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-navigation-sitemap-customizations); for ribbons: [where ribbons are defined](https://learn.microsoft.com/power-apps/developer/model-driven-apps/ribbons-available#ribbon-definitions); the rest is observed. Observed for a form over a managed form: recording of 9.2.26112, 2026-12 |

## Acceptance

- Installing `SupportDeskSla` over `SupportDesk` gives the effective component instances of the example. Uninstalling it
  gives back those of `SupportDesk`

## Related

- [Solution layers](solution-layers.md): the stacks that merging resolves
- [Form merging](../platform-component-types/form-merging.md): how the solution layers of a form merge
- [Option sets](../platform-component-types/option-sets.md) and
  [security roles](../platform-component-types/security-roles.md): rules of their own
- [Component types](../metadata/component-types.md): the component type definition that names the layer merge behavior
- [Labels](../metadata/labels.md): solution layers for each label
- [Solution operations](../changing/solution-operations.md): Overwrite Customizations for top-wins component types
