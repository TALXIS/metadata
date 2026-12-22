# Form merging

Several solutions can change one form, and the form in effect is the merge of their
[solution layers](../../platform/glossary.md#layers). A solution above a
[managed layer](../../platform/glossary.md#layers) holds a [difference](form-differences.md), which a merge applies to
the form beneath. This topic covers what each solution operation does to the merge, and where the parts that can't be
merged go.

## How it works

| Step | Effect |
|---|---|
| Installing as managed | Applies the difference to the form the environment has (M01). A difference for a form the environment lacks fails the import ([M31](form-differences-in-a-workspace.md#how-dataverse-does-it)) |
| Importing as unmanaged | Replaces the target's own unmanaged changes to the form with what the import holds, a difference merged over the managed layers or a whole form (M19) |
| Installing a patch | Applies the patch as M32 says |
| Changing a solution layer | Merges the solution layers above it onto it again (M23) |
| Uninstalling | Removes what that solution added, and nothing else (M25) |

## Rules

- <a id="fdm-1"></a>FDM-1 DO merge the unmanaged layer of a form over its managed layers section by section (M20)
- <a id="fdm-2"></a>FDM-2 DO put the component elements of a form that can't be merged on a conflicts tab (M12, M13),
  and report each one

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| M01 | A managed solution that changes a form with a managed layer beneath holds only its differences. Installing it merges them into the form of the solution layers beneath | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations) |
| M12 | Component elements of a form that cannot be merged go to a tab that Dataverse adds, "Conflicts Tab" | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#identifying-and-resolving-form-merge-conflicts) |
| M13 | The conflicts tab takes added sections and cells whose parent is gone. A modified node whose node beneath is gone is dropped, and its added descendants are kept. Other orphans are dropped | Observed |
| M19 | An unmanaged export of a form that is managed beneath writes a difference. Learn says that an unmanaged import of the difference merges it with the target's own unmanaged changes. A recording saw the import replace them instead: the form then held the managed layers merged with the difference only, and the target's own cells and section were gone. An unmanaged import of a whole form replaces the form of the unmanaged layer | Documentation: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#maintaining-unmanaged-solutions-and-customizations-for-an-existing-form-across-multiple-development-environments). Observed for the export, and for the replacement on import without Overwrite Customizations: recording of 9.2.26112, 2026-12. The documentation says it merges |
| M20 | The form in effect is the form of the unmanaged layer merged over the managed layers beneath it, section by section. An unmanaged change to a section conceals managed changes to that section, later updates included | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations) |
| M23 | When a solution layer changes, the solution layers above it are merged onto it again | Documentation: [introduction to solutions](https://learn.microsoft.com/dynamics365/customerengagement/on-premises/developer/introduction-solutions#conflict-resolution) |
| M25 | Uninstalling a managed solution removes only the component elements of a form that it brought | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations) |
| M27 | The new forms of an entity are interleaved with the existing ones in its list of forms | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations) |
| M32 | A patch whose form is whole is compared with the managed layer of its parent solution, ignoring earlier patches: a node of that managed layer which the patch lacks is removed, and a node that a patch adds can't be removed by a later patch. A patch whose form is a difference removes nothing | Documentation: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#creating-a-new-form-and-making-customizations-using-patches-and-upgrades), [patches over a managed form](https://learn.microsoft.com/power-platform/alm/form-alm#customizing-an-existing-managed-form-and-maintaining-it-using-patches-and-upgrades) |
| M45 | Marks in the form of the solution that created it make Dataverse add the conflicts tab (M12) when it imports the form over an existing one. Where the form doesn't exist, the import fails ([M31](form-differences-in-a-workspace.md#how-dataverse-does-it)) | Observed |

## Acceptance

- Applying the difference of a fixture recorded from an environment gives the form or sitemap the environment shows
- Installing a managed solution and uninstalling it again leaves the form as it was
- A patch whose form is whole removes a node of its parent solution's managed layer that the patch lacks. A patch whose
  form is a difference removes nothing
- An unmanaged import of a difference over a form with unmanaged changes gives the form that a recording of the same
  import shows

## Related

- [Form differences](form-differences.md): the marks and ordinals that a merge applies
- [Merging](../layering/merging.md): which component types merge their solution layers, and how
- [Solution layers](../layering/solution-layers.md): how the solution layers of a component instance stack
- [Solution operations](../changing/solution-operations.md): export, install, patch and uninstall
- [Labels](../metadata/labels.md): the labels of a form, which have solution layers of their own
