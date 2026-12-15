# Principles

Principles are the stances that decide a design question anywhere in the kernel. A rule about one feature lives in the
topic of that feature, and a principle links to it instead of repeating it.

## Dataverse's behavior is the specification

Dataverse defines what solutions mean: how [solution layers](../platform/glossary.md#layers) stack and merge, what
depends on what, and what import, upgrade and uninstall do. The kernel matches Dataverse, so that a solution behaves
after import as the kernel said it would. Each topic records the behaviors it relies on under "How Dataverse does it",
one behavior to a row.

Example: row T07 of [Component types](metadata/component-types.md#how-dataverse-does-it) says that forms merge the
changes of every solution layer. Its evidence is a Microsoft Learn page.

- <a id="pr-1"></a>PR-1 DO NOT give a solution that Dataverse accepts a meaning other than Dataverse's, or design a rule
  of the kernel where Dataverse defines one. The kernel would then predict what no environment does
- <a id="pr-2"></a>PR-2 DO go beyond Dataverse only by addition, such as [user layers](layering/user-layers.md). A
  solution that uses an addition must still import into Dataverse and work there as Dataverse treats it
- <a id="pr-3"></a>PR-3 DO put a choice of the kernel under Rules, never under "How Dataverse does it". A reader would
  take it for Dataverse's behavior and build on it as if Dataverse enforced it

### Evidence

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it). A recording is a test fixture
captured from a Dataverse environment through its public API: requests and responses, or a solution exported from it.

| Evidence | Meaning |
|---|---|
| Documentation | A Microsoft Learn page says so, and the row links it. An entity reference page counts when it names the attribute and its values |
| Observed | Seen in how Dataverse behaves. The row names a recording or links a published write-up where one exists. A test written by hand is no recording: it shows what the kernel does |
| Assumed | Neither documented nor observed. The kernel builds on it all the same |
| Open | Sources disagree, or nobody knows. The row says what is unknown, and a recording decides |

- <a id="pr-4"></a>PR-4 DO add a row under "How Dataverse does it" before code relies on a behavior of Dataverse that
  has none. A behavior that isn't written down is invented a second time, differently
- <a id="pr-5"></a>PR-5 DO give every row one kind of evidence: a Microsoft Learn link, "Observed" with a recording or a
  write-up where one exists, "Assumed" or "Open". A claim without evidence can't be checked, and a wrong one spreads
  into code
- <a id="pr-6"></a>PR-6 DO confirm an assumed row before much code depends on it, and change the row where the recording
  disagrees. Record a row about a difference between two states from each state to the other. A wrong assumption costs
  more with every line that depends on it

## Metadata, not files

The metadata holds what a solution means: identity, names, labels, attribute types and references between
[component instances](../platform/glossary.md#solutions-and-metadata). A file layout is one serialization of it. The
SolutionPackager folder is one [format](../platform/glossary.md#solutions-and-metadata) among several. C# classes that
mirror `customizations.xml` are that format's view, not the metadata.

Code therefore works on the metadata, whichever format or
[metadata source](../platform/glossary.md#solutions-and-metadata) it came from. The rules live in the topics:

| Rule | Holds for |
|---|---|
| [CT-4](metadata/component-types.md#ct-4) | Readers, validation rules, workspace edits and queries: written against C# classes, not against XML or files |
| [CT-13](metadata/component-types.md#ct-13) | Every component type the kernel reads: its component instances can be created too |
| [Formats](loading-and-saving/formats.md#rules) | Format packages: a component instance written from the metadata alone, and the original document kept inside the format package |

## One meaning on every runtime

A [runtime](../platform/glossary.md#workloads-and-apps) is what a workload is deployed to and does not modify. Dataverse
with its own UI is one runtime, and the TALXIS backend and frontend together are another. The metadata means the same on
both.

What only Dataverse has, such as component type codes and system entities, lives in the Dataverse
[runtime profile](../platform/glossary.md#solutions-and-metadata).

Dataverse's file formats and the shapes of its APIs live in the
[format packages](../platform/glossary.md#code-structure) and the
[API packages](../platform/glossary.md#behind-the-apis). [CT-2](metadata/component-types.md#ct-2) and the rules of
[Nupkgs](structure/nupkgs.md#rules) hold those facts there.

- <a id="pr-7"></a>PR-7 DO add support for another runtime as an addition, such as a runtime profile of its own, without
  a breaking change. Consumers on Dataverse would otherwise break for a runtime they don't use
- <a id="pr-8"></a>PR-8 DO add a format or an API that TALXIS defines as one more format package or API package over the
  same metadata. Changing the metadata for one format would change what every other format and API reads

## The kernel owns what solutions mean

The kernel owns the solution framework: what component types, component instances, solution layers and dependencies
mean. Everything that uses it stays apart. The build SDK orchestrates a build, the template pack holds content and the
command line hosts commands. The backend runs a workload, and the frontend presents it.

Each of them meets the kernel at a seam, such as the library API, the metadata API or the change feed
([seams](../platform/overview.md#seams)). The kernel publishes its analyzers as a nupkg, so that a
[consumer](../platform/glossary.md#code-structure) can check itself against [PR-11](#pr-11).

Example: the frontend applies user layers in a browser by calling the kernel, never with code of its own.

- <a id="pr-9"></a>PR-9 DO NOT put into the kernel what another repository owns: a command, a template, a process,
  stored records, business logic or rendering. Code merely convenient to write here ends up maintained twice, and the
  kernel can no longer run in a browser or a build task
- <a id="pr-10"></a>PR-10 DO extend a seam when a change needs something across it, never work around it. A workaround
  ties both sides to a detail that neither promises to keep
- <a id="pr-11"></a>PR-11 DO NOT parse or patch solution files in a consumer, or rebuild there what the kernel knows.
  Add what the consumer lacks to the kernel instead. Two implementations of one format disagree, and a fix in one never
  reaches the other
- <a id="pr-12"></a>PR-12 DO keep a library for a neighboring concern, such as the query library, free to move out: the
  kernel doesn't depend on it. A library the kernel depends on can never leave, and the kernel grows with it

## Built for agents

The same tools serve a new workload and one that has run for years. An agent in a container with no network reads the
workload, finds the cause of a defect and proposes a change ([example](purpose.md#example)).

- <a id="pr-13"></a>PR-13 DO answer from the [workspace](../platform/glossary.md#solutions-and-metadata) alone every
  question that the metadata can decide. That includes what is wrong, which solution sets a value, what uses a
  component instance and what differs between two states. An agent in an offline container has neither an environment
  nor a person who remembers the workload
- <a id="pr-14"></a>PR-14 DO NOT leave to an import an error that the kernel has the facts to catch. An import finds it
  late, in an environment, after the change has left the editor
- <a id="pr-15"></a>PR-15 DO make output deterministic and machine-readable: the same input gives the same output, in
  the same order. An agent compares runs and parses results, and reordered output looks like a change
- <a id="pr-16"></a>PR-16 DO let an agent learn from the tools themselves what exists and what it can do, such as the
  commands and [workspace edits](../platform/glossary.md#solutions-and-metadata) on offer. An agent knows only what the
  tools tell it, so a capability it can't discover goes unused

## Related

- [Purpose](purpose.md): what the kernel is for, and what it leaves to other repositories
- [Review](review.md): how a review cites these rules
- [Component types](metadata/component-types.md): rules CT-1 to CT-16, on what a component type is
- [Nupkgs](structure/nupkgs.md): what each nupkg may know, Dataverse's facts included
- [Platform overview](../platform/overview.md): the seams and the repository that owns each concern
