# Contributing across repositories

Contributing to a TALXIS repository follows the rules on this page, the same in the kernel, the backend and the
frontend. Each repository's `CONTRIBUTING.md` adds how to build and test it, and its `AGENTS.md` what an agent reads
first. A review cites these rules by their anchors, as it cites the rules of a topic
([Reviewing a pull request](review.md)).

## Example

A coding agent names a new C# type `FormDefinition` in the kernel. The build fails with TXA001, because the glossary
allows that word in code only in names such as `ComponentTypeDefinition` ([CN-2](#cn-2)). The agent renames the C# type
after the glossary's term ([CN-4](#cn-4)). Adding the name to the analyzer's baseline instead would weaken the check
([CN-7](#cn-7)).

## Terms

The terms of every document and of the code have the meanings the [glossary](glossary.md) gives. The kernel's analyzer
checks C# type names and documents against it ([code rules](../code-rules.md#enforcement)). The backend runs the same
analyzer over its documents, also before it has code. The frontend's lint rules check its names in code.

- <a id="cn-1"></a>CN-1 DO use each term in the sense the glossary gives, in its full form where a shorter one reads two
  ways
- <a id="cn-2"></a>CN-2 DO NOT use a word of the glossary's table "Words never used alone" outside its phrases, or a
  word of "Words not used"
- <a id="cn-3"></a>CN-3 DO add a term to the glossary before using a new word for a concept, and never give a concept a
  second word
- <a id="cn-4"></a>CN-4 DO name code after the glossary's term, as its column "In code" gives it: C# and
  TypeScript types, members, namespaces, folders and nupkgs. One search then finds the code and the documents
- <a id="cn-5"></a>CN-5 DO use the names of Dataverse's SDK, Web API, [Client API](glossary.md#client-api) and
  [code component](glossary.md#code-component) contract, such as entity, attribute, record, option set, `EntityMetadata`
  and `formContext`, never the UI's table, column, row and choice
- <a id="cn-6"></a>CN-6 DO use Microsoft's name for Microsoft's product, such as Dataverse or Unified Interface, and a
  TALXIS term only where it covers more than one product

## Checks

A check is anything that fails a build or a test. Checks come in four kinds, from the strongest:

| Kind | How it holds a rule |
|---|---|
| Structure | What the compiler can't reach can't be misused: references between projects, visibility, collaborators that are passed in |
| Analyzers and lint rules | An error with a code at build time |
| Contract tests | One suite for each property that everything registered must have, run over every registry |
| [Ratchets](glossary.md#ratchet) | For a measure that can't be zero yet, a checked-in baseline of the current violations. The check fails when the baseline grows, or lists something that no longer violates |

- <a id="cn-7"></a>CN-7 DO NOT weaken a check to make a change pass. Switching it off, lowering it, suppressing a
  diagnostic and editing a baseline or a banned symbol list all weaken it
- <a id="cn-8"></a>CN-8 DO redesign the change when a check blocks it. If the check seems wrong, say so in the pull
  request and leave it failing for the maintainers
- <a id="cn-9"></a>CN-9 DO change checks, their configuration, baselines, banned symbol lists and public API files only
  with a review by the repository's maintainers
- <a id="cn-10"></a>CN-10 DO add a rule about code together with the check that enforces it, in the same pull request. A
  rule without a check is advice, and agents follow the errors they get more reliably than a document
- <a id="cn-11"></a>CN-11 DO run every check in the repository's build and test commands, offline. A check that needs a
  network or another tool is skipped where an agent works
- <a id="cn-12"></a>CN-12 DO name, in the message of a failing check, the API to use or the place the code belongs, and
  link to the rule. The agent that hits the check then fixes the code, not the check
- <a id="cn-13"></a>CN-13 DO choose the strongest kind of check that can express a rule. A weaker kind catches less, and
  catches it later
- <a id="cn-14"></a>CN-14 DO use a ratchet only for violations that exist when its rule comes in. A rule that all code
  keeps needs a plain check, which tolerates nothing

## Code

- <a id="cn-15"></a>CN-15 DO extend what exists in this repository or those it builds on before adding a helper, a
  C# type, a [validation rule](glossary.md#validation-rule) or a UI component. A second implementation drifts from the
  first
- <a id="cn-16"></a>CN-16 DO name a breaking change to a public API in the pull request's description. Include the
  matching change for each [consumer](glossary.md#consumer), or a link to it
- <a id="cn-17"></a>CN-17 DO explain in a comment why the code does what it does, not what it does
- <a id="cn-18"></a>CN-18 CONSIDER deleting code before adding it
- <a id="cn-39"></a>CN-39 DO refuse what the code can't do as Dataverse does, with an error or a diagnostic that says
  so, and never approximate it, such as with a success for a message whose effect it skips. A caller would otherwise
  build on behavior that Dataverse doesn't have

## Diagnostic codes

Every [diagnostic](glossary.md#diagnostic) has a code: a prefix that names who issues it, and a number.

| Prefix | Issued by |
|---|---|
| `TXM` | The kernel's validation rules, those of the data packages library included |
| `TXQ` | The query library, in the kernel's repository |
| `FLOW` | The kernel's checks of cloud flows |
| `TXA` | The kernel's analyzers |
| `TXB` | The backend |
| `TXF` | The frontend's lint rules |
| `TXC` | The command line |
| A prefix of its own | Each [extension](glossary.md#extension) of the kernel |

- <a id="cn-19"></a>CN-19 DO give every diagnostic a code with the prefix of the repository or extension that issues it,
  unique within that prefix
- <a id="cn-20"></a>CN-20 DO assign the number of a new code when the pull request that adds it merges. Two open pull
  requests would otherwise take the same number
- <a id="cn-21"></a>CN-21 DO NOT change the meaning of a shipped code, remove it or reuse it. Build settings, documents
  and agents refer to codes

## Documents

The documents of each repository describe its target: where it will end up. Two files describe the work instead:
`docs/gaps.md`, what the code still lacks, and `docs/roadmap.md`, the order of work.

### Topic headings

| Heading | Holds |
|---|---|
| Example | One case, usually from the [support desk](../design/purpose.md#example) |
| How it works | Concepts, examples and tables; no requirement |
| Rules | Each requirement once |
| How Dataverse does it | One behavior to a row, with its [evidence](../design/principles.md#evidence) |
| Acceptance | Scenarios the rules don't make obvious |
| Related | Links |

### Limits

| Item | Limit |
|---|---|
| Sentence | One idea, at most 25 words |
| Rule | One sentence; a reason only as [CN-32](#cn-32) says |
| Example | A line or a small table |
| List of like things | A table |
| Topic | About 100 lines; long Dataverse tables excepted |

### Rules for documents

- <a id="cn-22"></a>CN-22 DO reach every milestone of a roadmap through a thin slice first: one entity, one form and one
  view through the whole path, then wider. A slice shows early where the parts don't fit, while each part is still small
  enough to change
- <a id="cn-23"></a>CN-23 DO NOT describe the code as it is, work in progress, or who works on what and when, outside
  `docs/gaps.md` and `docs/roadmap.md`. Such text goes stale with every pull request
- <a id="cn-24"></a>CN-24 DO change the direction in a pull request that changes only documents. Code for the new
  direction waits until it merges, because the review reads the base branch ([RVP-1](review.md#rvp-1))
- <a id="cn-25"></a>CN-25 DO remove a row of `docs/gaps.md` in the pull request that closes the gap. Add one in the pull
  request that gives the design something the code lacks
- <a id="cn-26"></a>CN-26 DO say in a gap row what the code does instead, naming the C# type, member or module, or
  "None" where no code exists. Link the rule or the Dataverse behavior the row concerns
- <a id="cn-27"></a>CN-27 DO refer to a table row, such as a gap or a behavior of Dataverse, by its id in issues, pull
  requests and tests. Never reuse an id
- <a id="cn-28"></a>CN-28 DO keep one fact in one place, and link to it from elsewhere. A parent document states each
  child's point in one sentence and links to it
- <a id="cn-29"></a>CN-29 DO write a topic under the [topic headings](#topic-headings), in that order, and leave out
  those it doesn't need
- <a id="cn-30"></a>CN-30 DO make each block readable alone: its first sentence names its subject, and a term a
  Dataverse developer doesn't know links to the glossary at its first use
- <a id="cn-31"></a>CN-31 DO keep a document within the [limits](#limits)
- <a id="cn-32"></a>CN-32 DO give each rule an anchor with its topic's prefix and number, and the word DO, DO NOT,
  CONSIDER or AVOID. Give a reason only where a reader would otherwise ask why. A review cites the anchor, and the word
  decides whether a finding fails the check ([RVP-4](review.md#rvp-4))

## Confidentiality

- <a id="cn-33"></a>CN-33 DO use synthetic examples and fixtures, such as the support desk with the prefix `sd_`, never
  a customer's solution or a Microsoft sample company. The kernel and the frontend are public
- <a id="cn-34"></a>CN-34 DO NOT put customer names, project codes, customers' solutions, or text from a decompiled or
  confidential Microsoft source into a repository, an issue or a pull request. The history keeps it after a later commit
  removes it

## Between repositories

Other repositories also link these pages and headings of the kernel:

| Target | Linked for |
|---|---|
| `docs/code-rules.md` | The code rules that hold in the backend too |
| `docs/design/principles.md#evidence` | The kinds of evidence in every "How Dataverse does it" table |
| `docs/design/structure/performance.md#budgets` | The kernel's budgets |
| `docs/platform/contributing.md#checks` | The rules for checks |
| `docs/platform/contributing.md#documents` | The rules for documents |

- <a id="cn-35"></a>CN-35 DO merge a change that spans repositories in this order: the kernel, then the backend and the
  frontend. A link or a reference to the kernel then resolves when it lands
- <a id="cn-36"></a>CN-36 DO link to another repository with an absolute link to its default branch, and only to the
  [platform overview](overview.md), the glossary, its `docs/design/README.md`, a topic, a fixed heading, a rule anchor
  or a target of the table above, which keeps its name. That repository's link check can't see a broken link from here
- <a id="cn-37"></a>CN-37 DO NOT link to TALXIS/backend from a public repository; name it instead. The backend is
  private, so the link fails for readers outside the organization
- <a id="cn-38"></a>CN-38 DO follow the kernel where its documents and another repository's overlap, and the backend
  where the backend's and the frontend's overlap. Then remove the overlap

## Related

- [Platform overview](overview.md): the repositories and what each owns
- [Glossary](glossary.md): the terms of every repository
- [Reviewing a pull request](review.md): how a review cites these rules
- [Code rules](../code-rules.md): the kernel's code rules and the checks that enforce them
