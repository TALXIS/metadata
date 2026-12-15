# Extensions

An extension is a library that adds checks, file formats or support for another runtime to the kernel, without a change
to the kernel. The kernel's own nupkgs register what they add in the same way, so an extension is loaded, checked and
tested like them.

## Example

A team builds a support desk. It wants every view of the entity `sd_ticket` to show the attribute `sd_priority`, a check
that only its workload needs.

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
| [Validation rules](../checking/validation-rules.md) | A check that one workload needs, or the checks of a library beside the kernel, such as the [query library](../libraries/query.md) |
| A [format package](../../platform/glossary.md#code-structure) | A second file layout for solutions, beside the SolutionPackager folder |
| A [metadata source](../../platform/glossary.md#solutions-and-metadata) | Metadata loaded from another kind of store |
| A [runtime profile](../../platform/glossary.md#solutions-and-metadata) | The facts of a runtime other than Dataverse: its component type codes, system entities and base language |

Component types are not added this way. A solution defines a configured component type, and the kernel reads it without
code ([CT-12](../metadata/component-types.md#ct-12)). An extension can add validation rules for it. An extension reports
its diagnostics under a diagnostic code prefix of its own ([contributing](../../platform/contributing.md)).

### One entry point

Each extension has one entry point: a public class that a C# attribute on the extension's assembly names. The process
host calls it with the registries it passes to the kernel, and the entry point adds its parts to them. The kernel's own
nupkgs register their parts through the same kind of entry point. The [contract tests](../../code-rules.md) then cover
an extension's parts as they cover the kernel's own.

One place in the kernel assembles the default registries: the built-in component types, formats and validation rules. A
caller that wants the defaults takes them from there.

### Finding extensions

Each process host decides how a person names the extensions it uses: an MSBuild item, a command line option or a project
setting. The kernel never looks for an extension itself.

A source generator reads the attribute of each extension when the program that uses it compiles, and writes the code
that calls the entry point. No reflection runs to find an extension, so the kernel still trims for a browser
([PF-3](performance.md#pf-3)).

A build server stays alive between builds and reuses its process. It loads an extension there once and keeps its
assembly unlocked, so the next build can rebuild the extension.

## Rules

- <a id="ex-1"></a>EX-1 DO register what an extension adds through its one entry point, the same kind the kernel's own
  nupkgs use. A second way in would let an extension's parts skip the checks and contract tests that the kernel's parts
  pass
- <a id="ex-2"></a>EX-2 DO name the entry point with a C# attribute on the extension's assembly, and let a source
  generator write the code that calls it. Finding the entry point by reflection would break trimming, and the kernel
  must trim to run in a browser
- <a id="ex-3"></a>EX-3 DO NOT make the kernel look for extensions in a folder, a setting or an environment variable.
  The process host names them and passes them in; otherwise the kernel would depend on files and hosts it must not know
  ([NP-6](nupkgs.md#np-6))
- <a id="ex-4"></a>EX-4 DO assemble the default registries and validation rules in one place, for callers that want the
  defaults. Otherwise each process host keeps its own list, and the lists drift apart
- <a id="ex-5"></a>EX-5 DO write an extension as a library of its own that references the kernel's nupkgs, never as code
  inside them. The extension then ships on its own schedule, and the kernel holds no check that only one workload needs
- <a id="ex-6"></a>EX-6 DO NOT let a reused build process lock an extension's assembly or load it twice. A locked file
  stops the next build from rebuilding the extension, and a second copy holds its C# types twice, so its registrations
  no longer match

## Acceptance

- A second format package and a runtime profile for a second runtime are added as extensions, with no change to the
  core package
- An extension's validation rule runs in a build, in the language server and in the browser build, with no trimming
  warning
- A build server runs two builds in a row, with the extension rebuilt between them, and the second build runs the
  rebuilt extension's validation rules
- A process host gets every built-in component type, format and validation rule from one call

## Related

- [Nupkgs](nupkgs.md): the tiers an extension's parts belong to
- [Performance and portability](performance.md): trimming and the browser build
- [Validation rules](../checking/validation-rules.md): what a validation rule may read
- [Component types](../metadata/component-types.md): configured component types, which need no extension
- [Command line and build](../serving/command-line-and-build.md): the process hosts that name extensions
- [Contributing](../../platform/contributing.md): diagnostic code prefixes
