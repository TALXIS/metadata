# Writing documents

The documents of a TALXIS repository describe where its code will end up. Coding agents converge on them, and the
[pull request check](glossary.md#pull-request-check) reviews every change against their rules
([Reviewing a pull request](review.md)). This page says how to write them, the same in the kernel, the backend and the
frontend. Terms, confidentiality and links between repositories are in [Contributing](contributing.md).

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

### What the documents are for

| File | Holds |
|---|---|
| `docs/design/` | The target design: concepts, rules and Dataverse's behavior |
| `docs/gaps.md` | What the code still lacks, a row for each gap, by milestone of the roadmap |
| `docs/roadmap.md` | The order of work: capabilities in order, each linking the topic whose Acceptance says when it is done |

The documents change only when the direction changes. An ordinary pull request changes nothing in `docs/design/`, and in
`docs/gaps.md` only removes the rows it closes. A change of direction comes in a pull request that changes only
documents ([CN-25](contributing.md#cn-25)).

### Gap rows

A row of `docs/gaps.md` has three columns. Id names the gap. Design links the rules or the rows of "How Dataverse does
it" that the code misses, and never restates them. Code says what the code does instead, by the name of a C# or
TypeScript type, a member or a module, or "None" where no code exists. A repository without code has no `docs/gaps.md`;
its whole design is the gap.

### Topic headings

A topic answers one question. Its title names the subject, and its first paragraph says in plain words what it is and
why it matters. Its headings follow in this order:

| Heading | Holds |
|---|---|
| Example | One case, usually from the [support desk](../design/purpose.md#example), which only the kernel's purpose page introduces. Dataverse's own entities, such as account, need no introduction |
| How it works | Concepts, examples and tables, in subsections; no requirement |
| Rules | Each requirement once |
| How Dataverse does it | One behavior to a row, with its [evidence](../design/principles.md#evidence) |
| Acceptance | Scenarios the rules don't make obvious |
| Related | Links |

### Limits

| Item | Limit |
|---|---|
| Sentence | One idea, at most 25 words |
| Paragraph | At most two new terms |
| Rule | One sentence with one requirement; a reason only as [WD-12](#wd-12) says |
| Example | A line, a small table or a few lines of code |
| List of like things | A table |
| Topic | About 100 lines; a long "How Dataverse does it" table excepted |

### Words and style

Documents read like the Framework Design Guidelines or the design notes of dotnet/runtime: plain, short and technical,
written by an engineer for engineers. American spelling. Terms follow [CN-1](contributing.md#cn-1) to
[CN-6](contributing.md#cn-6). These are never written:

| Kind | Such as |
|---|---|
| Selling | powerful, seamless, robust, best-in-class, unlock, leverage, empower, effortless, exclamation marks |
| Filler | rhetorical questions, "It's not X, it's Y", "Here's the thing", "In short", triads for rhythm, a sentence that repeats the one before |
| Hedging | "generally" or "in most cases" without saying when |
| Emphasis | bold, emoji, chains of em dashes |
| A pointer without a link | "see above", "as described below" |
| Bullets as paragraphs | a bullet that runs to a paragraph, or ends with a period |

### How a rule is written

A rule is one bullet under Rules, such as this one from [Solutions](../design/metadata/solutions.md#rules):

```
- <a id="sln-2"></a>SLN-2 DO compare solution versions as four numbers, never as text. As text, 1.10.0.0 sorts before
  1.9.0.0
```

| Part | Form |
|---|---|
| Anchor and id | The topic's prefix, which no other topic of the three repositories uses, and a number. A new topic numbers its rules from 1 in reading order; a rule added later takes the number after the highest its prefix has had, wherever it stands. A number never changes |
| Word | DO, DO NOT, CONSIDER or AVOID. Only a finding on a DO NOT rule fails the check ([RVP-4](review.md#rvp-4)) |
| Requirement | One, specific enough for a review to cite. A rule that another topic states is linked, never repeated |
| Reason | Only where a reader would otherwise ask why |

### Rows of "How Dataverse does it"

A row records one behavior of Dataverse that the design relies on ([PR-4](../design/principles.md#pr-4)). The table's
columns are Id, Behavior and Evidence. The header Evidence links the
[kinds of evidence](../design/principles.md#evidence), with an absolute link outside the kernel. No sentence above the
table repeats them.

| Column | Form |
|---|---|
| Id | Letters and two digits: T07 or SP01 in the kernel, B and a letter in the backend, such as BP01, F and a letter in the frontend, such as FR01. A new row takes the number after the highest its letters have had |
| Behavior | One behavior of Dataverse in our own words. A choice of TALXIS goes under Rules ([PR-3](../design/principles.md#pr-3)) |
| Evidence | `Documentation:` and a Microsoft Learn link; `Observed:` and a link to a recording or a write-up, or `Observed` alone where none is public; `Assumed`; `Open` and what is unknown ([PR-5](../design/principles.md#pr-5)) |

### Checks

| Check | Finds | Rule |
|---|---|---|
| Line length | Prose over 120 columns | [WD-18](#wd-18) |
| Glossary analyzer | A word outside its phrases, or a word not used | [CN-2](contributing.md#cn-2) |
| Status words | "today", "currently", "not yet", "missing", "built", "absent", gap ids or code revisions in `docs/design/` | [WD-1](#wd-1) |
| Links | A link or an anchor of this repository that doesn't resolve | [WD-19](#wd-19) |
| Loss check | A fact, decision or rule of the text before a change that the text after it no longer holds | [WD-20](#wd-20) |

Continuous integration runs the first four in each repository ([review](review.md#pull-requests-that-change-documents)).
The writer runs the links across the three repositories ([WD-19](#wd-19)) and the loss check.

## Rules

- <a id="wd-1"></a>WD-1 DO NOT describe the code as it is, work in progress, or who works on what and when, outside
  `docs/gaps.md` and `docs/roadmap.md`. Such text goes stale with every pull request
- <a id="wd-2"></a>WD-2 DO remove a row of `docs/gaps.md` in the pull request that closes the gap
- <a id="wd-3"></a>WD-3 DO add a row to `docs/gaps.md` in the pull request that gives the design something the code
  lacks
- <a id="wd-4"></a>WD-4 DO write a gap row as [Gap rows](#gap-rows) says: the rule or row it concerns, and what the code
  does instead
- <a id="wd-5"></a>WD-5 DO write a topic under the [topic headings](#topic-headings), in that order, and leave out those
  it doesn't need
- <a id="wd-6"></a>WD-6 DO keep a document within the [limits](#limits)
- <a id="wd-7"></a>WD-7 DO start each block with a sentence that names its subject, never with "It", "This" or "Such". A
  block is the text under one heading, and a reader may land on it alone
- <a id="wd-8"></a>WD-8 DO link a term that a Dataverse developer doesn't know to the glossary at its first use in a
  block
- <a id="wd-9"></a>WD-9 DO NOT write what [Words and style](#words-and-style) lists
- <a id="wd-10"></a>WD-10 DO NOT name a command that the command line doesn't have; describe what it does. TALXIS/cli
  names its commands by the rules of its command surface
- <a id="wd-11"></a>WD-11 DO write each rule as [How a rule is written](#how-a-rule-is-written) says. A review cites the
  anchor, and the word decides whether a finding fails the check
- <a id="wd-12"></a>WD-12 DO give a rule a reason only where a reader would otherwise ask why
- <a id="wd-13"></a>WD-13 DO write one behavior of Dataverse to a row, as
  [Rows of "How Dataverse does it"](#rows-of-how-dataverse-does-it) says
- <a id="wd-14"></a>WD-14 DO cite a table row, such as a gap or a Dataverse behavior, by its id in issues, pull requests
  and tests
- <a id="wd-15"></a>WD-15 DO NOT renumber a rule or a row, or reuse the id of one that was removed or moved
- <a id="wd-16"></a>WD-16 DO NOT introduce the support desk again outside the kernel's purpose page; link to it
- <a id="wd-17"></a>WD-17 DO keep one fact in one place, in all three repositories, and link to it elsewhere. A parent
  document states each child's point in one sentence and links to it
- <a id="wd-18"></a>WD-18 DO wrap prose at 120 columns, never inside a glossary term. The glossary analyzer reads one
  line at a time
- <a id="wd-19"></a>WD-19 DO make every link and anchor resolve, in this repository and in the repositories it links
- <a id="wd-20"></a>WD-20 DO keep every fact, decision and rule when rewording, in place or where it belongs. Drop one
  only as a duplicate, as wrong or as trivial

## Related

- [Contributing across repositories](contributing.md): terms, confidentiality and links between repositories
- [Glossary](glossary.md): the terms of every repository, and the words never used alone
- [Principles](../design/principles.md#evidence): the kinds of evidence for Dataverse's behavior
- [Reviewing a pull request](review.md): how a review cites these rules
- [Solutions](../design/metadata/solutions.md) and [Merging](../design/layering/merging.md): two topics in this form
