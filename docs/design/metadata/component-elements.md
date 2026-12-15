# Component elements

A [component element](../../platform/glossary.md#solutions-and-metadata) is a part of a component instance that a
solution can't include alone, such as a form tab or a sitemap subarea. Validation rules, dependencies, solution layers
and tools all point at component elements. Each component element therefore needs an identity that survives a move, a
merge and every other change.

## Example

The main form of tickets has a tab "Details" with a section "Triage". Each part is identified within the form:

| Component element | Identity keys present | Identified by |
|---|---|---|
| Tab "Details" | `id`, a GUID, and `name` | Its `id` |
| Tab "History", saved without `id` | `name` | Its `name`, `history` |
| Section "Triage" | `id` and `name` | Its `id` |
| The second form row of section "Triage" | None | An address: section "Triage", form row 2 |

Moving section "Triage" to tab "History" keeps its identity. A script that calls `formContext.ui.tabs.get("details")`
still finds tab "Details" by its name.

## How it works

### Identity and address

The kernel traverses, checks and changes a component element as it does a component instance. Two terms tell apart how a
component element is reached:

| Term | Meaning |
|---|---|
| Identity | Names the same component element in every solution layer, in every metadata source and after every change |
| Address | Locates a component element in one component instance at one point in time. It may count positions |

### Identity keys

Each kind of component element lists its [identity keys](../../platform/glossary.md#solutions-and-metadata) in order of
preference: an id, then a name, then whatever else the format offers. The first one present identifies the
component element. An identity key value is unique only within its component instance: a copy of a form repeats the same
values.

A form tab has two identity keys, and both are optional in the XML schema: `id`, a GUID, and `name`
([Form.xsd](../../../src/TALXIS.Platform.Metadata.Validation/Schemas/Form.xsd)). A tab without `id` is identified by its
`name`. A tab with neither is found by its position, which gives an address only.

The identity keys that do not identify stay usable for lookup. Scripts and code components find tabs, sections and
controls by name through the [Client API](../../platform/glossary.md#dataverse-names).

### The tree of a component instance

The kernel may carry what it gives no C# class as a neutral tree, such as the body of a form or a sitemap. A neutral
tree holds the XML elements and XML attributes as read. The tree merges and is written without the kernel knowing every
kind of XML element in it. Component elements that tools address, such as tabs, sections and control bindings, stay
reachable in it with their identity.

## Rules

- <a id="ce-1"></a>CE-1 DO identify a component element by its kind and its first identity key present, preferring an
  id, then a name. Identity key values are unique only within one component instance, because copies of a form repeat
  them
- <a id="ce-2"></a>CE-2 DO keep the identity keys that do not identify a component element usable for lookup. Scripts
  and code components address tabs, sections and controls by name through the Client API
- <a id="ce-3"></a>CE-3 DO keep the place of a component element in the tree, such as its tab, section or form row, out
  of its identity. A moved section is then the same section, and every reference to it still holds. Dataverse's own
  differences write a move as a removal and an addition
  ([M03](../layering/form-and-sitemap-differences.md#how-dataverse-does-it))
- <a id="ce-4"></a>CE-4 DO give a component element without an identity key, such as a form row, only an address: its
  nearest identified ancestor and a path of positions below it. Positions are all that tells such a component element
  apart, and the identified ancestor keeps the path short
- <a id="ce-5"></a>CE-5 DO NOT point at an address from anything that must hold across changes or solution layers. A
  difference in a solution layer, a reference or a dependency points at an identified component element instead, and
  states a placement. An address breaks when a sibling is added or removed
- <a id="ce-6"></a>CE-6 DO use one identity to match component elements across solution layers, to address them in
  workspace edits and the C# API, to locate diagnostics and to follow references. Two identities for one tab drift
  apart, and a diagnostic then names another tab than the workspace edit changes
- <a id="ce-7"></a>CE-7 DO NOT add identity key values when reading a solution or writing it back unchanged. The
  workspace edit that creates, moves or changes a component element assigns a value where none exists and the format
  allows one. Otherwise an unchanged solution gets a diff that nobody made
  ([writing back](../loading-and-saving/writing-back.md))
- <a id="ce-8"></a>CE-8 DO give the identity of a component element one canonical text form, and keep it a value, not a
  string to parse, in the metadata. Diagnostics, the C# API and tools then show one form, and no parser breaks on a name
  that contains its separator

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| X01 | A form tab and a section carry an optional `id`, a GUID, and an optional `name`. A cell carries an optional `id` | Documentation: [FormXML of dashboards](https://learn.microsoft.com/power-apps/developer/model-driven-apps/understand-dashboards-dashboard-components-formxml#formxml-elements-supported-for-dashboards); the XML schema [Form.xsd](../../../src/TALXIS.Platform.Metadata.Validation/Schemas/Form.xsd) |
| X02 | Scripts get a tab and a section by name through the Client API | Documentation: [formContext.ui.tabs](https://learn.microsoft.com/power-apps/developer/model-driven-apps/clientapi/reference/formcontext-ui-tabs) |

How Dataverse matches the component elements of forms and sitemaps between solution layers is in
[form and sitemap differences](../layering/form-and-sitemap-differences.md#how-dataverse-does-it).

## Acceptance

- Moving section "Triage" to another tab changes no reference, dependency or difference that points at it
- A tab without `id` is matched across solution layers by its `name`
- Reading and writing back an unchanged form whose tabs have no `id` adds no `id`
- A diagnostic about a form row names its nearest identified ancestor and the position below it

## Related

- [Component instances](component-instances.md): identity of what a solution can include alone
- [Component types](component-types.md): the component type definition that lists identity keys
- [Form and sitemap differences](../layering/form-and-sitemap-differences.md): matching component elements between
  solution layers
- [Workspace edits](../changing/workspace-edits.md): the only place that assigns an identity key value
- [Diagnostics](../checking/diagnostics.md): locating a problem inside a component instance
