# User layers

A [user layer](../../platform/glossary.md#layers) holds the changes that one user or one team makes to forms, views,
navigation or commands for themselves. User layers sit above the [solution layers](../../platform/glossary.md#layers) of
a component instance. They are stored as records, never in a solution.

Everything beneath them is [deployed metadata](../../platform/glossary.md#solutions-and-metadata): the same for
everyone, enforced, and changed only through a deployment. Dataverse has no user layers: its personal view is a copy of
a view, not a change to it (U03). The kernel resolves user layers, so a person's arrangement survives each deployment.

## Example

The support desk's view "Active tickets" is changed in three places:

| Where | Its change to the view "Active tickets" |
|---|---|
| Solution layers | Columns: title, `sd_priority`, created on |
| User layer of the team "Tier 1 agents" | Adds the filter: owned by the team |
| User layer of one agent | Removes the column "created on" and puts `sd_priority` first |

A later deployment adds the column "customer" to the view. The agent then sees `sd_priority`, title and customer, for
tickets owned by the team. A Dataverse personal view, copied before the deployment, would not show the new column (U04).

## How it works

### Above the solution layers

User layers go above the unmanaged layer, the top solution layer, each owned by one team or one user. A request names
its resolution context, who asks and in which app module, and gets the user layers that apply
([effective metadata](effective-metadata.md)). Resolving without user layers gives exactly Dataverse's result.

The team user layers stack in the order of a priority set for each team, and the person's own user layer goes on top of
them all. So a person's change wins over a team default.

### What a user layer may change

A user layer changes presentation only. The [data model](../../platform/glossary.md#solutions-and-metadata), security
and behavior stay deployed metadata ([component instances](../metadata/component-instances.md) say which values are
which).

| Applies to | What a user layer may change |
|---|---|
| Form | Its layout |
| View | Its attributes, their order and its filter |
| Sitemap | Navigation |
| Command bar | The arrangement of commands |
| Any of these | Formatting |

Deployed metadata also decides, for each property and component element, whether it is enforced, open to a team or open
to each user. [Managed properties](managed-properties.md) decide the same for solution layers. A user layer's change to
something enforced is ignored and reported.

### Held as differences

A user layer holds differences against what lies beneath it, as a managed layer of a form does
([form and sitemap differences](form-and-sitemap-differences.md)). A deployment that changes the component instance
beneath applies the user layer again. A difference whose component element is gone is dropped and reported to the user
or team that owns the user layer. Removing the user layer restores what lies beneath.

A person may keep several variants of one component instance, such as two arrangements of a view, and choose the one in
use. Removing a variant's user layer resets it.

### Stored as records, resolved by the kernel

A user layer is data: records owned by its user or team, as Dataverse's personal views are (U01). The kernel receives
user layers as contributions, each with the user or team that owns it, and resolves them. Its resolution also runs in a
browser, behind the frontend's metadata provider. The frontend can therefore apply user layers over Dataverse, which
knows nothing of them.

## Rules

- <a id="ul-1"></a>UL-1 DO hold a user layer as differences against what lies beneath it. A copy, like Dataverse's
  personal view, misses every later deployment, and only a difference can be removed to restore what lies beneath
- <a id="ul-2"></a>UL-2 DO apply a user layer again after each deployment that changes the component instance beneath,
  dropping and reporting each difference whose component element is gone. Otherwise the person silently loses the
  arrangement or keeps a broken one
- <a id="ul-3"></a>UL-3 DO let deployed metadata mark each property and component element as enforced, open to a team or
  open to each user. Managed properties do the same for solution layers. Without them, a user layer could change what
  the workload's developers must control
- <a id="ul-4"></a>UL-4 DO ignore and report a difference in a user layer that touches an enforced property or
  component element. Applying it breaks what deployed metadata enforces, and without the report the person cannot tell
  why the change had no effect
- <a id="ul-5"></a>UL-5 DO put only presentation in a user layer: form layout, view attributes with their order and
  filter, navigation, command arrangement and formatting. Personal data models, security or behavior would make business
  rules and permissions differ from person to person
- <a id="ul-6"></a>UL-6 DO let a person keep several variants of a component instance, choose the one in use, and reset
  by removing the user layer. The person can then try an arrangement without losing the one that works
- <a id="ul-7"></a>UL-7 DO NOT put a user layer or a personal change into a solution. A deployment would give one
  person's arrangement to everyone
- <a id="ul-8"></a>UL-8 DO resolve user layers in the kernel, which receives them as contributions with the user or team
  that owns each. The kernel's resolution also runs in a browser, so the frontend can apply user layers over Dataverse,
  which knows nothing of them
- <a id="ul-9"></a>UL-9 DO NOT assume in a consumer that the effective metadata is the same for everyone. Two people in
  one app module can see different forms and views, so a result cached for one is wrong for the other
- <a id="ul-10"></a>UL-10 DO NOT hard-code the scopes of user layers, team and user, in resolution. A new scope, such as
  a business unit, would then change the code of resolution
- <a id="ul-11"></a>UL-11 DO stack the person's own user layer above the user layers of their teams, and the teams'
  user layers by the priority set for each team. A person's change then wins over a team default, and two teams'
  defaults combine in an order that anyone can predict

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| U01 | A personal view is a `userquery` record. A user or a team owns it, and it can be assigned and shared like any record | Documentation: [saved queries](https://learn.microsoft.com/power-apps/developer/data-platform/saved-queries), [userquery](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/userquery) |
| U02 | A personal dashboard is a `userform` record, owned, assigned and shared like a personal view. A dashboard the organization owns is a `systemform`: solution-aware, and it cannot be assigned or shared | Documentation: [analyze data with dashboards](https://learn.microsoft.com/power-apps/developer/model-driven-apps/analyze-data-with-dashboards) |
| U03 | A personal view holds its own FetchXML, and names in `parentqueryid` the view it was created from | Documentation: [userquery](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/userquery) |
| U04 | A change to a view does not reach the personal views created from it | Assumed |
| U05 | A user has no form, sitemap or command bar of their own, only personal views and personal dashboards | Assumed |
| U06 | A solution cannot include a personal view or a personal dashboard | Assumed |

## Acceptance

- A person's change to a form, a view, navigation or commands is seen by that person only
- When a person and one of their teams change the same form, the person's change wins; two teams' changes combine in the
  order of the teams' priorities
- A property or a component element that deployed metadata enforces cannot be changed by a user layer, and the attempt
  is reported
- A deployment that changes the component instance beneath keeps the personal change where it still applies, and reports
  each difference it drops
- Removing the user layer restores what lies beneath
- Resolving without user layers gives exactly Dataverse's result
- Adding a scope, such as a business unit, changes no code of resolution

## Related

- [Effective metadata](effective-metadata.md): resolution contexts, and effective metadata for everyone, a team or one
  user
- [Managed properties](managed-properties.md): what a managed solution allows the solution layers above it to change
- [Form and sitemap differences](form-and-sitemap-differences.md): how a difference is held and applied
- [Component instances](../metadata/component-instances.md): which values are behavior and which are presentation
- [Solution layers](solution-layers.md): the stack that user layers sit above
