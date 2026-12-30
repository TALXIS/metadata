# Supported runtimes

The kernel must run wherever its consumers run: in a build on .NET, in a Dataverse plug-in on .NET Framework, in a
browser on WebAssembly.

## Example

In the [support desk](../purpose.md#example), the kernel that a language server runs, compiled to WebAssembly, answers
the metadata API in the browser where the support desk's front end runs.

## How it works

The kernel runs on three runtimes:

| Runtime | Who runs the kernel there | Rule |
|---|---|---|
| .NET | The command line, the build, the language server, the backend | [NP-9](nupkgs.md#np-9) |
| .NET Framework 4.6.2, in a Dataverse plug-in | Plug-ins that read stored queries | [NP-10](nupkgs.md#np-10) |
| WebAssembly, in a browser | The frontend's [metadata provider](../../platform/glossary.md#user-interface) | [PRT-1](#prt-1), and [UL-8](../layering/user-layers.md#ul-8) for why |

## Rules

- <a id="prt-1"></a>PRT-1 DO keep the nupkgs of the browser build safe for trimming and ahead-of-time compilation: no
  serialization by reflection, no code generated at run time. The trimmer removes code that only reflection reaches, so
  the browser build would fail as it runs. Extensions are found as [EX-2](extensions.md#ex-2) says
- <a id="prt-2"></a>PRT-2 DO NOT keep a cache, a set of validation rules, a clock or other mutable state in a static
  field; pass it in. Two workspaces in one process, as in a language server or the backend, would see each other's
  state. The component type registry has its own rule, [CT-10](../metadata/component-types.md#ct-10)
- <a id="prt-3"></a>PRT-3 DO yield between component instances in a long operation in the browser

## Related

- [Nupkgs](nupkgs.md): target frameworks and what the core package may use
- [Performance](performance.md): the budgets of the browser build
- [Extensions](extensions.md): extensions found without reflection
- [Principles](../principles.md#pr-11): why the frontend asks the kernel instead of merging solution layers itself
- [Metadata API](../apis-and-tools/metadata-api.md): what the browser build answers
- [Query library](../libraries/query-library.md#the-same-result-everywhere): the same diagnostics in a build and in a
  plug-in
