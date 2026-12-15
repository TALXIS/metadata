# Code generation

Code generation turns the [effective metadata](../../platform/glossary.md#solutions-and-metadata) into typed C# and
TypeScript code. Plug-ins, scripts, controls and tests are code that names entities, attributes, option sets and
messages. With generated C# types and TypeScript types, the compiler checks those names against the metadata. The input
is the [workspace](../../platform/glossary.md#solutions-and-metadata), dependencies included, so no environment is
needed.

## Example

A team builds a support desk with a plug-in on `sd_ticket` and a script on the main form of tickets. The generator
writes a C# class for `sd_ticket` with a property `sd_priority` of a generated enumeration, and a TypeScript interface
for its Web API payload. A developer removes `sd_priority`. The build of the plug-in and of the script fails at once,
before any import.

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

### Where the code goes

A generator returns text and touches no file ([nupkgs](../structure/nupkgs.md)). A process host, such as the build SDK
or the command line, places the text in the project. A generated member carries the identity of its component instance,
so a symbol in code maps back to the metadata for [dependencies](../layering/dependencies.md) and rename.

## Rules

- <a id="cg-1"></a>CG-1 DO generate from the effective metadata of the workspace, never from source files or an
  environment directly. The generated code then matches what the solutions amount to once layered, without an import
- <a id="cg-2"></a>CG-2 DO keep the C# output compatible with code written against Dataverse's early-bound classes (C01,
  C03, C04, C06). Existing plug-ins then compile unchanged
- <a id="cg-3"></a>CG-3 DO keep the TypeScript output compatible with the Client API typings of the npm package
  `@types/xrm`. Existing form scripts then compile unchanged
- <a id="cg-4"></a>CG-4 DO make output deterministic: stable order, no timestamps, no content that depends on the
  machine. Generated files then change in a diff only when the metadata changed
- <a id="cg-5"></a>CG-5 DO carry the component instance identity on every generated member. Without it, impact analysis
  and rename can't find the code that uses a component instance
- <a id="cg-6"></a>CG-6 DO let a project state which entities and messages it uses, and generate only those (C02).
  C# types for every entity of a workspace make a large file that builds slowly
- <a id="cg-7"></a>CG-7 DO generate a code app's typed data model and data access from the workspace, as the Power Apps
  CLI does from an environment (C05). A code app then builds without an environment
- <a id="cg-8"></a>CG-8 DO regenerate, after a metadata delta, only the files whose entities or messages changed. A full
  regeneration on every edit slows the loop from an edit to a build
- <a id="cg-9"></a>CG-9 DO NOT edit generated code. Change the metadata or the generator instead, because the next
  generation overwrites a change made by hand
- <a id="cg-10"></a>CG-10 DO build C# output from syntax nodes, not from text templates or CodeDOM. A text template can
  emit code that doesn't parse, and CodeDOM covers only an old subset of C#
- <a id="cg-11"></a>CG-11 DO emit one C# file for each entity, as `pac modelbuilder build` does (C01). A change to one
  entity then changes one file

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| C01 | `pac modelbuilder build` reads the entities, global option sets and messages of a connected environment. It writes C# or Visual Basic, with a file for each entity in `Entities` and each message in `Messages`. It also writes option set enumerations and a service context, but no TypeScript | Documentation: [generate early-bound classes](https://learn.microsoft.com/power-apps/developer/data-platform/org-service/generate-early-bound-classes) |
| C02 | It generates the entities and messages its filters name, and every entity and message without a filter | Documentation: [generate early-bound classes](https://learn.microsoft.com/power-apps/developer/data-platform/org-service/generate-early-bound-classes#understand-what-files-are-written) |
| C03 | An early-bound class derives from `Entity` and has a typed property for each attribute, named by its schema name. The SDK's C# type of a `Lookup`, `Customer` or `Owner` attribute is `EntityReference`, and of currency `Money`. An option set, state or status attribute is `OptionSetValue`, and two options are `bool`. A whole number is `int`, and decimal, floating point, date and unique identifier attributes are `decimal`, `double`, `DateTime` and `Guid`. Text and entity names are `string`, an image is `byte[]`, and a managed property is `BooleanManagedProperty` | Documentation: [entity class operations](https://learn.microsoft.com/power-apps/developer/data-platform/org-service/entity-operations#late-bound-access-to-table-columns) |
| C04 | A generated property of an option set attribute takes the generated enumeration, not `OptionSetValue`. A multi-select one takes a collection of the enumeration, while the SDK's own C# type is `OptionSetValueCollection` | Assumed |
| C05 | The Power Apps CLI generates, for each entity a code app adds as a data source, a TypeScript data model and a service with typed data access | Documentation: [connect a code app to Dataverse](https://learn.microsoft.com/power-apps/developer/code-apps/how-to/connect-to-dataverse#set-up-your-code-app) |
| C06 | A generated property is nullable where its C# type can't hold null, such as `int?` for a whole number. A big integer is `long?`, and a file attribute is `Guid?`, the id of its file. A party list is a collection of the generated `ActivityParty` class, and an option set attribute without a generated enumeration takes `OptionSetValue` | Assumed |

## Acceptance

- Removing the attribute `sd_priority` fails the build of every plug-in, script and code app in the workspace that uses
  it, before any import
- A plug-in written against the classes of `pac modelbuilder build` compiles against the generated classes
- A code app of the support desk builds from the workspace, with no environment
- Two generations from the same workspace on two machines give identical files

## Related

- [Dependencies](../layering/dependencies.md): references from code outside a solution
- [Metadata versions](../layering/metadata-versions.md): the metadata delta that triggers a regeneration
- [Nupkgs](../structure/nupkgs.md): the generator tier, and what it may depend on
- [Command line and build](command-line-and-build.md): the process hosts that place the generated code
