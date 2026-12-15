# Workload contract

The workload contract describes once what a caller may do in a
[workload](../../platform/glossary.md#workloads-and-apps): its entities, attributes, queries, commands and business
rules. Every [channel](../../platform/glossary.md#workloads-and-apps) presents the same workload contract: a graphical
front end, a conversation, an API and an agent. A person and an agent then get the same workload and the same refusals.

## Example

A team builds a support desk. In the app module "Support desk", a support agent creates tickets (`sd_ticket`), picks
`sd_priority`, works from the view "Active tickets" and runs the command "Escalate". A business rule scoped to the
entity says that a ticket with priority Critical needs a description.

The workload contract holds all of this once. A person sees it as the main form of tickets. An agent gets `sd_ticket` as
a resource, "Active tickets" as a query and "Escalate" as a tool. Both get the same refusal for a Critical ticket
without a description.

## How it works

### What the workload contract holds

The kernel computes the workload contract from the [effective metadata](../layering/effective-metadata.md) for one
resolution context: who is asking, and in which app module. Two callers with different security roles or user layers get
different workload contracts.

| Part | Content |
|---|---|
| Entities | The entities the app module includes, and what the caller may do with each |
| Attributes | For each entity, the attributes a form exposes, with their attribute type, requirement level, default value and validation |
| Queries | The views, as named queries with their attributes |
| Commands | Each command, with its parameters and the condition that makes it available |
| Business rules | The rules that govern all of these, for every channel |

### Channels

| Channel | Presents the workload contract as |
|---|---|
| Graphical front end | Forms, views and navigation with their layout, read through the metadata API and the data API |
| Conversation or agent | Entities as resources, views as queries, forms as the attributes a create or an update takes, and commands as tools, each with a JSON schema derived from the metadata. An agent works in an app module as a person does, without a browser |
| Any other API caller | The same metadata through the [metadata API](metadata-api.md) and the data API, so a front end written from scratch gets the same workload |

### Layout and composite definitions

Presentation is metadata as well, and it never carries a business rule. What Dataverse declares, such as forms, views
and sitemaps, are component instances of built-in component types. A front end adds more, such as a task plan, a map or
the setup of a list, each configured by a [composite definition](../../platform/glossary.md#user-interface).

Who changes a composite definition decides how it is held, as
[when to add a component type](../metadata/component-types.md#when-to-add-a-component-type) explains:

| Changed by | Held as |
|---|---|
| Developers, only through deployments | A component instance of a configured component type whose component type definition the front end publishes ([CT-10](../metadata/component-types.md#ct-10)). The kernel checks it against its component type definition and against the entities and attributes it names |
| Users or administrators, at runtime | Records of an entity ([CT-11](../metadata/component-types.md#ct-11)) |

### Who runs the logic

No channel carries logic of its own. The kernel computes the workload contract. The backend reads and writes data, runs
commands and enforces the business rules, the same way for every channel. A front end may evaluate a business rule early
to respond faster, while the backend still enforces it.

Logic that exists in one front end only, such as a script on a form or on a command, is outside the workload contract.
Dataverse accepts such logic (W01 to W03), so the kernel reports it rather than refuses it.

## Rules

- <a id="wc-1"></a>WC-1 DO compute the workload contract from the effective metadata for one resolution context: who is
  asking, and in which app module. A workload contract computed once for everyone offers callers what their security
  roles or user layers don't allow
- <a id="wc-2"></a>WC-2 DO describe in the workload contract everything a caller may do, business rules included, for
  every channel. A business rule that only a front end holds is bypassed by a call to the API
- <a id="wc-3"></a>WC-3 DO derive the JSON schemas that an agent gets for resources and tools from the metadata, never
  write them by hand. A schema written by hand drifts from the attributes it describes
- <a id="wc-4"></a>WC-4 DO NOT carry a business rule in a layout or a composite definition. A channel that ignores the
  layout would skip the rule
- <a id="wc-5"></a>WC-5 DO report logic that only one channel runs as a diagnostic, such as a business rule scoped to
  forms or a business-required attribute. Otherwise nobody knows what an API caller or an agent can do that a person
  can't

## How Dataverse does it

Evidence is documentation (Microsoft Learn), observed (seen in how Dataverse behaves, with a link where a public record
exists) or assumed (not yet shown; it must be confirmed before much code depends on it).

| Id | Behavior | Evidence |
|---|---|---|
| W01 | A business rule scoped to the entity runs on the server and on every form. Scoped to all forms or to one form, it runs only there | Documentation: [create a business rule for a table](https://learn.microsoft.com/power-apps/maker/data-platform/data-platform-create-business-rule#create-a-business-rule) |
| W02 | On the server, a business rule only sets values and shows errors. Locking, visibility, requirement levels and recommendations apply on forms only | Documentation: [business rules on a form](https://learn.microsoft.com/power-apps/maker/model-driven-apps/create-business-rules-recommendations-apply-logic-form) |
| W03 | Dataverse's APIs enforce only the requirement level `SystemRequired`. Power Apps enforce a business-required attribute (`ApplicationRequired`), and a call to the API may leave it empty | Documentation: [column requirement level](https://learn.microsoft.com/power-apps/developer/data-platform/entity-attribute-metadata#column-requirement-level) |

## Acceptance

- A Critical ticket without a description is refused with the same message from the graphical front end, the data API
  and an agent
- Through the workload contract and without a browser, an agent creates, finds and escalates a ticket in the app module
  "Support desk". It gets the attributes, views and commands a person has there
- A front end written against the metadata API and the data API alone presents the same workload
- For an existing workload, the kernel lists the logic other channels lack, such as a business rule scoped to the main
  form of tickets
- An acceptance test that clicks through the app module "Support desk" passes against a local environment and against
  Dataverse. A step that names an attribute that does not exist is reported before the test runs

## Related

- [Effective metadata](../layering/effective-metadata.md): the resolution context a workload contract is computed for
- [Component types](../metadata/component-types.md): when presentation becomes a configured component type
- [Metadata API](metadata-api.md): what an API caller reads
- [Dependencies](../layering/dependencies.md): references from acceptance tests and scripts
- [Other channels](https://github.com/TALXIS/base-controls/blob/master/docs/design/channels/other-channels.md) in the
  frontend: a conversation rendered from the workload contract
- TALXIS/backend: the server agents connect to, the data API and the enforcement of business rules
