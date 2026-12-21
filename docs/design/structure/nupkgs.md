# Nupkgs

The kernel ships as several [nupkgs](../../platform/glossary.md#code-structure), so that a consumer takes only what it
needs. Each nupkg belongs to one tier, and its tier decides what the nupkg may know and depend on. Keeping to the tiers
lets the same core package run in a build, a Dataverse plug-in and a browser.

## Example

In the [support desk](../purpose.md#example), a plug-in checks the FetchXML that an `sd_escalationrule` record stores,
before the record is saved.

| Nupkg | Why the plug-in takes it | Target |
|---|---|---|
| The core package | Entities, attributes and diagnostics | net462, which the plug-in sandbox runs |
| The query library | Reading and checking FetchXML | net462 |

Neither nupkg brings a further assembly into the plug-in. The workload's build takes the same two for netstandard2.0,
with the SolutionPackager format package and the validation rules.

## How it works

### Structure

The tiers, from the top. A tier uses only the tiers below it. Process hosts, such as the command line, the build SDK,
editors and servers, use every tier from other repositories.

| Tier | Holds | Knows the runtime | Knows a format | Touches files or the network |
|---|---|---|---|---|
| [API packages](../../platform/glossary.md#behind-the-apis) | Four: language features, the metadata API, the solution messages and the workload contract. No process, no transport | The metadata API and the solution messages use Dataverse's shapes; the other two are neutral | No | No |
| Generators | Generators of typed C# and TypeScript code | The SDK its output targets | No | No; a generator returns text |
| [Validation rules](../checking/validation-rules.md) | Checks over the workspace and its effective metadata | Only the validation rules in a runtime profile | No | No |
| Metadata sources | Source packages: file sets, solution nupkgs, a live environment | Where its metadata source requires it | No | Yes, when the caller asks |
| Formats | Format packages: the SolutionPackager folder, the solution zip, others | Its runtime's | Its own | Only through a file set |
| Runtime profiles | Dataverse's: component type codes, a base language, how an environment stores things | Its own | No | No |
| Core | Solutions, publishers, component types, component instances, solution layers, dependencies, effective metadata, metadata deltas, workspace edits, diagnostics | No | No | No |

The core package holds the solution framework, the same on every runtime. The facts of one runtime are in its
[runtime profile](../../platform/glossary.md#solutions-and-metadata). The built-in component type definitions ship with
the core package, and their component type codes with the Dataverse runtime profile.

The core package loads in a Dataverse plug-in with no further assembly ([NP-2](#np-2), [NP-10](#np-10)). The collections
that let metadata versions share what a change didn't touch are therefore the kernel's own
([MV-13](../layering/metadata-versions.md#mv-13)).

The source package of live environments reads Dataverse through the one library of Dataverse access ([NP-12](#np-12)).
The core package depends on none of Dataverse's APIs ([NP-2](#np-2)). Writes to an environment go only through the
command line's environment commands ([MV-12](../layering/metadata-versions.md#mv-12)).

### Libraries beside the tiers

The [query library](../libraries/query.md) and the [data packages library](../libraries/data-packages.md) use the
core package but belong to no tier, and no tier references them ([PR-12](../principles.md#pr-12)). They register their
validation rules through an entry point, as an extension does ([EX-1](extensions.md#ex-1)).

## Rules

- <a id="np-1"></a>NP-1 DO make a nupkg depend only on nupkgs in the tiers below it
- <a id="np-2"></a>NP-2 DO NOT give the core package a dependency that flows to its consumers: no Dataverse SDK, HTTP
  client, database driver or backend nupkg. A plug-in, a build task and a browser then all load it without a conflict of
  package versions (N02)
- <a id="np-3"></a>NP-3 DO use only `System.*` namespaces in the core package, and of them no XML, files, network,
  console, process environment, clock or random source. Format packages and metadata sources do the input and output,
  and a hidden clock or random source gives the same input two results
- <a id="np-4"></a>NP-4 DO NOT read files or use the network in validation rules, generators or API packages. They then
  behave the same on source files, an editor's unsaved document and a solution in a browser
- <a id="np-5"></a>NP-5 DO keep a Dataverse fact, such as the base language, in the Dataverse runtime profile.
  Component type codes have their own rule, [CT-2](../metadata/component-types.md#ct-2), and system entities come from
  solution dependencies, [WS-7](../loading-and-saving/workspace.md#ws-7)
- <a id="np-6"></a>NP-6 DO keep a path, a file name or a folder layout in the format package that owns it
- <a id="np-7"></a>NP-7 DO NOT make the kernel depend on MSBuild, HTTP, a transport or a particular front end. Each
  process host uses the kernel without the others. Commands and templates are [PR-9](../principles.md#pr-9)
- <a id="np-8"></a>NP-8 DO keep the code that loads validation rules out of the core package, in a nupkg of its own. A
  consumer that only reads metadata then doesn't carry it, and the core package stays within its size budget
- <a id="np-9"></a>NP-9 DO target netstandard2.0 in every nupkg. Every consumer loads it, including MSBuild in Visual
  Studio, which runs on .NET Framework
- <a id="np-10"></a>NP-10 DO target net462 as well in the core package and the query library. A plug-in may target any
  .NET Framework from 4.6.2 to 4.8, and only net462 loads in all of them (N01)
- <a id="np-11"></a>NP-11 DO ship every nupkg of this repository, the two libraries beside the tiers included, with one
  package version in each release
- <a id="np-12"></a>NP-12 DO sign in to and talk with Dataverse only through one library of this repository, which the
  command line and every process host share. A second implementation drifts from the first

## How Dataverse does it

| Id | Behavior | [Evidence](../principles.md#evidence) |
|---|---|---|
| N01 | Dataverse runs plug-in assemblies that target .NET Framework 4.6.2 to 4.8 | Documentation: [supported customizations](https://learn.microsoft.com/power-apps/developer/data-platform/supported-customizations#support-for-net-framework-versions) |
| N02 | A plug-in assembly that needs other assemblies is uploaded with them in a `PluginPackage` record. Without one, the assembly must be signed and stand alone | Documentation: [build plug-in code](https://learn.microsoft.com/power-apps/developer/data-platform/build-and-package#dependent-assemblies) |

## Acceptance

- A plug-in that targets .NET Framework 4.6.2 loads the core package and the query library, and needs no other assembly

## Related

- [Extensions](extensions.md): how another library adds to a tier
- [Performance and portability](performance.md): budgets, trimming and the runtimes the nupkgs run on
- [Code rules](../../code-rules.md): the checks that enforce the tiers
- [Formats](../loading-and-saving/formats.md): file sets and format packages
- [Component types](../metadata/component-types.md): component type codes and the Dataverse runtime profile
