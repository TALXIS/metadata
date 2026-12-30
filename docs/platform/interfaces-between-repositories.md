# Interfaces between repositories

Other programs meet the kernel at its seams. This page lists the seams, and the concepts that more than one repository
holds a part of.

## Seams

The kernel meets every other program at a [seam](glossary.md#seam):

| Seam | What crosses it | Used by |
|---|---|---|
| Library API | Load, query, change, validate and write metadata | The command line, the build SDK, the backend |
| [Language features](../design/apis-and-tools/language-server.md) | The same, driven by documents open in an editor | The language server, in the command line |
| [Metadata API](../design/apis-and-tools/metadata-api.md) | Dataverse's Web API shapes for metadata: `EntityDefinitions`, `RelationshipDefinitions`, `GlobalOptionSetDefinitions` | The backend serves it. The frontend reads it, and on Dataverse answers it with the kernel in a web worker ([UL-8](../design/layering/user-layers.md#ul-8)) |
| Component instance records | Records of `systemform`, `savedquery`, `appmodule`, `sitemap` and similar entities, projected from the effective metadata | The backend's data API. A front end that reads other shapes gets an adapter outside the kernel |
| [Solution messages](../design/apis-and-tools/solution-messages.md) | Import, upgrade, uninstall and export, with their parameters, results and refusals | The backend |
| [Workload contract](../design/apis-and-tools/workload-contract.md) | What a caller can do in a workload: entities and attributes with their requirements, named queries, commands and business rules | The backend enforces it for every channel. The frontend and the agent server present it, and may evaluate a business rule early |
| [Change feed](../design/versions/change-feed.md) | The saved changes between two metadata versions, and each publish | The backend changes its database from it. A program that caches metadata, such as the frontend, refreshes from it |
| [Format packages](../design/formats/format-packages.md) and [metadata sources](../design/workspace/metadata-sources.md) | The C# types that a new format or metadata source implements | [Extensions](../design/structure/extensions.md) |
| External references | The identities of component instances, as documents outside a solution name them | Tests, scripts, plug-in code and descriptions of the business |

The backend tells each connected caller, such as the frontend, a new metadata version with the ids of the changed
component instances, as the change feed names them. Open: the protocol and the payload of these change notifications.

## Concepts that cross repositories

| Concept | Kernel | Build SDK | Command line | Backend | Frontend |
|---|---|---|---|---|---|
| Local environment | Loads the workspace and builds each [metadata version](../design/versions/metadata-versions.md) | | Builds and runs the [local process](https://github.com/TALXIS/cli/blob/master/docs/design/local-stack/running-the-local-stack.md) | Applies the metadata versions, in nupkgs that the local process loads | Supplies the local host: [hosts](https://github.com/TALXIS/frontend/blob/master/docs/design/hosts/hosts.md) |
| User layers | Resolves them: [user layers](../design/layering/user-layers.md) | | | Stores and serves them | Lets a person change, switch and reset them: [user layers](https://github.com/TALXIS/frontend/blob/master/docs/design/rendering/user-layers.md) |
| Configured component types | Reads and checks them: [configured component types](../design/configured-component-types/configured-component-types.md) | | | None | Ships the configured component types for composite definitions that only deployments change: [composite definition carriers](https://github.com/TALXIS/frontend/blob/master/docs/design/rendering/where-composite-definitions-are-stored.md) |
| Query model | Defines it: [query library](../design/libraries/query-library.md) | | | Plans queries in it | Has its own: [data providers](https://github.com/TALXIS/frontend/blob/master/docs/design/data/data-providers.md) |
| Code apps | Generates their TypeScript types: [code generation](../design/apis-and-tools/code-generation.md) | | | Serves their data | Hosts them: [hosts](https://github.com/TALXIS/frontend/blob/master/docs/design/hosts/hosts.md) |
| Build steps | Holds each one: [build steps](../design/apis-and-tools/build-steps.md) | Calls them in a build: [what a build hands the kernel](https://github.com/TALXIS/sdk/blob/master/docs/design/what-a-build-hands-the-kernel.md) | Runs them on every workspace it loads: [loading a workspace](https://github.com/TALXIS/cli/blob/master/docs/design/loading-a-workspace.md) | | |
| Code projects | Holds their output: [compiled content](../design/versions/compiled-content.md) | Names the command and the output folder of each: [building code projects](https://github.com/TALXIS/sdk/blob/master/docs/design/building-code-projects.md) | Runs their watchers: [watching code projects](https://github.com/TALXIS/cli/blob/master/docs/design/local-stack/watching-code-projects.md) | Swaps a rebuilt plug-in assembly | Loads a rebuilt bundle: [reloading a changed control](https://github.com/TALXIS/frontend/blob/master/docs/design/hosts/reloading-a-changed-control.md) |

## Related

- [TALXIS repositories](repositories.md): the repositories and what each owns
- [Principles](../design/principles.md#the-kernel-owns-what-solutions-mean): what belongs on the kernel's side of a seam
- [Working across repositories](../contributing/working-across-repositories.md): the order in which a change that spans
  repositories merges
