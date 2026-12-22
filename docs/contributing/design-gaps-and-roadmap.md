# Design, gaps and roadmap

A repository describes its target design, what the code still lacks and the order of work in three separate places. This
page says what each holds, and which pull request changes it.

## How it works

### What the documents are for

| File | Holds |
|---|---|
| `docs/design/`, and in the kernel `docs/platform/local-development/` for what crosses the repositories | The target design: concepts, rules and Dataverse's behavior |
| `docs/gaps.md` | What the code still lacks, a row for each gap, by milestone of the roadmap |
| `docs/roadmap.md` | The order of work: capabilities in order, each linking the topic whose Acceptance says when it is done |

The documents change only when the direction changes. An ordinary pull request changes nothing in `docs/design/`, and in
`docs/gaps.md` only removes the rows it closes. A change of direction comes in a pull request that changes only
documents ([GAP-6](#gap-6)).

### Gap rows

A row of `docs/gaps.md` has three columns. Id names the gap. Design links the rules or the rows of "How Dataverse does
it" that the code misses, and never restates them. Code says what the code does instead, by the name of a C# or
TypeScript type, a member or a module, or "None" where no code exists. A repository without code has no `docs/gaps.md`;
its whole design is the gap.

## Rules

- <a id="gap-1"></a>GAP-1 DO NOT describe the code as it is, work in progress, or who works on what and when, outside
  `docs/gaps.md` and `docs/roadmap.md`. Such text goes stale with every pull request
- <a id="gap-2"></a>GAP-2 DO remove a row of `docs/gaps.md` in the pull request that closes the gap
- <a id="gap-3"></a>GAP-3 DO add a row to `docs/gaps.md` in the pull request that gives the design something the code
  lacks
- <a id="gap-4"></a>GAP-4 DO write a gap row as [Gap rows](#gap-rows) says: the rule or row it concerns, and what the
  code does instead
- <a id="gap-5"></a>GAP-5 DO reach every milestone of a roadmap through a thin slice first: one entity, one form and one
  view through the whole path, then wider. A slice shows early where the parts don't fit, while each part is still small
  enough to change
- <a id="gap-6"></a>GAP-6 DO change the direction in a pull request that changes only documents. Code for the new
  direction waits until it merges, because the review reads the base branch ([RVP-1](reviewing-pull-requests.md#rvp-1))

## Related

- [Writing a page](writing-a-page.md#topic-headings): the form of a page in `docs/design/`
- [Automated pull request review](automated-pull-request-review.md): how a wrong finding leads to a change of direction
- [Reviewing pull requests](reviewing-pull-requests.md#what-to-check): the questions on the purpose and the documents of
  a change
