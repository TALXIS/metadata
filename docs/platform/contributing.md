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

The terms of every document and of the code have the meanings the [glossary](glossary.md) gives. The kernel's build
checks C# type names and documents against it (TXA001 to TXA003), and the backend runs the same analyzer. The frontend's
lint rules check its names of code.

- <a id="cn-1"></a>CN-1 DO use each term in the sense the glossary gives, in its full form where a shorter one reads two
  ways. A reader or an agent otherwise takes one concept for another
- <a id="cn-2"></a>CN-2 DO NOT use a word of the glossary's table "Words never used alone" outside its phrases, or a
  word of "Words not used". Such a word reads two ways, or hides the name a reader searches for
- <a id="cn-3"></a>CN-3 DO add a term to the glossary before using a new word for a concept, and never give a concept a
  second word. Two words make a reader look for two things
- <a id="cn-4"></a>CN-4 DO name code after the glossary's term, as its column "In code" gives it: C# and
  TypeScript types, members, namespaces, folders and nupkgs. Code and documents then share one vocabulary, and one
  search finds both
- <a id="cn-5"></a>CN-5 DO use the names of Dataverse's SDK, Web API, [Client API](glossary.md#dataverse-names) and
  [code component](glossary.md#user-interface) contract: entity, attribute, record, option set, `EntityMetadata`,
  `formContext`. Never use the UI's table, column, row and choice. The metadata then maps onto those shapes without
  translation
- <a id="cn-6"></a>CN-6 DO use Microsoft's name for Microsoft's product, such as Dataverse or Unified Interface. Keep a
  TALXIS term only where it covers more than one product. A TALXIS name for a Microsoft product hides whose behavior it
  is

## Checks

A check is anything that fails a build or a test: the compiler, an analyzer, a lint rule or a test. A ratchet is a check
whose baseline of known violations may only shrink. Agents follow the errors they get more reliably than a document.

- <a id="cn-7"></a>CN-7 DO NOT weaken a check to make a change pass: no check switched off or lowered, no suppressed
  diagnostic, no edited baseline or banned symbol list. The next change could then break the rule unseen
- <a id="cn-8"></a>CN-8 DO redesign the change when a check blocks it, because the check is probably right. If the check
  seems wrong, say so in the pull request and leave it failing for the maintainers to decide
- <a id="cn-9"></a>CN-9 DO change checks, their configuration, baselines, banned symbol lists and public API files only
  with a review by the repository's maintainers. Otherwise a change could relax the check that blocks it
- <a id="cn-10"></a>CN-10 DO add a rule about code together with the check that enforces it, in the same pull request. A
  rule without a check is advice, and agents don't follow advice reliably

## Code

- <a id="cn-11"></a>CN-11 DO search this repository and those it builds on before adding a helper, a C# type, a
  [validation rule](glossary.md#solutions-and-metadata) or a UI component. Use or extend what exists. A second
  implementation drifts from the first, and a fix reaches only one of them
- <a id="cn-12"></a>CN-12 DO deliver each step of the roadmap as a thin slice first, such as one entity with one form
  and one view through every tier, then wider. A slice that runs end to end shows a wrong design early
- <a id="cn-13"></a>CN-13 DO name a breaking change to a public API in the pull request's description, with the matching
  change for each [consumer](glossary.md#code-structure) or a link to it. A consumer otherwise breaks at its next update
- <a id="cn-14"></a>CN-14 DO explain in a comment why the code does what it does, not what it does. The code already
  says what, and a comment that repeats it goes stale
- <a id="cn-15"></a>CN-15 CONSIDER deleting code before adding it. Less code has fewer defects and less to review

## Diagnostic codes

Every [diagnostic](glossary.md#solutions-and-metadata) has a code: a prefix that names who issues it, and a number.

| Prefix | Issued by |
|---|---|
| `TXM` | The kernel's validation rules |
| `TXQ` | The query library, in the kernel's repository |
| `FLOW` | The kernel's checks of cloud flows |
| `TXA` | The kernel's analyzers |
| `TXB` | The backend |
| `TXF` | The frontend's lint rules |
| `TXC` | The command line |
| A prefix of its own | Each [extension](glossary.md#code-structure) of the kernel |

- <a id="cn-16"></a>CN-16 DO give every diagnostic a code with the prefix of the repository or extension that issues it,
  unique within that prefix. A code then leads to the one check that reports it
- <a id="cn-17"></a>CN-17 DO assign the number of a new code when the pull request that adds it merges. Two open pull
  requests would otherwise take the same number
- <a id="cn-18"></a>CN-18 DO NOT change the meaning of a shipped code, remove it or reuse it. Build settings, documents
  and agents refer to codes, and would silently apply to another problem

## Documents

The documents of each repository describe its target: where it will end up. Two files describe the work instead:
`docs/gaps.md`, what the code still lacks, and `docs/roadmap.md`, the order of work.

- <a id="cn-19"></a>CN-19 DO NOT describe the code as it is, work in progress, or who works on what and when, outside
  `docs/gaps.md` and `docs/roadmap.md`. A document that describes the code goes stale, and every pull request would have
  to touch it
- <a id="cn-20"></a>CN-20 DO change the design documents in the pull request that changes the direction, and say so in
  its description. Any other pull request touches `docs/` only to remove the gap rows it closes
- <a id="cn-21"></a>CN-21 DO remove a row of `docs/gaps.md` in the pull request that closes the gap. Add one in the pull
  request that gives the design something the code lacks. The gaps then list exactly what is left
- <a id="cn-22"></a>CN-22 DO say in a gap row what the code does instead, naming the C# type, member or module. Link the
  rule or the Dataverse behavior the row concerns. A row that says only what the code lacks names nothing to change
- <a id="cn-23"></a>CN-23 DO refer to a table row, such as a gap or a behavior of Dataverse, by its id in issues, pull
  requests and tests. Never reuse an id. A link or a test then keeps pointing at the same fact
- <a id="cn-24"></a>CN-24 DO keep one fact in one place, and link to it from elsewhere. A parent document states each
  child's point in one sentence and links to it. Two copies drift apart, and a review cites only one
- <a id="cn-25"></a>CN-25 DO write a topic under the fixed headings, in this order: Example, How it works, Rules, How
  Dataverse does it, Acceptance, Related. Leave out those it doesn't need. Links from reviews and other repositories
  then find the same headings everywhere
- <a id="cn-26"></a>CN-26 DO make each block readable alone. Its first sentence says what it is about. Each term is
  common knowledge for a Dataverse developer, explained in the block, or linked to the glossary at its first use. A
  reviewer or an agent arrives at one block from a link
- <a id="cn-27"></a>CN-27 DO keep documents concise. A sentence has one idea and at most 25 words, and a rule takes one
  line with its reason. An example is a line or a small table, like things go in a table, and a topic stays under about
  100 lines. A reader then finds the rule without reading around it
- <a id="cn-28"></a>CN-28 DO give each rule an anchor with its topic's prefix and number, the word DO, DO NOT, CONSIDER
  or AVOID, and its reason. A review cites the anchor, and the word decides whether a finding fails the check
  ([RVP-4](review.md#rvp-4))

## Confidentiality

- <a id="cn-29"></a>CN-29 DO use synthetic examples and test fixtures, such as a support desk with the publisher prefix
  `sd_`. Never use a customer's solution or one of Microsoft's sample companies. The kernel and the frontend are public,
  and a fixture copied from a solution publishes it
- <a id="cn-30"></a>CN-30 DO NOT put customer names, project codes, customers' solutions, or text from decompiled or
  confidential Microsoft sources into code, fixtures, documents, issues, pull requests or commits. What enters a
  repository stays in its history, even after a later commit removes it

## Between repositories

- <a id="cn-31"></a>CN-31 DO merge a change that spans repositories in this order: the kernel, then the backend and the
  frontend. Both build on the kernel, so a link or a reference to the kernel resolves when it lands
- <a id="cn-32"></a>CN-32 DO link to another repository with an absolute link to its default branch. Link only to the
  [platform overview](overview.md), the glossary, its `docs/design/README.md`, a topic, a fixed heading or a rule
  anchor. Renaming any other heading would break a link that the repository's own check can't see
- <a id="cn-33"></a>CN-33 DO NOT link to TALXIS/backend from a public repository; name it instead. The backend is
  private, so the link fails for readers outside the organization
- <a id="cn-34"></a>CN-34 DO follow the kernel where its documents and another repository's overlap, and the backend
  where the backend's and the frontend's overlap. Then remove the overlap. Two documents that disagree leave a review
  with no rule to cite

## Related

- [Platform overview](overview.md): the repositories and what each owns
- [Glossary](glossary.md): the terms of every repository
- [Reviewing a pull request](review.md): how a review cites these rules
- [Code rules](../code-rules.md): the kernel's code rules and the checks that enforce them
