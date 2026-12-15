# Metadata snapshots

A [metadata snapshot](../../platform/glossary.md#solutions-and-metadata) is the
[effective metadata](../../platform/glossary.md#solutions-and-metadata) of one
[metadata version](../../platform/glossary.md#solutions-and-metadata), saved as files. It loads again without the parser
of the format it was read from, because parsing source files is the slowest step of a load.

The same files can be published to static storage, such as a CDN. The
[frontend](../../platform/glossary.md#workloads-and-apps) and other programs then read metadata as plain files, with no
server answering queries.

A metadata snapshot can also hold the [contributions](formats.md#what-a-format-package-does) of one solution, as its
format package read them.

## Example

A team deploys its support desk to production. The deployment writes the metadata snapshot of the new metadata version
and uploads it to the store. Only the files of component instances that changed are new.

A user opens the app module "Support desk". The [metadata provider](../../platform/glossary.md#user-interface) of the
frontend reads three kinds of file:

| Request | Answer | Cached |
|---|---|---|
| `environments/<environment>/current.json` | The metadata version the environment runs | Briefly: a deployment changes it |
| `versions/<metadata version>/manifest.json` | Every component instance with its content hash, and the indexes | Forever |
| `objects/<content hash>.json`, for `entity/sd_ticket`, the main form of tickets and the view "Active tickets" | One component instance each | Forever |

The page shows before the rest of the workload has arrived.

## How it works

### What a metadata snapshot holds

| Part | Content |
|---|---|
| Manifest | Each component instance with its component type, identity, content hash and size |
| Component instances | Each a JSON document of its own, named by its content hash |
| Indexes | The component instances by component type, by entity and by app module |

The manifest names each component instance by its component type and identity, such as `entity/sd_ticket` or `form/<form
id>`. A program that knows what it wants looks the name up and fetches one file. It never runs a query.

An unchanged component instance keeps its content hash ([metadata versions](../layering/metadata-versions.md)). So
metadata snapshots of two metadata versions share its file, and a deployment uploads only what changed.

### The format

The format is the kernel's own. It is JSON, because a browser, Node.js and most other languages parse it with no extra
library. Where Dataverse's Web API already has a JSON shape for the same metadata, such as an entity definition, the
document uses that shape, so code written for the Web API reads it.

The files are the same on a disk and in the store. A folder that the kernel writes can be uploaded as it is.

### What is not in it

A metadata snapshot holds the deployed metadata only. [User layers](../layering/user-layers.md) change at runtime, per
user, so the consumer applies them after it loads the metadata snapshot.

A metadata snapshot can always be rebuilt from its metadata sources, and nothing edits it. It differs from an
[environment snapshot](../../platform/glossary.md#behind-the-apis), which copies the whole folder of a local
environment: its solution state, database and file store.

## Rules

- <a id="ms-1"></a>MS-1 DO store each component instance in a file of its own, named by its content hash. Unchanged
  component instances are then shared between metadata versions and cached forever
- <a id="ms-2"></a>MS-2 DO describe a metadata snapshot by a manifest that lists each component instance with its
  component type, identity, content hash and size. A program then decides from the manifest alone what to fetch
- <a id="ms-3"></a>MS-3 DO name each component instance in the manifest by its component type and identity, such as
  `entity/sd_ticket`. A program then finds a file by name, with no query and no server
- <a id="ms-4"></a>MS-4 DO include indexes of the component instances by component type, by entity and by app module. A
  program then fetches only the component instances it needs
- <a id="ms-5"></a>MS-5 DO let a program start from the manifest and the parts it needs, before the whole
  metadata snapshot has arrived. A page then shows without waiting for every form of the workload
- <a id="ms-6"></a>MS-6 DO write every file as JSON, in the shape of Dataverse's Web API where it has one. JavaScript
  then parses it with no XML parser and no extra library, and Web API code reads it
- <a id="ms-7"></a>MS-7 DO keep component instance files and manifests immutable, and change only the file that says
  which metadata version an environment runs. Every other file can then be cached forever by a CDN and a browser
- <a id="ms-8"></a>MS-8 DO write the same files to a disk and to the store. A folder can then be uploaded as it is, and
  a test reads the same files a browser reads
- <a id="ms-9"></a>MS-9 DO let a program skip the parts of a metadata snapshot that it does not know. An older program
  then keeps reading metadata snapshots that a newer kernel wrote
- <a id="ms-10"></a>MS-10 DO NOT put user layers in a metadata snapshot. They change at runtime for each user, and a
  published file would show one user's changes to everybody
- <a id="ms-11"></a>MS-11 DO NOT serve the store to a caller who may not read the environment's metadata. Entity names,
  attributes and forms describe a customer's business
- <a id="ms-12"></a>MS-12 DO NOT treat a metadata snapshot as a source of truth, or change one in place. It is rebuilt
  from metadata sources, so a change made only in it is lost

## Acceptance

- A metadata snapshot loads with no XML parser and answers every query as the workspace it was saved from does
- A metadata snapshot of a typical solution, about 200 component instances, loads within its budget in
  [performance](../structure/performance.md)
- Metadata snapshots of two consecutive metadata versions share every unchanged component instance, and a deployment
  that changes one form uploads one component instance file, one manifest and the environment's pointer
- A folder that the kernel wrote, uploaded as it is to static storage, opens the app module "Support desk" in a browser
  with no server code
- A program written for an older metadata snapshot format reads a newer metadata snapshot
- A deleted metadata snapshot is rebuilt from its metadata sources with equal content

## Related

- [Metadata sources](metadata-sources.md): a metadata snapshot as one of them
- [Metadata versions](../layering/metadata-versions.md): metadata versions and content hashes
- [Metadata API](../serving/metadata-api.md): the same metadata answered by a server
- [User layers](../layering/user-layers.md): what a consumer applies after loading
- [Performance](../structure/performance.md): the budget for loading a metadata snapshot
- [Formats](formats.md): the formats a metadata snapshot avoids parsing
