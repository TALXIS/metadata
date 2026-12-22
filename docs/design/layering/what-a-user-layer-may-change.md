# What a user layer may change

A [user layer](../../platform/glossary.md#layers) may change how something is presented, never how it behaves.
[Deployed metadata](../../platform/glossary.md#solutions-and-metadata) can allow less.

## How it works

[Behavior and presentation](../metadata/behavior-and-presentation.md#behavior-and-presentation) says which values are
presentation. A user layer may change these:

| Applies to | What a user layer may change |
|---|---|
| Form | Its layout |
| View | Its attributes, their order, their widths and its filter |
| Entity, in an app module | The view selected for it |
| Sitemap | Navigation |
| Command bar | The arrangement of commands |
| Composite definition held as a component instance | What its composite's JSON schema marks as presentation |
| Any of these | Formatting |

## Rules

- <a id="ulc-1"></a>ULC-1 DO let deployed metadata mark each property and component element as enforced, open to a team
  or open to each user. [Managed properties](managed-properties.md) do the same for solution layers
- <a id="ulc-2"></a>ULC-2 DO ignore and report a difference in a user layer that touches an enforced property or
  component element
- <a id="ulc-3"></a>ULC-3 DO put only what [the table](#how-it-works) lists into a user layer. Business rules and
  permissions must be the same for everyone

## Related

- [User layers](user-layers.md): how user layers are held, stacked and resolved
- [Managed properties](managed-properties.md): what a managed solution allows the solution layers above it to change
- [Behavior and presentation](../metadata/behavior-and-presentation.md#behavior-and-presentation): which values are
  which
