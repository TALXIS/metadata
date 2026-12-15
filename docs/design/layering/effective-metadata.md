# Effective metadata

[Effective metadata](../../platform/glossary.md#solutions-and-metadata) is what the solutions of a workspace or an
environment amount to once the solution layers of every component instance are resolved. It is what an environment with
these solutions would report. Every consumer reads it, so no consumer needs to know about solution layers.

## Example

A team builds a support desk. The main form of tickets has three solution layers. `SupportDesk` brings the form,
`SupportDeskSla` adds the section "SLA", and an unmanaged change in a development environment renames the tab "General"
to "Overview".

| Question | The kernel's answer |
|---|---|
| What is the main form of tickets? | One form: tab "Overview" with the sections "Details" and "SLA" |
| Where does the section "SLA" come from? | From `SupportDeskSla`. No solution layer beneath it has that section |
| What does a support agent see in the app module "Support desk"? | The same form with the agent's own user layer applied, such as the section "SLA" collapsed |

## How it works

### One result for every consumer

[Metadata sources](../../platform/glossary.md#solutions-and-metadata) feed the kernel, and
[consumers](../../platform/glossary.md#code-structure) read its effective metadata. Validation rules, the language
server, code generation and the backend all read the same result.

The frontend reads it through its [metadata provider](../../platform/glossary.md#user-interface), which may run the
kernel in a browser.

Beside the effective metadata, the kernel keeps what each solution contributes. A change is then written back to the
solution it belongs to ([writing back](../loading-and-saving/writing-back.md)). Each change also yields a new
[metadata version](metadata-versions.md).

| Property | Meaning |
|---|---|
| Read-only | No consumer changes it. A change goes into one solution's contributions, through a workspace edit, a solution operation, or a direct change to a development environment's unmanaged layer |
| Explained | Every value says which solution layer it comes from, and what lies beneath it |
| For a resolution context | The answer depends on who asks, and in which app module |

### Resolution contexts

[Deployed metadata](../../platform/glossary.md#solutions-and-metadata) is the effective metadata without user layers,
the same for everyone. A request names its resolution context: who is asking, and in which app module. The answer is the
deployed metadata with the user layers that apply, and without what that person may not see. A form assigned to other
security roles is one example. The kernel computes the deployed metadata once, and each resolution context adds only its
own differences.

## Rules

- <a id="em-1"></a>EM-1 DO NOT combine the copies of a component instance from several solutions in a consumer. Read the
  effective metadata, and extend the kernel where it lacks a resolution. Each consumer would otherwise resolve them its
  own way, unlike Dataverse
- <a id="em-2"></a>EM-2 DO compute effective metadata for a resolution context: the deployed metadata, plus the
  user layers that apply, minus what the caller may not see. One result for everyone would show one person's changes to
  all
- <a id="em-3"></a>EM-3 DO compute the deployed metadata once, and add only the differences of each resolution context.
  Resolving every stack again for each caller makes every request as slow as loading the workspace
- <a id="em-4"></a>EM-4 DO NOT let a consumer change the effective metadata. A change made to the result belongs to no
  solution, so the next resolution loses it and no deployment carries it
- <a id="em-5"></a>EM-5 DO let every value name the solution layer it comes from and the solution layers beneath it.
  Without that, nobody can tell why a change has no effect, such as one that an unmanaged layer hides

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| E01 | The metadata API returns published metadata. With `RetrieveAsIfPublished`, it includes unpublished changes as they would look once published | Documentation: [retrieve published metadata](https://learn.microsoft.com/power-apps/developer/data-platform/best-practices/work-with-metadata/retrieve-published-metadata) |
| E02 | A main form can be assigned to security roles. A user whose security roles have no main form of an entity gets its fallback form | Documentation: [control access to forms](https://learn.microsoft.com/power-apps/maker/model-driven-apps/control-access-forms) |

## Acceptance

- For the recorded fixtures, the effective metadata of a workspace equals what an environment's metadata API returns
  after importing and publishing the same solutions
- Every value of the effective metadata names its solution layer and the solution layers beneath it
- Two resolution contexts of one workspace share one deployed metadata, and the second resolves no stack again

## Related

- [Solution layers](solution-layers.md) and [merging](merging.md): how each stack is resolved
- [User layers](user-layers.md): the differences a resolution context adds
- [Metadata versions](metadata-versions.md): how each state of the effective metadata is published
- [Writing back](../loading-and-saving/writing-back.md): how a change reaches the files of its solution
- [Metadata API](../serving/metadata-api.md): the effective metadata in the shapes of Dataverse's Web API
