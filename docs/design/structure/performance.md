# Performance and portability

The kernel must answer within a second on a large workspace. It must also run wherever its consumers run: in a build on
.NET, in a Dataverse plug-in on .NET Framework, in a browser on WebAssembly. Budgets in numbers, each checked by a test,
keep speed and size from eroding one change at a time.

## Example

In the [support desk](../purpose.md#example), an agent renames the attribute `sd_priority` of the entity `sd_ticket`.
Within 100 ms the language server reports that the view "Active tickets" still sorts by the old name. The same kernel,
compiled to WebAssembly, answers the metadata API in the browser where the support desk's front end runs.

## How it works

### Budgets

A large workspace is 35 solutions with about 2,000 component instances, together with the base metadata-only solution
nupkg of Dataverse's own solutions ([SN-4](../loading-and-saving/solution-nupkgs.md#sn-4),
[SN-5](../loading-and-saving/solution-nupkgs.md#sn-5)). A typical solution has about 200 component instances. For scale,
Dataverse's own solutions, as a development environment holds them, have about 49,000 component instances, and 102,000
with web resources, plug-in steps and workflows. A simple implementation that meets the budgets is enough.

| What | Budget |
|---|---|
| Cold load of a large workspace | Under 1 s |
| One changed file, to the effective metadata and refreshed diagnostics | Under 100 ms, never over 1 s |
| Lookup of a component instance by identity | Constant time |
| Full validation of a large workspace, in a warm process | Under 1 s |
| One workspace edit from a new process, written to disk | Under 1 s |
| Comparison of two states of a large workspace | Under 1 s |
| Retained memory of a loaded workspace | Under 2 KB per component instance |
| Cold load of a [metadata snapshot](../../platform/glossary.md#solutions-and-metadata) of a typical solution | Under 100 ms |
| Size of the core package | A few hundred kilobytes |
| Browser build of the core package, the SolutionPackager format package and the metadata API package | Trims with no warning from this repository's code; compiled ahead of time; under about 8 MB compressed with the .NET runtime; ready in under 1 s |
| Loading what one page needs, in the browser build | Under 100 ms |

The browser build favors a fast start over a small download. A browser downloads it once per release and caches it by
package version.

### Runtimes

| Runtime | Who runs the kernel there | Rule |
|---|---|---|
| .NET | The command line, the build, the language server, the backend | [NP-9](nupkgs.md#np-9) |
| .NET Framework 4.6.2, in a Dataverse plug-in | Plug-ins that read stored queries | [NP-10](nupkgs.md#np-10) |
| WebAssembly, in a browser | The frontend's [metadata provider](../../platform/glossary.md#user-interface) | [PF-3](#pf-3), and [UL-8](../layering/user-layers.md#ul-8) for why |

### Indexes

The kernel finds a component instance through an index: by its identity, or by a relation that queries follow. Queries
follow these relations: an entity's attributes, forms and views; an app module's component instances; everything a
solution contains.

## Rules

- <a id="pf-1"></a>PF-1 DO meet every budget in [Budgets](#budgets), checked in continuous integration by a test on a
  large workspace fixture. Each test comes with the first code its budget covers. A budget first measured once a process
  host exists is missed by a design too late to change
- <a id="pf-2"></a>PF-2 DO look up component instances through an index, never by a scan. A scan grows with the
  workspace and breaks the 100 ms budget of one change
- <a id="pf-3"></a>PF-3 DO keep the nupkgs of the browser build safe for trimming and ahead-of-time compilation: no
  serialization by reflection, no code generated at run time. The trimmer removes code that only reflection reaches, so
  the browser build would fail as it runs. Extensions are found as [EX-2](extensions.md#ex-2) says
- <a id="pf-4"></a>PF-4 DO NOT keep a cache, a set of validation rules, a clock or other mutable state in a static
  field; pass it in. Two workspaces in one process, as in a language server or the backend, would see each other's
  state. The component type registry has its own rule, [CT-10](../metadata/component-types.md#ct-10)
- <a id="pf-5"></a>PF-5 DO perform once any expensive work that doesn't depend on the input, such as compiling the XML
  schemas
- <a id="pf-6"></a>PF-6 DO read and parse a file only once for each state of its content. A second read can see newer
  content than the first, so two steps disagree
- <a id="pf-7"></a>PF-7 DO take a `CancellationToken` in every kernel API that can run longer than a few milliseconds,
  validation rules and entry points of extensions included. A token added later changes every public signature
- <a id="pf-8"></a>PF-8 DO yield between component instances in a long operation in the browser

## Related

- [Nupkgs](nupkgs.md): target frameworks and what the core package may use
- [Extensions](extensions.md): extensions found without reflection
- [Principles](../principles.md#pr-11): why the frontend asks the kernel instead of merging solution layers itself
- [Language server](../serving/language-server.md): the process host that runs the whole path within the budget
- [Metadata API](../serving/metadata-api.md): what the browser build answers
- [Metadata snapshots](../loading-and-saving/metadata-snapshots.md): fast start
