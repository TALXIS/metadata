# Query library

The query library reads and checks stored queries without running them: FetchXML in views, in rules stored in records
and in the filters of data packages, and OData queries. The same nupkg checks a query at design time and evaluates a
stored rule at run time ([The same result everywhere](#the-same-result-everywhere)).

## How it works

### Reading

Reading turns text, or an XML element already loaded, into read-only views of the XML elements and XML attributes as
written. The views describe XML, not FetchXML. Whether a name, an operator or a value is valid FetchXML is a separate
check. An editor still gets the structure of a query that isn't valid.

Each view carries where its XML element or XML attribute starts and ends, in lines and columns, and the file path the
caller passes. A query inside a larger file, such as the `<fetchxml>` of a view, is the format package's business. The
format package passes the query's text and maps the positions back to its file.

Reading takes untrusted text ([QY-6](#qy-6)). Text over one million characters or nested over 256 levels deep is not
read, and both limits are options. Deep nesting can exhaust the stack of code that walks XML recursively.

### The same result everywhere

The nupkg targets netstandard2.0 and net462 ([NP-10](../structure/nupkgs.md#np-10)). A build, a tool or an editor uses
it at design time. At run time, TALXIS/backend and Dataverse plug-ins evaluate stored rules with it.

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
- <a id="qy-2"></a>QY-2 DO keep what every query language needs in `TALXIS.Platform.Metadata.Query`, and each language
  in a namespace of its own that uses no other language. A second language would otherwise copy FetchXML's code or
  depend on it
- <a id="qy-3"></a>QY-3 DO reference only the core package and the .NET base library from the query library's nupkg. A
  language that needs a third-party library, such as an OData parser, gets a nupkg of its own. A consumer that needs
  only FetchXML then carries no other parser
- <a id="qy-4"></a>QY-4 DO NOT assume a file system or a build anywhere in the library, and use nothing that
  [The same result everywhere](#the-same-result-everywhere) lists
- <a id="qy-5"></a>QY-5 DO NOT throw an exception for a bad query: reading and checking return diagnostics. A caller
  that has to fail, such as an API, decides at its own boundary. Exceptions are for programming errors, such as a null
  argument
- <a id="qy-6"></a>QY-6 DO read text as untrusted: refuse a DTD, and stop at the limits on length and depth. Otherwise
  one crafted query could expand without end or keep a server busy

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| Q05 | Plug-ins run in one transaction, and parallel or multi-threaded calls in them aren't supported | Documentation: [no parallel execution in plug-ins](https://learn.microsoft.com/power-apps/developer/data-platform/best-practices/business-logic/do-not-use-parallel-execution-in-plug-ins) |

## Acceptance

- A query gets the same diagnostics in a build on .NET and in a plug-in on .NET Framework 4.6.2
- A query with a DTD, over a million characters or nested over 256 levels returns a diagnostic and no exception

## Related

- [FetchXML checks](fetchxml-checks.md#fetchxml-checks): what makes a query valid FetchXML
- [Query diagnostic codes](query-diagnostic-codes.md#query-diagnostic-codes): the codes of the problems it reports
- [Diagnostics](../checking/diagnostics.md): how a problem is reported
- [Data packages library](data-packages-library.md): FetchXML filters of data packages
- [Nupkgs](../structure/nupkgs.md): target frameworks and libraries beside the tiers
- [Metadata API](../apis-and-tools/metadata-api.md): metadata queries parsed by this library
