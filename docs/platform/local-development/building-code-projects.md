# Building code projects

A [code project](../../design/versions/compiled-content.md#build-output) compiles content that a solution declares, such
as a script library, a plug-in or a code component. This page says how the local process keeps the output of each code
project current while the local stack runs.

## How it works

The local process runs a watcher for each code project in use. The build SDK names each code project's watch or build
command and its output folder ([BCP-1](#bcp-1)).

## Rules

- <a id="bcp-1"></a>BCP-1 DO let the local process run each code project's watch or build command, as the build SDK
  names it, and follow its output folder. Any bundler then works
- <a id="bcp-2"></a>BCP-2 DO start a code project's watcher only when its sources change or its output is first needed,
  and stop it when idle. One watcher can hold hundreds of MB
- <a id="bcp-3"></a>BCP-3 DO build every component type through TALXIS's own build targets, never Microsoft's code app
  tooling. Each component type then has the same hot reload and the same way to debug

## Related

- [Build output](../../design/versions/compiled-content.md#build-output): the output folder as a metadata source, and
  compiled content in a metadata version
- [Running the local stack](running-the-local-stack.md#the-development-loop): what starts the watchers
- [From an edit to the screen](from-edit-to-screen.md): how a new output reaches an open screen
- [Debugging and tracing](debugging-and-tracing.md#dbg-2): what a build keeps for a debugger
