# Review

A review of a kernel pull request checks its diff against the rules of these documents. A review agent runs it on every
pull request, and people review the same way. [Reviewing a pull request](../platform/review.md) holds what every TALXIS
repository shares, and this page adds what the kernel's documents need.

## Example

A pull request adds a `switch` over component types to a validation rule. The reviewer writes a finding on that line: it
cites [CT-7](metadata/component-types.md#ct-7) and suggests moving each branch into the class of its component type.
CT-7 is a DO NOT rule, so the finding fails the check ([RVP-4](../platform/review.md#rvp-4)).

## Where the rules are

| Document | Holds |
|---|---|
| [Principles](principles.md) | The stances that hold in every part of the kernel |
| The topic of the changed code | Its rules, and the behavior of Dataverse it must match |
| [Code rules](../code-rules.md) | What the build checks: tiers, analyzers and the public API |
| [Contributing](../platform/contributing.md) | What holds in every TALXIS repository: terms, checks, diagnostic codes and documents |
| [Gaps](../gaps.md) | What the code still lacks |

## What to check

The reviewer answers each question that applies to the change. The description of a pull request is a short reading
guide and doesn't answer them.

| Subject | Question | Rules |
|---|---|---|
| Purpose | Which step of the [roadmap](../roadmap.md) does it serve, or which consumer is blocked without it? | [RV-1](#rv-1) |
| Meaning or bytes | Does it put a fact into the metadata, or only move text between files? | [Metadata, not files](principles.md#metadata-not-files) |
| Every source and format | Does it work for metadata from a solution nupkg or a live environment, and for a format other than the SolutionPackager folder? | [Metadata sources](loading-and-saving/metadata-sources.md#rules), [Formats](loading-and-saving/formats.md#rules) |
| Dataverse's behavior | Does every claim about Dataverse that the code relies on have its row and evidence? | [PR-4](principles.md#pr-4) to [PR-6](principles.md#pr-6) |
| Whole workload | Does it hold for a component instance from a solution the workspace depends on, and tell "does not exist" from "not loaded"? | [Workspace](loading-and-saving/workspace.md#rules) |
| Runtime | Is each line true on a runtime other than Dataverse? A line that isn't belongs in the Dataverse runtime profile or in a format package | [CT-2](metadata/component-types.md#ct-2), [Nupkgs](structure/nupkgs.md#rules) |
| Every channel | Does behavior it adds hold for a caller that never opens a form? | [Workload contract](serving/workload-contract.md#rules) |
| User layers | Does it assume the same effective metadata for everyone, or a fixed set of scopes? | [User layers](layering/user-layers.md#rules) |
| Core | Does the core package gain a nupkg dependency, file access, reflection, static state or a member for each component type? | [Nupkgs](structure/nupkgs.md#rules), [CT-7](metadata/component-types.md#ct-7), [CT-9](metadata/component-types.md#ct-9) |
| Cost | What does it do to load time, to the time from a change to its diagnostics, and to the size of the core package? | [Performance and portability](structure/performance.md#rules) |
| Seams and consumers | Does it belong on the other side of a seam? Which code of a consumer does it let be deleted? | [PR-9](principles.md#pr-9) to [PR-11](principles.md#pr-11) |
| Duplicates | Does anything it adds already exist, in the kernel or in a consumer? | [CN-11](../platform/contributing.md#cn-11) |
| Checks | What fails when a code rule or a tier boundary that it adds is broken? | [Code rules](../code-rules.md#enforcement) |
| Breaking changes | Does it break a consumer of the public API, and does the matching change for that consumer come with it? | [Code rules](../code-rules.md#public-api) |
| Agents | Can an agent in an offline container use it and check the result? | [PR-13](principles.md#pr-13) to [PR-16](principles.md#pr-16) |
| Documents | Does it remove the rows of the gaps it closes? | [CN-21](../platform/contributing.md#cn-21) |

## Rules

- <a id="rv-1"></a>RV-1 DO report a broken rule even when a consumer is blocked without the change, and say whether the
  description names what will replace it. People may still approve it, but without a named replacement the exception
  stays for good

## Related

- [Reviewing a pull request](../platform/review.md): the procedure every TALXIS repository shares
- [Principles](principles.md): the rules that hold in every part of the kernel
- [Gaps](../gaps.md): what the code still lacks, and the rows a pull request closes
