# Metadata versions

The kernel tells two states of metadata apart by their
[metadata versions](../../platform/glossary.md#solutions-and-metadata). A metadata version is one published state of the
[effective metadata](../../platform/glossary.md#solutions-and-metadata): what the solutions of a workspace amount to
once layered.

Each change publishes a new metadata version and a [metadata delta](../../platform/glossary.md#solutions-and-metadata):
the component instances added, changed or removed. The metadata deltas form the change feed, which consumers follow
instead of reloading everything. The kernel also compares any two states, and turns a metadata delta into a solution for
a development environment.

## Example

In the [support desk](../purpose.md#example), a developer changes the display name of `sd_priority` in a source file.
The kernel publishes metadata version 42 with this metadata delta:

| Component instance | Change |
|---|---|
| Attribute `sd_priority` of the entity `sd_ticket` | Display name changed |

The language server checks again only what reads that attribute, such as the main form of tickets. The metadata API
answers "what changed since 41" with the attribute. The backend's data service finds no database schema change.

## How it works

### Changes

A change is anything that alters what a solution contributes. Edited files, documents changed in an editor and workspace
edits are changes. So are installed or removed solutions, and a refreshed capture, which loads the metadata of an
environment again. For a changed component instance, the metadata delta also says what changed in it.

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
component instances and component elements, not lines of text.

| Use | States compared |
|---|---|
| Review | The base and the head of a pull request |
| Drift | The source files and an environment |
| Upgrade preview | The installed solution version of a solution and the next one |
| Delta delivery | The state to deliver and the state of the target environment |

### Delta delivery

A development environment needs only what changed. An import takes 16 to 26 seconds even when it holds one changed form,
so a delivery imports once for all its changes and publishes only the entities they touch (V03). Delta delivery sends it
a solution that holds only the changed component instances. Dataverse accepts a solution that holds part of an entity
([O12](../changing/solution-operations.md#how-dataverse-does-it)). An import leaves alone what the solution doesn't hold
([O13](../changing/solution-operations.md#how-dataverse-does-it)), and unmanaged changes take effect only when published
([O10](../changing/solution-operations.md#how-dataverse-does-it)). A delivery uses only the environment commands that
the TALXIS command line already has (`txc env`), such as solution import, solution publish and solution export. It never
writes a component instance through the Web API.

## Rules

- <a id="mv-1"></a>MV-1 DO publish each state of the effective metadata as a metadata version, and answer what changed
  since a given metadata version
- <a id="mv-2"></a>MV-2 DO recompute only what a change touches: its stacks of solution layers, their dependency graph
  edges and the validation rules that read them. A full recomputation, or a reload from disk, can't meet the budgets in
  [performance](../structure/performance.md)
- <a id="mv-3"></a>MV-3 DO publish whole metadata versions only: an edit of several files, a workspace edit or a Git
  branch switch publishes one metadata version
- <a id="mv-4"></a>MV-4 DO show a reader one metadata version for as long as it reads, never a mixture of two
- <a id="mv-5"></a>MV-5 DO keep the last readable state of a component instance whose source file became unreadable, and
  report a diagnostic. A half-typed file would otherwise delete the component instance
- <a id="mv-6"></a>MV-6 DO NOT publish a metadata version for a change that leaves the metadata equal, such as a file
  rewritten with the same content
- <a id="mv-7"></a>MV-7 DO give every component instance a content hash of its metadata, independent of the format it
  was read from. Equal component instances are then found without a structural comparison, also across formats
- <a id="mv-8"></a>MV-8 DO compare states from different metadata sources, such as a commit with an environment or a
  solution nupkg with a working tree
- <a id="mv-9"></a>MV-9 DO turn a metadata delta into a solution of only the changed component instances, in the shape
  Dataverse accepts for an update. Send two lists with it: the component instances to delete and those to publish. Carry
  a form as a difference. Either way the import replaces the environment's own unmanaged changes to the form
  ([M19](../platform-component-types/form-sitemap-and-app-module-differences.md#how-dataverse-does-it)), so bring them
  into the source files first (MV-11)
- <a id="mv-10"></a>MV-10 DO NOT deliver a metadata delta outside a development environment. Test and production get
  whole solution versions through [solution operations](../changing/solution-operations.md)
- <a id="mv-11"></a>MV-11 DO compare what was last delivered to a development environment
  ([SO-3](../changing/solution-operations.md#so-3)) with the environment before the next delivery, and report drift. The
  delivery would otherwise overwrite a change made there unseen
- <a id="mv-12"></a>MV-12 DO NOT write a component instance to an environment through the Web API. Deliver and read only
  through the environment commands of the TALXIS command line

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
- [Metadata API](../serving/metadata-api.md): metadata version stamps and "what changed since" for callers
- [Language server](../serving/language-server.md): diagnostics refreshed from the change feed
- [Solution operations](../changing/solution-operations.md): import, update and publish, which delta delivery uses
- [Metadata sources](../loading-and-saving/metadata-sources.md): captures of an environment, and drift
- [Metadata snapshots](../loading-and-saving/metadata-snapshots.md): a metadata version saved to load fast
