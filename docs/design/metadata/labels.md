# Labels

A label is text that people see, such as the display name of an attribute, with one text for each language. Every
environment has one base language, chosen when it is created. An import adds, drops and fills in the texts of labels,
and the kernel must do the same to show what an environment would show.

## Example

The display name of `sd_priority` has two texts in the support desk solution, which was exported from an environment
whose base language is English:

| Language | Text |
|---|---|
| English, 1033 | Priority |
| Czech, 1029 | Priorita |

The solution is imported into an environment whose base language is German and that has no Czech. The German display
name is "Priority", taken from the source's base language. The Czech text is dropped, with a warning.

## How it works

### One label, every language

The kernel holds a label as one value: a text for each language code. The texts are matched by language code, never by
position ([form and sitemap differences](../layering/form-and-sitemap-differences.md#how-dataverse-does-it)). The base
language is a fact of the environment, which its [runtime profile](../../platform/glossary.md#solutions-and-metadata)
holds.

### Labels in source files

The SolutionPackager format stores labels in four patterns of XML elements. The format package reads each pattern into
the same label value:

| Pattern | XML elements | Used by |
|---|---|---|
| Pascal case | `<LocalizedNames>/<LocalizedName>` | Entities, solutions, publishers, app modules |
| Lower case | `<labels>/<label>` | Form tabs, sections and cells; options of option sets |
| Lower case | `<displaynames>/<displayname>` | Attributes; display names of option sets |
| Titles | `<Titles>/<Title LCID="" Title="">` | Sitemap areas, groups and subareas |

### Solution layers and import

A label has [solution layers](../../platform/glossary.md#layers) of its own, apart from those of its component instance
(R06). An import changes the texts of a label as Dataverse does (R07, R09, R10). Texts in languages the environment
lacks are dropped. Where the solution has no text in the environment's base language, the text in the source's base
language stands in.

## Rules

- <a id="lb-1"></a>LB-1 DO read every pattern of label XML elements into the one label C# type, with a text for each
  language code. A validation rule or a workspace edit written once then works for display names, tab labels and sitemap
  titles alike
- <a id="lb-2"></a>LB-2 DO resolve the solution layers of each label on their own (R06). Dataverse shows a label's own
  solution layers, and the effective metadata must match what it shows
- <a id="lb-3"></a>LB-3 DO change the texts of labels on import as Dataverse does (R07, R09). Otherwise the effective
  metadata shows texts that Dataverse would not
- <a id="lb-4"></a>LB-4 DO report, as a diagnostic, a label without text in the base language of its solution. Dataverse
  requires a base language text for every label (R10), and the import has none to fill it from (R09)

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| R06 | Each label has solution layers of its own | Documentation: [solution layers, maker guide](https://learn.microsoft.com/power-apps/maker/data-platform/solution-layers#view-the-solution-layers-for-a-component), the Localized Labels tab |
| R07 | An import drops the texts in languages that the target environment does not have, and logs a warning | Documentation: [export and import translations](https://learn.microsoft.com/power-platform/alm/create-solutions-support-multiple-languages#export-and-import-translations) |
| R09 | When a solution has no text in the target environment's base language, an import uses the text in the source's base language | Documentation: [export and import translations](https://learn.microsoft.com/power-platform/alm/create-solutions-support-multiple-languages#export-and-import-translations) |
| R10 | A base language text can't be empty, so an import never removes one | Documentation: [export and import translations](https://learn.microsoft.com/power-platform/alm/create-solutions-support-multiple-languages#export-and-import-translations) |
| R11 | The SolutionPackager format holds labels in the four patterns of XML elements in [labels in source files](#labels-in-source-files) | Observed |

## Acceptance

- An import into an environment whose base language is German shows "Priority" as the German display name and drops the
  Czech text, with a warning
- A tab label, an entity's display name and a sitemap title read into one label C# type and write back unchanged
- A label with no text in its solution's base language is reported with its component instance and position

## Related

- [Component instances](component-instances.md): labels in every language are a C# member of their own
- [Form and sitemap differences](../layering/form-and-sitemap-differences.md): how the texts of a label are matched
- [Solution layers](../layering/solution-layers.md): the stack each label has
- [Formats](../loading-and-saving/formats.md): the files that hold labels
- [Solution operations](../changing/solution-operations.md): the import that changes labels
