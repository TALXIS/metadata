# Working across repositories

A change or a link that spans TALXIS repositories follows the rules on this page. They say which repository merges
first, what another repository may link, and which one wins where two overlap.

## How it works

Other repositories also link these pages and headings of the kernel:

| Target | Linked for |
|---|---|
| [Enforcement](../code-rules/enforcement.md#in-the-backend), [Single ownership](../code-rules/single-ownership.md) and [Public API](../code-rules/public-api.md) | The code rules that hold in the backend too |
| [Evidence](recording-dataverse-behavior.md#evidence) | The kinds of evidence in every "How Dataverse does it" table |
| [Budgets](../design/structure/performance.md#budgets) | The kernel's budgets |
| [Checks in the build](checks-in-the-build.md) | The rules for checks |
| [Writing documents](README.md#writing-documents), [Topic headings](writing-a-page.md#topic-headings) and [Gap rows](design-gaps-and-roadmap.md#gap-rows) | How to write documents, the headings of a topic, and the form of a gap row |

## Rules

- <a id="cn-36"></a>CN-36 DO merge a change that spans repositories in this order: the kernel, then the backend and the
  frontend. A link or a reference to the kernel then resolves when it lands
- <a id="cn-37"></a>CN-37 DO link to another repository with an absolute link to its default branch, and only to the
  [TALXIS repositories](../platform/repositories.md), the glossary, its `docs/design/README.md`, a topic, a page of
  `docs/platform/local-development/`, a fixed heading, a rule anchor or a target of the table above, which keeps its
  name. That repository's link check can't see a broken link from here
- <a id="cn-38"></a>CN-38 DO NOT link to TALXIS/backend from a public repository; name it instead. The backend is
  private, so the link fails for readers outside the organization
- <a id="cn-39"></a>CN-39 DO follow the kernel where its documents and another repository's overlap, and the backend
  where the backend's and the frontend's overlap. Then remove the overlap

## Related

- [TALXIS repositories](../platform/repositories.md): the repositories and what each owns
- [Interfaces between repositories](../platform/interfaces-between-repositories.md#seams): where the repositories meet
  in code
- [COD-2](code-changes.md#cod-2): what a breaking change to a public API brings with it
