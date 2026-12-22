# Form differences in a workspace

Dataverse computes the [difference](form-differences.md) of a form when it exports the solution, against the
[solution layers](../../platform/glossary.md#layers) beneath, and applies it when it imports the solution. A form with
no managed layer beneath is exported whole. This topic covers when the kernel computes a difference in a
[workspace](../../platform/glossary.md#workspace), and what it writes to the source files. A rule that names a
[sitemap](sitemap-differences.md) holds for one too.

## How it works

### When a difference is computed or read

| Step | Effect |
|---|---|
| Exporting a form, as managed or as unmanaged | Writes the difference between the form in effect and the form the managed layers beneath merge to ([M19](form-merging.md#how-dataverse-does-it), M21, M22, M38), in the shape of [M41 to M43](form-differences.md#how-dataverse-does-it). With no managed layer beneath, writes the whole form (M36) |
| Reading an unmanaged solution | Gives the contribution that [FDW-1](#fdw-1) computes |
| Reading source files | Takes a form, a sitemap or an app module from its `_managed` file where one exists, which holds the whole component instance or its difference ([managed and unmanaged builds](../formats/managed-and-unmanaged-builds.md#managed-and-unmanaged-builds)) |

### Solutions being built

A [solution being built](../../platform/glossary.md#solution-being-built) holds a difference where a form or a sitemap
has a managed layer beneath in its
[as-developed projection](../layering/as-developed-and-as-installed.md#as-developed-and-as-installed). A solution
beneath it, another solution being built included, created or changed the form
([the target solution](../changing/target-solution.md#how-it-works)). In the [support desk](../purpose.md#example),
`SupportDeskData` creates the main form of tickets empty, and `SupportDeskUI` holds the difference that adds its tabs
(M39). The difference stays one in the source files and in the managed solution zip that the build packs. An environment
then merges it on import over the same managed layers that the workspace merges it over.

## Rules

- <a id="fdw-1"></a>FDW-1 DO compute the contribution of an unmanaged solution as the difference from what lies beneath,
  where its source files hold a whole form or sitemap. Only the difference says what the solution changes
- <a id="fdw-2"></a>FDW-2 DO make computing and applying exact inverses: applying the computed difference to the form
  beneath gives back the form it was computed from
- <a id="fdw-3"></a>FDW-3 DO compute the difference of a solution being built against the form or sitemap that the
  managed layers beneath merge to in the as-developed projection (M21), with the ordinals and marks of
  [M09 to M11](form-differences.md#how-dataverse-does-it), [M12 and M13](form-merging.md#how-dataverse-does-it), and
  [M14 and M15](form-differences.md#how-dataverse-does-it)
- <a id="fdw-4"></a>FDW-4 DO write a difference that the source files hold back as a difference, never as the whole form
  or sitemap. A managed import of the whole form can't remove what lies beneath (M34)
- <a id="fdw-5"></a>FDW-5 DO report a difference whose form or sitemap no solution layer beneath holds. Its import fails
  (M31)
- <a id="fdw-6"></a>FDW-6 DO delete the file of a form whose difference becomes empty. The next export leaves the form
  out (M38)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| M21 | The difference of a managed layer is taken against the form that the managed layers beneath it merge to | Documentation: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#full-and-differential-form-xml), [FAQ on `solutionaction`](https://learn.microsoft.com/power-apps/maker/model-driven-apps/model-app-faq) |
| M22 | An exported difference holds only what changed. A node added and removed again in the same unmanaged layer is not in it | Documentation: [how managed solutions are merged](https://learn.microsoft.com/power-platform/alm/how-managed-solutions-merged#merge-form-customizations), [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#customizing-an-existing-managed-form-and-maintaining-it-using-multiple-managed-solutions) |
| M31 | Importing a difference for a form that the environment does not have fails: "full formXml is expected to create a form" | Documentation: [troubleshooting](https://learn.microsoft.com/troubleshoot/power-platform/dataverse/working-with-solutions/full-formxml-expected-to-create-form-error) |
| M34 | A managed solution that carries a whole form for a form another solution created can't remove anything from that form | Documentation: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#unhealthy-example-for-this-scenario) |
| M36 | A form with no managed layer beneath, such as one created in the environment that exports it, is exported whole, as managed and as unmanaged. Every solution exported from that environment holds it whole | Documentation: [form ALM](https://learn.microsoft.com/power-platform/alm/form-alm#full-formxml) |
| M38 | An export writes only the forms and sitemaps that have an unmanaged layer. It leaves out a form whose difference is empty, unless its activation state changed; that form carries an empty `form` XML element. The managed and the unmanaged export of a form with a managed layer beneath hold the same marks and ordinals, and differ in labels ([M42](form-differences.md#how-dataverse-does-it), [M43](form-differences.md#how-dataverse-does-it)) | Observed; labels: recording of 9.2.26112, 2026-12 |
| M39 | Only the solution that creates a form, with its patches and upgrades, should hold the whole form. Every other solution that changes the form should hold a difference | Documentation: [form ALM recommendations](https://learn.microsoft.com/power-platform/alm/form-alm-recommendations) |

## Acceptance

- Computing the difference between the two forms of a fixture recorded from an environment gives the recorded difference

## Related

- [Form merging](form-merging.md): what applying a difference does to the form in effect
- [Sitemap differences](sitemap-differences.md): what an export of a sitemap holds
- [The target solution](../changing/target-solution.md): when a workspace edit writes a difference
- [As developed and as installed](../layering/as-developed-and-as-installed.md#as-developed-and-as-installed): what lies
  beneath a solution being built
- [Managed and unmanaged builds](../formats/managed-and-unmanaged-builds.md#managed-and-unmanaged-builds): the
  `_managed` files of a form
