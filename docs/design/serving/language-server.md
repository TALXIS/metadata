# Language server

A language server tells an editor or a coding agent what is wrong while files change. It also lets them change the
workspace without knowing its file layout. The kernel supplies the language features as an
[API package](../../platform/glossary.md#behind-the-apis); the command line runs them as a language server process,
within the budget of [performance](../structure/performance.md). An editor such as VS Code connects to that process. The
command line, not the editor, is the entry point ([CL-3](command-line-and-build.md#cl-3)).

## Example

In the [support desk](../purpose.md#example), a developer renames the attribute `sd_priority` to `sd_urgency` in an
editor and has not saved yet. Within the budget, the language server reports the main form of tickets and the view
"Active tickets", which still name `sd_priority`. It offers the rename as a workspace edit that changes both.

## How it works

Each edit to an open document is a [draft](../../platform/glossary.md#draft). It builds a new metadata version and a
[metadata delta](../../platform/glossary.md#solutions-and-metadata) for this editor's language features only
([metadata versions](../layering/metadata-versions.md)), from which the language server refreshes diagnostics. A saved
document goes to the change feed.

| Feature | Behavior |
|---|---|
| Diagnostics | The diagnostics of the workspace, refreshed after each change |
| Completion | Where a reference is expected: entities, attributes, relationships, option sets and their values, forms and views, kinds of control |
| Navigation | From a reference to what it names, and from a component instance to everything that uses it |
| Hover | The effective value, and the solution layer it comes from |
| Workspace edits | The edits that apply where the cursor is |
| Rename | Follows the [dependencies](../layering/dependencies.md), references from outside a solution included |

## Rules

- <a id="ls-1"></a>LS-1 DO treat an open document, saved or not, as the content of its file. Diagnostics for the file on
  disk would describe what the person no longer sees
- <a id="ls-2"></a>LS-2 DO refresh the diagnostics of every file that depends on an edited file
- <a id="ls-3"></a>LS-3 DO return a workspace edit that the editor asked for as text edits for the editor to apply,
  never write files from the language server. A write to disk would overwrite changes the editor holds unsaved
- <a id="ls-4"></a>LS-4 DO offer completion and navigation across the whole workspace, dependencies included. A form
  often names attributes of an entity from another solution
- <a id="ls-5"></a>LS-5 DO give a coding agent the same diagnostics and workspace edits after each edit as an editor
  gets
- <a id="ls-6"></a>LS-6 DO keep the `version` that LSP requires for each open document. A workspace edit is checked by
  content hashes all the same ([WE-8](../changing/workspace-edits.md#we-8))
- <a id="ls-7"></a>LS-7 DO write a workspace edit from another client, such as an agent's `txc` command, to disk, and
  merge it into the buffer of an editor that holds the file unsaved through LSP `workspace/applyEdit`. Where the two
  touch the same lines, write it to disk only and tell the user

## Acceptance

- Renaming `sd_priority` in an unsaved editor reports the view "Active tickets" before the file is saved

## Related

- [Metadata versions](../layering/metadata-versions.md): how a change becomes a metadata delta
- [Diagnostics](../checking/diagnostics.md): what a diagnostic holds
- [Workspace edits](../changing/workspace-edits.md): the edits the language server offers
- [Performance and portability](../structure/performance.md): the budget from a change to its diagnostics
- [Command line and build](command-line-and-build.md): the entry point, which runs the language server
- [Platform overview](../../platform/overview.md#repositories): the repositories of the command line and the editor
  extension
