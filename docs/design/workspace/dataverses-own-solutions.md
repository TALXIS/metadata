# Dataverse's own solutions

Dataverse's own solutions hold the system entities that every solution needs, such as `systemuser`, and entities of one
domain, such as `account`. They reach a [workspace](workspace.md) as
[metadata-only solution nupkgs](solution-nupkgs.md), so the kernel checks references into them offline.

## How it works

TALXIS ships Dataverse's own solutions as metadata-only solution nupkgs through NuGet ([DSN-1](#dsn-1)), as Microsoft
shipped reference assemblies for .NET Framework. Each package version holds the exact schema of one Dataverse release.
They are never imported ([SN-3](solution-nupkgs.md#sn-3)), and the kernel hard-codes none of their content
([WSD-4](workspace-dependencies.md#wsd-4)).

| Nupkg | Holds |
|---|---|
| Base | The system entities every solution needs, such as `systemuser`, `team`, `businessunit`, `transactioncurrency` and the units of measure (`uom`, `uomschedule`) |
| Apart from the base | Entities of one domain, such as `account` and `contact` |

## Rules

- <a id="dsn-1"></a>DSN-1 DO ship Dataverse's own solutions as metadata-only solution nupkgs of TALXIS, one
  package version for each Dataverse release, with its exact schema
- <a id="dsn-2"></a>DSN-2 DO keep the system entities every solution needs in a base nupkg, and domain-specific
  entities, such as `account` and `contact`, in nupkgs of their own. More of Microsoft's metadata, such as another of
  its products, is then one more nupkg with no change to the kernel

## Related

- [Solution nupkgs](solution-nupkgs.md): what a solution nupkg and a metadata-only solution nupkg hold
- [Workspace dependencies](workspace-dependencies.md#declaring-what-a-workspace-depends-on): how a solution project
  declares what it depends on
- [What a workspace can answer](what-a-workspace-can-answer.md): what a lookup answers where a nupkg holds only part of
  a solution
- [Performance](../structure/performance.md): the size of Dataverse's own solutions
