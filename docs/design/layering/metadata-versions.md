# Metadata versions

The kernel tells two states of metadata apart by their
[metadata versions](../../platform/glossary.md#solutions-and-metadata). A metadata version is one published state of the
[effective metadata](../../platform/glossary.md#solutions-and-metadata): what the solutions of a workspace amount to
once layered.

Each change publishes a new metadata version and a [metadata delta](../../platform/glossary.md#solutions-and-metadata):
the component instances added, changed or removed. The metadata deltas form the change feed, which consumers follow
instead of reloading everything.

## Example

A developer of the support desk changes the display name of `sd_priority` in a source file. The kernel publishes
metadata version 42 with this metadata delta:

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

The kernel then resolves again only the stacks of solution layers that the change touches. It rebuilds only the
dependency graph edges of those component instances, and runs again only the validation rules that read them. A change
that leaves the metadata equal publishes nothing. A content hash of each component instance finds equal ones without a
structural comparison.

### Reading one metadata version

A reader sees one metadata version, never a mixture of two. A metadata version stays cheap to keep while someone still
reads it. An edit of several files, a workspace edit or a Git branch switch publishes one metadata version.

A source file that becomes unreadable keeps the last readable state of its component instances, with a diagnostic.

### The change feed

| Consumer | Turns a metadata delta into |
|---|---|
| Language server | Refreshed diagnostics |
| [Metadata API](../serving/metadata-api.md) | A new metadata version stamp, and the answer to "what changed since" |
| Data service of the backend | Database schema changes |

The change feed follows Dataverse's metadata change tracking (V01). A caller presents the metadata version stamp it has,
and receives what was added or changed and the ids of what was deleted. A caller whose metadata version is no longer
kept gets Dataverse's error for an expired stamp, and loads everything again (V02).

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

An import takes time in proportion to the size of the solution, and a development environment needs only what changed.
Delta delivery sends it a solution that holds only the changed component instances, which Dataverse accepts (V03). A
list of component instances to delete and a list to publish go with it. An import leaves alone what a solution does not
contain (O13), and unmanaged changes take effect only when published (O10). Both rows are in
[solution operations](../changing/solution-operations.md#how-dataverse-does-it).

The kernel records what it delivered to each environment, so the next comparison starts from that record without a
capture. Before a delivery it compares the record with the environment, and reports drift: changes made there by other
means. Test and production environments receive whole solution versions through solution operations only.

## Rules

- <a id="mv-1"></a>MV-1 DO publish each state of the effective metadata as a metadata version, and answer what changed
  since a given metadata version. Consumers otherwise reload everything to see one change
- <a id="mv-2"></a>MV-2 DO recompute only the stacks a change touches, the dependency graph edges of their
  component instances and the validation rules that read them. A full recomputation cannot meet the budgets in
  [performance](../structure/performance.md)
- <a id="mv-3"></a>MV-3 DO NOT make a full reload from disk the only way to see a change. Editors and servers would
  restart to show one edited label
- <a id="mv-4"></a>MV-4 DO publish whole metadata versions only: an edit of several files, a workspace edit or a Git
  branch switch publishes one metadata version. A reader would otherwise see half of a change, such as a form that shows
  an attribute the entity does not have
- <a id="mv-5"></a>MV-5 DO show a reader one metadata version for as long as it reads, never a mixture of two. A query
  that spans a change would otherwise combine states that never existed together
- <a id="mv-6"></a>MV-6 DO keep the last readable state of a component instance whose source file became unreadable, and
  report a diagnostic. A half-typed file would otherwise delete the component instance and break everything that depends
  on it
- <a id="mv-7"></a>MV-7 DO NOT publish a metadata version for a change that leaves the metadata equal, such as a file
  rewritten with the same content. Every consumer would redo its work for nothing
- <a id="mv-8"></a>MV-8 DO give every component instance a content hash of its metadata, independent of the format it
  was read from. Equal component instances are then found without a structural comparison, also across formats
- <a id="mv-9"></a>MV-9 DO compare states from different metadata sources, such as a commit with an environment or a
  solution nupkg with a working tree. Drift, for one, compares source files with an environment, which no single
  metadata source holds
- <a id="mv-10"></a>MV-10 DO turn a metadata delta into a solution of only the changed component instances, in the shape
  Dataverse accepts for an update. Send the component instances to delete and to publish with it, as two lists. An
  import alone deletes nothing and leaves unmanaged changes unpublished
- <a id="mv-11"></a>MV-11 DO record what was delivered to each environment. The next comparison then needs no capture of
  the environment
- <a id="mv-12"></a>MV-12 DO compare that record with the environment before a delivery, and report drift. A delivery
  would otherwise overwrite a change made there without anyone noticing
- <a id="mv-13"></a>MV-13 DO NOT deliver a metadata delta, or change metadata through an environment's metadata API,
  outside a development environment. Test and production environments change only through solution operations, with
  whole solution versions

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| V01 | `RetrieveMetadataChanges` with a `ClientVersionStamp` returns the metadata added or changed since then. With `DeletedMetadataFilters` it also returns the ids of deleted metadata | Documentation: [cache schema data](https://learn.microsoft.com/power-apps/developer/data-platform/cache-schema-data#detect-changes) |
| V02 | Dataverse keeps changes for `Organization.ExpireSubscriptionsInDays`, 90 days by default. An older stamp gets the error `ExpiredVersionStamp` (`0x80044352`), and the caller loads everything again | Documentation: [cache schema data](https://learn.microsoft.com/power-apps/developer/data-platform/cache-schema-data#manage-expired-cache) |
| V03 | A solution may hold only some of an entity's attributes, forms and views (table segmentation) | Documentation: [table segmentation](https://learn.microsoft.com/power-platform/alm/segmented-solutions-alm) |

## Acceptance

- After any sequence of edits that leaves every source file readable, the incremental state equals a fresh load of the
  final source files
- After a source file becomes unreadable, the kernel keeps the previous state in place and reports a diagnostic
- A workspace edit that writes several files produces one metadata version
- Rewriting a file with the same content produces no metadata version
- A consumer of the change feed can derive every database schema change between two metadata versions
- A fixture recorded from an environment confirms [O13](../changing/solution-operations.md#how-dataverse-does-it) before
  delta delivery relies on it

## Related

- [Effective metadata](effective-metadata.md): what a metadata version holds
- [Metadata API](../serving/metadata-api.md): metadata version stamps and "what changed since" for callers
- [Language server](../serving/language-server.md): diagnostics refreshed from the change feed
- [Solution operations](../changing/solution-operations.md): import, update and publish, which delta delivery uses
- [Metadata sources](../loading-and-saving/metadata-sources.md): captures of an environment, and drift
- [Metadata snapshots](../loading-and-saving/metadata-snapshots.md): a metadata version saved to load fast
