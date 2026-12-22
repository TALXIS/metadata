# Writing a rule

A rule is one requirement that a review can cite by its anchor. This page gives the parts of a rule, and says how rules
and table rows keep their ids.

## How it works

A rule is one bullet under Rules, such as this one from [Solutions](../design/metadata/solutions.md#rules):

```
- <a id="sln-2"></a>SLN-2 DO compare solution versions as four numbers, never as text. As text, 1.10.0.0 sorts before
  1.9.0.0
```

| Part | Form |
|---|---|
| Anchor and id | The topic's prefix, which no other topic of the three repositories uses, and a number. A new topic numbers its rules from 1 in reading order; a rule added later takes the number after the highest its prefix has had, wherever it stands. A number never changes |
| Word | DO, DO NOT, CONSIDER or AVOID. Only a finding on a DO NOT rule fails the check ([PRC-1](automated-pull-request-review.md#prc-1)) |
| Requirement | One, specific enough for a review to cite. A rule that another topic states is linked, never repeated |
| Reason | Only where a reader would otherwise ask why |

## Rules

- <a id="rul-1"></a>RUL-1 DO write each rule as [the table](#how-it-works) says. A review cites the anchor, and the word
  decides whether a finding fails the check
- <a id="rul-2"></a>RUL-2 DO give a rule a reason only where a reader would otherwise ask why
- <a id="rul-3"></a>RUL-3 DO cite a table row, such as a gap or a Dataverse behavior, by its id in issues, pull requests
  and tests
- <a id="rul-4"></a>RUL-4 DO NOT renumber a rule or a row, or reuse the id of one that was removed or moved
- <a id="rul-5"></a>RUL-5 DO give a rule that moves to another topic the next number of that topic's prefix, and retire
  its old id

## Related

- [Reviewing pull requests](reviewing-pull-requests.md#rvp-3): how a finding cites a rule
- [Checks in the build](checks-in-the-build.md#chk-4): the check that a rule about code comes with
- [Recording Dataverse behavior](recording-dataverse-behavior.md#rows-of-how-dataverse-does-it): the ids and the form of
  table rows
- [Writing a page](writing-a-page.md#topic-headings): where the rules of a topic stand
