# Effective metadata

[Effective metadata](../../platform/glossary.md#solutions-and-metadata) is what the solutions of a workspace or an
environment amount to once the [stack](solution-layers.md#the-stack) of every component instance is resolved. An
environment with these solutions would report the same. Every consumer reads it, so no consumer needs to know about
solution layers.

## Example

In the [support desk](../purpose.md#example), `SupportDesk` brings the main form of tickets and the
[gantt of tickets](../configured-component-types/configured-component-types.md#example). The gantt is a
component instance of a [configured component type](../../platform/glossary.md#configured-component-type).
`SupportDeskSla` adds the section "SLA" to the form and ends the bars of the gantt at its attribute `sd_resolveby`. An
unmanaged change in a development environment renames the tab "General" to "Overview".

| Question | The kernel's answer |
|---|---|
| What is the main form of tickets? | One form: tab "Overview" with the sections "Details" and "SLA" |
| What is the gantt of tickets? | The record in the managed layer of `SupportDeskSla`, whole: a bar ends at `sd_resolveby` |
| Where does the section "SLA" come from? | From `SupportDeskSla`. No solution layer beneath it has that section |
| What does a support agent see in the app module "Support desk"? | The same form with the agent's own user layer applied, such as the section "SLA" collapsed |

## How it works

### Resolving the stacks

The kernel resolves the stack of every component instance by the layer merge behavior of its component type
([merging](merging.md)). It leaves out a component instance whose solution layer in effect marks it deleted
([DEL-1](uninstalling-and-deleting.md#del-1)). It assembles a component instance from its own stack and those of its
subcomponents ([SL-1](solution-layers.md#sl-1)).

### One result for every consumer

[Metadata sources](../../platform/glossary.md#solutions-and-metadata) feed the kernel, and
[consumers](../../platform/glossary.md#code-structure) read its effective metadata. Validation rules, the language
server, code generation and the backend all read the same result. The frontend reads it through its
[metadata provider](../../platform/glossary.md#user-interface), which may run the kernel in a browser.

Beside the effective metadata, the kernel keeps what each solution contributes. A change goes into one solution's
contributions: through a workspace edit, a solution operation, or a direct change to a development environment's
unmanaged layer. The kernel writes it back to the files of that solution ([writing back](../formats/writing-back.md)),
and builds a new [metadata version](../versions/metadata-versions.md).

### Resolution contexts

[Deployed metadata](../../platform/glossary.md#solutions-and-metadata) is the effective metadata without user layers,
the same for everyone. A request names its resolution context: who is asking, and in which app module. A form assigned
to other security roles is one thing that a resolution context hides (E02).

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

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| E02 | A main form can be assigned to security roles. A user whose security roles have no main form of an entity gets its fallback form | Documentation: [control access to forms](https://learn.microsoft.com/power-apps/maker/model-driven-apps/control-access-forms) |

## Acceptance

- For the recorded fixtures, the effective metadata of a workspace equals what an environment's metadata API returns
  after importing and publishing the same solutions

## Related

- [Solution layers](solution-layers.md) and [merging](merging.md): how each stack is resolved
- [User layers](user-layers.md): the differences a resolution context adds
- [Metadata versions](../versions/metadata-versions.md): how each state of the effective metadata becomes a
  metadata version
- [Draft, saved and published](../versions/draft-saved-and-published.md): the published and the unpublished state of an
  environment
- [Writing back](../formats/writing-back.md): how a change reaches the files of its solution
- [Metadata API](../apis-and-tools/metadata-api.md): the effective metadata in the shapes of Dataverse's Web API
