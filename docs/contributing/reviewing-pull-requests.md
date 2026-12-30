# Reviewing pull requests

A review checks the diff of a pull request against the rules of the documents. The pull request check, an agent that
runs on every pull request in every TALXIS repository, follows this page. A person who reviews follows it too. Each
repository's `docs/design/review-questions.md` adds the questions that matter there.

## Example

A pull request to the kernel adds a validation rule. The reviewer reads the rules of the base branch and writes:

| In the diff | The reviewer writes | The check |
|---|---|---|
| A call to `File.ReadAllText` in the validation rule | A finding on that line citing [NP-4](../design/structure/nupkgs.md#np-4), a DO NOT rule: check the loaded metadata instead | Fails |
| A validation rule that doesn't declare what it reads | A finding citing [VR-3](../design/checking/validation-rules.md#vr-3), a DO rule: declare it | A comment |
| A test named `Test1` | A hole: no rule says how a test is named | A comment |
| A gap that `docs/gaps.md` lists, left as it was | Nothing | No effect |

## How it works

### What the reviewer reads

| Source | Read from |
|---|---|
| The rules every repository shares: [Contributing](README.md), this page and [Writing documents](README.md#writing-documents) included, the [glossary](../platform/glossary.md), the kernel's `docs/platform/local-development/`, its [principles](../design/principles.md) PR-1 to PR-3, PR-10 and PR-11, and the [code rules](../code-rules/enforcement.md#in-the-backend) that hold in the backend too | The default branch of TALXIS/metadata, or the base branch in the kernel |
| The repository's own rules: its `docs/design/` and, in the kernel, `docs/code-rules/` | The base branch |
| What the code still lacks: `docs/gaps.md` | The base branch |
| The change | The diff of the pull request |

The repository's `docs/design/review-questions.md` says where its rules are and which questions of its own to ask.

### What to check

The reviewer answers each question that applies to the change, then those of the repository. The description of a pull
request is a short reading guide and doesn't answer them.

| Subject | Question | Rules |
|---|---|---|
| Purpose | Which milestone of the repository's roadmap does it serve, or which consumer is blocked without it? | [RVP-10](#rvp-10) |
| Dataverse's behavior | Does every behavior of Dataverse that the code relies on have its row and evidence? | [DVB-1](recording-dataverse-behavior.md#dvb-1) to [DVB-3](recording-dataverse-behavior.md#dvb-3) |
| Refusals | Does it refuse what it can't do as Dataverse does, rather than approximate it? | [COD-5](code-changes.md#cod-5) |
| Duplicates | Does anything it adds already exist, in this repository, in one it builds on or in a consumer? | [COD-1](code-changes.md#cod-1) |
| Checks | What fails when a rule about code that it adds is broken? | [CHK-4](checks-in-the-build.md#chk-4) |
| Breaking changes | Does it break a consumer of the public API, and does the matching change for that consumer come with it? | [COD-2](code-changes.md#cod-2) |
| Confidentiality | Does it add a customer name, a project code, a customer's solution, or text from a source that isn't public? | [CNF-1](confidentiality.md#cnf-1), [CNF-2](confidentiality.md#cnf-2) |
| Documents | Does it remove the rows of the gaps it closes? | [GAP-2](design-gaps-and-roadmap.md#gap-2) |

### What the reviewer writes

| Output | What it holds |
|---|---|
| [Finding](../platform/glossary.md#finding) | A comment on one line of the diff ([RVP-3](#rvp-3)) |
| [Hole](../platform/glossary.md#hole) | A problem that no rule covers ([RVP-5](#rvp-5)) |
| Review | One review in the state "comment". Its summary lists the findings, the gap rows the pull request closes, and the holes |
| Check run | "Design review": a failure when a finding fails the check ([PRC-1](automated-pull-request-review.md#prc-1)), a success otherwise |

### Pull requests that change documents

Continuous integration checks line length and links, and runs the glossary's analyzer and the search for status words.
The review judges the other [rules for documents](README.md#writing-documents) ([RVP-7](#rvp-7)).

## Rules

- <a id="rvp-1"></a>RVP-1 DO read the rules from the documents of the base branch, not of the pull request. A pull
  request could otherwise change the rules it is checked against
- <a id="rvp-2"></a>RVP-2 DO review the diff, not the whole repository. A finding on a line the pull request didn't
  touch blocks it for a problem it didn't cause
- <a id="rvp-3"></a>RVP-3 DO cite exactly one rule anchor in each finding, that of the rule that states the requirement
  rather than one that links it. Quote the line of the diff and say what to change
- <a id="rvp-5"></a>RVP-5 DO report a problem that no rule covers as a hole, with no rule anchor
- <a id="rvp-6"></a>RVP-6 DO NOT report a gap that the repository's `docs/gaps.md` lists, unless the pull request makes
  it worse
- <a id="rvp-7"></a>RVP-7 DO check a pull request that changes `docs/` against the rules for documents as well
- <a id="rvp-10"></a>RVP-10 DO report a broken rule even when a consumer is blocked without the change. Say whether the
  description names the later change that removes the exception. People may still merge it, but an exception without a
  named replacement stays for good

## Related

- [Automated pull request review](automated-pull-request-review.md#rules): the workflow that runs this review, and the
  rules it obeys besides these: which finding fails the check, a pull request's text read as data, and no approval
- [Contributing across repositories](README.md): the rules every TALXIS repository shares
- [Kernel review questions](../design/review-questions.md): what a review of a kernel pull request asks
- [Build SDK design](https://github.com/TALXIS/sdk/blob/master/docs/design/README.md),
  [command line design](https://github.com/TALXIS/cli/blob/master/docs/design/README.md) and
  [frontend design](https://github.com/TALXIS/frontend/blob/master/docs/design/README.md): the documents of each, their
  review questions included
- [TALXIS repositories](../platform/repositories.md): every TALXIS repository, the private backend included
