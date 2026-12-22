# Validation rules

A [validation rule](../../platform/glossary.md#solutions-and-metadata) is one check over the metadata of a workspace or
an environment. An example: every control binding names an attribute of its entity. Validation rules read the
[effective metadata](../../platform/glossary.md#solutions-and-metadata), report diagnostics and run again only when what
they read changes.

## Example

Three validation rules find three mistakes in the [support desk](../purpose.md#example):

| Validation rule | Lives in | Finds |
|---|---|---|
| A control binding names an attribute of its entity | The folder of the form component type | `sd_prioirty` on the main form of tickets |
| The FetchXML of a view is valid | The query library | A second `<entity>` in the view "Active tickets" |
| A single line of text holds at most 4,000 characters (Y03) | The Dataverse runtime profile | `sd_summary` with a maximum length of 5,000 |

## How it works

### Where a validation rule lives

Validation rules live in several nupkgs:

| A validation rule about | Lives in |
|---|---|
| One component type | The folder of the component type ([CLS-6](../metadata/component-types-in-csharp.md#cls-6)) |
| What one library reads, such as FetchXML | That library, such as the query library |
| A limit that only Dataverse has | The Dataverse [runtime profile](../../platform/glossary.md#solutions-and-metadata) |

### What a validation rule reads

A validation rule reads metadata through a context that records each read. A change then runs again only the validation
rules that read what it changed ([metadata versions](../versions/metadata-versions.md)). A lookup that the loaded
metadata does not cover answers unknown ([what a workspace can answer](../workspace/what-a-workspace-can-answer.md)).

### Files the kernel does not know

Dataverse adds component types over time. A configured component type has no XML schema
([T06](../configured-component-types/exported-files.md#how-dataverse-does-it)). Inside `customizations.xml`, Microsoft's
schema of that file doesn't declare its XML elements (Y01). Configured component types also differ in how strictly an
import checks their values (Y02).

### The FetchXML of views

A view file holds its query as nested markup, in CDATA sections or as escaped text. A `<fetchxml>` XML element holds one
FetchXML document, so text or a second XML element beside a nested `<fetch>` is TXQ001. The XML schema of views accepts
any content in `<fetchxml>`, so only the query library's checks see mistakes there ([DG-7](diagnostics.md#dg-7)).

## Rules

- <a id="vr-1"></a>VR-1 DO keep validation rules neutral to the runtime. Put one that holds only on Dataverse in the
  Dataverse runtime profile, under diagnostic codes of its own. Another runtime would otherwise report Dataverse's
  limits
- <a id="vr-2"></a>VR-2 DO give a validation rule read-only access to the effective metadata and to the
  component instance it checks. A validation rule that changes metadata makes the result depend on the order the
  validation rules run in
- <a id="vr-3"></a>VR-3 DO let a validation rule read metadata only through a context that records what it reads. A list
  of reads declared by hand drifts from the code
- <a id="vr-4"></a>VR-4 DO NOT let a validation rule pass because what it checks against is not loaded; report
  incomplete coverage instead
- <a id="vr-5"></a>VR-5 DO report an XML file whose root XML element no XML schema declares as a warning, never as an
  error. A solution that holds a component type newer than the kernel must still validate
- <a id="vr-6"></a>VR-6 DO check a component instance of a configured component type against the metadata of its entity,
  never an XML schema, also inside `customizations.xml`
- <a id="vr-7"></a>VR-7 DO check the FetchXML of every view, in each of its three forms, with the query library's
  checks. Report each finding at its line and column in the view file
- <a id="vr-8"></a>VR-8 DO mark a validation rule that needs the whole workspace, such as one for cycles or for
  uniqueness across solutions, so it runs apart

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| Y01 | Microsoft's published XML schema of `customizations.xml` doesn't declare the XML elements of configured component types ([F25](../configured-component-types/exported-files.md#how-dataverse-does-it)), associations included ([F07](../configured-component-types/exported-files.md#how-dataverse-does-it)). An exported solution that holds them inside `customizations.xml` fails that schema | Assumed |
| Y02 | Configured component types differ in how strictly an import checks their values. Some values pass the import and fail only at run time | Observed: [Dataverse's component types](https://blog.networg.com/dataverse-solution-component-types/) |
| Y03 | A single line of text attribute holds at most 4,000 characters | Documentation: [MaxSupportedLength](https://learn.microsoft.com/dotnet/api/microsoft.xrm.sdk.metadata.stringattributemetadata.maxsupportedlength) |

## Acceptance

- A workload captured from an environment is checked by the same validation rules as one loaded from source files, with
  the same diagnostics
- A solution with a file of a component type the kernel does not know validates, with one warning for that file
- A mistake inside the `<fetchxml>` of a view is reported once, by the query library's check

## Related

- [Diagnostics](diagnostics.md): what a validation rule reports
- [Component types in C#](../metadata/component-types-in-csharp.md): the folder that holds a component type's validation
  rules
- [What a workspace can answer](../workspace/what-a-workspace-can-answer.md): what the loaded metadata can answer
- [Metadata versions](../versions/metadata-versions.md): what changed, and so which validation rules run again
- [FetchXML checks](../libraries/fetchxml-checks.md#fetchxml-checks): what the query library checks
- [Extensions](../structure/extensions.md): validation rules from outside the kernel
