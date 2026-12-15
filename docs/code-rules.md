# Code rules

The code rules say how the kernel's C# code is written, and each comes with the check that enforces it
([CN-10](platform/contributing.md#cn-10)). The design rules live in the topics, such as the tiers in
[Nupkgs](design/structure/nupkgs.md), and this page names the check for each of them. The rules every TALXIS repository
shares, those for checks included, are in [Contributing across repositories](platform/contributing.md).

## Example

A format package calls `File.ReadAllText`, and the build fails: banned symbols let only one class use the file system's
C# types. The message names the [file set](platform/glossary.md#file-set) to use instead
([CN-12](platform/contributing.md#cn-12)). The agent reads through the file set, and the build passes. Adding the call
to a baseline would have weakened the check ([CN-7](platform/contributing.md#cn-7)).

## Enforcement

Every check fails `dotnet build` or `dotnet test` ([CN-11](platform/contributing.md#cn-11)). The kernel's checks, by the
[kinds of check](platform/contributing.md#checks), from the strongest:

| Kind | In the kernel |
|---|---|
| Structure | Project references, visibility, and collaborators that are passed in |
| Analyzers | Banned symbols for each tier, the public API files, the .NET SDK's analyzers, and this repository's analyzers for rules nothing else expresses |
| Contract tests | One suite for each property that everything registered must have, such as a format package writing an unchanged solution back byte for byte. Each suite runs over the registries of component types, formats, metadata sources and validation rules |
| Ratchets | The count of suppressions (`#pragma warning disable`, `SuppressMessage`, `NoWarn`), and the glossary's baseline |

The glossary's analyzer reports a C# type name that breaks the glossary as TXA001, and a document that does as TXA003.
Its baseline, `eng/GlossaryBaseline.txt`, lists the C# type names that broke the glossary when the check came in. TXA002
reports a line of it that no longer matches.

## Design rules and their checks

The rules below live in their topics or in [Contributing](platform/contributing.md). Each has one check:

| Rule | Check |
|---|---|
| [NP-1](design/structure/nupkgs.md#np-1): a nupkg depends only on lower tiers | Project references; a build check on the reference graph |
| [NP-2](design/structure/nupkgs.md#np-2): no dependency of the core package flows on to its consumers | A build check on the core package's dependencies |
| [NP-3](design/structure/nupkgs.md#np-3): the core package uses `System.*` only, without XML, files, network, console, process environment, clock or random source | Banned symbols for the core package |
| [NP-5](design/structure/nupkgs.md#np-5), [CT-2](design/metadata/component-types.md#ct-2): Dataverse facts only in the Dataverse runtime profile, and component type codes also in the format packages of Dataverse solutions | An analyzer |
| [NP-6](design/structure/nupkgs.md#np-6): paths, file names and folder layouts only in the format package that owns them | Banned symbols outside format packages; an analyzer for path parameters in public APIs |
| [NP-7](design/structure/nupkgs.md#np-7): no reference to MSBuild, HTTP, a transport or a particular front end | The reference graph check; banned namespaces |
| [PR-12](design/principles.md#pr-12): no dependency of the kernel on a library for a neighboring concern | The reference graph check |
| [FM-6](design/loading-and-saving/formats.md#fm-6): files only through a file set | Banned symbols: one class may use the file system's C# types |
| [SRC-1](design/loading-and-saving/metadata-sources.md#src-1): no code asks which metadata source supplied a solution | An analyzer for a C# type test of a metadata source, or of a format, outside its own folder |
| [PF-3](design/structure/performance.md#pf-3): safe for trimming and ahead-of-time compilation | The trimming and ahead-of-time analyzers, as errors |
| [PF-4](design/structure/performance.md#pf-4), [CT-10](design/metadata/component-types.md#ct-10): no mutable static state | An analyzer for static state |
| [CT-8](design/metadata/component-types.md#ct-8): no branching on the component type outside its class or the code of one file format | An analyzer for a `switch` or a chain of C# type tests over component types |
| [CT-9](design/metadata/component-types.md#ct-9): adding a component type changes no other folder | A test registers a component type the kernel has never seen, and runs the contract tests on it |
| [VR-2](design/checking/validation-rules.md#vr-2), [VR-3](design/checking/validation-rules.md#vr-3): a validation rule reads only what it declared, and changes nothing | The entry point of a validation rule offers nothing else |
| [CN-21](platform/contributing.md#cn-21): no shipped diagnostic code removed or reused | A test over the file that lists the shipped diagnostic codes |

## Single ownership

Duplication is the main defect in this repository's code: an agent that can't find the existing helper writes a new one
([CN-15](platform/contributing.md#cn-15)).

- <a id="cr-1"></a>CR-1 DO give every piece of knowledge one home, in the lowest tier that may know it. A rule of the
  solution framework, a fact about Dataverse, a detail of a file layout and a helper each have one
- <a id="cr-2"></a>CR-2 DO ban a low-level API that invites a second implementation everywhere but in its home. Banned
  this way: reading files, loading XML, comparing names and component instance ids, normalizing identifiers, resolving
  labels, detecting line endings and encodings
- <a id="cr-3"></a>CR-3 DO NOT clone code. Bodies that are the same once identifier names and literals are ignored fail
  the build within a nupkg, and a check across nupkgs
- <a id="cr-4"></a>CR-4 DO NOT keep dead code or compatibility shims: an unused member is an error, and code that
  nothing calls is deleted. An agent reads dead code as an example and copies it
- <a id="cr-5"></a>CR-5 DO share fixtures and builders between tests, so that a test states only what is particular to
  it

## Classes and folders

- <a id="cr-6"></a>CR-6 DO give a class one job for one component type: it reads, writes or checks. Limits on the size,
  complexity and coupling of a C# type and a method check it
- <a id="cr-7"></a>CR-7 DO keep interfaces small: what only some component types have, such as merging or
  component elements, is an interface of its own
- <a id="cr-8"></a>CR-8 DO define in the core package the C# types that formats, metadata sources and runtime profiles
  implement, and pass their implementations in; never create or look one up. The reference graph check keeps the
  core package from depending on any of them
- <a id="cr-9"></a>CR-9 DO name the folder and the namespace of a component type after it, in the plural, such as
  `Entities`. Use the same folder name in every nupkg. An analyzer checks that each namespace matches its folder. One
  name then finds the reader, the writer and the validation rules of a component type
- <a id="cr-10"></a>CR-10 DO keep the component types of subcomponents, and component elements, in the folder of their
  parent component type, such as attributes under `Entities`
- <a id="cr-11"></a>CR-11 DO NOT use static abstract members in the core package. They need .NET 7 or later, and the
  core package also targets netstandard2.0 and net462

## Public API

- <a id="cr-12"></a>CR-12 DO keep a member internal unless it is meant to be used
- <a id="cr-13"></a>CR-13 DO list the public surface of every nupkg in a file in the repository. A change to it is then
  a line in the diff
- <a id="cr-14"></a>CR-14 DO label every public API as stable, preview or experimental
- <a id="cr-15"></a>CR-15 DO NOT make an undeclared incompatible change to a stable API. A check compares each nupkg
  with its previous release and fails on one
- <a id="cr-16"></a>CR-16 DO announce the removal of a stable API one release ahead, with its replacement
- <a id="cr-17"></a>CR-17 DO document every public member: a public member without a documentation comment is an error
- <a id="cr-18"></a>CR-18 DO make a C# type sealed and read-only unless it holds options. Unsealing it or adding a
  setter later is compatible, while the reverse breaks consumers
- <a id="cr-19"></a>CR-19 DO NOT remove or renumber a value of an enum; only add values
- <a id="cr-21"></a>CR-21 DO NOT let a production assembly see the internals of another. What one nupkg needs from
  another is public API, the same that an extension gets. A test over `InternalsVisibleTo` checks it

## In the backend

TALXIS/backend is written in C# too. Its code follows [Single ownership](#single-ownership) and
[Public API](#public-api), and its build runs the glossary's analyzer ([Enforcement](#enforcement)). The design rules
above and [Classes and folders](#classes-and-folders) hold only in the kernel. The backend's tiers, and the checks that
enforce them, are its own.

## Related

- [Nupkgs](design/structure/nupkgs.md): the tiers, and what each nupkg may know
- [Performance and portability](design/structure/performance.md): trimming, budgets and static state
- [Component types](design/metadata/component-types.md): one folder for each component type, and no branching on it
- [Contributing across repositories](platform/contributing.md): checks, diagnostic codes and the other shared rules
- [Review](design/review.md): how a review of a kernel pull request uses these rules
