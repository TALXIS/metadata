# Validation rules

A [validation rule](../../platform/glossary.md#solutions-and-metadata) is one check over the metadata of a workspace or
an environment, such as "every control binding names an attribute of its entity". Validation rules read the
[effective metadata](../../platform/glossary.md#solutions-and-metadata), report diagnostics and run again only when what
they read changes. Rules that hold on every runtime are kept apart from those that hold only on Dataverse.

## Example

Three validation rules find three mistakes in the support desk:

| Validation rule | Lives in | Finds |
|---|---|---|
| A control binding names an attribute of its entity | The folder of the form component type | `sd_prioirty` on the main form of tickets |
| The FetchXML of a view is valid | The query library | A second `<entity>` in the view "Active tickets" |
| A single line of text holds at most 4,000 characters, Dataverse's limit | The Dataverse runtime profile | `sd_summary` with a maximum length of 5,000 |

## How it works

### Where a validation rule lives

Validation rules are a role, not one nupkg. A validation rule lives in the folder of the component type it concerns
([CT-8](../metadata/component-types.md#ct-8)), or in the nupkg it concerns, such as the query library. A validation rule
that holds only on Dataverse lives in the Dataverse
[runtime profile](../../platform/glossary.md#solutions-and-metadata), under diagnostic codes of its own.

### What a validation rule reads

A validation rule gets read-only access to the effective metadata and to the component instance it checks. It declares
what it reads, so after a change only the validation rules whose inputs changed run again
([metadata versions](../layering/metadata-versions.md)). A lookup that the loaded metadata does not cover answers
unknown, and the validation rule then reports incomplete coverage
([coverage](../loading-and-saving/workspace.md#coverage)).

### Files the kernel does not know

Dataverse adds component types over time. An XML file whose root XML element no XML schema declares gets a warning, not
an error. A component instance of a configured component type has no XML schema
([T06](../metadata/component-types.md#how-dataverse-does-it)), so the kernel checks it against the metadata of its
entity.

### The FetchXML of views

Workspace validation checks the FetchXML of every view with the query library's checks. A view file may hold the query
as nested markup, in CDATA sections or as escaped text, and all three are checked. A `<fetchxml>` XML element holds one
FetchXML document, so text or a second XML element beside a nested `<fetch>` is TXQ001. A finding points at its line and
column in the view file. The XML schema of views accepts any content in `<fetchxml>`, so this check alone reports
mistakes there ([DG-7](diagnostics.md#dg-7)).

## Rules

- <a id="vr-1"></a>VR-1 DO keep validation rules neutral to the runtime, and put one that holds only on Dataverse in the
  Dataverse runtime profile, under diagnostic codes of its own. Another runtime would otherwise report Dataverse's
  limits as its own errors
- <a id="vr-2"></a>VR-2 DO give a validation rule read-only access to the effective metadata and to the
  component instance it checks. A validation rule that changes metadata makes the result depend on the order the rules
  run in
- <a id="vr-3"></a>VR-3 DO make a validation rule declare what it reads. After a change only the validation rules whose
  inputs changed run again, which keeps feedback within its budget
- <a id="vr-4"></a>VR-4 DO NOT let a validation rule pass because what it checks against is not loaded; it reports
  incomplete coverage instead. Otherwise a broken reference goes unreported
- <a id="vr-5"></a>VR-5 DO report an XML file whose root XML element no XML schema declares as a warning, never as an
  error. A solution that holds a component type newer than the kernel must still validate
- <a id="vr-6"></a>VR-6 DO NOT check a component instance of a configured component type against an embedded XML schema;
  check it against the metadata of its entity. A configured component type has no XML schema, and its entity says which
  attributes its component instances have

## Acceptance

- A workload captured from an environment is checked by the same validation rules as one loaded from source files, with
  the same diagnostics
- After a change to one attribute, only the validation rules that read that attribute run again
- A workspace without the Dataverse runtime profile runs no validation rule that holds only on Dataverse
- A solution with a file of a component type the kernel does not know validates, with one warning for that file
- A mistake inside the `<fetchxml>` of a view is reported once, at its line and column in the view file

## Related

- [Diagnostics](diagnostics.md): what a validation rule reports
- [Component types](../metadata/component-types.md): the folder that holds a component type's validation rules
- [Workspace](../loading-and-saving/workspace.md): coverage of the loaded metadata
- [Metadata versions](../layering/metadata-versions.md): what changed, and so which validation rules run again
- [Query library](../libraries/query.md): the checks of FetchXML
- [Extensions](../structure/extensions.md): validation rules from outside the kernel
