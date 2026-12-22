# From an edit to the screen

Development works like a hot reload: a [saved change](../glossary.md#saved-change) to source files reaches an open
screen without a restart, as the frontend's live preview. This page lists the steps in between, and what a running
development environment does with each kind of change.

## How it works

A [draft](../glossary.md#draft) reaches only the editor. Whether a runtime follows saved changes or only the
[published metadata version](../glossary.md#published-metadata-version) is a setting
([PUB-2](../../design/versions/draft-saved-and-published.md#pub-2)).

### Work in proportion to the change

The hot reload holds only if every step does work in proportion to the change, never to the size of the workload:

| Step | Does only | Rule |
|---|---|---|
| Write the source files | The lines of the component instances that changed | [WB-1](../../design/formats/writing-back.md#wb-1) |
| Build compiled content | The code projects whose sources changed, each with its own watch or build command | [BCP-2](building-code-projects.md#bcp-2) |
| Recompute the effective metadata | What the change touches, as a metadata delta | [MV-2](../../design/versions/metadata-versions.md#mv-2) |
| Regenerate code | The files whose entities or messages changed | [CG-7](../../design/apis-and-tools/code-generation.md#cg-7) |
| Apply it to a local environment | The changed component instances, announced by id | BWF-4 in TALXIS/backend, workspace following |
| Redraw the screen | The changed component instances; the route, the open record and unsaved input stay | [FFM-1](https://github.com/TALXIS/frontend/blob/master/docs/design/data/following-metadata-changes.md#ffm-1) |

### Changes in a running development environment

A runtime under the development setting of [PUB-2](../../design/versions/draft-saved-and-published.md#pub-2) follows
saved changes. Each kind of change has its step, from applying it in place to a restart ([ETS-1](#ets-1)). .NET's Hot
Reload works the same way: it applies a method body in place, and rebuilds after a rude edit.

| Change | What a running development environment does |
|---|---|
| A label, a form | Applies it in place |
| A new attribute | Applies it once the data service has run its [schema plan](../glossary.md#schema-plan) |
| A code component's bundle | Reloads the part that uses it: each instance of the control |
| A plug-in assembly | Swaps the assembly. Executions in flight finish on the old one |
| Another attribute type for `sd_priority` | Restarts, or migrates the records of `sd_ticket` |

Where a step can't apply a change, the runtime takes the next heavier one ([ETS-2](#ets-2)). The backend and the
frontend apply the changes of each component type through an [update handler](../glossary.md#update-handler), as .NET
code does through a `MetadataUpdateHandler` ([ETS-3](#ets-3)). [Hot reload](../glossary.md#hot-reload) belongs to the
development setting only.

## Rules

- <a id="ets-1"></a>ETS-1 DO apply each saved change in a running development environment with the lightest step of
  [the table](#changes-in-a-running-development-environment) that keeps it correct. A restart for every change makes
  each one as slow as a start
- <a id="ets-2"></a>ETS-2 DO fall back to the next heavier step by itself where a lighter one can't apply a change. A
  developer can't tell which change needs which step
- <a id="ets-3"></a>ETS-3 DO let the backend and the frontend each register, for each component type, the update handler
  that its changes run. The code that holds a cache knows what a change invalidates

## Related

- [Following workspace files](following-workspace-files.md): how a saved file is noticed
- [Building code projects](building-code-projects.md#bcp-1): the watchers that rebuild a bundle or a plug-in assembly
- [Change feed](../../design/versions/change-feed.md#the-change-feed): how consumers learn what changed
- [Draft, saved and published](../../design/versions/draft-saved-and-published.md#the-states-of-a-change): the states a
  change passes through
- [Performance](../../design/structure/performance.md): the kernel's budgets for a change
