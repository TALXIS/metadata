# Workspace edits

A [workspace edit](../../platform/glossary.md#solutions-and-metadata) is one named change to a workspace, such as adding
an attribute to an entity or placing a control on a form. The kernel applies it to the metadata in memory and checks the
result before it writes any file. A library call, a command of the command line and a language server run the same
workspace edit. A person, a template and an AI agent therefore change a workload the same way.

## Example

The support desk team adds the attribute `sd_region` to account, an entity that Dataverse owns, and shows it on the main
form of account:

| Workspace edit | Parameters | What solution SupportDesk holds afterwards |
|---|---|---|
| Add an attribute | Entity `account`, logical name `sd_region`, attribute type string | `account` as a shell with only the attribute `sd_region` |
| Place a control | The main form of account, tab "Summary", attribute `sd_region` | The whole main form of account, as changed |

Neither workspace edit copies the other attributes, forms or views of account into the solution.

## How it works

### A workspace edit is data

A workspace edit is described as data: the component types it applies to, its parameters and what it produces. A command
line or an editor lists the workspace edits of each component type from these descriptions. A configured component type
gets the generic workspace edits with no code of its own ([CT-13](../metadata/component-types.md#ct-13)).

### The target solution

Each workspace edit changes one solution that the workspace builds, its target solution. A reference solution, such as
one of Dataverse's own, is read-only ([workspace](../loading-and-saving/workspace.md)).

### Extending what another solution owns

When a target solution changes a component instance that another solution owns, the workspace edit adds it the way
Dataverse exports an unmanaged solution (O12 in [solution operations](solution-operations.md#how-dataverse-does-it)):

| Component instance owned elsewhere | In the target solution |
|---|---|
| An entity | A shell, which names the entity but holds none of its properties, with only the attributes that the target solution adds or changes |
| A form | The whole form, as changed |

### Apply, check, write

A workspace edit changes the metadata first. The kernel validates the result in the same workspace. Only then does
[writing back](../loading-and-saving/writing-back.md) write the files the change requires.

## Rules

- <a id="we-1"></a>WE-1 DO describe a workspace edit as data: the component types it applies to, its parameters and what
  it produces. A command line or an editor then lists the workspace edits of every component type, configured ones
  included, with no code for any of them
- <a id="we-2"></a>WE-2 DO aim a workspace edit at one solution that the workspace builds, never at a reference
  solution. A reference solution is read-only and never deployed from the workspace, so a change to it is lost
- <a id="we-3"></a>WE-3 DO extend a component instance that another solution owns as Dataverse exports it from an
  unmanaged solution, never as a copy of the effective component instance. A copy adds solution layers that hide later
  updates from the owning solution
- <a id="we-4"></a>WE-4 DO apply a workspace edit to the metadata and validate the result in the same workspace before
  writing any file. A workspace edit that breaks the workload then leaves the files untouched

## Acceptance

- A workspace edit that the language server offers changes the workspace and returns text edits that touch only the
  files it must
- In one process, workspace edits create a solution with an entity, its attributes, a relationship, a form and a view.
  Further workspace edits add a security role, a plug-in step and an app module with a sitemap entry
- Adding the attribute `sd_region` to account leaves account in solution SupportDesk as a shell with that attribute only
- A workspace edit aimed at a reference solution is refused with a diagnostic, and no file changes

## Related

- [Workspace](../loading-and-saving/workspace.md): the solutions it builds and reference solutions
- [Writing back](../loading-and-saving/writing-back.md): how the files of a workspace edit are written
- [Solution operations](solution-operations.md): how Dataverse exports what another solution owns
- [Language server](../serving/language-server.md): workspace edits offered in an editor
- [Command line and build](../serving/command-line-and-build.md): workspace edits as commands
- [Diagnostics](../checking/diagnostics.md): the workspace edit a diagnostic names as its fix
