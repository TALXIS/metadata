# Diagnostic codes

Every [diagnostic](../platform/glossary.md#diagnostic) has a code: a prefix that names who issues it, and a number.

## How it works

| Prefix | Issued by |
|---|---|
| `TXM` | The kernel's validation rules, those of the data packages library included |
| `TXQ` | The query library, in the kernel's repository |
| `FLOW` | The kernel's checks of cloud flows |
| `TXA` | The kernel's analyzers |
| `TXB` | The backend |
| `TXF` | The frontend's lint rules |
| `TXC` | The command line |
| A prefix of its own | Each [extension](../platform/glossary.md#extension) of the kernel |

## Rules

- <a id="dco-1"></a>DCO-1 DO give every diagnostic a code with the prefix of the repository or extension that issues it,
  unique within that prefix
- <a id="dco-2"></a>DCO-2 DO assign the number of a new code when the pull request that adds it merges. Two open pull
  requests would otherwise take the same number
- <a id="dco-3"></a>DCO-3 DO NOT change the meaning of a shipped code, remove it or reuse it. Build settings, documents
  and agents refer to codes

## Related

- [Diagnostics](../design/checking/diagnostics.md): what a diagnostic of the kernel holds
- [Checks in the build](checks-in-the-build.md): the kinds of check that report diagnostics
