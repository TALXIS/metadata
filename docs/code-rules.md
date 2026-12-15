# Code rules

The code rules say how the kernel's C# code is written, and each comes with the check that enforces it. Most of the code
is written by coding agents, in sessions that don't know of each other. An agent follows the code it sees and the errors
it gets more reliably than a document.

The design rules live in the topics, such as the tiers in [Nupkgs](design/structure/nupkgs.md). This page names the
check for each of them, and holds the rules about how code is written. The rules every TALXIS repository shares are in
[Contributing across repositories](platform/contributing.md).

## Example

A format package calls `File.ReadAllText`, and the build fails: banned symbols let only one class use the file system's
C# types. The message names the [file set](platform/glossary.md#file-set) to use instead ([CR-2](#cr-2)). The agent
reads through the file set, and the build passes. Adding the call to a baseline would have weakened the check
([CN-7](platform/contributing.md#cn-7)).

## Enforcement

Every check fails `dotnet build` or `dotnet test`. Checks come in four kinds, from the strongest:

| Strength | Kind | How it holds a rule |
|---|---|---|
| 1 | Structure | What the compiler can't reach can't be misused: project references, visibility, and collaborators that are passed in |
| 2 | Analyzers | Build errors with a code: banned symbols for each tier, the public API files, the .NET SDK's analyzers, and this repository's analyzers for rules nothing else expresses |
| 3 | Contract tests | One suite for each property that everything registered must have, such as a format package writing an unchanged solution back byte for byte. Each suite runs over the registries of component types, formats, metadata sources and validation rules, so whatever is registered is covered at once |
| 4 | Ratchets | For a measure that can't be zero yet, a checked-in baseline of the current violations. The check fails when the baseline grows or lists something that no longer violates, so it only shrinks and stays exact |

Suppressions (`#pragma warning disable`, `SuppressMessage`, `NoWarn`) are counted, and the count is a ratchet. The
glossary's analyzer has a baseline too, `eng/GlossaryBaseline.txt`: the C# type names that broke the glossary when its
check came in. TXA002 reports a line of it that no longer matches.

- <a id="cr-1"></a>CR-1 DO run every check in `dotnet build` and `dotnet test`, offline. They run the same on a
  developer's machine, in an agent's container and in continuous integration. A check that needs a network or another
  tool is skipped where an agent works
- <a id="cr-2"></a>CR-2 DO name, in the message of a failing check, the API to use or the place the code belongs, and
  link to the rule. The agent that hits the check then fixes the code, not the check
- <a id="cr-3"></a>CR-3 DO choose the strongest kind of check that can express a rule. A weaker kind catches less, and
  catches it later
- <a id="cr-4"></a>CR-4 DO use a ratchet only for violations that exist when its rule comes in. A rule that all code
  keeps needs a plain check, which tolerates nothing

## Design rules and their checks

The rules below live in their topics or in [Contributing](platform/contributing.md). Each has one check:

| Rule | Check |
|---|---|
| [NP-1](design/structure/nupkgs.md#np-1): a nupkg depends only on lower tiers | Project references; a build check on the reference graph |
| [NP-2](design/structure/nupkgs.md#np-2): no dependency of the core package flows on to its consumers | A build check on the core package's dependencies |
| [NP-3](design/structure/nupkgs.md#np-3): the core package uses `System.*` only, without XML, files, network, console, process environment, clock or random source | Banned symbols for the core package |
| [NP-5](design/structure/nupkgs.md#np-5), [CT-2](design/metadata/component-types.md#ct-2): Dataverse facts and component type codes only in the Dataverse runtime profile and the format packages of Dataverse solutions | An analyzer |
| [NP-6](design/structure/nupkgs.md#np-6): paths, file names, folder layouts and XML element names only in their format package | Banned symbols outside format packages; an analyzer for path parameters in public APIs |
| [NP-7](design/structure/nupkgs.md#np-7), [PR-12](design/principles.md#pr-12): no reference to a neighboring library, a process host, a transport, MSBuild or a command line library | The reference graph check; banned namespaces |
| [FM-6](design/loading-and-saving/formats.md#fm-6): files only through a file set | Banned symbols: one class may use the file system's C# types |
| [PF-3](design/structure/performance.md#pf-3): safe for trimming and ahead-of-time compilation | The trimming and ahead-of-time analyzers, as errors |
| [PF-4](design/structure/performance.md#pf-4), [CT-9](design/metadata/component-types.md#ct-9): no mutable static state | An analyzer for static state |
| [CT-7](design/metadata/component-types.md#ct-7): no branching on the component type outside its class or a format package | An analyzer for a `switch` or a chain of C# type tests over component types |
| [CT-8](design/metadata/component-types.md#ct-8): adding a component type changes no other folder | A test registers a component type the kernel has never seen, and runs the contract tests on it |
| [VR-2](design/checking/validation-rules.md#vr-2), [VR-3](design/checking/validation-rules.md#vr-3): a validation rule reads only what it declared | The entry point of a validation rule offers nothing else |
| [CN-18](platform/contributing.md#cn-18): no shipped diagnostic code removed or reused | A test over the file that lists the shipped diagnostic codes |

## Single ownership

Duplication is the main defect in this repository's code. An agent that can't find the existing helper writes a new one,
and the two drift.

- <a id="cr-5"></a>CR-5 DO give every piece of knowledge one home, in the lowest tier that may know it. A rule of the
  solution framework, a fact about Dataverse, a detail of a file layout and a helper each have one. Every other place
  calls the home, so a fix lands once
- <a id="cr-6"></a>CR-6 DO ban a low-level API that invites a second implementation everywhere but in its home, and name
  the home in the message of the ban. Reading files, loading XML, comparing names and component instance ids,
  normalizing identifiers, resolving labels, and detecting line endings and encodings are banned this way. The build
  error then leads an agent to the existing helper
- <a id="cr-7"></a>CR-7 DO NOT clone code. Bodies that are the same once identifier names and literals are ignored fail
  the build within a nupkg, and a check across nupkgs. Clones drift, and a fix reaches only one of them
- <a id="cr-8"></a>CR-8 DO NOT keep dead code or compatibility shims: an unused member is an error, and code that
  nothing calls is deleted. An agent reads dead code as an example and copies it
- <a id="cr-9"></a>CR-9 DO share fixtures and builders between tests, so that a test states only what is particular to
  it. A shared builder then changes once when the metadata does

## Classes and folders

- <a id="cr-10"></a>CR-10 DO give a class one job for one component type: it reads, writes or checks. Limits on the
  size, complexity and coupling of a C# type and a method check it. A class with two jobs changes for two reasons
- <a id="cr-11"></a>CR-11 DO keep interfaces small: what only some component types have, such as merging or
  component elements, is an interface of its own. A component type then implements only what it has
- <a id="cr-12"></a>CR-12 DO NOT test which format or metadata source an object is outside its own folder; every one
  passes the same contract tests. An analyzer reports such a C# type test. A caller that asks must change for every new
  format or metadata source
- <a id="cr-13"></a>CR-13 DO define in the core package the C# types that formats, metadata sources and runtime profiles
  implement. Pass collaborators in; never create or look them up. The reference graph, the static state analyzer and
  banned ambient APIs check it. A test then passes in what it needs, and the core package depends on nothing
- <a id="cr-14"></a>CR-14 DO name the folder and the namespace of a component type after it, in the plural, such as
  `Entities`. Use the same folder name in every nupkg. An analyzer checks that each namespace matches its folder. One
  name then finds the reader, the writer and the validation rules of a component type
- <a id="cr-15"></a>CR-15 DO keep the component types of subcomponents, and component elements, in the folder of their
  parent component type, such as attributes under `Entities`. A change to entities then touches one folder in each nupkg
- <a id="cr-16"></a>CR-16 DO NOT use static abstract members in the core package. They need .NET 7 or later, and the
  core package also targets netstandard2.0 and net462

## Public API

- <a id="cr-17"></a>CR-17 DO keep a member internal unless it is meant to be used. Everything public is a promise to
  consumers
- <a id="cr-18"></a>CR-18 DO list the public surface of every nupkg in a file in the repository. A change to it is then
  a line in the diff that a reviewer sees
- <a id="cr-19"></a>CR-19 DO label every public API as stable, preview or experimental. Consumers then know what they
  may rely on, and the compatibility check knows what to compare
- <a id="cr-20"></a>CR-20 DO NOT make an undeclared incompatible change to a stable API. A check compares each nupkg
  with its previous release and fails on one. A consumer would otherwise break on an update it took as safe
- <a id="cr-21"></a>CR-21 DO announce the removal of a stable API one release ahead, with its replacement. Consumers
  then get a release to move
- <a id="cr-22"></a>CR-22 DO document every public member: a public member without a documentation comment is an error.
  Consumers and agents learn how to use the API from these comments
- <a id="cr-23"></a>CR-23 DO make a C# type sealed and read-only unless it holds options. Unsealing it or adding a
  setter later is compatible, while the reverse breaks consumers
- <a id="cr-24"></a>CR-24 DO NOT remove or renumber a value of an enum; only add values. Stored and serialized values
  would otherwise change meaning
- <a id="cr-25"></a>CR-25 DO NOT let a production assembly see the internals of another. What one nupkg needs from
  another is public API, the same that an extension gets. A test over `InternalsVisibleTo` checks it. Otherwise the
  kernel's own nupkgs could do what no extension can

## Related

- [Nupkgs](design/structure/nupkgs.md): the tiers, and what each nupkg may know
- [Performance and portability](design/structure/performance.md): trimming, budgets and static state
- [Component types](design/metadata/component-types.md): one folder for each component type, and no branching on it
- [Contributing across repositories](platform/contributing.md): checks, diagnostic codes and the other shared rules
- [Review](design/review.md): how a review of a kernel pull request uses these rules
