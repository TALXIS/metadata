# User layers

A [user layer](../../platform/glossary.md#layers) holds the changes that one user or one team makes to forms, views,
navigation or commands for themselves. User layers sit above the [solution layers](../../platform/glossary.md#layers) of
a component instance. They are stored as records, never in a solution.

Everything beneath them is [deployed metadata](../../platform/glossary.md#solutions-and-metadata), the same for
everyone. Dataverse has only personal views, which copy a view (U03).

## Example

In the [support desk](../purpose.md#example), the view "Active tickets" is changed in three places:

| Where | Its change to the view "Active tickets" |
|---|---|
| Solution layers | Columns: title, `sd_priority`, created on |
| User layer of the team "Tier 1 support" | Adds the filter: owned by the team |
| User layer of one support engineer | Removes the column "created on" and puts `sd_priority` first |

A later deployment adds the column "customer" to the view. The support engineer then sees `sd_priority`, title and
customer, for tickets owned by the team. A Dataverse personal view, copied before the deployment, would not show the new
column (U04).

## How it works

### Above the solution layers

User layers go above the unmanaged layer, each owned by one team or one user, in the order of [UL-11](#ul-11). A request
names its resolution context, who asks and in which app module, and gets the user layers that apply
([effective metadata](effective-metadata.md)). A user layer is data: records owned by its user or team, as Dataverse's
personal views are (U01).

### On Dataverse

Dataverse holds no user layers, only personal views, charts and dashboards (U05). The kernel resolves user layers in the
browser there ([UL-8](#ul-8)). Open: where Dataverse stores them. The intended way is configured component types for
user-defined attributes, forms and sitemaps, first in solutions of TALXIS, later known to the kernel by name. Until
then, nothing stores general user layers on Dataverse. Each solution layer of a configured component type holds a whole
record ([subcomponents](../metadata/subcomponents.md#sub-parts-with-solution-layers-of-their-own)).

## Rules

- <a id="ul-1"></a>UL-1 DO hold a user layer as differences against what lies beneath it, as a managed layer of a form
  does ([differences](../platform-component-types/form-differences.md)). A copy misses every later deployment (U04)
- <a id="ul-2"></a>UL-2 DO apply a user layer again after each deployment that changes the component instance beneath,
  and drop each difference whose component element is gone. Report each dropped difference to the user or team that owns
  the user layer
- <a id="ul-6"></a>UL-6 DO let a person keep several variants of a component instance, such as two arrangements of a
  view, and choose the one in use. Removing the user layer of a variant resets it
- <a id="ul-7"></a>UL-7 DO NOT put a user layer or a personal change into a solution
- <a id="ul-8"></a>UL-8 DO resolve user layers in the kernel, which receives them as contributions with the user or team
  that owns each. The kernel also runs in a browser, so the frontend can apply user layers over Dataverse, which knows
  nothing of them
- <a id="ul-9"></a>UL-9 DO NOT assume in a consumer that the effective metadata is the same for everyone. A result
  cached for one person is wrong for another
- <a id="ul-10"></a>UL-10 DO NOT hard-code the scopes of user layers, team and user, in resolution. A new scope, such as
  a business unit, must need no change to resolution
- <a id="ul-11"></a>UL-11 DO stack the person's own user layer above the user layers of their teams, and the teams'
  user layers by the priority set for each team

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| U01 | A personal view is a `userquery` record. A user or a team owns it, and it can be assigned and shared like any record | Documentation: [saved queries](https://learn.microsoft.com/power-apps/developer/data-platform/saved-queries), [userquery](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/userquery) |
| U02 | A personal dashboard is a `userform` record, owned, assigned and shared like a personal view. A dashboard the organization owns is a `systemform`: solution-aware, and it cannot be assigned or shared | Documentation: [analyze data with dashboards](https://learn.microsoft.com/power-apps/developer/model-driven-apps/analyze-data-with-dashboards) |
| U03 | A personal view holds its own FetchXML, and names in `parentqueryid` the view it was created from | Documentation: [userquery](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/userquery) |
| U04 | A change to a view does not reach the personal views created from it | Assumed |
| U05 | A user has no form, sitemap or command bar of their own, only personal views, personal charts and personal dashboards | Assumed |
| U06 | A solution cannot include a personal view or a personal dashboard | Assumed |
| U07 | A personal chart is a `userqueryvisualization` record, owned, assigned and shared like a personal view. A chart the organization owns is a `savedqueryvisualization`, which is solution-aware | Documentation: [visualization ownership](https://learn.microsoft.com/power-apps/developer/model-driven-apps/view-data-with-visualizations-charts#visualization-ownership) |

## Acceptance

- After the deployment of the example, the support engineer sees `sd_priority`, title and customer, for tickets owned by
  the team
- A person's change to a form, a view, navigation or commands is seen by that person only
- Resolving without user layers gives exactly Dataverse's result

## Related

- [What a user layer may change](what-a-user-layer-may-change.md): presentation only, and what deployed metadata
  enforces
- [Effective metadata](effective-metadata.md): resolution contexts, and effective metadata for everyone, a team or one
  user
- [Form differences](../platform-component-types/form-differences.md): how a difference is held and applied
- [Solution layers](solution-layers.md): the stack that user layers sit above
