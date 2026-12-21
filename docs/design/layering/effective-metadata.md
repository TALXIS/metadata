# Effective metadata

[Effective metadata](../../platform/glossary.md#solutions-and-metadata) is what the solutions of a workspace or an
environment amount to once the [stack](solution-layers.md#the-stack) of every component instance is resolved. An
environment with these solutions would report the same. Every consumer reads it, so no consumer needs to know about
solution layers.

## Example

In the [support desk](../purpose.md#example), `SupportDesk` brings the main form of tickets and the
[escalation plan](../metadata/configured-component-types.md#example). The plan is a component instance of a
[configured component type](../../platform/glossary.md#configured-component-type). `SupportDeskSla` adds the section
"SLA" to the form and makes the plan escalate after 4 hours. An unmanaged change in a development environment renames
the tab "General" to "Overview".

| Question | The kernel's answer |
|---|---|
| What is the main form of tickets? | One form: tab "Overview" with the sections "Details" and "SLA" |
| What is the escalation plan? | The record in the managed layer of `SupportDeskSla`, whole: escalate after 4 hours |
| Where does the section "SLA" come from? | From `SupportDeskSla`. No solution layer beneath it has that section |
| What does a support agent see in the app module "Support desk"? | The same form with the agent's own user layer applied, such as the section "SLA" collapsed |

## How it works

### Resolving the stacks

The kernel resolves the stack of every component instance by the layer merge behavior of its component type
([merging](merging.md)). It leaves out a component instance whose solution layer in effect marks it deleted
([SL-8](solution-layers.md#sl-8)). It assembles a component instance from its own stack and those of its subcomponents
([SL-1](solution-layers.md#sl-1)).

### One result for every consumer

[Metadata sources](../../platform/glossary.md#solutions-and-metadata) feed the kernel, and
[consumers](../../platform/glossary.md#code-structure) read its effective metadata. Validation rules, the language
server, code generation and the backend all read the same result. The frontend reads it through its
[metadata provider](../../platform/glossary.md#user-interface), which may run the kernel in a browser.

Beside the effective metadata, the kernel keeps what each solution contributes. A change goes into one solution's
contributions: through a workspace edit, a solution operation, or a direct change to a development environment's
unmanaged layer. The kernel writes it back to the files of that solution
([writing back](../loading-and-saving/writing-back.md)), and builds a new [metadata version](metadata-versions.md).

### Resolution contexts

[Deployed metadata](../../platform/glossary.md#solutions-and-metadata) is the effective metadata without user layers,
the same for everyone. A request names its resolution context: who is asking, and in which app module. A form assigned
to other security roles is one thing that a resolution context hides (E02).

### Published and unpublished

An environment holds published metadata and, in its unmanaged layer, changes that wait to be published
([L21](solution-layers.md#how-dataverse-does-it)). Publishable component types are some
[platform component types](../../platform/glossary.md#platform-component-type), such as forms and views, and
configured component types whose entity says so
([O10 and O21](../changing/solution-operations.md#how-dataverse-does-it)). Dataverse's metadata API answers with the
published state unless the caller asks for the unpublished changes (E01).

### Changes in a running development environment

A runtime under the development setting of [MV-19](metadata-versions.md#mv-19) follows saved changes. Each kind of
change has its step, from applying it in place to a restart ([EM-7](#em-7)). .NET's Hot Reload works the same way: it
applies a method body in place, and rebuilds after a rude edit.

| Change | What a running development environment does |
|---|---|
| A label, a form | Applies it in place |
| A new attribute | Applies it once the data service has run its [schema plan](../../platform/glossary.md#schema-plan) |
| A code component's bundle | Reloads the part that uses it: each instance of the control |
| A plug-in assembly | Swaps the assembly. Executions in flight finish on the old one |
| Another attribute type for `sd_priority` | Restarts, or migrates the records of `sd_ticket` |

Where a step can't apply a change, the runtime takes the next heavier one ([EM-8](#em-8)). The backend and the frontend
apply the changes of each component type through an [update handler](../../platform/glossary.md#update-handler), as .NET
code does through a `MetadataUpdateHandler` ([EM-9](#em-9)). [Hot reload](../../platform/glossary.md#hot-reload) belongs
to the development setting only.

## Rules

- <a id="em-1"></a>EM-1 DO read the effective metadata in a consumer ([PR-11](../principles.md#pr-11)), and extend the
  kernel where it lacks a resolution
- <a id="em-2"></a>EM-2 DO compute effective metadata for a resolution context: the deployed metadata, plus the
  user layers that apply, minus what the caller may not see
- <a id="em-3"></a>EM-3 DO compute the deployed metadata once, and add only the differences of each resolution context.
  Resolving every stack for each caller makes each request as slow as loading the workspace
- <a id="em-4"></a>EM-4 DO NOT let a consumer change the effective metadata. A change to the result belongs to no
  solution, so no deployment carries it
- <a id="em-5"></a>EM-5 DO let every value name the solution layer it comes from and the solution layers beneath it. A
  person can then tell why a change has no effect
- <a id="em-6"></a>EM-6 DO keep the published and the unpublished state of a component instance apart where a metadata
  source holds both. Answer the published state by default, and the unpublished state to a caller that asks for it, as
  `RetrieveAsIfPublished` does (E01)
- <a id="em-7"></a>EM-7 DO apply each saved change in a running development environment with the lightest step of
  [the table](#changes-in-a-running-development-environment) that keeps it correct. A restart for every change makes
  each one as slow as a start
- <a id="em-8"></a>EM-8 DO fall back to the next heavier step by itself where a lighter one can't apply a change. A
  developer can't tell which change needs which step
- <a id="em-9"></a>EM-9 DO let the backend and the frontend each register, for each component type, the update handler
  that its changes run. The code that holds a cache knows what a change invalidates

## How Dataverse does it

| Id | Behavior | [Evidence](../principles.md#evidence) |
|---|---|---|
| E01 | The metadata API returns published metadata. With `RetrieveAsIfPublished`, it includes unpublished changes as they would look once published | Documentation: [retrieve published metadata](https://learn.microsoft.com/power-apps/developer/data-platform/best-practices/work-with-metadata/retrieve-published-metadata) |
| E02 | A main form can be assigned to security roles. A user whose security roles have no main form of an entity gets its fallback form | Documentation: [control access to forms](https://learn.microsoft.com/power-apps/maker/model-driven-apps/control-access-forms) |

## Acceptance

- For the recorded fixtures, the effective metadata of a workspace equals what an environment's metadata API returns
  after importing and publishing the same solutions
- For an environment read with an unpublished change, the default answer equals what its metadata API returns. The
  answer with unpublished changes equals what `RetrieveAsIfPublished` returns

## Related

- [Solution layers](solution-layers.md) and [merging](merging.md): how each stack is resolved
- [User layers](user-layers.md): the differences a resolution context adds
- [Metadata versions](metadata-versions.md): how each state of the effective metadata becomes a metadata version
- [Writing back](../loading-and-saving/writing-back.md): how a change reaches the files of its solution
- [Metadata API](../serving/metadata-api.md): the effective metadata in the shapes of Dataverse's Web API
