# Query diagnostic codes

Reading and checking a query with the [query library](query-library.md) report each problem as a
[diagnostic](../checking/diagnostics.md) with a `TXQ` code.

## How it works

The range of a code tells what kind of problem it is:

| Codes | Problems |
|---|---|
| TXQ001–TXQ019 | Reading a query, in any language: invalid syntax (TXQ001), empty (TXQ002), over a limit (TXQ003), not supported (TXQ004) |
| TXQ020–TXQ099 | A language's vocabulary; FetchXML's codes start at TXQ020 |
| TXQ100–TXQ149 | Mapping FetchXML to the [query model](../../platform/glossary.md#behind-the-apis) |
| TXQ150–TXQ199 | Semantic checks |
| TXQ200–TXQ299 | Profile checks: what a given engine supports |
| TXQ300–TXQ399 | Checks against entity and attribute metadata |
| TXQ600–TXQ619 | Rewriting a query for a check on the server |

## Rules

- <a id="qdc-1"></a>QDC-1 DO give a problem common to every query language a code in `QueryDiagnosticCodes`, and a
  problem of one language a code in its namespace. Callers then handle a problem the same way whatever the language, and
  the message says what exactly is wrong
- <a id="qdc-2"></a>QDC-2 DO take a new code from the range of its kind in [the table](#how-it-works). Callers and
  filters select problems by range, and a code keeps its meaning forever

## Related

- [Query library](query-library.md): reading queries, and what its diagnostics must keep
- [FetchXML checks](fetchxml-checks.md#fetchxml-checks): what is reported from TXQ020 on
- [Diagnostics](../checking/diagnostics.md): what a diagnostic holds beside its code
- [Diagnostic codes](../../contributing/diagnostic-codes.md): the prefixes of every repository
