# Language server

A language server tells an editor or a coding agent what is wrong while files change. It also lets them change the
workspace without knowing its file layout. The kernel supplies the language features as an
[API package](../../platform/glossary.md#behind-the-apis); the command line runs them as a language server process. The
language server is the first [process host](../../platform/glossary.md#user-interface) that runs the whole path from a
change to its consequences, within the budget of [performance](../structure/performance.md).

## Example

A team builds a support desk. A developer renames the attribute `sd_priority` to `sd_urgency` in an editor and has not
saved yet. Within the budget, the language server reports the main form of tickets and the view "Active tickets", which
still name `sd_priority`. It offers the rename as a workspace edit that changes both.

## How it works

An open document overlays its file, saved or not, and every edit is a change. The change produces a new metadata version
and a [metadata delta](../../platform/glossary.md#solutions-and-metadata)
([metadata versions](../layering/metadata-versions.md)). The diagnostics of every file that depends on the change are
then refreshed.

| Feature | Behavior |
|---|---|
| Diagnostics | For the edited file and for every file whose diagnostics depend on it |
| Completion | Where a reference is expected: entities, attributes, relationships, option sets and their values, forms and views, kinds of control |
| Navigation | From a reference to what it names, and from a component instance to everything that uses it, across solutions and into reference solutions |
| Hover | The effective value, and the solution layer it comes from |
| Workspace edits | Offered where they apply, returned as text edits for the editor to apply |
| Rename | Follows the [dependencies](../layering/dependencies.md), references from outside a solution included |

An editor extension in its own repository starts the language server when it finds a solution manifest
([platform overview](../../platform/overview.md)).

## Rules

- <a id="ls-1"></a>LS-1 DO treat an open document, saved or not, as the content of its file. Diagnostics for the file on
  disk would describe what the person no longer sees
- <a id="ls-2"></a>LS-2 DO refresh the diagnostics of every file that depends on an edited file. Otherwise a rename
  leaves the forms and views that still use the old name without an error
- <a id="ls-3"></a>LS-3 DO return a workspace edit as text edits for the editor to apply, never write files from the
  language server. A write to disk would overwrite changes the editor holds unsaved
- <a id="ls-4"></a>LS-4 DO offer completion and navigation across the whole workspace, dependencies included. A form
  often names attributes of an entity from another solution
- <a id="ls-5"></a>LS-5 DO give a coding agent the same diagnostics and workspace edits after each edit as an editor
  gets. An agent without an editor would otherwise learn of a mistake only at import

## Acceptance

- An edit to a file, saved or not, refreshes its diagnostics and those of every file that depends on it within the
  budget
- Completion in the main form of tickets offers the entities and attributes of the whole workspace, dependencies
  included
- A coding agent gets the same diagnostics after each edit as an editor does
- Renaming `sd_priority` in an unsaved editor reports the view "Active tickets" before the file is saved

## Related

- [Metadata versions](../layering/metadata-versions.md): how a change becomes a metadata delta
- [Diagnostics](../checking/diagnostics.md): what a diagnostic holds
- [Workspace edits](../changing/workspace-edits.md): the edits the language server offers
- [Performance and portability](../structure/performance.md): the budget from a change to its diagnostics
- [TALXIS/cli](https://github.com/TALXIS/cli): the language server process
