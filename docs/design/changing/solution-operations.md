# Solution operations

A [solution operation](../../platform/glossary.md#solutions-and-metadata) is what an environment does with a whole
solution: install, update, upgrade, stage for upgrade, patch, uninstall, publish or export. Removing the unmanaged layer
of one component instance is here too. All but export change the metadata of the environment. The kernel performs each
one on the [state of an environment](state-of-an-environment.md), as Dataverse does.

## Example

In the [support desk](../purpose.md#example), the managed solution SupportDesk 1.0.0.0 is installed in a test
environment. Its next solution version, 1.1.0.0, no longer contains the view "Old tickets":

| Operation with 1.1.0.0 | The view "Old tickets" afterwards |
|---|---|
| Update | Stays |
| Upgrade | Deleted. If something else needs it, the upgrade fails (O20) |
| Stage for upgrade | Stays until the upgrade is applied, then deleted |

A patch SupportDesk 1.0.1.0 can add the attribute `sd_priority` to tickets, but can't delete the view.

## How it works

| Operation | Effect on the solution layers | Rows |
|---|---|---|
| Install | Adds a managed layer for every component instance of the solution, where the [order of solution layers](../layering/solution-layer-order.md#how-it-works) puts it | [L18](../layering/solution-layer-order.md#how-dataverse-does-it) |
| Update | Replaces the solution layers of the solution in place with those of the new solution version. Component instances that the new solution version lacks stay | O02 |
| Upgrade | As update, then deletes the component instances that the new solution version lacks, and rolls up the patches | O03, O20 |
| Stage for upgrade | Holds the new solution version beside the old one, as a [holding solution](../../platform/glossary.md#solutions-and-metadata), until the upgrade is applied | O04 |
| Patch | Adds or changes component instances of its parent solution. Deletes none | O06 |
| Uninstall | Removes the solution layers of the solution, and deletes what [uninstalling and deleting](../layering/uninstalling-and-deleting.md) says | L11, [L07](../layering/uninstalling-and-deleting.md#how-dataverse-does-it) |
| Remove the unmanaged layer | Drops the unmanaged layer of one component instance, so the managed layers show through | O09, [S13](../apis-and-tools/solution-messages.md#how-dataverse-does-it) |
| Publish | Makes the unmanaged changes to publishable component instances take effect | O10, O21, L13 |
| Export | Changes nothing. Writes the solution as a solution zip, managed or unmanaged, with its missing dependencies. A component instance with a managed layer beneath is written as [layer merge behaviors](../layering/merging.md#layer-merge-behaviors) says, a form as a difference | [D03](../dependencies/dependencies-between-solutions.md#how-dataverse-does-it), [R12](../layering/merging.md#how-dataverse-does-it) |

Upgrade and patch need the difference between two solution versions of one solution. Uninstall needs the
[dependency graph](../dependencies/dependency-graph.md). The
[order of solution layers](../layering/solution-layer-order.md#how-it-works)
explains how a workspace declares solution layers and how an environment's history leaves them.

## Rules

- <a id="so-1"></a>SO-1 DO refuse, with a diagnostic, an operation that the kernel can't reproduce faithfully
  ([COD-5](../../contributing/code-changes.md#cod-5))
- <a id="so-2"></a>SO-2 DO refuse an operation where Dataverse refuses it, as rows
  [D04 and D06](../dependencies/dependencies-between-solutions.md#how-dataverse-does-it),
  [S07 to S09](../apis-and-tools/solution-messages.md#how-dataverse-does-it), O19 and
  [L07](../layering/uninstalling-and-deleting.md#how-dataverse-does-it) describe. Refusals for what depends on a
  component instance follow [DPS-4](../dependencies/dependencies-between-solutions.md#dps-4)
- <a id="so-4"></a>SO-4 DO change the [deployed metadata](../../platform/glossary.md#solutions-and-metadata) of a test
  or production environment only through solution operations. Take direct changes only into the
  [unmanaged layer](../../platform/glossary.md#layers) of a development environment
- <a id="so-5"></a>SO-5 DO match the unique names of solutions without regard to case (O17)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| L11 | Uninstalling a managed solution brings the solution layer beneath into effect | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm) |
| L13 | A component instance has a state, its `componentstate`: published, unpublished, deleted or deleted unpublished | Documentation: [systemform](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/systemform) |
| O02 | Update: the newer solution replaces the installed one. Component instances that the newer solution lacks stay | Documentation: [update](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions) |
| O03 | Upgrade: as update, and component instances that the newer solution lacks are deleted. Patches are rolled up | Documentation: [update](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions) |
| O04 | Stage for upgrade installs the newer solution beside the older one, named with the suffix `_Upgrade`. Applying the upgrade deletes the older solution and its patches. A single-step upgrade uses no `_Upgrade` solution | Documentation: [update](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions) |
| O05 | An update with a lower solution version than the installed one imports. An upgrade needs a higher one ([S08](../apis-and-tools/solution-messages.md#how-dataverse-does-it)) | Observed |
| O06 | A patch keeps the major and minor numbers of its parent's solution version and has a higher build or revision number. An import of a patch whose solution version is lower than the installed parent's fails. A patch adds and changes component instances, and deletes none | Documentation: [patches](https://learn.microsoft.com/power-platform/alm/create-patches-simplify-solution-updates), [error 80048539](https://learn.microsoft.com/troubleshoot/power-platform/dataverse/working-with-solutions/error-code-80048539-when-importing-solution-patch) |
| O07 | Uninstalling a managed parent solution uninstalls its patches first, newest first. An unmanaged parent solution can be deleted only after its patches | Documentation: [patches](https://learn.microsoft.com/power-platform/alm/create-patches-simplify-solution-updates#delete-a-patch) |
| O08 | Overwrite Customizations removes the unmanaged changes to component instances of the solution, except merged ones and those with another managed layer above the solution's | Documentation: [update](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions#overwrite-customizations-option), [merge form customizations](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations) |
| O09 | Removing the unmanaged layer of a component instance is refused when it is the only solution layer | Documentation: [remove an unmanaged layer](https://learn.microsoft.com/power-apps/maker/data-platform/solution-layers#remove-an-unmanaged-layer) |
| O10 | Managed component instances arrive published. Unmanaged changes to publishable component instances take effect when published | Documentation: [update](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions), [dependencies](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components) |
| O11 | Uninstalling a solution deletes its component instances and their data | Documentation: [update](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions) |
| O12 | A root component is included with all its subcomponents, with selected subcomponents only, or as a shell. Adding an existing entity to a solution preselects the parts with unmanaged changes | Documentation: [solutioncomponent](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponent), [segmented solutions](https://learn.microsoft.com/power-platform/alm/segmented-solutions-alm) |
| O13 | An import processes the component instances present in the solution, subcomponents included, and leaves the others as they are. An entity included as a shell imports only the parts it includes | Observed |
| O14 | An import runs in one transaction. A failure leaves nothing behind | Observed: [making solution imports fast](https://blog.networg.com/making-solution-imports-fast/) |
| O17 | The unique names of solutions match without regard to case | Assumed |
| O19 | A solution that has patches can't be updated directly. While a holding solution of the solution exists, a new update, upgrade or patch is refused | Documentation for the holding solution: [upgrade fails due to a pending upgrade](https://learn.microsoft.com/troubleshoot/power-platform/dataverse/working-with-solutions/upgrade-fails-pending-upgrade); observed for patches |
| O20 | Applying an upgrade fails when another component instance, such as a view or a copy of a form that the customer created, needs a component instance that the upgrade would delete | Documentation: [removing dependencies](https://learn.microsoft.com/power-platform/alm/removing-dependencies#actions-to-remove-a-managed-dependency) |
| O21 | A configured component type is publishable where its entity says so. A managed import publishes its component instances without a publish message, and drops their unpublished changes. Publishing goes forward only, and publishing a parent publishes its parent-child children too | Observed |

## Acceptance

- For every fixture recorded from an environment, each solution operation leaves the same effective metadata as it did
  there

## Related

- [The state of an environment](state-of-an-environment.md): what the kernel keeps for the next solution operation
- [Solution layers](../layering/solution-layers.md): the stack each operation changes
- [Uninstalling and deleting](../layering/uninstalling-and-deleting.md): what an uninstall and an upgrade leave
- [Dependencies between solutions](../dependencies/dependencies-between-solutions.md): what an uninstall and an upgrade
  must not break
- [Solution messages](../apis-and-tools/solution-messages.md): the requests that start these operations
- [Syncing with a development environment](https://github.com/TALXIS/cli/blob/master/docs/design/environments/syncing-with-a-development-environment.md)
  in TALXIS/cli: delivering only what changed, and pulling direct changes back to source files
