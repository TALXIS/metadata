# Labels

A label is text that people see, such as the display name of an attribute, with one text for each language. Every
environment has one base language, chosen when it is created. An import adds, drops and fills in the texts of labels.

## Example

In the [support desk](../purpose.md#example), the display name of `sd_priority` has two texts. The solution was exported
from an environment whose base language is English:

| Language | Text |
|---|---|
| English, 1033 | Priority |
| Czech, 1029 | Priorita |

The solution is imported into an environment whose base language is German and that has no Czech. The German display
name is "Priority", taken from the source's base language. The Czech text is dropped, with a warning.

## How it works

### One label, every language

The kernel holds a label as one value: a text for each language code. The texts are matched by language code
([form and sitemap differences](../layering/form-and-sitemap-differences.md#how-dataverse-does-it)). The base language
is a fact of the environment, which its [runtime profile](../../platform/glossary.md#solutions-and-metadata) holds.

### Labels in source files

The SolutionPackager format stores labels in five patterns of XML elements. The format package reads each pattern into
the same label value:

| Pattern | XML elements | Used by |
|---|---|---|
| Pascal case | `<LocalizedNames>/<LocalizedName>` | Entities, solutions, publishers, app modules |
| Lower case | `<labels>/<label>` | Form tabs, sections and cells; options of option sets |
| Lower case | `<displaynames>/<displayname>` | Attributes; display names of option sets |
| Titles | `<Titles>/<Title LCID="" Title="">` | Sitemap areas, groups and subareas |
| One child for each language | A `<label>` child of the attribute's XML element for each language | Attributes of configured component types |

### Solution layers and import

A label has [solution layers](../../platform/glossary.md#layers) of its own, apart from those of its component instance
(R06). An import changes the texts of a label as Dataverse does ([PR-1](../principles.md#pr-1)): R07, R09 and R10.

## Rules

- <a id="lb-1"></a>LB-1 DO read every pattern of label XML elements into the one label C# type, with a text for each
  language code
- <a id="lb-2"></a>LB-2 DO resolve the solution layers of each label on their own (R06)
- <a id="lb-3"></a>LB-3 DO change the texts of labels on import as Dataverse does (R07, R09)
- <a id="lb-4"></a>LB-4 DO report, as a diagnostic, a label without text in the base language of its solution (R10). An
  import would have no text to fill the target's base language from (R09)

## How Dataverse does it

| Id | Behavior | [Evidence](../principles.md#evidence) |
|---|---|---|
| R06 | Each label has solution layers of its own | Documentation: [solution layers, maker guide](https://learn.microsoft.com/power-apps/maker/data-platform/solution-layers#view-the-solution-layers-for-a-component), the Localized Labels tab |
| R07 | An import drops the texts in languages that the target environment does not have, and logs a warning | Documentation: [export and import translations](https://learn.microsoft.com/power-platform/alm/create-solutions-support-multiple-languages#export-and-import-translations) |
| R09 | When a solution has no text in the target environment's base language, an import uses the text in the source's base language | Documentation: [export and import translations](https://learn.microsoft.com/power-platform/alm/create-solutions-support-multiple-languages#export-and-import-translations) |
| R10 | A base language text can't be empty, so an import never removes one | Documentation: [export and import translations](https://learn.microsoft.com/power-platform/alm/create-solutions-support-multiple-languages#export-and-import-translations) |
| R11 | The SolutionPackager format holds labels in the five patterns of XML elements in [labels in source files](#labels-in-source-files), the pattern of configured component types included | Observed |

## Acceptance

- Imported where the base language is German, the display name of `sd_priority` is "Priority", and the Czech text is
  dropped with a warning
- A tab label, an entity's display name, a sitemap title and a label of a configured component type read into one label
  C# type. Each writes back unchanged

## Related

- [Component instances](component-instances.md): labels in every language are a C# member of their own
- [Form and sitemap differences](../layering/form-and-sitemap-differences.md): how the texts of a label are matched
- [Solution layers](../layering/solution-layers.md): the stack each label has
- [Formats](../loading-and-saving/formats.md): the files that hold labels
- [Solution operations](../changing/solution-operations.md): the import that changes labels
- [Metadata API](../serving/metadata-api.md): which texts of a label a caller gets
