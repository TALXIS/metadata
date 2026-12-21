# Review

A review of a kernel pull request checks its diff against the rules of these documents. A review agent runs it on every
pull request, and people review the same way. [Reviewing a pull request](../platform/review.md) holds what every TALXIS
repository shares, and this page adds what the kernel's documents need.

## Example

A pull request adds a `switch` over component types to a validation rule. The reviewer writes a finding on that line: it
cites [CT-8](metadata/component-types.md#ct-8) and suggests moving each branch into the class of its component type.
CT-8 is a DO NOT rule, so the finding fails the check ([RVP-4](../platform/review.md#rvp-4)).

## Where the rules are

| Document | Holds |
|---|---|
| [Principles](principles.md) | The stances that hold in every part of the kernel |
| The topic of the changed code | Its rules, and the behavior of Dataverse it must match |
| [Code rules](../code-rules.md) | What the build checks: tiers, analyzers and the public API |
| [Glossary](../platform/glossary.md) | One term for each concept, and the words never used alone |
| [Contributing](../platform/contributing.md) | What holds in every TALXIS repository: terms, checks and diagnostic codes |
| [Writing documents](../platform/writing-documents.md) | How every TALXIS repository writes its documents |
| [Gaps](../gaps.md) | What the code still lacks |

## What to check

The reviewer answers the [questions every repository asks](../platform/review.md#what-to-check), then each of these that
applies to the change:

| Subject | Question | Rules |
|---|---|---|
| Meaning or bytes | Does it put a fact into the metadata, or only move text between files? | [Code works on metadata](principles.md#code-works-on-metadata) |
| Every source and format | Does it work for metadata from a solution nupkg or a live environment, and for a format other than the SolutionPackager folder? | [Metadata sources](loading-and-saving/metadata-sources.md#rules), [Formats](loading-and-saving/formats.md#rules) |
| Whole workload | Does it hold for a component instance from a solution the workspace depends on, and tell "does not exist" from "not loaded"? | [Workspace](loading-and-saving/workspace.md#rules) |
| Runtime | Is each line true on a runtime other than Dataverse? A Dataverse fact belongs in the Dataverse runtime profile, and a fact about Dataverse's files in their format package | [CT-2](metadata/component-types.md#ct-2), [NP-5](structure/nupkgs.md#np-5), [NP-6](structure/nupkgs.md#np-6) |
| Every channel | Does behavior it adds hold for a caller that never opens a form? | [Workload contract](serving/workload-contract.md#rules) |
| User layers | Does it assume the same effective metadata for everyone, or a fixed set of scopes? | [User layers](layering/user-layers.md#rules) |
| Core | Does the core package gain a nupkg dependency, file access, reflection, static state or a member for each component type? | [Nupkgs](structure/nupkgs.md#rules), [CT-8](metadata/component-types.md#ct-8), [CT-10](metadata/component-types.md#ct-10) |
| Cost | What does it do to load time, to the time from a change to its diagnostics, and to the size of the core package? | [Performance and portability](structure/performance.md#rules) |
| Seams and consumers | Does it belong on the other side of a seam? Which code of a consumer does it let be deleted? | [PR-9](principles.md#pr-9) to [PR-11](principles.md#pr-11) |
| Code rules | Which check enforces a tier boundary it adds? Does a change to the public API follow the code rules? | [Code rules](../code-rules.md#enforcement), [Public API](../code-rules.md#public-api) |
| Agents | Can an agent in an offline container use it and check the result? | [PR-13](principles.md#pr-13) to [PR-16](principles.md#pr-16) |

## Related

- [Reviewing a pull request](../platform/review.md): the procedure every TALXIS repository shares
- [Principles](principles.md): the rules that hold in every part of the kernel
- [Gaps](../gaps.md): what the code still lacks, and the rows a pull request closes
