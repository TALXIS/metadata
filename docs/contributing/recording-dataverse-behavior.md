# Recording Dataverse behavior

Every topic records the behaviors of Dataverse that it relies on, one to a row, under the heading "How Dataverse does
it". This page gives the form of a row and the kinds of evidence for it.

## How it works

### Rows of "How Dataverse does it"

A row records one behavior of Dataverse that the design relies on ([DVB-1](#dvb-1)). The table's columns are Id,
Behavior and Evidence. The header Evidence links the [kinds of evidence](#evidence), with an absolute link outside the
kernel. No sentence above the table repeats them.

| Column | Form |
|---|---|
| Id | Letters and two digits: T07 or SP01 in the kernel, T and a letter in the command line, such as TH01, B and a letter in the backend, such as BP01, F and a letter in the frontend, such as FR01. A new row takes the number after the highest its letters have had. A row that moves to another repository keeps its id ([RUL-4](writing-a-rule.md#rul-4)) |
| Behavior | One behavior of Dataverse in our own words. A choice of TALXIS goes under Rules ([PR-3](../design/principles.md#pr-3)) |
| Evidence | `Documentation:` and a Microsoft Learn link; `Observed:` and a link to a recording or a write-up, or `Observed` alone where none is public; `Assumed`; `Open` and what is unknown ([DVB-2](#dvb-2)) |

### Evidence

The evidence column of every "How Dataverse does it" table holds one of these:

| Evidence | Meaning |
|---|---|
| Documentation | A Microsoft Learn page says so, and the row links it. An entity reference page counts when it names the attribute and its values |
| Observed | Seen in how Dataverse behaves. The row links a [recording](../platform/glossary.md#recording) or a published write-up where one exists. A test written by hand is no recording: it shows what the kernel does. A test that runs Microsoft's own client counts for how that client behaves |
| Assumed | Neither documented nor observed. Code may build on it within the limit of [DVB-3](#dvb-3) |
| Open | Sources disagree, or nobody knows. The row says what is unknown until an observation settles it |

## Rules

- <a id="dvb-1"></a>DVB-1 DO add a row under "How Dataverse does it" before code relies on a behavior of Dataverse that
  has none. A behavior that isn't written down is invented a second time, differently
- <a id="dvb-2"></a>DVB-2 DO give every row one of the four kinds of evidence, with the link that its kind asks for.
  Where parts of a row rest on different evidence, name the evidence of each part
- <a id="dvb-3"></a>DVB-3 DO confirm an assumed row before much code depends on it. Where Dataverse behaves otherwise,
  change the row
- <a id="dvb-4"></a>DVB-4 DO write one behavior of Dataverse to a row, as
  [Rows of "How Dataverse does it"](#rows-of-how-dataverse-does-it) says

## Related

- [Principles](../design/principles.md#dataverses-behavior-is-the-specification): why Dataverse's behavior is the
  specification
- [Confidentiality](confidentiality.md): sources that no row may quote
- [COD-5](code-changes.md#cod-5): what the code does with a behavior it lacks
