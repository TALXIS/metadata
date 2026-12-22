# Writing a page

A topic is one page of a repository's design documents, or of the kernel's `docs/platform/local-development/`. This page
gives its headings, its limits, its file name and the checks it passes.

## Example

In the [support desk](../design/purpose.md#example), a writer records that the view "Active tickets" of `SupportDeskSla`
replaces that of `SupportDesk`. Each statement goes to one place:

| Statement | Goes to |
|---|---|
| Dataverse takes a view from its top solution layer | Row T07 of [Merging](../design/layering/merging.md#how-dataverse-does-it), with its Microsoft Learn link |
| The kernel does the same | Rule [MG-1](../design/layering/merging.md#mg-1) |
| The view of `SupportDeskSla` is the effective one | The example of Merging |
| If the code merged the columns of views instead | A row of the kernel's `docs/gaps.md` that links MG-1 and names the C# type |
| A topic of the frontend relies on it | A link to MG-1, never a second statement |

## How it works

### Topic headings

A topic answers one question. Its title names the subject, and its first paragraph says in plain words what it is and
why it matters. Its headings follow in this order:

| Heading | Holds |
|---|---|
| Example | One case, usually from the [support desk](../design/purpose.md#example), which only the kernel's purpose page introduces. Dataverse's own entities, such as account, need no introduction |
| How it works | Concepts, examples and tables, in subsections; no requirement |
| Rules | Each requirement once |
| How Dataverse does it | One behavior to a row, with its [evidence](recording-dataverse-behavior.md#evidence) |
| Acceptance | Scenarios the rules don't make obvious |
| Related | Links |

### Limits

| Item | Limit |
|---|---|
| Sentence | One idea, at most 25 words |
| Paragraph | At most two new terms |
| Rule | One sentence with one requirement; a reason only as [RUL-2](writing-a-rule.md#rul-2) says |
| Example | A line, a small table or a few lines of code |
| List of like things | A table |
| File | About 80 lines, at most 100, without the "How Dataverse does it" table |

### Checks

| Check | Finds | Rule |
|---|---|---|
| Line length | Prose over 120 columns | [STY-5](writing-style.md#sty-5) |
| Glossary analyzer | A word outside its phrases, or a word not used | [TRM-2](using-glossary-terms.md#trm-2) |
| Status words | "today", "currently", "not yet", "missing", "built", "absent", gap ids or code revisions in `docs/design/` and `docs/platform/local-development/` | [GAP-1](design-gaps-and-roadmap.md#gap-1) |
| Links | A link or an anchor of this repository that doesn't resolve | [WD-19](#wd-19) |
| Loss check | A fact, decision or rule of the text before a change that the text after it no longer holds | [WD-20](#wd-20) |

Continuous integration runs the first four in each repository
([review](reviewing-pull-requests.md#pull-requests-that-change-documents)). The writer runs the links across the
repositories ([WD-19](#wd-19)) and the loss check.

## Rules

- <a id="wd-5"></a>WD-5 DO write a topic under the [topic headings](#topic-headings), in that order, and leave out those
  it doesn't need
- <a id="wd-6"></a>WD-6 DO keep a document within the [limits](#limits)
- <a id="wd-16"></a>WD-16 DO NOT introduce the support desk again outside the kernel's purpose page; link to it
- <a id="wd-24"></a>WD-24 DO show as part of a solution, in an example, only what developers change through a
  deployment. Show what users or administrators change at runtime as records
  ([ACT-2](../design/metadata/adding-a-component-type.md#act-2))
- <a id="wd-17"></a>WD-17 DO keep one fact in one place, across all repositories, and link to it elsewhere
  ([CN-40](working-across-repositories.md#cn-40)). A parent document states each child's point in one sentence and links
  to it
- <a id="wd-19"></a>WD-19 DO make every link and anchor resolve, in this repository and in the repositories it links
- <a id="wd-20"></a>WD-20 DO keep every fact, decision and rule when rewording, in place or where it belongs. Drop one
  only as a duplicate, as wrong or as trivial
- <a id="wd-21"></a>WD-21 DO give each file one question to answer, and split a file that answers two
- <a id="wd-22"></a>WD-22 DO make the file name the title in lower case with hyphens, so that it says what is inside to
  a reader who sees only the folder tree. Small words may drop
- <a id="wd-23"></a>WD-23 DO NOT give two files of a repository the same name, except `README.md`

## Related

- [Writing style](writing-style.md): the words of a topic
- [Writing a rule](writing-a-rule.md): the form of a rule and its id
- [Recording Dataverse behavior](recording-dataverse-behavior.md#rows-of-how-dataverse-does-it): the rows of "How
  Dataverse does it"
- [Design, gaps and roadmap](design-gaps-and-roadmap.md#what-the-documents-are-for): what stays out of a topic
- [Solutions](../design/metadata/solutions.md) and [Merging](../design/layering/merging.md): two topics in this form
