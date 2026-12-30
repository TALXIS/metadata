# Workspace edits

A [workspace edit](../../platform/glossary.md#solutions-and-metadata) is one named change to a workspace, such as adding
an attribute to an entity or placing a control on a form. The kernel applies it to the metadata in memory and checks the
result before it writes any file. A library call, a command of the command line and a language server run the same
workspace edit.

## How it works

### Workspace edits as data

A command line or an editor lists the workspace edits of each component type from their descriptions. A
configured component type gets the generic workspace edits with no code of its own
([CLS-7](../metadata/component-types-in-csharp.md#cls-7)).

### Applying a workspace edit

A workspace edit carries the content hashes ([MV-7](../versions/metadata-versions.md#mv-7)) of the component instances
it read and of those it changes ([WE-7](#we-7)). Applying it has three outcomes ([WE-8](#we-8)):

| Outcome | When |
|---|---|
| Applied | What it read is unchanged |
| Already applied | The workspace already equals what it would produce. A retry is then safe, with nothing stored |
| Refused as a conflict | Otherwise |

In the [support desk](../purpose.md#example), a developer's workspace edit changes the attribute `sd_priority`, and an
agent's the attribute `sd_duedate`, both in `Entity.xml` of `sd_ticket`. Neither read the attribute that the other
changes, so both are applied.

## Rules

- <a id="we-1"></a>WE-1 DO describe a workspace edit as data: the component types it applies to, its parameters and what
  it produces
- <a id="we-4"></a>WE-4 DO apply a workspace edit to the metadata and validate the result in the same workspace before
  [writing back](../formats/writing-back.md) changes any file
- <a id="we-7"></a>WE-7 DO carry in a workspace edit the content hashes of the component instances it read and of those
  it changes
- <a id="we-8"></a>WE-8 DO apply a workspace edit, answer "already applied" or refuse it as a conflict, as
  [Applying a workspace edit](#applying-a-workspace-edit) says
- <a id="we-9"></a>WE-9 DO derive the values of new identity keys from the workspace edit and what it read, never at
  random. A dry run then predicts the values of the real run ([PR-15](../principles.md#pr-15))

## Acceptance

- A workspace edit that the language server offers changes the workspace and returns text edits that touch only the
  files and lines it must
- In one process, workspace edits create a solution with an entity, its attributes, a relationship, a form and a view.
  Further workspace edits add a security role, a plug-in step and an app module with a sitemap entry

## Related

- [The target solution](target-solution.md): which solution a workspace edit changes, and what it writes there
- [Writing back](../formats/writing-back.md): how the files of a workspace edit are written
- [Language server](../apis-and-tools/language-server.md): workspace edits offered in an editor
- [Command line and build](../apis-and-tools/command-line-and-build.md): workspace edits as commands
- [Diagnostics](../checking/diagnostics.md): the workspace edit a diagnostic names as its fix
