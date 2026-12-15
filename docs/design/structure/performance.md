# Performance and portability

The kernel must answer within a second on a large workspace. It must also run wherever its consumers run: in a build on
.NET, in a Dataverse plug-in on .NET Framework, in a browser on WebAssembly. Budgets in numbers, each checked by a test,
keep speed and size from eroding one change at a time.

## Example

A team builds a support desk. An agent renames the attribute `sd_priority` of the entity `sd_ticket`. Within 100 ms the
language server reports that the view "Active tickets" still sorts by the old name. The same kernel, compiled to
WebAssembly, answers the metadata API in the browser where the support desk's front end runs.

## How it works

### Budgets

A large workspace is 35 solutions with about 2,000 component instances. A typical solution has about 200. A simple
implementation that meets the budgets is enough.

| What | Budget |
|---|---|
| Cold load of a large workspace | Under 1 s |
| One changed file, to the effective metadata and refreshed diagnostics | Under 100 ms, never over 1 s |
| Lookup of a component instance by identity | Constant time |
| Full validation of a large workspace, in a warm process | Under 1 s |
| One workspace edit from a new process, written to disk | Under 1 s |
| Comparison of two states of a large workspace | Under 1 s |
| Cold load of a [metadata snapshot](../../platform/glossary.md#solutions-and-metadata) of a typical solution | Under 100 ms |
| Size of the core package | A few hundred kilobytes |
| Browser build of the core package, the SolutionPackager format package and the metadata API package | Trims with no warning from this repository's code; under 3 MB compressed with the .NET runtime; ready in under 1 s |

### Runtimes

| Runtime | Who runs the kernel there | What the kernel needs there |
|---|---|---|
| .NET | The command line, the build, the language server, the backend | netstandard2.0 ([NP-9](nupkgs.md#np-9)) |
| .NET Framework 4.6.2, in a Dataverse plug-in | Plug-ins that read stored queries | net462 for the core package and the query library ([NP-10](nupkgs.md#np-10)) |
| WebAssembly, in a browser | The frontend's [metadata provider](../../platform/glossary.md#user-interface), for example to apply user layers on Dataverse | Trimming and ahead-of-time compilation ([PF-3](#pf-3)) |

The frontend's own code never merges solution layers or validates. The frontend asks the kernel instead, which runs in
the same browser.

### Indexes

The kernel finds a component instance through an index: by its identity, or by a relation that queries follow. Queries
follow these relations: an entity's attributes, forms and views; an app module's component instances; everything a
solution contains.

## Rules

- <a id="pf-1"></a>PF-1 DO meet every budget in [Budgets](#budgets), checked by a test in continuous integration from
  the first code that the budget covers. A budget first measured once a process host exists is missed by a design too
  late to change
- <a id="pf-2"></a>PF-2 DO look up component instances through an index, never by a scan. A scan grows with the
  workspace and breaks the 100 ms budget of one change
- <a id="pf-3"></a>PF-3 DO keep the nupkgs of the browser build safe for trimming and ahead-of-time compilation: no
  serialization by reflection, no code generated at run time. The trimmer removes code that only reflection reaches, so
  the browser build would fail as it runs. Extensions are found as [EX-2](extensions.md#ex-2) says
- <a id="pf-4"></a>PF-4 DO NOT keep a cache, a set of validation rules, a clock or other mutable state in a static
  field; pass it in. Two workspaces in one process, as in a language server or the backend, would see each other's
  state. The component type registry has its own rule, [CT-9](../metadata/component-types.md#ct-9)
- <a id="pf-5"></a>PF-5 DO perform once any expensive work that doesn't depend on the input, such as compiling the XML
  schemas. Repeating it on every call spends the budget of one change before any check runs
- <a id="pf-6"></a>PF-6 DO read and parse a file only once for each state of its content. A second read costs time from
  the budget and can see newer content than the first, so two steps disagree

## Acceptance

- The kernel answers the metadata API in a browser, within the budgets
- Each budget has a test on a large workspace fixture that fails when the budget is missed
- The browser build trims with no warning from this repository's code

## Related

- [Nupkgs](nupkgs.md): target frameworks and what the core package may use
- [Extensions](extensions.md): extensions found without reflection
- [Language server](../serving/language-server.md): the process host that first runs the whole path within the budget
- [Metadata API](../serving/metadata-api.md): what the browser build answers
- [Metadata snapshots](../loading-and-saving/metadata-snapshots.md): fast start
