# Solution operations

A [solution operation](../../platform/glossary.md#solutions-and-metadata) is what an environment does with a whole
solution: import as install, update or upgrade, stage for upgrade, patch, uninstall or export. All but export change the
solutions the environment holds. The kernel performs each one on the state of an environment as Dataverse does. A local
environment then ends with the effective metadata that Dataverse would show.

## Example

The support desk is installed as the managed solution SupportDesk 1.0.0.0 in a test environment. Its next
solution version, 1.1.0.0, no longer contains the view "Old tickets":

| Operation with 1.1.0.0 | The view "Old tickets" afterwards |
|---|---|
| Update | Stays |
| Upgrade | Deleted, unless something else depends on it |
| Stage for upgrade | Stays until the upgrade is applied, then deleted |

A patch SupportDesk 1.0.1.0 could add the attribute `sd_priority` to tickets, but could not delete the view.

## How it works

### What each operation does

| Operation | Effect on the solution layers | Rows |
|---|---|---|
| Install | Adds a solution layer for every component instance of the solution, above what is installed | O01 |
| Update | Replaces the solution layers of the solution with those of the new solution version. Component instances that the new solution version lacks stay | O02 |
| Upgrade | As update, then deletes the component instances that the new solution version lacks, and rolls up the patches. Stage for upgrade holds the new solution version beside the old one until the upgrade is applied | O03, O04 |
| Patch | Adds or changes component instances of its parent solution. Removes nothing | O06 |
| Uninstall | Removes the solution layers of the solution. A component instance left with no solution layer is deleted; the rest resolve again from what remains. Refused while something outside the solution depends on one of its component instances | L11, O11 |
| Remove active customizations | Drops the unmanaged layer of one component instance, so the managed layers show through | O09 |

Upgrade and patch need the difference between two solution versions of one solution. Uninstall needs the
[dependency graph](../layering/dependencies.md).

### Refusals

An operation is refused for the causes Dataverse refuses it. An import is refused when a required component instance is
in neither the solution nor the environment ([D04](../layering/dependencies.md#how-dataverse-does-it)). A patch is
refused without its parent solution (O06). An uninstall is refused while something outside the solution depends on it
(O11).

### Workspace and environment

Solutions reach the solution layers in two ways, and the solution layers come out the same:

| Origin | Solution layers |
|---|---|
| Workspace | Declared: projects, solution nupkgs and references fix the solutions and their order, and the kernel computes the solution layers afresh |
| Environment | A history: solutions were installed, upgraded and removed one after another, and the solution layers are what that history left |

### The state of an environment

For an environment the kernel keeps what the next solution operation needs. For each installed solution that is its
solution version, its solution layers and the content it was installed from. With it an upgrade knows what to delete,
and an uninstall restores what lies beneath. An import can then process only the component instances that changed since
the last import, as Dataverse is assumed to (O15). The state is a value, which a process host saves and loads.

### What changes an environment

Only solution operations change the metadata of a test or production environment. Its
[deployed metadata](../../platform/glossary.md#solutions-and-metadata) then stays what the deployments made it
([user layers](../layering/user-layers.md)). A development environment also takes direct changes into its
[unmanaged layer](../../platform/glossary.md#layers), as Dataverse's does. Those changes are exported back to source
files.

## Rules

- <a id="so-1"></a>SO-1 DO refuse, with a diagnostic, an operation that the kernel can't reproduce faithfully, and never
  approximate it. An approximation leaves effective metadata that no Dataverse environment would have
- <a id="so-2"></a>SO-2 DO refuse an import for the causes Dataverse refuses it, such as a required component instance
  in neither the solution nor the environment, or a patch without its parent. A deployment the kernel let through would
  otherwise fail on Dataverse ([DP-5](../layering/dependencies.md#dp-5) covers uninstall)
- <a id="so-3"></a>SO-3 DO keep, for each environment, the state that the next solution operation needs, as a value that
  a process host saves and loads. Without the content a solution was installed from, an upgrade can't tell what to
  delete
- <a id="so-4"></a>SO-4 DO change the metadata of a test or production environment only through solution operations.
  Direct changes go only into the unmanaged layer of a development environment and are exported back to source files.
  Otherwise an environment drifts from what source control holds
- <a id="so-5"></a>SO-5 DO match the unique names of solutions without regard to case, as Dataverse is assumed to (O17).
  Otherwise `SupportDesk` and `supportdesk` install as two solutions where Dataverse sees one

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it). Open means that sources
disagree.

| Id | Behavior | Evidence |
|---|---|---|
| L11 | Uninstalling a managed solution brings the solution layer beneath into effect | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm) |
| L13 | A component instance has a state, its `componentstate`: published, unpublished, deleted or deleted unpublished | Documentation: [systemform](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/systemform) |
| O01 | Importing a managed solution adds its managed layer above those installed before | Documentation: [solution layers](https://learn.microsoft.com/power-platform/alm/solution-layers-alm) |
| O02 | Update: the newer solution replaces the installed one. Component instances that the newer solution lacks stay | Documentation: [update](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions) |
| O03 | Upgrade: as update, and component instances that the newer solution lacks are deleted. Patches are rolled up | Documentation: [update](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions) |
| O04 | Stage for upgrade installs the newer solution beside the older one, named with the suffix `_Upgrade`. Applying the upgrade deletes the older solution and its patches. A single-step upgrade uses no `_Upgrade` solution | Documentation: [update](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions) |
| O05 | A newer solution has a higher solution version | Open: [update](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions#understanding-version-numbers-for-updates) requires one, while [`pac solution import --skip-lower-version`](https://learn.microsoft.com/power-platform/developer/cli/reference/solution#pac-solution-import) implies that a lower one imports. A recording decides |
| O06 | A patch needs its parent solution, keeps the major and minor numbers of the parent's solution version and has a higher build or revision number. A patch adds and changes, and removes nothing | Documentation: [patches](https://learn.microsoft.com/power-platform/alm/create-patches-simplify-solution-updates) |
| O07 | Uninstalling a managed parent solution uninstalls its patches first, newest first. An unmanaged parent solution can be deleted only after its patches | Documentation: [patches](https://learn.microsoft.com/power-platform/alm/create-patches-simplify-solution-updates#delete-a-patch) |
| O08 | Overwrite Customizations removes the unmanaged changes to component instances of the solution, except merged ones and those with another managed layer above the solution's | Documentation: [update](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions#overwrite-customizations-option) |
| O09 | Removing the unmanaged layer of a component instance is refused when it is the only solution layer | Documentation: [remove an unmanaged layer](https://learn.microsoft.com/power-apps/maker/data-platform/solution-layers#remove-an-unmanaged-layer) |
| O10 | Managed component instances arrive published. Unmanaged changes to publishable component instances take effect when published | Documentation: [update](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions), [dependencies](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components) |
| O11 | Uninstalling a solution deletes its component instances and their data, and is refused while something depends on them | Documentation: [update](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions), [dependencies](https://learn.microsoft.com/power-platform/alm/dependency-tracking-solution-components) |
| O12 | A root component is included with all its subcomponents, with selected subcomponents only, or as a shell. Adding an existing entity to a solution preselects the parts with unmanaged changes | Documentation: [solutioncomponent](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/solutioncomponent), [segmented solutions](https://learn.microsoft.com/power-platform/alm/segmented-solutions-alm) |
| O13 | An import processes the component instances present in the solution, subcomponents included, and leaves the others as they are | Assumed |
| O14 | An import runs in one transaction. A failure leaves nothing behind | Assumed |
| O15 | An upgrade compares the newer solution with the previous one, which the environment keeps, and processes only the component instances that changed. It does not when Overwrite Customizations is set or the environment no longer has the previous solution zip. Which component types it compares is unknown | Assumed |
| O17 | The unique names of solutions match without regard to case | Assumed |

## Acceptance

- A change to one component instance reaches a development environment as an import of that component instance alone
- For every fixture recorded from an environment, each solution operation leaves the same effective metadata as it did
  there
- The kernel refuses a deployment that an environment would refuse, for the same cause, before it reaches an environment

## Related

- [Solution layers](../layering/solution-layers.md): the stack each operation changes
- [Dependencies](../layering/dependencies.md): what an uninstall and an upgrade must not break
- [Metadata versions](../layering/metadata-versions.md): delivering only what changed to a development environment
- [Solution messages](../serving/solution-messages.md): the requests that start these operations
- [Workspace](../loading-and-saving/workspace.md): the declared side of the same solution layers
- [User layers](../layering/user-layers.md): changes kept above the solution layers
