# Component elements

A [component element](../../platform/glossary.md#solutions-and-metadata) is a part of a component instance that a
solution can't include alone, such as a form tab or a sitemap subarea. Validation rules, dependencies, solution layers
and tools all point at component elements. Each component element therefore needs an identity that survives a move, a
merge and every other change.

## Example

In the [support desk](../purpose.md#example), the main form of tickets has a tab "Details" with a section "Triage". Each
part is identified within the form:

| Component element | Identity key | Identified by |
|---|---|---|
| Tab "Details" | `id`, a GUID | Its `id`. Its `name`, `details`, serves scripts |
| Tab "History", saved without `id` | None | An address: the second tab of the form |
| Section "Triage" | `id` | Its `id` |
| The second form row of section "Triage" | None | An address: section "Triage", form row 2 |

Moving section "Triage" to tab "History" keeps its identity. A script that calls `formContext.ui.tabs.get("details")`
still finds tab "Details" by its name.

## How it works

### Identity and address

The kernel traverses, checks and changes a component element as it does a component instance. A component element is
reached by its [identity](../../platform/glossary.md#identity), which holds in every solution layer and after every
change. One without an identity has only an [address](../../platform/glossary.md#address), which locates it in one
state.

### Identity keys

Each kind of component element has its [identity key](../../platform/glossary.md#solutions-and-metadata): the XML
attributes that Dataverse matches it by between solution layers
([M06](../platform-component-types/form-sitemap-and-app-module-differences.md#how-dataverse-does-it)). Where a
component element lacks it, no other XML attribute and no position stands in. An identity key value is unique only
within its component instance: a copy of a form repeats the same values.

A form tab's identity key is `id`, a GUID. Both `id` and `name` are optional in the XML schema
([Form.xsd](../../../src/TALXIS.Platform.Metadata.Validation/Schemas/Form.xsd), X01). A tab without `id` has only an
address, and its `name` serves only lookups.

### The tree of a component instance

The kernel can carry what it gives no C# class as a neutral tree, such as the body of a form or a sitemap. A neutral
tree holds the XML elements and XML attributes as read. The tree merges and is written without the kernel knowing every
kind of XML element in it. Component elements that tools address, such as tabs, sections and control bindings, stay
reachable in it with their identity.

## Rules

- <a id="ce-1"></a>CE-1 DO identify a component element by its kind and its identity key
  ([M06](../platform-component-types/form-sitemap-and-app-module-differences.md#how-dataverse-does-it)), never by a
  fallback to another XML attribute
- <a id="ce-2"></a>CE-2 DO keep XML attributes that are no identity key usable for lookup, such as a tab's `name`.
  Scripts and code components look up tabs, sections and controls by name through the
  [Client API](../../platform/glossary.md#dataverse-names) (X02)
- <a id="ce-3"></a>CE-3 DO keep the place of a component element, such as its tab, section or form row, out of its
  identity. Dataverse's own differences still write a move as a removal and an addition
  ([M03](../platform-component-types/form-sitemap-and-app-module-differences.md#how-dataverse-does-it))
- <a id="ce-4"></a>CE-4 DO give a component element without an identity key, such as a form row, only an address. The
  address is its nearest identified ancestor and a path of positions below it
- <a id="ce-5"></a>CE-5 DO NOT point at an address from a difference in a solution layer, a reference or a dependency.
  Point at an identified component element and state a placement; an address breaks when a sibling is added or removed
- <a id="ce-6"></a>CE-6 DO use the same identity of a component element in solution layers, workspace edits, the C# API,
  diagnostics and references
- <a id="ce-7"></a>CE-7 DO NOT add identity key values when reading a solution or
  [writing it back](../loading-and-saving/writing-back.md) unchanged. Only the workspace edit that creates, moves or
  changes a component element assigns one, where the format allows it
- <a id="ce-8"></a>CE-8 DO give the identity of a component element one canonical text form. Hold it in the metadata as
  a value, never as a string to parse. A name can contain the separator

## How Dataverse does it

| Id | Behavior | [Evidence](../principles.md#evidence) |
|---|---|---|
| X01 | A form tab and a section carry an optional `id`, a GUID, and an optional `name`. A cell carries an optional `id` | Documentation: [FormXML of dashboards](https://learn.microsoft.com/power-apps/developer/model-driven-apps/understand-dashboards-dashboard-components-formxml#formxml-elements-supported-for-dashboards); the XML schema [Form.xsd](../../../src/TALXIS.Platform.Metadata.Validation/Schemas/Form.xsd) |
| X02 | Scripts get a tab and a section by name through the Client API | Documentation: [formContext.ui.tabs](https://learn.microsoft.com/power-apps/developer/model-driven-apps/clientapi/reference/formcontext-ui-tabs) |

How Dataverse matches the component elements of forms and sitemaps between solution layers is in
[matching nodes](../platform-component-types/form-sitemap-and-app-module-differences.md#matching-nodes).

## Acceptance

- Moving section "Triage" to another tab changes no reference, dependency or difference that points at it
- A diagnostic about a form row names its nearest identified ancestor and the position below it

## Related

- [Component instances](component-instances.md): identity of what a solution can include alone
- [Component types](component-types.md): the component type definition that lists identity keys
- [Form, sitemap and app module differences](../platform-component-types/form-sitemap-and-app-module-differences.md):
  matching component elements between solution layers
- [Workspace edits](../changing/workspace-edits.md): the only place that assigns an identity key value
- [Diagnostics](../checking/diagnostics.md): locating a problem inside a component instance
