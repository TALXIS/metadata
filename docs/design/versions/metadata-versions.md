# Metadata versions

The kernel tells two states of metadata apart by their
[metadata versions](../../platform/glossary.md#solutions-and-metadata). A metadata version is one immutable state of the
[effective metadata](../../platform/glossary.md#solutions-and-metadata): what the solutions of a workspace amount to
once layered.

Each change builds a new metadata version and a [metadata delta](../../platform/glossary.md#solutions-and-metadata): the
component instances added, changed or removed. The metadata deltas form the [change feed](change-feed.md), which
consumers follow instead of reloading everything. The kernel also [compares any two states](comparing-states.md), and
turns a metadata delta into a [solution for a development environment](../changing/delta-solutions.md).

## Example

In the [support desk](../purpose.md#example), a developer changes the display name of `sd_priority` in a source file and
saves it. The kernel builds metadata version 42 with this metadata delta:

| Component instance | Change |
|---|---|
| Attribute `sd_priority` of the entity `sd_ticket` | Display name changed |

## How it works

### A chain of immutable metadata versions

The kernel holds metadata as a chain of immutable metadata versions. A change builds the next metadata version, which
shares every component instance the change didn't touch ([MV-13](#mv-13)). Git commits share unchanged files the same
way. A reader keeps reading its metadata version while the next one is built. Building a metadata version also gives its
metadata delta: the component instances it replaced ([MV-14](#mv-14)).

### Changes

A change is anything that alters what a solution contributes. Every change enters the core the same way, as
[contribution changes](../../platform/glossary.md#contribution-change): a component instance of a solution added,
changed or removed ([MV-15](#mv-15)). The core reads no file. The process host takes the text of each file as a
[text snapshot](../../platform/glossary.md#text-snapshot), and the format package turns it into contribution changes
([FM-15](../formats/format-packages.md#fm-15)).

Files come in this way, whether saved, open in an editor, changed by another tool or by a Git branch switch. So do
workspace edits from `txc`, calls to the backend's API, a pull from an environment, and installed or removed solutions.
A refreshed [capture](../../platform/glossary.md#capture), which loads the metadata of an environment again, comes in
the same way. For a changed component instance, the metadata delta also says what changed in it.

## Rules

- <a id="mv-1"></a>MV-1 DO make each state of the effective metadata a metadata version, and answer what changed since a
  given metadata version
- <a id="mv-2"></a>MV-2 DO recompute only what a change touches: its stacks of solution layers, their dependency graph
  edges and the validation rules that read them. A full recomputation, or a reload from disk, can't meet the budgets in
  [performance](../structure/performance.md)
- <a id="mv-3"></a>MV-3 DO build one whole metadata version from all contribution changes handed over together, such as
  those of several edited files or a workspace edit
- <a id="mv-4"></a>MV-4 DO let a reader read one metadata version, with no lock, for as long as it reads, never a
  mixture of two
- <a id="mv-5"></a>MV-5 DO keep the last readable state of a component instance whose source file became unreadable, and
  report a diagnostic. A half-typed file would otherwise delete the component instance
- <a id="mv-6"></a>MV-6 DO stop every step of a change, from reading a file to its diagnostics, where its output equals
  the previous metadata version's. A change that leaves the metadata equal, such as a file rewritten with the same
  content, builds no metadata version
- <a id="mv-7"></a>MV-7 DO give every component instance a content hash of its metadata, independent of the format it
  was read from. Equal component instances are then found without a structural comparison, also across formats
- <a id="mv-13"></a>MV-13 DO build a change as the next metadata version, never by changing one that exists. The next
  metadata version shares every component instance the change didn't touch
- <a id="mv-14"></a>MV-14 DO take the metadata delta of a change from building its metadata version, never from
  comparing the two metadata versions afterwards
- <a id="mv-15"></a>MV-15 DO take every change into the core as contribution changes, whatever its source. A second way
  in would be a second code path that drifts from the first

## Acceptance

- After any sequence of edits that leaves every source file readable, the incremental state equals a fresh load of the
  final source files

## Related

- [Effective metadata](../layering/effective-metadata.md): what a metadata version holds
- [Draft, saved and published](draft-saved-and-published.md): which changes the change feed carries, and to whom
- [Compiled content](compiled-content.md): built code in a metadata version
- [Format packages](../formats/format-packages.md): text snapshots, and how a file becomes contribution changes
- [Following workspace files](https://github.com/TALXIS/cli/blob/master/docs/design/local-stack/following-workspace-files.md#fol-6)
  in TALXIS/cli: how the files of a Git branch switch or of a generator are handed over together
- [Performance](../structure/performance.md): the budgets that a change must meet
- [Metadata snapshots](../formats/metadata-snapshots.md): a metadata version saved to load fast
