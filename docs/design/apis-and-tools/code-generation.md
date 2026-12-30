# Code generation

Code generation turns the [effective metadata](../../platform/glossary.md#solutions-and-metadata) into typed C# and
TypeScript code. Plug-ins, scripts, controls and tests are code that names entities, attributes, option sets and
messages. With generated C# types and TypeScript types, the compiler checks those names against the metadata. The input
is the [workspace](../../platform/glossary.md#solutions-and-metadata), dependencies included, so no environment is
needed.

## Example

In the [support desk](../purpose.md#example), a plug-in on `sd_ticket` and a script on the main form of tickets read
`sd_priority`. The generator writes a C# class for `sd_ticket` with a property `sd_priority` of a generated enumeration,
and a TypeScript interface for its Web API payload. A developer removes `sd_priority`. The builds of the plug-in and of
the script fail at once, before any import.

## How it works

### What is generated

| Generated from | C# | TypeScript |
|---|---|---|
| An entity and its attributes | An early-bound class with typed properties | An interface for Web API payloads; the attribute and control names of a form |
| An option set | An enumeration | A union or an enumeration |
| A lookup attribute and a relationship | A typed reference and navigation | A typed reference and navigation |
| A custom API or an action | Request and response classes | Request and response TypeScript types |
| Validation | | A schema for each entity's payload, for checks at run time |
| The data access of a code app | | A typed data model and typed access to the Web API, for the entities its solution project names |

### C# types of attributes

| Attribute type | SDK C# type (C03) | Generated C# type (C04, C06) |
|---|---|---|
| `Lookup`, `Customer`, `Owner` | `EntityReference` | `EntityReference` |
| Currency | `Money` | `Money` |
| Option set, state, status | `OptionSetValue` | The generated enumeration, nullable; `OptionSetValue` where none is generated |
| Multi-select option set | `OptionSetValueCollection` | A collection of the generated enumeration |
| Two options | `bool` | `bool?` |
| Whole number, big integer | `int`, `long` | `int?`, `long?` |
| Decimal, floating point | `decimal`, `double` | `decimal?`, `double?` |
| Date and time | `DateTime` | `DateTime?` |
| Unique identifier | `Guid` | `Guid?` |
| Text, entity name | `string` | `string` |
| Image | `byte[]` | `byte[]` |
| File | None: read through the file messages | `Guid?`, the id of its file |
| Party list | Not listed | A collection of the generated `ActivityParty` class |
| Managed property | `BooleanManagedProperty` | `BooleanManagedProperty` |

### Where the code goes

A generator returns text and touches no file ([NP-4](../structure/nupkgs.md#np-4)). A process host, such as the build
SDK or the command line, places the text in the project.

## Rules

- <a id="cg-1"></a>CG-1 DO generate from the effective metadata of the workspace, never from source files or an
  environment directly. Source files hold solution layers, not what they amount to
- <a id="cg-2"></a>CG-2 DO keep the C# output compatible with the classes of `pac modelbuilder build` (C01, C03, C04,
  C06)
- <a id="cg-3"></a>CG-3 DO keep the TypeScript output compatible with the Client API typings of the npm package
  `@types/xrm`
- <a id="cg-4"></a>CG-4 DO carry the component instance identity on every generated member. Impact analysis and rename
  find the code that uses a component instance through it
- <a id="cg-5"></a>CG-5 DO let a project state which entities and messages it uses, and generate only those (C02).
  C# types for every entity of a workspace build slowly
- <a id="cg-6"></a>CG-6 DO generate a code app's data model and data access from the workspace, as the Power Apps CLI
  does from an environment (C05)
- <a id="cg-7"></a>CG-7 DO regenerate, after a metadata delta, only the files whose entities or messages changed
- <a id="cg-8"></a>CG-8 DO NOT edit generated code; change the metadata or the generator
- <a id="cg-9"></a>CG-9 DO build C# output from syntax nodes, not from text templates or CodeDOM. A text template can
  emit code that doesn't parse, and CodeDOM covers only an old subset of C#
- <a id="cg-10"></a>CG-10 DO emit one C# file for each entity, as `pac modelbuilder build` does (C01)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| C01 | `pac modelbuilder build` reads the entities, global option sets and messages of a connected environment. It writes C# or Visual Basic, with a file for each entity in `Entities` and each message in `Messages`. Files are named by logical name, such as `Entities/account.cs`, and local option sets go to one file. It also writes option set enumerations and a service context, but no TypeScript | Documentation: [generate early-bound classes](https://learn.microsoft.com/power-apps/developer/data-platform/org-service/generate-early-bound-classes) |
| C02 | It generates the entities and messages its filters name, and every entity and message without a filter | Documentation: [generate early-bound classes](https://learn.microsoft.com/power-apps/developer/data-platform/org-service/generate-early-bound-classes#understand-what-files-are-written) |
| C03 | An early-bound class derives from `Entity` and has a typed property for each attribute, named by its schema name. The SDK's C# type of each attribute type is in [C# types of attributes](#c-types-of-attributes) | Documentation: [entity class operations](https://learn.microsoft.com/power-apps/developer/data-platform/org-service/entity-operations#late-bound-access-to-table-columns), [multi-select option sets](https://learn.microsoft.com/power-apps/developer/data-platform/multi-select-picklist), [big integer](https://learn.microsoft.com/dotnet/api/microsoft.xrm.sdk.metadata.attributetypedisplayname.biginttype) |
| C04 | A generated property of an option set attribute takes the generated enumeration, not `OptionSetValue`. A multi-select one takes a collection of the enumeration | Assumed. Learn's early-bound samples assign `OptionSetValue`, as older generators produce. A recording of `pac modelbuilder build` output decides |
| C05 | The Power Apps CLI generates, for each entity a code app adds as a data source, a TypeScript data model and a service with typed data access | Documentation: [connect a code app to Dataverse](https://learn.microsoft.com/power-apps/developer/code-apps/how-to/connect-to-dataverse#set-up-your-code-app) |
| C06 | A generated property is nullable where its C# type can't hold null. A file attribute is the id of its file, and a party list is a collection of the generated `ActivityParty` class | Assumed. The recording of C04 decides |

## Acceptance

- Removing the attribute `sd_priority` fails the build of every plug-in, script and code app in the workspace that uses
  it, before any import
- Two generations from the same workspace on two machines give identical files

## Related

- [Principles](../principles.md#pr-15): deterministic output
- [References from outside a solution](../dependencies/references-from-outside-a-solution.md#references-from-outside-a-solution):
  references from code
- [Metadata versions](../versions/metadata-versions.md): the metadata delta that triggers a regeneration
- [Nupkgs](../structure/nupkgs.md): the generator tier, and what it may depend on
- [Command line and build](command-line-and-build.md): the process hosts that place the generated code
