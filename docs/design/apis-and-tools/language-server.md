# Language server

A language server tells an editor or a coding agent what is wrong while files change. It also lets them change the
workspace without knowing its file layout. The kernel supplies the language features as an
[API package](../../platform/glossary.md#behind-the-apis), within the budget of
[performance](../structure/performance.md). TALXIS/cli runs them as a process
([language server process](https://github.com/TALXIS/cli/blob/master/docs/design/language-server-process.md)).

## Example

In the [support desk](../purpose.md#example), a developer renames the attribute `sd_priority` to `sd_urgency` in an
editor and has not saved yet. Within the budget, the language server reports the main form of tickets and the view
"Active tickets", which still name `sd_priority`. It offers the rename as a workspace edit that changes both.

## How it works

Each edit to an open document is a [draft](../../platform/glossary.md#draft). It builds a new metadata version and a
[metadata delta](../../platform/glossary.md#solutions-and-metadata), which only this editor's language features see
([draft, saved and published](../versions/draft-saved-and-published.md)). The language server refreshes diagnostics from
them. A saved document goes to the change feed.

| Feature | Behavior |
|---|---|
| Diagnostics | The diagnostics of the workspace, refreshed after each change |
| Completion | Where a reference is expected: entities, attributes, relationships, option sets and their values, forms and views, kinds of control |
| Navigation | From a reference to what it names, and from a component instance to everything that uses it |
| Hover | The effective value, and the solution layer it comes from |
| Workspace edits | The edits that apply where the cursor is |
| Rename | Follows the [dependencies](../dependencies/dependency-graph.md), references from outside a solution included |

## Rules

- <a id="ls-1"></a>LS-1 DO treat an open document, saved or not, as the content of its file. Diagnostics for the file on
  disk would describe what the person no longer sees
- <a id="ls-2"></a>LS-2 DO refresh the diagnostics of every file that depends on an edited file
- <a id="ls-3"></a>LS-3 DO return a workspace edit that an editor asks for as text edits, and write no file from the
  language features. A write to disk would overwrite changes the editor holds unsaved
- <a id="ls-4"></a>LS-4 DO offer completion and navigation across the whole workspace, dependencies included. A form
  often names attributes of an entity from another solution

## Acceptance

- Renaming `sd_priority` in an unsaved editor reports the view "Active tickets" before the file is saved

## Related

- [Metadata versions](../versions/metadata-versions.md): how a change becomes a metadata delta
- [Diagnostics](../checking/diagnostics.md): what a diagnostic holds
- [Workspace edits](../changing/workspace-edits.md): the edits the language server offers
- [Performance](../structure/performance.md): the budget from a change to its diagnostics
- [Language server process](https://github.com/TALXIS/cli/blob/master/docs/design/language-server-process.md) in
  TALXIS/cli: what an editor connects to, and what a coding agent gets
- [TALXIS repositories](../../platform/repositories.md#repositories): the repositories of the command line and the
  editor extension
