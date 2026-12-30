# Checks in the build

A check is anything that fails a build or a test. This page lists the kinds of check that hold a rule, and says what to
do when one fails.

## How it works

Checks come in four kinds, from the strongest:

| Kind | How it holds a rule |
|---|---|
| Structure | What the compiler can't reach can't be misused: references between projects, visibility, collaborators that are passed in |
| Analyzers and lint rules | An error with a code at build time |
| Contract tests | One suite for each property that everything registered must have, run over every registry |
| [Ratchets](../platform/glossary.md#ratchet) | For a measure that can't be zero yet, a checked-in baseline of the current violations. The check fails when the baseline grows, or lists something that no longer violates |

## Rules

- <a id="chk-1"></a>CHK-1 DO NOT weaken a check to make a change pass. Switching it off, lowering it, suppressing a
  diagnostic and editing a baseline or a banned symbol list all weaken it
- <a id="chk-2"></a>CHK-2 DO redesign the change when a check blocks it. If the check seems wrong, say so in the pull
  request and leave it failing for the maintainers
- <a id="chk-3"></a>CHK-3 DO change checks, their configuration, baselines, banned symbol lists and public API files
  only with a review by the repository's maintainers
- <a id="chk-4"></a>CHK-4 DO add a rule about code together with the check that enforces it, in the same pull request. A
  rule without a check is advice, and agents follow the errors they get more reliably than a document
- <a id="chk-5"></a>CHK-5 DO run every check in the repository's build and test commands, offline. A check that needs a
  network or another tool is skipped where an agent works
- <a id="chk-6"></a>CHK-6 DO name, in the message of a failing check, the API to use or the place the code belongs, and
  link to the rule. The agent that hits the check then fixes the code, not the check
- <a id="chk-7"></a>CHK-7 DO choose the strongest kind of check that can express a rule. A weaker kind catches less, and
  catches it later
- <a id="chk-8"></a>CHK-8 DO use a ratchet only for violations that exist when its rule comes in. A rule that all code
  keeps needs a plain check, which tolerates nothing

## Related

- [Code rules](../code-rules/enforcement.md#enforcement): the kernel's checks, by kind
- [Diagnostic codes](diagnostic-codes.md): the codes that checks report
- [Automated pull request review](automated-pull-request-review.md): the review of a change against the rules of the
  documents
