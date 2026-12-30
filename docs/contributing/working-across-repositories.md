# Working across repositories

A statement, a change or a link that spans TALXIS repositories follows the rules on this page. They say which repository
holds a statement, which one merges first, what another repository may link, and which one wins where two overlap.

## How it works

### What each repository's documents hold

A statement stands in one repository ([CN-40](#cn-40)). The explanation, the examples, the Acceptance scenarios and the
rows that belong to a rule stand with it, its gap row and its roadmap row included.

| Repository | Its documents hold |
|---|---|
| TALXIS/metadata, the kernel | What the C# library does: read solution metadata, resolve its solution layers, check, compare, change and write it. Its API packages, and the libraries beside it for queries, data packages and access to Dataverse. No process and no command |
| TALXIS/metadata, `docs/platform/` and `docs/contributing/` | What every repository shares: who owns what, the glossary, how documents are written and reviewed. Also a chain that crosses repositories, stated once as a whole, such as [from an edit to the screen](../platform/local-development/from-edit-to-screen.md) |
| TALXIS/sdk | What the build SDK does with a workload's projects: project types, the graph of solutions and the parameters that a build hands the kernel, the build of code projects, outputs, Microsoft's build nupkgs and solution versions. Also what a project template of TALXIS/templates, which has no design documents, must put into a project |
| TALXIS/cli | What `txc` does: the [local process](../platform/glossary.md#local-process), from starting to stopping it, its ports and addresses, local state, following the workspace's files, the watchers of code projects, status, logs and traces. Also the commands against Dataverse environments and tenants, deployment, push to and pull from a development environment, and the language server's process |
| TALXIS/backend, private | What the server does: messages, pipeline, records, security, environments, plug-ins and what a hosted service adds. Also what its nupkgs offer, so that the local process can load them |
| TALXIS/frontend | What is drawn on a screen, hosts, controls and the npm package |

A requirement on both sides of an interface is split, each half in its repository, or stands where the interface is
defined, and the other side links it.

### What other repositories link

Other repositories also link these pages and headings of the kernel:

| Target | Linked for |
|---|---|
| [Enforcement](../code-rules/enforcement.md#in-the-backend), [Single ownership](../code-rules/single-ownership.md) and [Public API](../code-rules/public-api.md) | The code rules that hold in the backend too |
| [Evidence](recording-dataverse-behavior.md#evidence) | The kinds of evidence in every "How Dataverse does it" table |
| [Budgets](../design/structure/performance.md#budgets) and [Budget of the whole path](../platform/local-development/from-edit-to-screen.md#budget-of-the-whole-path) | The kernel's budgets, and the budget that every repository shares |
| [Seams](../platform/interfaces-between-repositories.md#seams) | What crosses between the repositories |
| [Gaps](../gaps.md) | The gap of the kernel that a gap row elsewhere waits for |
| [Checks in the build](checks-in-the-build.md) | The rules for checks |
| [Writing documents](README.md#writing-documents), [Topic headings](writing-a-page.md#topic-headings) and [Gap rows](design-gaps-and-roadmap.md#gap-rows) | How to write documents, the headings of a topic, and the form of a gap row |

## Rules

- <a id="cn-36"></a>CN-36 DO merge a change that spans repositories in this order: the kernel, then the build SDK, the
  backend and the frontend, then the command line, which loads the nupkgs of the kernel and the backend. A link or a
  reference to the kernel then resolves when it lands
- <a id="cn-37"></a>CN-37 DO link to another repository with an absolute link to its default branch, and only to the
  [TALXIS repositories](../platform/repositories.md), the glossary, its `docs/design/README.md`, a topic, a page of
  `docs/platform/local-development/` or of the `docs/` of TALXIS/cli or TALXIS/sdk, a fixed heading, a rule anchor or a
  target of [What other repositories link](#what-other-repositories-link), which keeps its name. That repository's link
  check can't see a broken link from here
- <a id="cn-38"></a>CN-38 DO NOT link to TALXIS/backend from a public repository; name it instead. The backend is
  private, so the link fails for readers outside the organization
- <a id="cn-39"></a>CN-39 DO follow the kernel where its documents and another repository's overlap, and the backend
  where the backend's and the frontend's overlap. Then remove the overlap
- <a id="cn-40"></a>CN-40 DO put a statement into the repository whose pull request can break it, and link it from the
  others ([table](#what-each-repositorys-documents-hold))

## Related

- [TALXIS repositories](../platform/repositories.md): the repositories and what each owns
- [Interfaces between repositories](../platform/interfaces-between-repositories.md#seams): where the repositories meet
  in code
- [COD-2](code-changes.md#cod-2): what a breaking change to a public API brings with it
