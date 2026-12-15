# Metadata snapshots

A [metadata snapshot](../../platform/glossary.md#solutions-and-metadata) is the
[effective metadata](../../platform/glossary.md#solutions-and-metadata) of one
[metadata version](../../platform/glossary.md#solutions-and-metadata), written as files in a format the kernel already
reads. The [frontend](../../platform/glossary.md#workloads-and-apps) and other programs load it from static storage,
such as a CDN. The kernel reads it there with the same code it uses for source files. There is no second format and no
second parser.

## Example

A team deploys its support desk. The deployment writes the metadata snapshot of the new metadata version and uploads it.

A user opens the app module "Support desk". The kernel runs in the browser behind the
[metadata provider](../../platform/glossary.md#user-interface). It reads the app module, follows its references and
fetches only the entity `sd_ticket`, the main form of tickets and the view "Active tickets". The view's FetchXML and
layout are parsed by the [query library](../libraries/query.md), the same code the build uses.

A small workload can load the whole metadata snapshot at once instead, and answer everything in the browser.

## How it works

### One format, one parser

The kernel writes a metadata snapshot in the SolutionPackager layout, as an unmanaged solution that holds every
component instance. A form, a view, a sitemap and an app module are each a file of their own, and an entity's files sit
in its folder. The path follows from the component type and the name, so a program finds a file without an index.

The browser, the build and the backend read these files with the same kernel. A format of our own would need a second
writer, a second reader, and tests to keep them equal. Metadata is large, and its readers are the code most likely to
drift apart.

### Two ways to load

| Way | When |
|---|---|
| Progressive | A large workload. The metadata provider fetches what a page needs and follows references from the app module |
| Complete | A small workload, offline use, or a page that needs most of the metadata. The whole metadata snapshot is fetched once and resolved in the browser |

Both read the same files. The choice is a setting, not code.

### Where it is published

Each metadata version is a folder that never changes. Each environment has one file that names the metadata version it
runs, and a deployment changes only that file. Everything else can be cached forever by a CDN and a browser.

### Left open

Indexes by app module, content hashes that share unchanged files between metadata versions, compression, or a compact
encoding may come later. Each is added only when a budget in [performance](../structure/performance.md) is missed and
measured, and only inside the kernel, so no consumer changes.

### What is not in it

[User layers](../layering/user-layers.md) change at runtime for each user, so the consumer applies them after it loads
the metadata snapshot. A metadata snapshot is rebuilt from its metadata sources, and nothing edits it. It differs from
an [environment snapshot](../../platform/glossary.md#behind-the-apis), which copies a local environment's solution
state, database and file store.

## Rules

- <a id="ms-1"></a>MS-1 DO write a metadata snapshot in a format the kernel already reads and writes: the
  SolutionPackager layout. A format of our own needs a second reader and writer, and they drift apart
- <a id="ms-2"></a>MS-2 DO NOT add an index, a hash scheme or an encoding to metadata snapshots before a budget in
  performance is missed and measured. Each is code to keep equal to the rest
- <a id="ms-3"></a>MS-3 DO read a metadata snapshot in the browser with the kernel and its query library. The frontend
  then has no parser of its own for forms, views or FetchXML
- <a id="ms-4"></a>MS-4 DO support progressive and complete loading of the same files. A large workload opens fast, a
  small one works offline, and switching needs no code
- <a id="ms-5"></a>MS-5 DO let a program find a file from the component type and name, or by following references from
  the app module. It then needs no query and no server
- <a id="ms-6"></a>MS-6 DO keep the files of a metadata version immutable, and change only the file that names an
  environment's metadata version. A CDN and a browser can then cache the rest forever
- <a id="ms-7"></a>MS-7 DO write the same files to a disk and to static storage. A folder is uploaded as it is, and a
  test reads what a browser reads
- <a id="ms-8"></a>MS-8 DO NOT put user layers in a metadata snapshot. A published file would show one user's changes to
  everybody
- <a id="ms-9"></a>MS-9 DO NOT serve a metadata snapshot to a caller who may not read the environment's metadata. Entity
  names, attributes and forms describe a customer's business
- <a id="ms-10"></a>MS-10 DO NOT treat a metadata snapshot as a source of truth, or change one in place. It is rebuilt
  from metadata sources, so a change made only in it is lost

## Acceptance

- The frontend opens the app module "Support desk" from a metadata snapshot in static storage, with the kernel in the
  browser and no server code
- Progressive loading fetches only the files of the component instances the page uses; complete loading answers the same
  queries
- The frontend parses views with the kernel's query library, and has no parser of its own
- A metadata snapshot of a typical solution, about 200 component instances, loads within its budget in
  [performance](../structure/performance.md)
- A deployment adds the folder of a new metadata version and changes no other file than the environment's pointer
- A deleted metadata snapshot is rebuilt from its metadata sources with equal content

## Related

- [Formats](formats.md): the SolutionPackager layout
- [Metadata sources](metadata-sources.md): a metadata snapshot as one of them
- [Metadata versions](../layering/metadata-versions.md): metadata versions
- [Metadata API](../serving/metadata-api.md): the same metadata answered by a server
- [User layers](../layering/user-layers.md): what a consumer applies after loading
- [Performance](../structure/performance.md): the budget for loading a metadata snapshot
