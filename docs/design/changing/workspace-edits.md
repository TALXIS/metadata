# Workspace edits

A [workspace edit](../../platform/glossary.md#solutions-and-metadata) is one named change to a workspace, such as adding
an attribute to an entity or placing a control on a form. The kernel applies it to the metadata in memory and checks the
result before it writes any file. A library call, a command of the command line and a language server run the same
workspace edit.

## Example

In the [support desk](../purpose.md#example), a vendor builds `SupportDeskData`, `SupportDeskLogic` and `SupportDeskUI`.
A customer runs them and adjusts them in a solution of its own, `CustomerDesk`, with the publisher prefix `cu_`
([vendor and customer repositories](../loading-and-saving/workspace.md#vendor-and-customer-repositories)):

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

### Workspace edits as data

A command line or an editor lists the workspace edits of each component type from their descriptions. A
configured component type gets the generic workspace edits with no code of its own
([CT-14](../metadata/component-types.md#ct-14)).

### The target solution

A workspace edit changes its [target solution](../../platform/glossary.md#solutions-and-metadata), one of the
[solutions being built](../../platform/glossary.md#solution-being-built), and sees the target's
[as-developed projection](../layering/solution-layers.md#as-developed-and-as-installed). A solution the workspace
depends on, such as one of Dataverse's own, is read-only ([workspace](../loading-and-saving/workspace.md)).

### Whole component instances and differences

What a workspace edit writes depends on what lies beneath the component instance in the target's as-developed
projection. In a Dataverse development environment it depends the same way on whether the component instance is managed:

| Beneath the component instance | The workspace edit changes | Dataverse's export of the same change |
|---|---|---|
| No [managed layer](../../platform/glossary.md#layers): the target solution creates it | Its whole source | The component instance is unmanaged, and every export writes it whole ([M36](../platform-component-types/form-sitemap-and-app-module-differences.md#how-dataverse-does-it)) |
| A managed layer of a solution beneath the target: a solution being built that is imported before it, or a solution the workspace depends on | The target solution's contribution, in the shape that [layer merge behaviors](../layering/merging.md#layer-merge-behaviors) gives for its component type: a difference for a form, for an entity a shell, which names the entity, holds none of its properties and holds only the attributes that change, the whole component instance for a view | The change goes into the unmanaged layer above the managed layers, and the export writes only that ([R12](../layering/merging.md#how-dataverse-does-it), [O12](solution-operations.md#how-dataverse-does-it)) |

### Applying a workspace edit

A workspace edit carries the content hashes ([MV-7](../layering/metadata-versions.md#mv-7)) of the component instances
it read and of those it changes. Applying it has three outcomes:

| Outcome | When |
|---|---|
| Applied | What it read is unchanged |
| Already applied | The workspace already equals what it would produce. A retry is then safe, with nothing stored |
| Refused as a conflict | Otherwise |

A developer's workspace edit changes the attribute `sd_priority`, and an agent's the attribute `sd_duedate`, both in
`Entity.xml` of `sd_ticket`. Neither read the attribute that the other changes, so both are applied.

## Rules

- <a id="we-1"></a>WE-1 DO describe a workspace edit as data: the component types it applies to, its parameters and what
  it produces
- <a id="we-2"></a>WE-2 DO refuse, with a diagnostic, a workspace edit aimed at a solution the workspace depends on
- <a id="we-3"></a>WE-3 DO write a change to a component instance with a managed layer beneath in the shape that
  Dataverse's export gives it ([the table](#whole-component-instances-and-differences)), never as a copy of the
  effective component instance. A copy adds solution layers that hide later updates of the solutions beneath
- <a id="we-4"></a>WE-4 DO apply a workspace edit to the metadata and validate the result in the same workspace before
  [writing back](../loading-and-saving/writing-back.md) changes any file
- <a id="we-5"></a>WE-5 DO change the whole source of a component instance that the target solution creates, with no
  managed layer beneath it
- <a id="we-6"></a>WE-6 DO refuse, with a diagnostic, a workspace edit to a component instance that only solutions above
  the target solution hold. The target's development environment does not have it
- <a id="we-7"></a>WE-7 DO carry in a workspace edit the content hashes of the component instances it read and of those
  it changes
- <a id="we-8"></a>WE-8 DO apply a workspace edit only when what it read is unchanged, answer "already applied" when the
  workspace already equals what it would produce, and refuse it as a conflict otherwise
- <a id="we-9"></a>WE-9 DO derive the values of new identity keys from the workspace edit and what it read, never at
  random. A dry run then predicts the values of the real run ([PR-15](../principles.md#pr-15))

## Acceptance

- A workspace edit that the language server offers changes the workspace and returns text edits that touch only the
  files and lines it must
- In one process, workspace edits create a solution with an entity, its attributes, a relationship, a form and a view.
  Further workspace edits add a security role, a plug-in step and an app module with a sitemap entry
- After the workspace edits of the example, `CustomerDesk` holds `sd_ticket` and `account` as shells, each with only the
  attribute it adds
- After the workspace edits of the example, the customer's workspace shows the effective main form of tickets. An
  environment shows the same after installing the vendor's PD package and then `CustomerDesk`, packed as managed from
  the source files

## Related

- [Workspace](../loading-and-saving/workspace.md): solutions being built and the solutions a workspace depends on
- [Writing back](../loading-and-saving/writing-back.md): how the files of a workspace edit are written
- [Solution operations](solution-operations.md): how Dataverse exports what another solution owns
- [Form, sitemap and app module differences](../platform-component-types/form-sitemap-and-app-module-differences.md):
  the difference that extends a form
- [Language server](../serving/language-server.md): workspace edits offered in an editor
- [Command line and build](../serving/command-line-and-build.md): workspace edits as commands
- [Diagnostics](../checking/diagnostics.md): the workspace edit a diagnostic names as its fix
