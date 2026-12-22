# Extensions

An extension is a library that adds checks, file formats, metadata sources or support for another runtime to the kernel,
without changing it. It never adds a component type.

## Example

In the [support desk](../purpose.md#example), the team wants every view of the entity `sd_ticket` to show the attribute
`sd_priority`, a check that only its workload needs.

| Step | What happens |
|---|---|
| The team writes a library | One validation rule, and an entry point that a C# attribute on the assembly names |
| The workload's build names the library as an MSBuild item | The build passes the extension to the kernel with the kernel's own validation rules |
| The build checks the workspace | The new rule reports the view "Active tickets" under the team's own diagnostic code prefix, such as `SD001` |

No file of the kernel changed.

## How it works

### What an extension adds

| Part | Example |
|---|---|
| [Validation rules](../checking/validation-rules.md) | A check that one workload needs, or the checks of a library beside the kernel, such as the [query library](../libraries/query-library.md) |
| A [format package](../../platform/glossary.md#code-structure) | A second file layout for solutions, beside the SolutionPackager folder |
| A [metadata source](../../platform/glossary.md#solutions-and-metadata) | Metadata loaded from another kind of store |
| A [runtime profile](../../platform/glossary.md#solutions-and-metadata) | The facts of a runtime other than Dataverse, such as its component type codes and base language |

An extension adds no component type. A solution defines a configured component type, and the kernel reads it without
code ([ACT-3](../metadata/adding-a-component-type.md#act-3)). An extension can add validation rules for it. Its
diagnostics carry a diagnostic code prefix of the extension ([DCO-1](../../contributing/diagnostic-codes.md#dco-1)).

### How an extension is found

| Step | What happens |
|---|---|
| A person names the extension | In an MSBuild item, a command line option or a project setting, as the process host decides |
| The program that uses it compiles | A source generator reads the C# attribute on the extension's assembly, which names its entry point, and writes the call to it |
| The process host starts the kernel | It calls each entry point with the registries it passes to the kernel, and the entry point adds its parts to them |

A build server stays alive between builds and reuses its process, so an extension it loads outlives one build.

## Rules

- <a id="ex-1"></a>EX-1 DO register what an extension adds through its one entry point, the same kind the kernel's own
  nupkgs use. A second way in would let an extension's parts skip the [contract tests](../../code-rules/enforcement.md)
  that the kernel's parts pass
- <a id="ex-2"></a>EX-2 DO name the entry point with a C# attribute on the assembly, and let a source generator write
  the call to it. Finding it by reflection would break trimming, which the browser build needs
- <a id="ex-3"></a>EX-3 DO NOT make the kernel look for extensions in a folder, a setting or an environment variable.
  The process host passes them in ([NP-7](nupkgs.md#np-7))
- <a id="ex-4"></a>EX-4 DO assemble the default registries and validation rules in one place, for callers that want the
  defaults
- <a id="ex-5"></a>EX-5 DO write an extension as a library of its own that references the kernel's nupkgs, never as code
  inside them. The kernel then holds no check that only one workload needs
- <a id="ex-6"></a>EX-6 DO NOT let a reused build process lock an extension's assembly or load it twice. A locked file
  stops the next build from rebuilding the extension, and a second copy holds its C# types twice

## Acceptance

- A second format package and a runtime profile for a second runtime are added as extensions, with no change to the
  core package
- An extension's validation rule runs in a build, in the language server and in the browser build, with no trimming
  warning

## Related

- [Nupkgs](nupkgs.md): the tiers an extension's parts belong to
- [Supported runtimes](supported-runtimes.md) and [Performance](performance.md): trimming, the browser build, and the
  cancellation that entry points take
- [Validation rules](../checking/validation-rules.md): what a validation rule may read
- [Configured component types](../configured-component-types/configured-component-types.md): component types that need
  no extension
- [Command line and build](../apis-and-tools/command-line-and-build.md): the process hosts that name extensions
- [Diagnostic codes](../../contributing/diagnostic-codes.md): diagnostic code prefixes
