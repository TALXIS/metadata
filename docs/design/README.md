# Kernel design documents

The kernel's design documents describe where the kernel will end up. Coding agents converge on them, and a review of
every pull request checks the change against their rules ([Review](review.md)).

Each topic answers one question under the same headings: Example, How it works, Rules, How Dataverse does it,
Acceptance, Related. A topic leaves out a heading it doesn't need. Each rule has an anchor that a review comment cites,
such as [CT-7](metadata/component-types.md#ct-7).

The documents describe the target, never the code as it is. What the code still lacks is in [Gaps](../gaps.md), and the
order of work is in [Roadmap](../roadmap.md). The design documents take precedence over an issue, a pull request
description or any other document. An error in them is corrected in a pull request of its own.

## How the parts fit

Metadata passes through the kernel in steps, from the inputs to the programs that read the result:

| Step | Done by |
|---|---|
| 1. The resolved graph: the solutions of a [workspace](../platform/glossary.md#solutions-and-metadata) and what they depend on, from source files, solution nupkgs, a live environment or edits in memory | [Metadata sources](loading-and-saving/metadata-sources.md), the build integration |
| 2. Contributions: what each solution says about each component instance | [Format packages](loading-and-saving/formats.md) |
| 3. [Solution layers](../platform/glossary.md#layers), in import order | Core package |
| 4. The [effective metadata](../platform/glossary.md#solutions-and-metadata), one [metadata version](../platform/glossary.md#solutions-and-metadata) at a time | Core package |
| 5. The dependency graph and the diagnostics | Core package, validation rules |
| 6. Answers to other programs: the language server, the metadata API, the workload contract, generated code | [Consumers](../platform/glossary.md#code-structure), through API packages and generators |

Each step is a pure function of the output of the step before it.

## Start here

- [Purpose](purpose.md): what the kernel is for, who uses it, and what it leaves to other repositories.
- [Principles](principles.md): the stances that decide a design question anywhere in the kernel, and what counts as
  evidence of Dataverse's behavior.
- [Review](review.md): how a reviewer checks a kernel pull request against these documents.
- [Gaps](../gaps.md): what the code still lacks, one row for each rule or Dataverse behavior.
- [Roadmap](../roadmap.md): the order of work.
- [Code rules](../code-rules.md): what the build checks in the code: tiers, analyzers and the public API.
- [Platform](../platform/overview.md): the documents every TALXIS repository shares: the overview, the glossary,
  contributing and reviewing.

## Metadata

What does the kernel hold in memory?

- [Component types](metadata/component-types.md): which component types the kernel handles, built-in and configured,
  when to add one, and the C# classes that represent them.
- [Component instances](metadata/component-instances.md): a component instance in memory: its values, its subcomponents,
  the solution it came from, and which values are behavior and which are presentation.
- [Component elements](metadata/component-elements.md): the parts inside a component instance, such as the tabs and
  sections of a form, and how each is identified and addressed.
- [Labels](metadata/labels.md): text shown to people in every language: how labels are held, which language is the base
  language, and how translations are read and written.

## Loading and saving

How does metadata get in and out?

- [Workspace](loading-and-saving/workspace.md): the solutions a repository builds and every solution they depend on,
  which the kernel reads, checks and changes together without an environment.
- [Metadata sources](loading-and-saving/metadata-sources.md): where metadata comes from: source files, solution nupkgs,
  solution zips and live environments, and how they are combined.
- [Formats](loading-and-saving/formats.md): how a format package reads files into the contributions of one solution and
  writes them back, and what each format holds.
- [Solution nupkgs](loading-and-saving/solution-nupkgs.md): how a solution travels between repositories as a nupkg, and
  what a consumer gets from it.
- [Writing back](loading-and-saving/writing-back.md): how a change in memory becomes files on disk: only what changed,
  all or nothing, with no noise in the diff.
- [Metadata snapshots](loading-and-saving/metadata-snapshots.md): a saved copy of loaded metadata that loads again
  without the parser of the format it was read from.

## Layering

How do solution layers become effective metadata?

- [Solution layers](layering/solution-layers.md): how the solutions in an environment stack up for each
  component instance, managed and unmanaged, as Dataverse stacks them.
- [Merging](layering/merging.md): how the solution layers of one component instance combine: the top solution layer
  wins, or the changes of every solution layer are merged.
- [Form and sitemap differences](layering/form-and-sitemap-differences.md): how a managed solution stores only its
  changes to a form or a sitemap, and how those changes are applied.
- [Managed properties](layering/managed-properties.md): which customizations a managed solution allows on its
  component instances, and how the kernel enforces them.
- [User layers](layering/user-layers.md): changes that a user or a team makes to forms and views for themselves, kept
  above the solution layers and stored as data.
- [Effective metadata](layering/effective-metadata.md): the result of merging every solution layer, which a runtime
  uses: how it is computed and kept current.
- [Dependencies](layering/dependencies.md): which component instances need which others, how the kernel finds them, and
  what they prevent.
- [Metadata versions](layering/metadata-versions.md): how the kernel tells two states of metadata apart:
  metadata versions, metadata deltas, comparing two states and the change feed.

## Changing

How is a workload changed?

- [Workspace edits](changing/workspace-edits.md): how a person, a template or an agent changes a workload: one named
  edit, applied and checked in memory before any file is written.
- [Solution operations](changing/solution-operations.md): import, update, upgrade, patch, uninstall and export, as
  Dataverse performs them, and the state an environment keeps between them.

## Checking

How is a workload checked?

- [Diagnostics](checking/diagnostics.md): how a problem is reported: its diagnostic code, severity and location, and the
  workspace edit that fixes it.
- [Validation rules](checking/validation-rules.md): which checks run over a workspace and its effective metadata, what
  each may read, and which checks hold only on Dataverse.

## Serving

What do other programs get from the kernel, which has no process of its own?

- [Metadata API](serving/metadata-api.md): how the kernel answers Dataverse's metadata requests from source files, a
  live environment or both, on a server or in a browser.
- [Solution messages](serving/solution-messages.md): the requests that import, export and uninstall solutions, as
  Dataverse defines them, answered by an API package of the kernel.
- [Language server](serving/language-server.md): how an editor or an agent learns what is wrong right after a change,
  and which fixes it can apply.
- [Workload contract](serving/workload-contract.md): what a workload offers to people and agents, described once, so
  that every front end, API and conversation presents the same workload.
- [Code generation](serving/code-generation.md): typed C# and TypeScript code generated from the effective metadata, and
  what the generated code may rely on.
- [Command line and build](serving/command-line-and-build.md): what the command line and the build SDK take from the
  kernel, and what they keep for themselves.

## Structure

How is the code organized?

- [Nupkgs](structure/nupkgs.md): how the code of the kernel is split into nupkgs, and what each nupkg may know and
  depend on.
- [Extensions](structure/extensions.md): how another library adds formats, validation rules and C# classes for
  configured component types, without a change to the kernel.
- [Performance and portability](structure/performance.md): the budgets the kernel meets, and the runtimes it runs on,
  from .NET Framework to WebAssembly in a browser.

## Libraries

Which neighboring libraries live in this repository? The kernel doesn't depend on them ([PR-12](principles.md#pr-12)).

- [Query library](libraries/query.md): the rules every part of the query library follows when it reads, checks and
  rewrites FetchXML and OData queries.
- [Data packages library](libraries/data-packages.md): how the data packages of the Configuration Migration tool are
  read and checked against the effective metadata.
