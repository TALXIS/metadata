# Merging

Merging decides what one component instance looks like when several [solution layers](../../platform/glossary.md#layers)
hold it. Its component type decides how, through its [layer merge behavior](../../platform/glossary.md#layers). For most
component types the top solution layer wins. Forms, sitemaps, app modules and ribbons combine their solution layers, and
option sets and security roles have rules of their own.

## Example

A team builds a support desk. Its solutions `SupportDesk` and `SupportDeskSla`, installed in that order, both hold three
component instances:

| Component instance | Layer merge behavior | `SupportDesk` | `SupportDeskSla` | Effective |
|---|---|---|---|---|
| The main form of tickets | Merged | Tab "General" with section "Details" | Adds section "SLA" to tab "General" | Both sections |
| The view "Active tickets" | Top wins | Columns title and priority | Columns title, priority and due date | The view of `SupportDeskSla` |
| The global option set `sd_prioritylevel` | Combined options | Low, Normal, High | Adds Critical | All four options |

Uninstalling `SupportDeskSla` removes the section "SLA", brings back the view with two columns, and leaves three
options.

## How it works

### Layer merge behaviors

| Layer merge behavior | Component types | The effective component instance |
|---|---|---|
| Top wins | Every component type not listed below, configured component types included | The top solution layer that holds it |
| Merged | Forms, sitemaps, app modules, ribbons | The solution layers combined. For forms and sitemaps, the differences of the upper solution layers are applied to the lowest ([form and sitemap differences](form-and-sitemap-differences.md)) |
| Combined options | Option sets | Every option of every managed layer. Uninstalling a solution restores the options as they were |
| By kind of role | Security roles | A custom security role: the imported one replaces it. A predefined one: privileges added by hand are dropped, and changed privilege levels are kept |
| By language | Labels | Each label has its own solution layers ([labels](../metadata/labels.md)) |

The component type definition of each component type names its layer merge behavior
([CT-15](../metadata/component-types.md#ct-15)). Dataverse documents top wins for every component type except forms,
sitemaps and app modules (T07). A configured component type is assumed to be top wins (T03). Both rows are in
[component types](../metadata/component-types.md#how-dataverse-does-it).

### Overwrite Customizations

An import can ask to overwrite customizations. It then removes unmanaged changes to the component instances of the
solution ([solution operations](../changing/solution-operations.md)). Merged component instances are exempt: an imported
form merges with every solution layer the form has, its unmanaged layer included.

## Rules

- <a id="mg-1"></a>MG-1 DO use top wins for every component type that the table above doesn't list,
  configured component types included. Dataverse documents top wins as the behavior of every other component type, and
  another behavior would give results that no environment shows
- <a id="mg-2"></a>MG-2 DO combine the options of an option set from every managed layer, and restore the options
  beneath when a solution is uninstalled. With top wins, installing a solution would drop options that records of other
  solutions still hold
- <a id="mg-3"></a>MG-3 DO let an import replace a custom security role, and merge a predefined one: drop the privileges
  added by hand, keep the changed privilege levels. Treating both kinds alike loses either the publisher's privileges or
  the administrator's privilege levels
- <a id="mg-4"></a>MG-4 DO leave merged component instances out of Overwrite Customizations. Dataverse merges an
  imported form with its unmanaged layer instead, so removing that unmanaged layer loses changes that an environment
  keeps

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| R02 | Ribbons merge too, but how ribbon differences of several solution layers combine is not documented | Open: [update](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions#overwrite-customizations-option) lists ribbons as merged, [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm#merge-behavior) names only app modules, forms and sitemaps |
| R03 | Every option that a managed solution gives an option set is available. Uninstalling the solution returns the options to their original state | Documentation: [merge](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-choice-columns-options) |
| R04 | An import replaces the privileges of a custom security role with those of the imported solution | Documentation: [merge](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#replace-behavior-for-custom-security-roles) |
| R05 | An import of a predefined security role removes the privileges added by hand and keeps the changed privilege levels | Documentation: [merge](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-behavior-for-predefined-security-roles) |
| R08 | How the solution layers of an app module combine. Learn says only that they merge | Open: not documented, and no recording |
| M26 | Overwrite Customizations does not affect the component types that merge: forms, sitemaps, ribbons and app modules | Documentation: [update](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions#overwrite-customizations-option), [merge](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations) |

## Acceptance

- Installing `SupportDeskSla` over `SupportDesk` gives the effective form, view and option set of the example.
  Uninstalling it gives back those of `SupportDesk`
- An import with Overwrite Customizations over a form that has an unmanaged change keeps the change
- Importing a predefined security role keeps a changed privilege level and drops a privilege added by hand
- App modules and ribbons resolve as fixtures recorded from an environment say they do

## Related

- [Solution layers](solution-layers.md): the stacks that merging resolves
- [Form and sitemap differences](form-and-sitemap-differences.md): how forms and sitemaps merge
- [Component types](../metadata/component-types.md): the component type definition that names the layer merge behavior
- [Labels](../metadata/labels.md): solution layers for each label
- [Solution operations](../changing/solution-operations.md): Overwrite Customizations for top-wins component types
