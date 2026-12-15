# Solution nupkgs

A [solution nupkg](../../platform/glossary.md#code-structure) is a nupkg that carries one solution zip, together with
the solution's identity, its solution version and the solutions it depends on. Solutions travel between repositories
this way. With every dependency available as a solution nupkg, the kernel loads and checks a whole
[workload](../../platform/glossary.md#workloads-and-apps) from the NuGet cache, offline.

## Example

A team builds a support desk. The entity `sd_ticket` has a lookup to the entity `kb_article` of a knowledge base, which
another team of the organization builds in its own repository. That team publishes its solution as a full solution
nupkg. The solution project of the support desk references it, and NuGet restore puts it in the NuGet cache. Dataverse's
own solutions come in the same way, as reference solution nupkgs.

## How it works

### Full and reference solution nupkgs

| Kind | Content | Use |
|---|---|---|
| Full solution nupkg | The solution as it is deployed | A dependency to check against, and the solution to install |
| Reference solution nupkg | Only the metadata needed to resolve and check references to the solution, as a .NET reference assembly holds signatures without code | Brings in Dataverse's own solutions, and solutions of other vendors that can't be redistributed. Never installed |

### Where a reference solution nupkg comes from

A reference solution nupkg is made from a solution zip. Where no solution zip can be had, it is made from a
[capture](metadata-sources.md#live-environments-and-captures) of an environment where the solution is installed. A
reference solution nupkg holds only part of its solution, so it records what it covers
([coverage](workspace.md#coverage)).

### Dependencies

A solution nupkg declares the solutions it depends on as dependencies of the nupkg. NuGet restore then resolves the
whole graph, and the build integration hands it to the kernel
([declaring dependencies](workspace.md#declaring-dependencies)).

## Rules

- <a id="sn-1"></a>SN-1 DO declare the dependencies of a solution nupkg in the nupkg. The resolved graph stops at a
  solution nupkg that omits them, and every lookup into the solutions it omits answers unknown
- <a id="sn-2"></a>SN-2 DO record in a reference solution nupkg which component instances it covers. Otherwise a lookup
  cannot tell a component instance the solution lacks from one the nupkg left out
- <a id="sn-3"></a>SN-3 DO NOT install a reference solution nupkg or put it in a PD package. It holds only what checking
  needs, not the solution an environment needs

## Acceptance

- A workload whose dependencies are all solution nupkgs in the NuGet cache loads and validates with no network
- A lookup into a part of a solution that its reference solution nupkg leaves out answers unknown

## Related

- [Workspace](workspace.md): how solution nupkgs join a workspace
- [Metadata sources](metadata-sources.md): the NuGet cache and live environments
- [Formats](formats.md): the solution zip that a solution nupkg carries
- [Nupkgs](../structure/nupkgs.md): the nupkgs of the kernel itself
