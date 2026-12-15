# Metadata snapshots

A [metadata snapshot](../../platform/glossary.md#solutions-and-metadata) is loaded metadata saved so that it loads again
fast, without the parser of the format it was read from. Parsing source files is the slowest step of a load, and
answering a query does not need it.

A metadata snapshot holds the [effective metadata](../../platform/glossary.md#solutions-and-metadata) of one
[metadata version](../../platform/glossary.md#solutions-and-metadata).

A metadata snapshot can also hold the [contributions](formats.md#what-a-format-package-does) of one solution, as its
format package read them.

## Example

The workspace of a support desk has about 200 component instances. Its metadata snapshot loads within the budget in
[performance](../structure/performance.md), with no XML parser. In a browser, the kernel loads it behind the
[metadata provider](../../platform/glossary.md#user-interface) of the
[frontend](../../platform/glossary.md#workloads-and-apps) to open the app module "Support desk".

The kernel fetches the manifest and the index by app module first. It then fetches only the entity `sd_ticket`, the main
form of tickets and the view "Active tickets". The page shows before the rest has arrived.

## How it works

### What a metadata snapshot holds

| Part | Content |
|---|---|
| Manifest | Each component instance with its component type, identity, content hash and size |
| Component instances | Each stored on its own in a compact binary form, addressed by its content hash |
| Indexes | The component instances by component type, by entity and by app module |

A metadata snapshot is addressed by its metadata version, which never changes. An unchanged component instance keeps its
content hash ([metadata versions](../layering/metadata-versions.md)), so metadata snapshots of two metadata versions
share it.

### A cache, not a source of truth

A metadata snapshot can always be rebuilt from its metadata sources, and nothing edits it. It differs from an
[environment snapshot](../../platform/glossary.md#behind-the-apis), which copies the whole folder of a local
environment: its solution state, database and file store.

## Rules

- <a id="ms-1"></a>MS-1 DO store each component instance on its own, addressed by its content hash. Unchanged
  component instances are then shared between metadata versions and cached indefinitely
- <a id="ms-2"></a>MS-2 DO describe a metadata snapshot by a manifest that lists each component instance with its
  component type, identity, content hash and size. A program then decides from the manifest alone what to fetch
- <a id="ms-3"></a>MS-3 DO include indexes of the component instances by component type, by entity and by app module. A
  program then fetches only the component instances it needs
- <a id="ms-4"></a>MS-4 DO let a program start from the manifest and the parts it needs, before the whole
  metadata snapshot has arrived. A page then shows without waiting for every form of the workload
- <a id="ms-5"></a>MS-5 DO address a metadata snapshot by its metadata version. A program then caches it as immutable
  and never asks whether it changed
- <a id="ms-6"></a>MS-6 DO store component instances in a compact binary form that needs no XML parser. Parsing is the
  slow step that a metadata snapshot exists to skip
- <a id="ms-7"></a>MS-7 DO let a program skip the parts of a metadata snapshot that it does not know. An older program
  then keeps reading metadata snapshots that a newer kernel wrote
- <a id="ms-8"></a>MS-8 DO NOT treat a metadata snapshot as a source of truth, or change one in place. It is a cache
  rebuilt from metadata sources, so a change made only in it is lost

## Acceptance

- A metadata snapshot loads with no XML parser and answers every query as the workspace it was saved from does
- A metadata snapshot of a typical solution, about 200 component instances, loads within its budget in
  [performance](../structure/performance.md)
- Metadata snapshots of two consecutive metadata versions share every unchanged component instance
- A program written for an older metadata snapshot format reads a newer metadata snapshot
- A deleted metadata snapshot is rebuilt from its metadata sources with equal content

## Related

- [Metadata sources](metadata-sources.md): a metadata snapshot as one of them
- [Metadata versions](../layering/metadata-versions.md): metadata versions and content hashes
- [Performance](../structure/performance.md): the budget for loading a metadata snapshot
- [Formats](formats.md): the formats a metadata snapshot avoids parsing
