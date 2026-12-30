# Subcomponents

A [subcomponent](../../platform/glossary.md#subcomponent) is a [component instance](component-instances.md) that belongs
to another, its parent, such as an attribute of an entity. This topic says how a subcomponent is identified, and when a
component type needs subcomponents.

## How it works

### Identity

A [subcomponent](../../platform/glossary.md#solutions-and-metadata) includes its parent in its component instance id.
The attribute `sd_priority` of tickets is `sd_ticket`/`sd_priority`, and an attribute of the same logical name on
contact is another component instance.

### Sub-parts with solution layers of their own

Each solution layer of a component instance of a configured component type holds the whole record, and the top
solution layer wins (T16). Forms and sitemaps merge their component elements across solution layers, but that
[merge](../platform-component-types/form-merging.md) is fixed for their XML elements. A configured component type can't
take part in it, whether its files hold XML or JSON.

A component type whose sub-parts need solution layers of their own is a parent with
[subcomponents](../../platform/glossary.md#subcomponent): the children of a parent-child relationship (T12). Each child
has solution layers of its own, so a solution above carries only the children it changes (T17). T18 gives the limits of
this design. A component element, by contrast, has no solution layers of its own.

## Rules

- <a id="sub-1"></a>SUB-1 DO include the parent component instance in the component instance id of a subcomponent
- <a id="sub-2"></a>SUB-2 DO delete the subcomponents of a component instance with it, such as the attributes of an
  entity

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| T12 | A configured component type can be the child of another. Under a parent-child relationship, a child is exported inside its parent's XML element, needs its parent, shares its security and ownership, and can't be deleted alone. Under a parental relationship, the child stays an independent component instance, exported on its own, with security and ownership of its own, and can be deleted alone. Either way, adding a child to a solution adds its parent as required, and adding the parent adds its children. Each association between two of them is a component instance of an intersect entity, itself a configured component type ([F07](../configured-component-types/exported-files.md#how-dataverse-does-it)) | Observed |
| T16 | Each solution layer of a component instance of a configured component type holds the whole record, and the top solution layer wins. No setting of `solutioncomponentconfiguration` and no extension point merges the parts of one record from several solution layers. The merge of forms and sitemaps by XML element is fixed for those component types | Observed |
| T17 | Each child of a configured component type (T12) has solution layers of its own. A solution above can carry only the children it changes, while the parent is present beneath | Observed |
| T18 | An upper solution layer can't mark a child as removed: a soft delete ([L26](../layering/uninstalling-and-deleting.md#how-dataverse-does-it)), where the configuration of the component type enables it, or an attribute that hides the child stands in. The order of children needs an attribute of its own. The parent record itself is top wins | Observed |

## Acceptance

- A solution above a parent configured component type that changes one child carries only that child. The effective
  metadata holds the other children as the solution beneath has them

## Related

- [Component elements](component-elements.md): the parts of a component instance that a solution can't include alone
- [Component type settings](../configured-component-types/component-type-settings.md): how the author of a
  configured component type makes a part a child
- [Exported files](../configured-component-types/exported-files.md): where the files of children lie
- [Solution layers](../layering/solution-layers.md): the stack of each component instance
- [Form merging](../platform-component-types/form-merging.md): the merge that a configured component type can't take
  part in
