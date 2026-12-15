# Purpose

The kernel is the C# library in this repository that understands Dataverse solutions without an environment. It reads
the solutions of a [workload](../platform/glossary.md#workloads-and-apps), resolves their
[solution layers](../platform/glossary.md#layers), checks them and works out what a change would do. All of it runs on
one machine, offline.

## Why it exists

A workload described in [component instances](../platform/glossary.md#solutions-and-metadata) needs far less code than
one written by hand. A component instance, such as the attribute `sd_priority` of the entity `sd_ticket`, is a few
declarative facts. The [runtime](../platform/glossary.md#workloads-and-apps) supplies the behavior, and tools check the
facts without running anything. Hand-written code has to be understood, secured and upgraded line by line. A coding
agent that works in component instances writes less of it, and a machine can verify the result.

Without the kernel, only a Dataverse environment knows what a solution amounts to. Microsoft's
[solution checker](https://learn.microsoft.com/power-apps/maker/data-platform/use-powerapps-checker) analyzes one
solution without the solutions it builds on, so it can't promise a successful import. Wrong metadata then shows up when
the solution is imported. Developers and agents need that check where they edit, as other back-end platforms offer it
through a local stack or an emulator.

The kernel implements Dataverse's solution framework as a library. The solution framework says what component types and
component instances mean, and how solutions layer, depend on each other and add
[configured component types](../platform/glossary.md#solutions-and-metadata). Dataverse's behavior is its specification
([principles](principles.md#dataverses-behavior-is-the-specification)). One open implementation keeps the command line,
the build, front ends and runtimes in agreement. Solutions then stay usable wherever a compatible runtime exists.

Success means that, given a [workspace](../platform/glossary.md#solutions-and-metadata), the kernel says what the
workload amounts to, what is wrong and what a change would do. It answers without a network, within the budgets of
[Performance and portability](structure/performance.md).

## Who uses it

The kernel serves people who would rather read a diff than click through the Power Apps maker portal. It also serves the
coding agents that work beside them. They reach it through [consumers](../platform/glossary.md#code-structure) such as
the command line, the build SDK and the backend, which [Platform overview](../platform/overview.md) lists.

## Example

A team has run its support desk for years. A user reports that new tickets always get the priority "Low". An agent gets
the repository and the report, in a container with no network:

| The agent | The kernel gives it |
|---|---|
| Finds the component instance | The attribute `sd_priority` and its default value, read from the source files |
| Learns why it has that value | The solution that sets it, and the solution layers beneath |
| Sees what a fix affects | Every form, view and business rule that uses the attribute |
| Makes the change | A [workspace edit](../platform/glossary.md#solutions-and-metadata), written back to the source files |
| Validates it | The diagnostics of the whole workload, with no environment |

## What it does

Each capability is usable without the others.

| Capability | What it gives |
|---|---|
| [Whole workload](loading-and-saving/workspace.md) | The solutions a repository builds and every solution they depend on, read, checked and changed together |
| [Exact writing](loading-and-saving/writing-back.md) | An unchanged solution written back without a diff, and a change that touches only its own files |
| [Feedback on edit](serving/language-server.md) | A language server that tells an editor or an agent what is wrong after each change, and offers fixes |
| [Metadata API](serving/metadata-api.md) | Dataverse's metadata requests answered from source files, a live environment or both, on a server or in a browser |
| [Solution messages](serving/solution-messages.md) | Import, upgrade, uninstall and export answered as Dataverse answers them, so that a local environment rehearses a deployment |
| [One workload on every channel](serving/workload-contract.md) | One description of a workload for a graphical front end, a conversation, an API and an agent |
| [User layers](layering/user-layers.md) | Forms, views, navigation and commands that people adjust for themselves, where the [deployed metadata](../platform/glossary.md#solutions-and-metadata) allows it |
| [Existing workloads](loading-and-saving/metadata-sources.md) | A workload never kept in source control, loaded from its live environment the same way as from source files |
| [State comparison](layering/metadata-versions.md) | Any two states of a workload, such as a commit and an environment, compared by component instance, so that only the difference is deployed |
| [Typed code](serving/code-generation.md) | C# and TypeScript types from the [effective metadata](../platform/glossary.md#solutions-and-metadata), so that a compiler checks plug-ins, scripts, controls and tests |
| [Open meta model](metadata/component-types.md) | Configured component types, and formats and validation rules from [extensions](structure/extensions.md), that work without a change to the kernel. A new component type is rare: [CT-10](metadata/component-types.md#ct-10) |

## Out of scope

The kernel has no process of its own, and it never stores records, runs business logic or renders UI
([PR-9](principles.md#pr-9)). The backend runs a workload: it stores records and runs plug-ins and business rules. The
frontend presents a workload, and flows run in a separate service. The command line, the build SDK and the template pack
host the kernel and feed it. [Platform overview](../platform/overview.md) lists every concern and the repository that
owns it.

Two neighboring libraries live in this repository, apart from the kernel: the [query library](libraries/query.md) for
FetchXML and OData queries, and the [data packages library](libraries/data-packages.md). The kernel doesn't depend on
them ([PR-12](principles.md#pr-12)).

## Related

- [Principles](principles.md): the stances that decide a design question anywhere in the kernel
- [Roadmap](../roadmap.md): the order in which the capabilities arrive
- [Platform overview](../platform/overview.md): which TALXIS repository owns what
