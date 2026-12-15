# Workspace edits

A [workspace edit](../../platform/glossary.md#solutions-and-metadata) is one named change to a workspace, such as adding
an attribute to an entity or placing a control on a form. The kernel applies it to the metadata in memory and checks the
result before it writes any file. A library call, a command of the command line and a language server run the same
workspace edit.

## Example

In the [support desk](../purpose.md#example), the team adds the attribute `sd_region` to account, which Dataverse owns,
and shows it on the main form of account:

| Workspace edit | Parameters | What solution SupportDesk holds afterwards |
|---|---|---|
| Add an attribute | Entity `account`, logical name `sd_region`, attribute type string | `account` as a shell with only the attribute `sd_region` |
| Place a control | The main form of account, tab "Summary", attribute `sd_region` | The difference for the main form of account: the control added to tab "Summary" |

Neither workspace edit copies the other attributes, forms or views of account into the solution.

## How it works

### Workspace edits as data

A command line or an editor lists the workspace edits of each component type from their descriptions. A
configured component type gets the generic workspace edits with no code of its own
([CT-14](../metadata/component-types.md#ct-14)).

### The target solution

A workspace edit changes its [target solution](../../platform/glossary.md#solutions-and-metadata), one of the solutions
the workspace builds. A [reference solution](../../platform/glossary.md#solutions-and-metadata), such as one of
Dataverse's own, is read-only ([workspace](../loading-and-saving/workspace.md)).

### Extending what another solution owns

A target solution can change a component instance that another solution owns. The workspace edit then adds it in the
shape that Dataverse's unmanaged export gives it ([O12](solution-operations.md#how-dataverse-does-it),
[M19](../layering/form-and-sitemap-differences.md#how-dataverse-does-it)):

| Component instance owned elsewhere | In the target solution |
|---|---|
| An entity | A shell, which names the entity but holds none of its properties, with only the attributes that the target solution adds or changes |
| A form | The difference against the form beneath, with its marks. Where the form beneath belongs to a solution the workspace builds, the whole form |

## Rules

- <a id="we-1"></a>WE-1 DO describe a workspace edit as data: the component types it applies to, its parameters and what
  it produces
- <a id="we-2"></a>WE-2 DO refuse, with a diagnostic, a workspace edit aimed at a reference solution. Aim each workspace
  edit at one solution that the workspace builds
- <a id="we-3"></a>WE-3 DO extend a component instance of another solution as Dataverse's unmanaged export holds it,
  never as a copy of the effective component instance. A copy adds solution layers that hide later updates of the owning
  solution
- <a id="we-4"></a>WE-4 DO apply a workspace edit to the metadata and validate the result in the same workspace before
  [writing back](../loading-and-saving/writing-back.md) changes any file

## Acceptance

- A workspace edit that the language server offers changes the workspace and returns text edits that touch only the
  files it must
- In one process, workspace edits create a solution with an entity, its attributes, a relationship, a form and a view.
  Further workspace edits add a security role, a plug-in step and an app module with a sitemap entry
- After the two workspace edits of the example, solution SupportDesk holds `account` as a shell with `sd_region` only.
  It holds the main form of account as a difference with the one control

## Related

- [Workspace](../loading-and-saving/workspace.md): the solutions it builds and reference solutions
- [Writing back](../loading-and-saving/writing-back.md): how the files of a workspace edit are written
- [Solution operations](solution-operations.md): how Dataverse exports what another solution owns
- [Form and sitemap differences](../layering/form-and-sitemap-differences.md): the difference that extends a form
- [Language server](../serving/language-server.md): workspace edits offered in an editor
- [Command line and build](../serving/command-line-and-build.md): workspace edits as commands
- [Diagnostics](../checking/diagnostics.md): the workspace edit a diagnostic names as its fix
