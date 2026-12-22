# The target solution

A [workspace edit](workspace-edits.md) changes its [target solution](../../platform/glossary.md#solutions-and-metadata),
one of the [solutions being built](../../platform/glossary.md#solution-being-built), and sees the target's
[as-developed projection](../layering/as-developed-and-as-installed.md#as-developed-and-as-installed). A solution the
workspace depends on, such as one of Dataverse's own, is read-only ([workspace](../workspace/workspace.md)).

## Example

In the [support desk](../purpose.md#example), a vendor builds `SupportDeskData`, `SupportDeskLogic` and `SupportDeskUI`.
A customer runs them and adjusts them in a solution of its own, `CustomerDesk`, with the publisher prefix `cu_`
([vendor and customer repositories](../workspace/workspace-dependencies.md#vendor-and-customer-repositories)):

| Repository and target solution | Workspace edit | What the target solution holds afterwards |
|---|---|---|
| The vendor's, `SupportDeskData` | Add the attribute `sd_priority` to `sd_ticket` | `sd_ticket` whole, with the attribute |
| The vendor's, `SupportDeskUI` | Add tab "General" with a control for `sd_priority` to the main form of tickets | The difference for the main form of tickets, which `SupportDeskData` creates: the tab, marked `solutionaction="Added"` |
| The customer's, `CustomerDesk` | Add the attribute `cu_contract` to `sd_ticket` | `sd_ticket` as a shell with only the attribute `cu_contract` |
| The customer's, `CustomerDesk` | Add the attribute `cu_region` to `account`, which Dataverse's system layer defines | `account` as a shell with only the attribute `cu_region` |
| The customer's, `CustomerDesk` | Place a control for `cu_contract` on tab "General" of the main form of tickets | The difference for the main form of tickets: the cell of the control, marked `solutionaction="Added"` |

No workspace edit copies into its target solution a component instance that it does not change, nor the whole form of a
solution beneath.

## How it works

What a workspace edit writes depends on what lies beneath the component instance in the target's as-developed
projection. In a Dataverse development environment it depends the same way on whether the component instance is managed:

| Beneath the component instance | The workspace edit changes | Dataverse's export of the same change |
|---|---|---|
| No [managed layer](../../platform/glossary.md#layers): the target solution creates it | Its whole source | The component instance is unmanaged, and every export writes it whole ([M36](../platform-component-types/form-differences-in-a-workspace.md#how-dataverse-does-it)) |
| A managed layer of a solution beneath the target: a solution being built that is imported before it, or a solution the workspace depends on | The target solution's contribution, in the shape that [layer merge behaviors](../layering/merging.md#layer-merge-behaviors) gives for its component type. A form gets a difference; an entity a shell with none of its properties and only the attributes that change; a view the whole component instance | The change goes into the unmanaged layer above the managed layers, and the export writes only that ([R12](../layering/merging.md#how-dataverse-does-it), [O12](solution-operations.md#how-dataverse-does-it)) |

## Rules

- <a id="tgt-1"></a>TGT-1 DO require every workspace edit to name its target solution, even where one solution is being
  built. Write only into that solution's source files. A guess can put a component instance into the wrong solution
- <a id="tgt-2"></a>TGT-2 DO refuse, with a diagnostic, a workspace edit aimed at a solution the workspace depends on
- <a id="tgt-3"></a>TGT-3 DO refuse, with a diagnostic, a workspace edit to a component instance that only solutions
  above the target solution hold. The target's development environment does not have it
- <a id="tgt-4"></a>TGT-4 DO change the whole source of a component instance that the target solution creates, with no
  managed layer beneath it
- <a id="tgt-5"></a>TGT-5 DO write a change to a component instance with a managed layer beneath in the shape that
  Dataverse's export gives it ([the table](#how-it-works)), never as a copy of the effective component instance. A copy
  adds solution layers that hide later updates of the solutions beneath

## Acceptance

- After the workspace edits of the example, `CustomerDesk` holds `sd_ticket` and `account` as shells, each with only the
  attribute it adds
- After the workspace edits of the example, the customer's workspace shows the effective main form of tickets. An
  environment shows the same after installing the vendor's PD package and then `CustomerDesk`, packed as managed from
  the source files

## Related

- [Workspace edits](workspace-edits.md): how a workspace edit is described and applied
- [As developed and as installed](../layering/as-developed-and-as-installed.md): the projection that the target solution
  sees
- [Workspace dependencies](../workspace/workspace-dependencies.md): the solutions a workspace depends on, and vendor and
  customer repositories
- [Merging](../layering/merging.md): what each layer merge behavior writes over a managed layer
- [Form differences](../platform-component-types/form-differences.md): the difference that extends a form
- [Solution operations](solution-operations.md): how Dataverse exports what another solution owns
