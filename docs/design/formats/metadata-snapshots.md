# Metadata snapshots

A [metadata snapshot](../../platform/glossary.md#solutions-and-metadata) is the
[effective metadata](../../platform/glossary.md#solutions-and-metadata) of one
[metadata version](../../platform/glossary.md#solutions-and-metadata), written as files in a format the kernel already
reads. The [frontend](../../platform/glossary.md#workloads-and-apps) and other programs load it from static storage,
such as a CDN, and read it with the kernel. It is not an
[environment snapshot](../../platform/glossary.md#behind-the-apis), which copies a local environment's solution state,
database and file store.

## Example

In the [support desk](../purpose.md#example), a deployment writes the metadata snapshot of the new metadata version and
uploads it.

A user opens the app module "Support desk". The kernel runs in the browser behind the
[metadata provider](../../platform/glossary.md#user-interface). It reads the app module, follows its references and
fetches only the entity `sd_ticket`, the main form of tickets and the view "Active tickets". The view's FetchXML and
layout are parsed by the [query library](../libraries/query-library.md), the same code the build uses.

A small workload can load the whole metadata snapshot at once instead, and answer everything in the browser.

## How it works

### The files

A metadata snapshot is an unmanaged solution in the
[SolutionPackager layout](solutionpackager-layout.md#the-solutionpackager-folder) that holds every component instance. A
form, a view, a sitemap and an app module are each a file of their own, and an entity's files sit in its folder. The
path follows from the component type and the name. The browser, the build and the backend read these files with the same
kernel ([PR-11](../principles.md#pr-11)).

### Two ways to load

| Way | When |
|---|---|
| Progressive | A large workload. The metadata provider fetches what a page needs and follows references from the app module |
| Complete | A small workload, offline use, or a page that needs most of the metadata. The whole metadata snapshot is fetched once and resolved in the browser |

### Publishing

The kernel writes the files of a metadata snapshot and reads them. Uploading them and telling which metadata version an
environment runs belong to the deployment in TALXIS/cli. Caching and deciding who may read them belong to the host that
serves the files.

## Rules

- <a id="ms-1"></a>MS-1 DO write a metadata snapshot in the SolutionPackager layout, never in a format of our own. A
  second format needs a second reader and writer, and they drift apart
- <a id="ms-2"></a>MS-2 DO NOT add an index, content hashes, compression or a compact encoding before a budget in
  [performance](../structure/performance.md) is missed and measured. Add one then only inside the kernel's reader and
  writer
- <a id="ms-3"></a>MS-3 DO read a metadata snapshot in the browser with the kernel and its query library
- <a id="ms-4"></a>MS-4 DO support progressive and complete loading of the same files. Switching between them must need
  no code
- <a id="ms-5"></a>MS-5 DO let a program find a file from the component type and name, or by following references from
  the app module. It then needs no index and no server
- <a id="ms-6"></a>MS-6 DO write the same files to a disk and to static storage, so that a test reads what a browser
  reads
- <a id="ms-7"></a>MS-7 DO NOT put [user layers](../layering/user-layers.md) in a metadata snapshot. A published file
  would show one user's changes to everybody
- <a id="ms-8"></a>MS-8 DO keep the files of a metadata version immutable, and change only the file that names the
  metadata version an environment runs. A CDN and a browser then cache the rest forever
- <a id="ms-9"></a>MS-9 DO NOT let a host serve a metadata snapshot to a caller who may not read that environment's
  metadata. Entity names, attributes and forms describe a customer's business
- <a id="ms-10"></a>MS-10 DO NOT treat a metadata snapshot as a source of truth, or change one in place. It is rebuilt
  from its metadata sources, so a change made only in it is lost

## Acceptance

- The frontend opens the app module "Support desk" from a metadata snapshot in static storage, with no server code
- Progressive loading fetches only the files of the component instances the page uses; complete loading answers the same
  queries
- A metadata snapshot of a typical solution, about 200 component instances, loads within its budget in
  [performance](../structure/performance.md)
- A deleted metadata snapshot is rebuilt from its metadata sources with equal content

## Related

- [SolutionPackager layout](solutionpackager-layout.md#the-solutionpackager-folder): the files of a metadata snapshot
- [Metadata sources](../workspace/metadata-sources.md): a metadata snapshot as one of them
- [Metadata versions](../versions/metadata-versions.md): metadata versions
- [Metadata API](../apis-and-tools/metadata-api.md): the same metadata answered by a server
- [User layers](../layering/user-layers.md): what a consumer applies after loading
- [Performance](../structure/performance.md): the budget for loading a metadata snapshot
