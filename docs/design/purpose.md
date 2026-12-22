# Purpose

The kernel is the C# library in this repository that implements Dataverse's
[solution framework](../platform/glossary.md#solutions-and-metadata) without an environment. The solution framework is
what Dataverse defines about solutions: what they hold, how their [solution layers](../platform/glossary.md#layers)
stack and what depends on what. Dataverse's behavior is its specification
([principles](principles.md#dataverses-behavior-is-the-specification)). A component instance, such as the attribute
`sd_priority`, is a few declarative facts, and tools check them without running anything.

The kernel reads the solutions of a [workload](../platform/glossary.md#workloads-and-apps), resolves their
solution layers, checks them and works out what a change would do. It runs on one machine and offline, within the
budgets of [Performance and portability](structure/performance.md).

Without the kernel, only a Dataverse environment knows what a solution amounts to. Microsoft's
[solution checker](https://learn.microsoft.com/power-apps/maker/data-platform/use-powerapps-checker) checks one solution
against best-practice rules. It doesn't resolve the solutions that one builds on, so a clean result says nothing about
whether the import succeeds. Wrong metadata then shows up only at import.

## Example

The examples in these documents follow one workload: a support desk that a team builds on Dataverse, with the publisher
prefix `sd_`. Each topic names only the parts it needs.

| Part | In the support desk |
|---|---|
| Solutions | `SupportDesk`, and `SupportDeskSla`, installed after it, which adds what service level agreements need, such as the attribute `sd_resolveby` |
| Entity | `sd_ticket`, the tickets that customers raise |
| Attribute | `sd_priority` of tickets, an option set attribute with the options Low, Normal and High |
| Form | The main form of tickets |
| View | "Active tickets" |
| App module | "Support desk" |
| Records | Tickets, and what support managers change at runtime: agreed response times, checklists, escalation rules and who is on call. No solution holds them ([ACT-2](metadata/adding-a-component-type.md#act-2)) |

The team has run the support desk for years. A user reports that new tickets always get the priority "Low". A
[coding agent](../platform/glossary.md#coding-agent) gets the repository and the report, in a container with no network:

| The coding agent | The kernel gives it |
|---|---|
| Finds the component instance | The attribute `sd_priority` and its default value, read from the source files |
| Learns why it has that value | The solution that sets it, and the solution layers beneath |
| Sees what a fix affects | Every form, view and business rule that uses the attribute |
| Makes the change | A [workspace edit](../platform/glossary.md#solutions-and-metadata), written back to the source files |
| Validates it | The diagnostics of the whole workload, with no environment |

## Who uses it

The kernel serves developers who work in source files, and the coding agents beside them. They reach it through
[consumers](../platform/glossary.md#code-structure): the command line, the build SDK, the backend and the frontend. All
of them use this one implementation. The [design index](README.md) lists what the kernel offers them, topic by topic.

## Out of scope

The kernel has no process of its own. It stores no records, runs no business logic and renders no UI
([PR-9](principles.md#pr-9)). The page [TALXIS repositories](../platform/repositories.md) names the repository that owns
each of these.

Two neighboring libraries live in this repository, apart from the kernel: the
[query library](libraries/query-library.md) for FetchXML and OData queries, and the
[data packages library](libraries/data-packages-library.md). The kernel doesn't depend on them
([PR-12](principles.md#pr-12)).

## Acceptance

- A coding agent in a container with no network gets the support desk's repository and the report of the example. It
  does each step of the [example](#example) with the kernel alone

## Related

- [Design index](README.md): every topic of the kernel's design
- [Principles](principles.md): the stances that decide a design question anywhere in the kernel
- [Roadmap](../roadmap.md): the order of work
- [TALXIS repositories](../platform/repositories.md): which TALXIS repository owns what
