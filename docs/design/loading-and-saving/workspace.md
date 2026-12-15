# Workspace

A [workspace](../../platform/glossary.md#solutions-and-metadata) is the source of a
[workload](../../platform/glossary.md#workloads-and-apps): the solutions a repository builds, loaded together with every
solution they depend on. A solution means little alone. Its forms show attributes of other solutions' entities, and its
views filter on system attributes. The kernel reads, checks and changes the whole workspace together, without an
environment.

## Example

A team builds a support desk in one repository with two solution projects. Its workspace holds these solutions:

| Solution | Kind | Comes in through |
|---|---|---|
| Support desk data: the entity `sd_ticket` and its attribute `sd_priority` | Solution being built | Its solution project |
| Support desk UI: the main form of tickets and the app module "Support desk" | Solution being built | Its solution project, which references the project of the data solution |
| A knowledge base that another team of the organization builds | Reference solution | A solution nupkg |
| Dataverse's own solutions, with `account` and `contact` | Reference solution | Reference solution nupkgs |

The main form of tickets shows `sd_priority` and a lookup to `account`. Both resolve in the workspace, offline.

## How it works

### Solutions in a workspace

| Kind | Meaning |
|---|---|
| Solution being built | A solution project in the repository, a project whose build makes one solution zip. It can be changed |
| Reference solution | Any other solution that a solution being built depends on: Dataverse's own, another vendor's, or one the same organization builds elsewhere. It is read-only, and the workspace never deploys it |

Reference solutions lie in the solution layers below the solutions that depend on them
([solution layers](../layering/solution-layers.md#how-it-works)).

### Declaring dependencies

A solution project declares its direct dependencies the way any project does. It references a project in the same
repository, or a [solution nupkg](solution-nupkgs.md). It does not list what its dependencies depend on.

NuGet restore in the build resolves the nupkgs. The build integration, the part of the build SDK that knows how
references resolve, reads the resolved graph. It hands the kernel the package version of each nupkg and its place in the
NuGet cache.

A [PD package](../../platform/glossary.md#code-structure) is another entry point. It names the solutions it installs,
and their order ([SL-3](../layering/solution-layers.md#sl-3)).

### Coverage

A lookup in a workspace answers found, not found or unknown. Unknown means that the loaded metadata does not cover the
question. A dependency may lie outside the workspace, or a reference solution nupkg or a
[capture](metadata-sources.md#live-environments-and-captures) may hold only part of a solution. Each loaded solution
records what it covers.

## Rules

- <a id="ws-1"></a>WS-1 DO bring every solution that a solution being built depends on into the workspace, through a
  project reference or a reference to a solution nupkg. A reference into a solution that was not loaded cannot be
  checked
- <a id="ws-2"></a>WS-2 DO load the transitive closure of the solutions being built, each dependency once however many
  paths lead to it, and nothing else. A second copy would stack twice, and an extra solution changes the effective
  metadata
- <a id="ws-3"></a>WS-3 DO NOT evaluate project files or call a NuGet feed in the kernel. NuGet restore already resolves
  each package version, and a second resolver would disagree with it
- <a id="ws-4"></a>WS-4 DO accept a PD package as an entry point, and load the solutions it names. A deployment installs
  exactly those, so the workspace checks what an environment will hold
- <a id="ws-5"></a>WS-5 DO answer "not found" only when the workspace covers the question, and "unknown" otherwise. A
  report that something does not exist, when its solution was simply not loaded, sends a person after a false error
- <a id="ws-6"></a>WS-6 DO NOT certify a workload as sound when one of its checks got the answer unknown. A check that
  passed on partial metadata can still fail at import
- <a id="ws-7"></a>WS-7 DO NOT hard-code a list of system entities or attributes, and load Dataverse's own solutions as
  reference solutions instead. They change with each release and with the solutions installed in an environment

## Acceptance

- Loading one solution loads its transitive dependencies, once each, from projects and from the NuGet cache
- A solution that extends a system entity and an entity of another vendor's solution nupkg loads and validates offline,
  with every reference resolved
- A lookup into a solution that the workspace lacks answers unknown, and no check reports it as not found
- A PD package loads as a workspace of the solutions it names

## Related

- [Metadata sources](metadata-sources.md): where each solution is loaded from
- [Solution nupkgs](solution-nupkgs.md): full and reference solution nupkgs
- [Solution layers](../layering/solution-layers.md): the order in which the solutions of a workspace stack
- [Dependencies](../layering/dependencies.md): references between component instances and between solutions
- [Workspace edits](../changing/workspace-edits.md): changes to the solutions being built
- [Command line and build](../serving/command-line-and-build.md): the build integration
