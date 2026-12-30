# Contributing across repositories

Contributing to a TALXIS repository follows the rules in this folder, the same in the kernel, the build SDK, the command
line, the backend and the frontend. Each repository's `CONTRIBUTING.md` adds how to build and test it, and its
`AGENTS.md` what an agent reads first. A review cites these rules by their anchors, as it cites the rules of a topic
([Reviewing pull requests](reviewing-pull-requests.md)).

## Changing code

| Page | Holds |
|---|---|
| [Using glossary terms](using-glossary-terms.md) | How documents and code use the words of the glossary |
| [Code changes](code-changes.md) | What to extend, refuse, explain and delete |
| [Checks in the build](checks-in-the-build.md) | The kinds of check that hold a rule, and what to do when one fails |
| [Diagnostic codes](diagnostic-codes.md) | The prefix of each repository, and how a code gets its number |
| [Confidentiality](confidentiality.md) | What never enters a repository, an issue or a pull request |
| [Working across repositories](working-across-repositories.md) | Which repository holds a statement, the order of merging, links to another repository, and which repository wins an overlap |
| [Reviewing pull requests](reviewing-pull-requests.md) | What a reviewer reads, asks and writes |
| [Automated pull request review](automated-pull-request-review.md) | The workflow that runs the review and can block merging |

## Writing documents

The documents of a TALXIS repository describe where its code will end up. Coding agents converge on them, and the
[pull request check](../platform/glossary.md#pull-request-check) reviews every change against their rules. These pages
say how to write them, the same in the kernel, the build SDK, the command line, the backend and the frontend:

| Page | Holds |
|---|---|
| [Design, gaps and roadmap](design-gaps-and-roadmap.md#what-the-documents-are-for) | What each kind of document is for, and the form of a gap row |
| [Writing a page](writing-a-page.md#topic-headings) | The headings, limits, file names and checks of a topic |
| [Writing style](writing-style.md) | Plain words, and what is never written |
| [Writing a rule](writing-a-rule.md) | The parts of a rule and its id |
| [Recording Dataverse behavior](recording-dataverse-behavior.md#rows-of-how-dataverse-does-it) | The rows of "How Dataverse does it" and their evidence |

## Related

- [TALXIS repositories](../platform/repositories.md): the repositories and what each owns
- [Glossary](../platform/glossary.md): the terms of every repository
- [Enforcement](../code-rules/enforcement.md): the kernel's code rules and the checks that enforce them
