# Query library

The query library reads and checks stored queries without running them: the FetchXML of views, of rules stored in
records and of the filters in data packages, and OData queries. One nupkg serves a build, an editor, the backend and
Dataverse plug-ins, so a query gets the same diagnostics wherever it is checked.

## Example

A team builds a support desk. The view "Active tickets" of the entity `sd_ticket` stores this condition:

```xml
<condition attribute="statecode" operator="equal" value="0" />
```

Reading succeeds and returns the XML elements and XML attributes as written. The FetchXML check then reports TXQ024, an
unknown operator, because FetchXML spells it `eq`. The finding points at the line and column of `operator` in the view's
file.

## How it works

### Reading

Reading turns text, or an XML element already loaded, into read-only views of the XML elements and XML attributes as
written. The views describe XML, not FetchXML. Whether a name, an operator or a value is valid FetchXML is a separate
check, so an editor still gets the structure of a query that is not valid yet.

Each view carries its position: the lines and columns where its XML element or XML attribute starts and ends, and the
file path the caller passes. A query inside a larger file, such as the `<fetchxml>` of a view, is the format package's business: it passes
the query's text and maps the positions back to its file.

Reading takes untrusted text. It refuses a DTD, so nothing in the text expands or loads anything from outside. Text over
one million characters or nested over 256 levels deep is not read, because loading XML takes time that grows with the
square of its depth. Both limits are options.

### Checking FetchXML

The FetchXML check compares a query with FetchXML's vocabulary (Q01, Q02). Its findings have FetchXML's own codes.

| Part | What the check requires |
|---|---|
| XML elements | Each is FetchXML's and stands where FetchXML allows it; `<fetch>` holds exactly one `<entity>` |
| XML attributes | Each is defined for its XML element. `<entity>`, `<link-entity>` and `<attribute>` have `name`; `<condition>` has `operator` and what it tests (`attribute`, `column` or `alias`); `<order>` has what it sorts by (`attribute` or `alias`) |
| Values | Each is one of the allowed choices, a whole number or a condition operator. Booleans are `true`, `false`, `1` or `0` |
| Text | Only `<value>` holds text. A finding about other text points at its first character and quotes it |

Names and values are compared with their letter case, as XML does (Q03). Values with placeholders such as `{0}` are not
checked (Q04). Entity and attribute names need metadata, so the checks against it have a range of their own.

FetchXML uses "attribute" in two senses. The XML element `<attribute>` selects an attribute, and the XML attribute
`attribute` of `<condition>` and `<order>` names one. Code and documents say "XML attribute" for markup such as
`name="account"`, as the [glossary](../../platform/glossary.md#dataverse-names) does.

### Diagnostic codes

Reading and checking report each problem as a [diagnostic](../checking/diagnostics.md) with a `TXQ` code.

| Codes | Problems |
|---|---|
| TXQ001–TXQ019 | Reading a query, in any language: invalid syntax (TXQ001), empty (TXQ002), over a limit (TXQ003), not supported (TXQ004) |
| TXQ020–TXQ099 | A language's vocabulary; FetchXML's codes start at TXQ020 |
| TXQ100–TXQ149 | Mapping FetchXML to the [query model](../../platform/glossary.md#behind-the-apis) |
| TXQ150–TXQ199 | Semantic checks |
| TXQ200–TXQ299 | Profile checks: what a given engine supports |
| TXQ300–TXQ399 | Checks against entity and attribute metadata |
| TXQ600–TXQ619 | Rewriting a query for a check on the server |

### The same result everywhere

The nupkg targets netstandard2.0 and net462 ([NP-9](../structure/nupkgs.md#np-9)). A build, a tool or an editor uses it
at design time. At run time, TALXIS/backend and Dataverse plug-ins evaluate stored rules with it.

| The library doesn't use | Because |
|---|---|
| Code generated at run time, or assemblies loaded at run time | The plug-in sandbox and ahead-of-time compilation don't allow it |
| Files, the network, the console or environment variables | Callers pass text and options; a plug-in can't rely on a file system |
| The current time, the local time zone, random numbers or generated ids | The same query would give different results on two runs |
| String operations that depend on the current culture | The same query would give different results on two machines |
| A regular expression without a timeout | One slow pattern would hold the plug-in's transaction |
| Threads of its own | Dataverse doesn't support parallel execution in plug-ins (Q05) |

## Rules

- <a id="qy-1"></a>QY-1 DO use the core package's C# types for entities, attributes, relationships, positions and
  diagnostics, and look entities up through the core package. When the query library needs more, the core package gains
  it. A second representation of entities would drift from the core's
- <a id="qy-2"></a>QY-2 DO put what every query language needs in the language-neutral namespace
  `TALXIS.Platform.Metadata.Query`, and give each language a namespace of its own that uses no other language. A second
  language would otherwise copy FetchXML's code or depend on it
- <a id="qy-3"></a>QY-3 DO reference only the core package and the .NET base library from the query library's nupkg. A
  language that needs a third-party library, such as an OData parser, gets a nupkg of its own. Nearly every consumer
  needs FetchXML, the way Dataverse stores queries, and must not carry a parser it doesn't use
- <a id="qy-4"></a>QY-4 DO NOT assume a file system or a build anywhere in the library, and use nothing that
  [The same result everywhere](#the-same-result-everywhere) lists. A stored rule must give the same result in a build,
  in the backend and in a Dataverse plug-in
- <a id="qy-5"></a>QY-5 DO NOT throw an exception for a bad query: reading and checking return diagnostics. A caller
  that has to fail, such as an API, decides at its own boundary. Exceptions are for programming errors, such as a null
  argument
- <a id="qy-6"></a>QY-6 DO read text as untrusted: refuse a DTD, and stop at the limits on length and depth. Otherwise
  one crafted query could expand without end or keep a server busy
- <a id="qy-7"></a>QY-7 DO give a problem that any query language can have one code in `QueryDiagnosticCodes`, which
  every language reports, and register a problem of one language in that language's namespace. Callers then handle a
  problem the same way whatever the language, and the message says what exactly is wrong
- <a id="qy-8"></a>QY-8 DO take a new code from the range of its kind in [Diagnostic codes](#diagnostic-codes). Callers
  and filters select problems by range, and a code keeps its meaning forever

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (a recording from an environment) or assumed (not yet shown; a
recording must confirm it before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| Q01 | The FetchXML reference lists the XML elements, their XML attributes and the condition operators. `<fetch>` holds one `<entity>` | Documentation: [FetchXML reference](https://learn.microsoft.com/power-apps/developer/data-platform/fetchxml/reference/), [operators](https://learn.microsoft.com/power-apps/developer/data-platform/fetchxml/reference/operators) |
| Q02 | Saved views hold XML attributes that the reference doesn't list, such as `build`, `addedby` and `uiname`, and Dataverse accepts them | Assumed |
| Q03 | Dataverse reads FetchXML names and values with their letter case | Assumed |
| Q04 | Saved queries hold placeholders such as `{0}` in values, filled in when the query runs | Assumed |
| Q05 | Plug-ins run in one transaction, and parallel or multi-threaded calls in them aren't supported | Documentation: [no parallel execution in plug-ins](https://learn.microsoft.com/power-apps/developer/data-platform/best-practices/business-logic/do-not-use-parallel-execution-in-plug-ins) |

## Acceptance

- A query gets the same diagnostics in a build on .NET and in a plug-in on .NET Framework 4.6.2
- A query with a DTD, over a million characters or nested over 256 levels returns a diagnostic and no exception
- Every saved view that Dataverse exports passes the FetchXML check
- The query library's nupkg has no dependency but the core package

## Related

- [Data packages library](data-packages.md): FetchXML filters of data packages
- [Validation rules](../checking/validation-rules.md): the check of saved queries in workspace validation
- [Diagnostics](../checking/diagnostics.md): how a problem is reported
- [Nupkgs](../structure/nupkgs.md): target frameworks and libraries beside the tiers
- [Contributing](../../platform/contributing.md): diagnostic code prefixes
