# Enforcement

The code rules say how the kernel's C# code is written, and each comes with the check that enforces it
([CHK-4](../contributing/checks-in-the-build.md#chk-4)). The design rules live in the topics, such as the tiers in
[Nupkgs](../design/structure/nupkgs.md), and this page names the check for each of them. The rules every TALXIS
repository shares, those for checks included, are in [Contributing across repositories](../contributing/README.md).

## Example

A format package calls `File.ReadAllText`, and the build fails: banned symbols let only one class use the file system's
C# types. The message names the [file set](../platform/glossary.md#file-set) to use instead
([CHK-6](../contributing/checks-in-the-build.md#chk-6)). The agent reads through the file set, and the build passes.
Adding the call to a baseline would have weakened the check ([CHK-1](../contributing/checks-in-the-build.md#chk-1)).

## How it works

### Kinds of check in the kernel

Every check fails `dotnet build` or `dotnet test` ([CHK-5](../contributing/checks-in-the-build.md#chk-5)). The kernel's
checks, by the [kinds of check](../contributing/checks-in-the-build.md), from the strongest:

| Kind | In the kernel |
|---|---|
| Structure | Project references, visibility, and collaborators that are passed in |
| Analyzers | Banned symbols for each tier, the public API files, the .NET SDK's analyzers, and this repository's analyzers for rules nothing else expresses |
| Contract tests | One suite for each property that everything registered must have, such as a format package writing an unchanged solution back byte for byte. Each suite runs over the registries of component types, formats, metadata sources and validation rules |
| Ratchets | The count of suppressions (`#pragma warning disable`, `SuppressMessage`, `NoWarn`), and the glossary's baseline |

The glossary's analyzer reports a C# type name that breaks the glossary as TXA001, and a document that does as TXA003.
Its baseline, `eng/GlossaryBaseline.txt`, lists the C# type names that broke the glossary when the check came in. TXA002
reports a line of it that no longer matches.

### Design rules and their checks

The rules below live in their topics or in [Contributing](../contributing/README.md). Each has one check:

| Rule | Check |
|---|---|
| [NP-1](../design/structure/nupkgs.md#np-1): a nupkg depends only on lower tiers | Project references; a build check on the reference graph |
| [NP-2](../design/structure/nupkgs.md#np-2): no dependency of the core package flows on to its consumers | A build check on the core package's dependencies |
| [NP-3](../design/structure/nupkgs.md#np-3): the core package uses `System.*` only, without XML, files, network, console, process environment, clock or random source | Banned symbols for the core package |
| [NP-5](../design/structure/nupkgs.md#np-5), [CT-2](../design/metadata/component-types.md#ct-2): Dataverse facts only in the Dataverse runtime profile, and component type codes also in the format packages of Dataverse solutions | An analyzer |
| [NP-6](../design/structure/nupkgs.md#np-6): paths, file names and folder layouts only in the format package that owns them | Banned symbols outside format packages; an analyzer for path parameters in public APIs |
| [NP-7](../design/structure/nupkgs.md#np-7): no reference to MSBuild, HTTP, a transport or a particular front end | The reference graph check; banned namespaces |
| [PR-12](../design/principles.md#pr-12): no dependency of the kernel on a library for a neighboring concern | The reference graph check |
| [FM-6](../design/formats/format-packages.md#fm-6): files only through a file set | Banned symbols: one class may use the file system's C# types |
| [SRC-1](../design/workspace/metadata-sources.md#src-1): no code asks which metadata source supplied a solution | An analyzer for a C# type test of a metadata source, or of a format, outside its own folder |
| [PRT-1](../design/structure/supported-runtimes.md#prt-1): safe for trimming and ahead-of-time compilation | The trimming and ahead-of-time analyzers, as errors |
| [PRT-2](../design/structure/supported-runtimes.md#prt-2), [CT-10](../design/metadata/component-types.md#ct-10): no mutable static state | An analyzer for static state |
| [CLS-5](../design/metadata/component-types-in-csharp.md#cls-5): no branching on the component type outside its class or the code of one file format | An analyzer for a `switch` or a chain of C# type tests over component types |
| [CLS-6](../design/metadata/component-types-in-csharp.md#cls-6): adding a component type changes no other folder | A test registers a component type the kernel has never seen, and runs the contract tests on it |
| [VR-2](../design/checking/validation-rules.md#vr-2), [VR-3](../design/checking/validation-rules.md#vr-3): a validation rule reads only what it declared, and changes nothing | The entry point of a validation rule offers nothing else |
| [DCO-3](../contributing/diagnostic-codes.md#dco-3): no shipped diagnostic code removed or reused | A test over the file that lists the shipped diagnostic codes |

### In the backend

TALXIS/backend is written in C# too. Its code follows [Single ownership](single-ownership.md#single-ownership) and
[Public API](public-api.md#public-api), and its build runs the glossary's analyzer ([Enforcement](#enforcement)). The
design rules above and [Classes and folders](classes-and-folders.md#classes-and-folders) hold only in the kernel. The
backend's tiers, and the checks that enforce them, are its own.

## Related

- [Single ownership](single-ownership.md#single-ownership),
  [Classes and folders](classes-and-folders.md#classes-and-folders) and [Public API](public-api.md#public-api): the code
  rules
- [Nupkgs](../design/structure/nupkgs.md): the tiers, and what each nupkg may know
- [Supported runtimes](../design/structure/supported-runtimes.md): trimming and static state
- [Checks in the build](../contributing/checks-in-the-build.md): what every TALXIS repository asks of a check
- [Review questions](../design/review-questions.md): how a review of a kernel pull request uses these rules
