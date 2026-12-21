# Metadata versions

The kernel tells two states of metadata apart by their
[metadata versions](../../platform/glossary.md#solutions-and-metadata). A metadata version is one immutable state of the
[effective metadata](../../platform/glossary.md#solutions-and-metadata): what the solutions of a workspace amount to
once layered.

Each change builds a new metadata version and a [metadata delta](../../platform/glossary.md#solutions-and-metadata): the
component instances added, changed or removed. The metadata deltas form the change feed, which consumers follow instead
of reloading everything. The kernel also compares any two states, and turns a metadata delta into a solution for a
development environment.

## Example

In the [support desk](../purpose.md#example), a developer changes the display name of `sd_priority` in a source file and
saves it. The kernel builds metadata version 42 with this metadata delta:

| Component instance | Change |
|---|---|
| Attribute `sd_priority` of the entity `sd_ticket` | Display name changed |

The language server checks again only what reads that attribute, such as the main form of tickets. The metadata API
answers "what changed since 41" with the attribute. The backend's data service finds no database schema change.

## How it works

### A chain of immutable metadata versions

The kernel holds metadata as a chain of immutable metadata versions. A change builds the next metadata version, which
shares every component instance the change didn't touch, as a Git commit shares the files it didn't change. A reader
keeps reading its metadata version while the next one is built. Building a metadata version also gives its metadata
delta: the component instances it replaced.

### Changes

A change is anything that alters what a solution contributes. Every change enters the core the same way, as
[contribution changes](../../platform/glossary.md#contribution-change): a component instance of a solution added,
changed or removed. The core reads no file. The process host takes the text of each file as a
[text snapshot](../../platform/glossary.md#text-snapshot), and the format package turns it into contribution changes
([FM-15](../loading-and-saving/formats.md#fm-15)).

Saved files, an editor's documents, workspace edits from `txc`, calls to the backend's API, a Git branch switch, a pull
from an environment and files that other tools change all come in this way. So do installed or removed solutions, and a
refreshed capture, which loads the metadata of an environment again. For a changed component instance, the metadata
delta also says what changed in it.

### Compiled content

Compiled content is what the build of a [code project](../loading-and-saving/metadata-sources.md#build-output) makes,
such as a script library's JavaScript or a code component's bundle. Plug-in assemblies and the files of a code app are
compiled content too. Compiled content is a value, with a content hash, of the component instance that declares it, such
as the web resource `sd_/scripts/ticket.js`. It is layered like every other value and served with the metadata version.
A rebuilt bundle is a change of its component instance in the change feed. The bytes stay on disk, found by their
content hash, and a metadata version holds only the hash ([MV-22](#mv-22)).

### Draft, saved and published

A change passes through up to three states:

| State | Example | Who reads it |
|---|---|---|
| [Draft](../../platform/glossary.md#draft) | An editor's unsaved text | The language features of that editor only |
| [Saved change](../../platform/glossary.md#saved-change) | A saved file, an applied call to the backend's API, an applied workspace edit | The change feed, and through it the frontend's live preview and a runtime that follows saved changes |
| [Published metadata version](../../platform/glossary.md#published-metadata-version) | The metadata version that the name "published" points to | A runtime in production |

Dataverse has the last two: a saved change is what it calls an unpublished change, and its publish makes the change take
effect ([O10](../changing/solution-operations.md#how-dataverse-does-it)).

What a runtime follows is a setting ([MV-19](#mv-19)). Working and debugging locally, it follows saved changes. In
production it reads only the published metadata version, with the settings and optimizations of production.

### The change feed

| Consumer | Turns a metadata delta into |
|---|---|
| Language server | Refreshed diagnostics |
| [Metadata API](../serving/metadata-api.md) | A new metadata version stamp, and the answer to "what changed since" |
| Data service of the backend | Database schema changes |

The change feed follows Dataverse's metadata change tracking (V01). A caller presents the metadata version stamp it has,
and receives what was added or changed and the ids of what was deleted. A metadata version is kept while a reader holds
it. A caller whose metadata version is no longer kept gets Dataverse's error for an expired stamp, and loads everything
again (V02).

### Comparing two states

Any two states that resolve to effective metadata can be compared. A state is a working tree, a commit, a
package version of a solution nupkg, an environment or a metadata snapshot. The result is a metadata delta in
component instances and component elements, not lines of text. Both states are compared with the same build parameters
applied ([what a build changes](../serving/command-line-and-build.md#what-a-build-changes)). A stamped solution version
or a publisher that the project sets is then no drift. A comparison names every component type it could not compare
([MV-24](#mv-24)).

| Use | States compared |
|---|---|
| Review | The base and the head of a pull request |
| Drift | The source files and an environment |
| Upgrade preview | The installed solution version of a solution and the next one |
| Delta delivery | The state to deliver and the state last delivered ([state of an environment](../changing/solution-operations.md#the-state-of-an-environment)) |

### Delta delivery

A development environment needs only what changed. An import takes 16 to 26 seconds even when it holds one changed form,
so a delivery imports once for all its changes and publishes only the entities they touch (V03). Delta delivery sends it
a solution that holds only the changed component instances. Dataverse accepts a solution that holds part of an entity
([O12](../changing/solution-operations.md#how-dataverse-does-it)). An import leaves alone what the solution doesn't hold
([O13](../changing/solution-operations.md#how-dataverse-does-it)), and unmanaged changes take effect only when published
([O10](../changing/solution-operations.md#how-dataverse-does-it)). A delivery uses only the environment commands that
the TALXIS command line already has (`txc env`), such as solution import, solution publish and solution export. It never
writes a component instance through the Web API.

A delivery overwrites what was changed in the environment, and a pull overwrites the source files with what the
environment holds. Git then shows the difference and merges it. Nothing else merges or finds what both sides changed.
Before a pull, the command line can list what the pull would overwrite, changing nothing ([MV-25](#mv-25)).

## Rules

- <a id="mv-1"></a>MV-1 DO make each state of the effective metadata a metadata version, and answer what changed since a
  given metadata version
- <a id="mv-2"></a>MV-2 DO recompute only what a change touches: its stacks of solution layers, their dependency graph
  edges and the validation rules that read them. A full recomputation, or a reload from disk, can't meet the budgets in
  [performance](../structure/performance.md)
- <a id="mv-3"></a>MV-3 DO build whole metadata versions only: several edited files, a workspace edit, a Git branch
  switch or a generator's output builds one metadata version
- <a id="mv-4"></a>MV-4 DO keep a metadata version readable for as long as someone reads it, with no lock, and never
  show a reader a mixture of two
- <a id="mv-5"></a>MV-5 DO keep the last readable state of a component instance whose source file became unreadable, and
  report a diagnostic. A half-typed file would otherwise delete the component instance
- <a id="mv-6"></a>MV-6 DO stop every step of a change, from reading a file to its diagnostics, where its output equals
  the previous metadata version's. A change that leaves the metadata equal, such as a file rewritten with the same
  content, builds no metadata version
- <a id="mv-7"></a>MV-7 DO give every component instance a content hash of its metadata, independent of the format it
  was read from. Equal component instances are then found without a structural comparison, also across formats
- <a id="mv-8"></a>MV-8 DO compare states from different metadata sources, such as a commit with an environment or a
  solution nupkg with a working tree
- <a id="mv-9"></a>MV-9 DO turn a metadata delta into a solution of only the changed component instances, in the shape
  Dataverse accepts for an update. Send two lists with it: the component instances to delete and those to publish. Carry
  a form as a difference. Either way the import replaces the environment's own unmanaged changes to the form
  ([M19](../platform-component-types/form-sitemap-and-app-module-differences.md#how-dataverse-does-it))
- <a id="mv-10"></a>MV-10 DO NOT deliver a metadata delta outside a development environment. Test and production get
  whole solution versions through [solution operations](../changing/solution-operations.md)
- <a id="mv-11"></a>MV-11 DO NOT compare a development environment with the source files before a delivery, or merge
  their changes part by part. The delivery overwrites the environment's own unmanaged changes, and the only merges are
  Dataverse's import and Git's
- <a id="mv-12"></a>MV-12 DO NOT write a component instance to an environment through the Web API. Deliver and read only
  through the environment commands of the TALXIS command line
- <a id="mv-13"></a>MV-13 DO build a change as the next metadata version, never by changing one that exists. The next
  metadata version shares every component instance the change didn't touch
- <a id="mv-14"></a>MV-14 DO take the metadata delta of a change from building its metadata version, never from
  comparing the two metadata versions afterwards
- <a id="mv-15"></a>MV-15 DO take every change into the core as contribution changes, whatever its source. A second way
  in would be a second code path that drifts from the first
- <a id="mv-16"></a>MV-16 DO NOT send a draft to the change feed. It serves only the language features of its editor
- <a id="mv-17"></a>MV-17 DO send a saved change to the change feed as atomic changes, one for each component instance
  and component element it changes
- <a id="mv-18"></a>MV-18 DO publish by moving the name "published" to a metadata version, and send one event to the
  change feed for it. Roll back by moving the name back
- <a id="mv-19"></a>MV-19 DO make what a runtime follows a setting: saved changes when working or debugging locally,
  only the published metadata version in production
- <a id="mv-20"></a>MV-20 DO overwrite the source files with the state of the environment on a pull, and leave showing
  and merging the difference to Git. Stop before overwriting a file with uncommitted changes, as `git pull` does
- <a id="mv-21"></a>MV-21 DO hold compiled content by content hash as a value of the component instance declaring it,
  and send a new hash to the change feed. A rebuilt bundle then reaches a screen as an edited form does
- <a id="mv-22"></a>MV-22 DO keep the bytes of compiled content on disk, read on demand, and only their content hash in
  a metadata version. A bundle of several MB in memory breaks the [budget](../structure/performance.md#budgets) of 2 KB
  per component instance
- <a id="mv-23"></a>MV-23 DO compare two states, as for drift or a pull, only with the same build parameters applied to
  both. A stamped solution version would otherwise show as drift
- <a id="mv-24"></a>MV-24 DO name, in the result of a comparison, every component type it could not compare, and fail
  when the caller asks for a complete comparison. A comparison that skips a component type in silence reports no drift
  where there is some
- <a id="mv-25"></a>MV-25 DO let a pull first list the files it would overwrite and what changes in each, and change
  nothing. A pull overwrites, and nothing merges before Git

## How Dataverse does it

| Id | Behavior | [Evidence](../principles.md#evidence) |
|---|---|---|
| V01 | `RetrieveMetadataChanges` with a `ClientVersionStamp` returns the metadata added or changed since then. With `DeletedMetadataFilters` it also returns the ids of deleted metadata | Documentation: [cache schema data](https://learn.microsoft.com/power-apps/developer/data-platform/cache-schema-data#detect-changes) |
| V02 | Dataverse keeps changes for `Organization.ExpireSubscriptionsInDays`, 90 days by default. An older stamp gets the error `ExpiredVersionStamp` (`0x80044352`), and the caller loads everything again | Documentation: [cache schema data](https://learn.microsoft.com/power-apps/developer/data-platform/cache-schema-data#manage-expired-cache) |
| V03 | In a development environment, an import of an unmanaged solution took 16 to 26 s, whether it held the whole solution or one changed form. `PublishXml` for one entity took 2.9 s, and `PublishAllXml` 11.2 s. An export of the whole solution took 16 s, and of a temporary solution holding one form 24 s | Observed: recording of 9.2.26112, 2026-12, medians of three runs |
| V04 | The records of component instances carry `versionnumber`, which every change moves, and every import moves too, also where nothing changed. A form has no `modifiedon`. Change tracking works for forms and views; for forms, only published changes appear in it. Unpublished changes to forms, sitemaps and app modules are read only through `RetrieveUnpublished` and `RetrieveUnpublishedMultiple`; ordinary reads, the solution layers and an export give the published state | Observed: recording of 9.2.26112, 2026-12 |
| V05 | Two exports of an unchanged solution, a minute apart or around an import of the same solution, extract to byte-identical files. The zip files differ in the times of their entries | Observed: recording of 9.2.26112, 2026-12 |

## Acceptance

- After any sequence of edits that leaves every source file readable, the incremental state equals a fresh load of the
  final source files
- A consumer of the change feed can derive every database schema change between two metadata versions

## Related

- [Effective metadata](effective-metadata.md): what a metadata version holds
- [Formats](../loading-and-saving/formats.md): text snapshots, and how a file becomes contribution changes
- [Metadata API](../serving/metadata-api.md): metadata version stamps and "what changed since" for callers
- [Language server](../serving/language-server.md): diagnostics refreshed from the change feed
- [Solution operations](../changing/solution-operations.md): import, update and publish, which delta delivery uses
- [Metadata sources](../loading-and-saving/metadata-sources.md): captures of an environment, and drift
- [Metadata snapshots](../loading-and-saving/metadata-snapshots.md): a metadata version saved to load fast
