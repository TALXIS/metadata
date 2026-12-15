# Workspace edits

A [workspace edit](../../platform/glossary.md#solutions-and-metadata) is one named change to a workspace, such as adding
an attribute to an entity or placing a control on a form. The kernel applies it to the metadata in memory and checks the
result before it writes any file. A library call, a command of the command line and a language server run the same
workspace edit.

## Example

In the [support desk](../purpose.md#example), a vendor builds `SupportDesk`. A customer runs it and adjusts it in a
solution of its own, `CustomerDesk`, with the publisher prefix `cu_`
([vendor and customer repositories](../loading-and-saving/workspace.md#vendor-and-customer-repositories)):

| Repository | Workspace edit | What the target solution holds afterwards |
|---|---|---|
| The vendor's, target `SupportDesk` | Place a control for `sd_priority` on tab "General" of the main form of tickets | The whole main form of tickets, with the control |
| The customer's, target `CustomerDesk` | Add the attribute `cu_contract` to `sd_ticket` | `sd_ticket` as a shell with only the attribute `cu_contract` |
| The customer's, target `CustomerDesk` | Place a control for `cu_contract` on tab "General" of the main form of tickets | The difference for the main form of tickets: the cell of the control, marked `solutionaction="Added"` |

No workspace edit of the customer copies the attributes, forms or views of `SupportDesk` into `CustomerDesk`.

## How it works

### Workspace edits as data

A command line or an editor lists the workspace edits of each component type from their descriptions. A
configured component type gets the generic workspace edits with no code of its own
([CT-14](../metadata/component-types.md#ct-14)).

### The target solution

A workspace edit changes its [target solution](../../platform/glossary.md#solutions-and-metadata), one of the
[solutions being built](../../platform/glossary.md#solution-being-built). A solution the workspace depends on, such as
one of Dataverse's own, is read-only ([workspace](../loading-and-saving/workspace.md)).

### Whole component instances and differences

What a workspace edit writes depends on what lies beneath the component instance in the
[as-developed projection](../layering/solution-layers.md#as-developed-and-as-installed). In a Dataverse development
environment it depends the same way on whether the component instance is managed:

| Beneath the component instance | The workspace edit changes | Dataverse's export of the same change |
|---|---|---|
| No [managed layer](../../platform/glossary.md#layers): only solutions being built hold it | Its whole source | The component instance is unmanaged, and every export writes it whole ([M36](../layering/form-and-sitemap-differences.md#how-dataverse-does-it)) |
| A managed layer of a solution the workspace depends on | The target solution's contribution, in the shape that [layer merge behaviors](../layering/merging.md#layer-merge-behaviors) gives for its component type: a difference for a form, a shell with the changed parts for an entity, the whole component instance for a view | The change goes into the unmanaged layer above the managed layers, and the export writes only that ([R12](../layering/merging.md#how-dataverse-does-it), [O12](solution-operations.md#how-dataverse-does-it)) |

## Rules

- <a id="we-1"></a>WE-1 DO describe a workspace edit as data: the component types it applies to, its parameters and what
  it produces
- <a id="we-2"></a>WE-2 DO refuse, with a diagnostic, a workspace edit aimed at a solution the workspace depends on. Aim
  each workspace edit at one solution being built
- <a id="we-3"></a>WE-3 DO write a change to a component instance with a managed layer beneath in the shape that
  Dataverse's export gives it ([the table](#whole-component-instances-and-differences)), never as a copy of the
  effective component instance. A copy adds solution layers that hide later updates of the solutions beneath
- <a id="we-4"></a>WE-4 DO apply a workspace edit to the metadata and validate the result in the same workspace before
  [writing back](../loading-and-saving/writing-back.md) changes any file
- <a id="we-5"></a>WE-5 DO apply a workspace edit to the whole source of a component instance with no managed layer
  beneath, in each solution being built that holds it ([SL-2](../layering/solution-layers.md#sl-2))

## Acceptance

- A workspace edit that the language server offers changes the workspace and returns text edits that touch only the
  files and lines it must
- In one process, workspace edits create a solution with an entity, its attributes, a relationship, a form and a view.
  Further workspace edits add a security role, a plug-in step and an app module with a sitemap entry
- After the workspace edits of the example, the customer's workspace shows the effective main form of tickets that an
  environment shows after installing `SupportDesk` and then `CustomerDesk`, both as managed solution zips packed from
  the source files

## Related

- [Workspace](../loading-and-saving/workspace.md): solutions being built and the solutions a workspace depends on
- [Writing back](../loading-and-saving/writing-back.md): how the files of a workspace edit are written
- [Solution operations](solution-operations.md): how Dataverse exports what another solution owns
- [Form and sitemap differences](../layering/form-and-sitemap-differences.md): the difference that extends a form
- [Language server](../serving/language-server.md): workspace edits offered in an editor
- [Command line and build](../serving/command-line-and-build.md): workspace edits as commands
- [Diagnostics](../checking/diagnostics.md): the workspace edit a diagnostic names as its fix
