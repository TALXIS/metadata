# Compiled content

Compiled content is what the build of a [code project](#build-output) makes, such as a script library's JavaScript or a
code component's bundle. Plug-in assemblies and the files of a code app are compiled content too.

## How it works

### Build output

A code project is a project whose build compiles content that a solution declares, such as a script library, a plug-in
or a code component. Its output folder is one more [metadata source](../../platform/glossary.md#solutions-and-metadata):
a file set that a process host follows like the source files
([FOL-1](https://github.com/TALXIS/cli/blob/master/docs/design/local-stack/following-workspace-files.md#fol-1) to
[FOL-5](https://github.com/TALXIS/cli/blob/master/docs/design/local-stack/following-workspace-files.md#fol-5)). It
supplies compiled content to component instances that the source files declare ([CMC-1](#cmc-1)).

### In a metadata version

Compiled content is a value of the component instance that declares it, such as the web resource
`sd_/scripts/ticket.js`. It is layered like every other value and served with the metadata version. A rebuilt bundle is
a change of its component instance in the change feed ([CMC-2](#cmc-2)). The bytes stay on disk, found by their content
hash, and a metadata version holds only the hash ([CMC-3](#cmc-3)).

## Rules

- <a id="cmc-1"></a>CMC-1 DO load build output as a metadata source that only supplies content to component instances
  that the source files declare. A second declaration gives one component instance two identities
- <a id="cmc-2"></a>CMC-2 DO hold compiled content as a value of the component instance that declares it, and send a new
  content hash to the change feed. A rebuilt bundle then reaches a screen as an edited form does
- <a id="cmc-3"></a>CMC-3 DO keep the bytes of compiled content on disk, read on demand, and only their content hash in
  a metadata version. A bundle of several MB in memory breaks the [budget](../structure/performance.md#budgets) of 2 KB
  per component instance

## Related

- [Metadata sources](../workspace/metadata-sources.md): the other metadata sources of a workspace
- [Building code projects](https://github.com/TALXIS/sdk/blob/master/docs/design/building-code-projects.md) in
  TALXIS/sdk: what the build SDK names and keeps for each code project
- [Watching code projects](https://github.com/TALXIS/cli/blob/master/docs/design/local-stack/watching-code-projects.md)
  in TALXIS/cli: those builds while a developer works
- [The change feed](change-feed.md): how a rebuilt bundle reaches its consumers
- [Component instances](../metadata/component-instances.md): the values that a component instance holds
- [Performance](../structure/performance.md): the budget of memory for each component instance
