# Solution nupkgs

A [solution nupkg](../../platform/glossary.md#code-structure) is a nupkg that carries one solution zip, together with
the solution's identity, its solution version and the solutions it depends on. Solutions travel between repositories
this way. With every dependency available as a solution nupkg, the kernel loads and checks a whole
[workload](../../platform/glossary.md#workloads-and-apps) from the NuGet cache, offline.

## Example

In the [support desk](../purpose.md#example), the entity `sd_ticket` has a lookup to the entity `kb_article` of a
knowledge base. Another team of the organization builds the knowledge base in its own repository. That team publishes
its solution as a solution nupkg. The solution project of the support desk references it, and NuGet restore puts it in
the NuGet cache. Dataverse's own solutions come in the same way, as metadata-only solution nupkgs.

## How it works

### Solution nupkgs and metadata-only solution nupkgs

| Kind | Content | Use |
|---|---|---|
| Solution nupkg | The solution as it is deployed | A dependency to check against, and the solution to install |
| Metadata-only solution nupkg | Only the metadata needed to resolve and check references to the solution, as a .NET reference assembly holds signatures without code | Brings in Dataverse's own solutions, and solutions of other vendors that can't be redistributed. Never installed |

### Where a metadata-only solution nupkg comes from

A metadata-only solution nupkg is made from a solution zip. Where no solution zip can be had, it is made from a
[capture](metadata-sources.md#live-environments-and-captures) of an environment where the solution is installed. A
metadata-only solution nupkg holds only part of its solution, so it records what it covers
([coverage](workspace.md#coverage)).

### Dataverse's own solutions

TALXIS ships Dataverse's own solutions as metadata-only solution nupkgs through NuGet, as Microsoft shipped reference
assemblies for .NET Framework. Each package version holds the exact schema of one Dataverse release. They are never
imported (SN-3), and the kernel hard-codes none of their content ([WS-7](workspace.md#ws-7)).

| Nupkg | Holds |
|---|---|
| Base | The system entities every solution needs, such as `systemuser`, `team`, `businessunit`, `transactioncurrency` and the units of measure (`uom`, `uomschedule`) |
| Apart from the base | Entities of one domain, such as `account` and `contact` |

### Dependencies

A solution nupkg declares the solutions it depends on as dependencies of the nupkg. NuGet restore then resolves the
whole graph, and the build integration hands it to the kernel
([what a workspace depends on](workspace.md#declaring-what-a-workspace-depends-on)).

## Rules

- <a id="sn-1"></a>SN-1 DO declare the dependencies of a solution nupkg in the nupkg. The resolved graph stops at a
  solution nupkg that omits them, and every lookup into the solutions it omits answers unknown
- <a id="sn-2"></a>SN-2 DO record in a metadata-only solution nupkg which component instances it covers. Otherwise a
  lookup cannot tell a component instance the solution lacks from one the nupkg left out
- <a id="sn-3"></a>SN-3 DO NOT install a metadata-only solution nupkg or put it in a PD package. It holds only what
  checking needs, not the solution an environment needs
- <a id="sn-4"></a>SN-4 DO ship Dataverse's own solutions as metadata-only solution nupkgs of TALXIS, with one
  package version for each Dataverse release that holds its exact schema
- <a id="sn-5"></a>SN-5 DO split them into a base nupkg of the system entities every solution needs and nupkgs apart
  from it for domain-specific entities, such as `account` and `contact`. More of Microsoft's metadata, such as another
  of its products, is then one more nupkg with no change to the kernel

## Acceptance

- A workload whose dependencies are all solution nupkgs in the NuGet cache loads and validates with no network

## Related

- [Workspace](workspace.md): how solution nupkgs join a workspace
- [Metadata sources](metadata-sources.md): the NuGet cache and live environments
- [Formats](formats.md): the solution zip that a solution nupkg carries
- [Nupkgs](../structure/nupkgs.md): the nupkgs of the kernel itself
