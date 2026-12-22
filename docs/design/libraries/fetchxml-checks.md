# FetchXML checks

The [query library](query-library.md) checks stored FetchXML without running it: in views, in rules stored in records
and in the filters of data packages. This page says what a query must hold to be valid FetchXML.

## Example

In the [support desk](../purpose.md#example), the view "Active tickets" of the entity `sd_ticket` stores this condition:

```xml
<condition attribute="statecode" operator="equal" value="0" />
```

Reading succeeds and returns the XML elements and XML attributes as written. The FetchXML check then reports TXQ024, an
unknown operator, because FetchXML spells it `eq`. The finding points at the line and column of `operator` in the view's
file.

## How it works

The FetchXML check compares a query with FetchXML's vocabulary (Q01, Q02). Its findings have FetchXML's own codes.

| Part | What the check requires |
|---|---|
| XML elements | Each is FetchXML's and stands where FetchXML allows it; `<fetch>` holds exactly one `<entity>` |
| XML attributes | Each is defined for its XML element. `<entity>`, `<link-entity>` and `<attribute>` have `name`; `<condition>` has `operator` and what it tests (`attribute`, `column` or `alias`); `<order>` has what it sorts by (`attribute` or `alias`) |
| Values | Each is one of the allowed choices, a whole number or a condition operator. Booleans are `true`, `false`, `1` or `0` |
| Text | Only `<value>` holds text. A finding about other text points at its first character and quotes it |

Names and values are compared with their letter case, as XML does (Q03). Values with placeholders such as `{0}` are not
checked (Q04). Entity and attribute names need metadata, so the checks against it have a
[range of codes](query-diagnostic-codes.md#how-it-works) of their own.

FetchXML uses "attribute" in two senses. The XML element `<attribute>` selects an attribute, and the XML attribute
`attribute` of `<condition>` and `<order>` names one. Code and documents say "XML attribute" for markup such as
`name="account"`, as the [glossary](../../platform/glossary.md#dataverse-names) does.

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| Q01 | The FetchXML reference lists the XML elements, their XML attributes and the condition operators. `<fetch>` holds one `<entity>` | Documentation: [FetchXML reference](https://learn.microsoft.com/power-apps/developer/data-platform/fetchxml/reference/), [operators](https://learn.microsoft.com/power-apps/developer/data-platform/fetchxml/reference/operators) |
| Q02 | The published FetchXML schema declares XML attributes that the reference pages don't list, such as `build`, `addedby`, `uiname` and `uitype` | Documentation: `Fetch.xsd` in the [schemas download](https://learn.microsoft.com/power-apps/developer/model-driven-apps/edit-customizations-xml-file-schema-validation) |
| Q03 | Dataverse reads FetchXML names and values with their letter case | Assumed. Learn says only that comparisons of string data ignore case, which is a different question |
| Q04 | Saved queries hold placeholders such as `{0}` in values, filled in when the query runs | Documentation that FetchXML takes `{0}` as a parameter: [hierarchical data](https://learn.microsoft.com/power-apps/developer/data-platform/query-hierarchical-data); that saved queries hold it is assumed |
| Q06 | A FetchXML query holds at most 500 `<condition>` and `<link-entity>` XML elements together, or fails with `0x8004430C`. It holds at most 15 `<link-entity>` XML elements, or fails with `0x8004430D` | Documentation: [condition limits](https://learn.microsoft.com/power-apps/developer/data-platform/fetchxml/filter-rows#condition-limits), [link-entity limitations](https://learn.microsoft.com/power-apps/developer/data-platform/fetchxml/join-tables#link-entity-limitations) |

## Acceptance

- Every saved view that Dataverse exports passes the FetchXML check

## Related

- [Query library](query-library.md#reading): how a query is read before it is checked
- [Query diagnostic codes](query-diagnostic-codes.md#query-diagnostic-codes): the codes of the findings
- [Validation rules](../checking/validation-rules.md): the check of saved queries in workspace validation
- [Data package checks](data-package-checks.md#data-package-checks): the check of FetchXML filters in data packages
