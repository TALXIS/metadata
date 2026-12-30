# Glossary

The terms of the documents and of the code of this repository, of [TALXIS/sdk](https://github.com/TALXIS/sdk), of
[TALXIS/cli](https://github.com/TALXIS/cli), of TALXIS/backend and of
[TALXIS/frontend](https://github.com/TALXIS/frontend).

## Solutions and metadata

| Term | Meaning | In code | Not to be confused with |
|---|---|---|---|
| <a id="solution"></a>Solution | A versioned set of component instances of one publisher, the unit Dataverse imports into an environment | `Solution` | A workload, a solution zip |
| <a id="component-type"></a>Component type | A kind of thing a solution contains: entity, attribute, form, view, app module, security role, or a configured component type | `ComponentType` as a prefix: `ComponentTypeDefinition`, `ComponentTypeCode` | A component instance |
| <a id="component-type-code"></a>Component type code | Dataverse's number for a component type, as in `solutioncomponent.componenttype`. It belongs to the Dataverse runtime profile | `ComponentTypeCode` | |
| <a id="component-type-definition"></a>Component type definition | The data that describes a component type: its name, its parent component type, how its component instances are identified, the properties they have, its layer merge behavior and how its component instances are stored | `ComponentTypeDefinition` | A composite definition |
| <a id="built-in-component-type"></a>Built-in component type | A component type whose component type definition ships with the kernel, such as entity, form or app module | | A configured component type |
| <a id="configured-component-type"></a>Configured component type | A component type that a solution adds by making an entity solution-aware, with its settings in a `solutioncomponentconfiguration` record. The record may come from a project's source files or from an environment ([configured component types](../design/configured-component-types/configured-component-types.md)) | | A built-in component type |
| <a id="platform-component-type"></a>Platform component type | A component type that Dataverse defines and handles in code of its own, with a fixed component type code. Examples: entity, form, view, code component, canvas app ([kinds](../design/metadata/kinds-of-component-types.md#kinds-of-component-types)) | | A built-in component type |
| <a id="transitional-component-type"></a>Transitional component type | An older component type that Dataverse moved off its own code onto the records and handling of configured component types. It keeps its fixed component type code. The environment variable (`environmentvariabledefinition`, 380) is one ([kinds](../design/metadata/kinds-of-component-types.md#kinds-of-component-types)) | | A configured component type |
| <a id="solution-aware-entity"></a>Solution-aware entity | An entity whose records have solution layers, one record for each ([L17](../design/layering/solution-layers.md#how-dataverse-does-it)). Forms and views are records of such entities; a configured component type is one that an author creates | | An entity that a solution includes |
| <a id="export-key"></a>Export key | An alternate key marked for export (`IsExportKey`). Its values identify a component instance of a configured component type in every environment, and name its folder | | A primary key, an identity key |
| <a id="file-scope"></a>File scope | Where an export writes the component instances of a configured component type (`filescope`): None, inside `customizations.xml`; Individual, a folder for each; Global, one file for all | | A format |
| <a id="lifecycle-message"></a>Lifecycle message | `ImportComponent`, `ExportComponent` or `UninstallComponent`: the private messages through which Dataverse imports, exports and uninstalls each component instance of a configured component type ([T10](../design/configured-component-types/lifecycle-plug-ins.md#how-dataverse-does-it)) | | A solution message |
| <a id="meta-model"></a>Meta model | The component types the kernel works with, built-in and configured, and their component type definitions | | A data model |
| <a id="component-instance"></a>Component instance | One instance of a component type in a solution: one form, one entity. Dataverse records that a solution includes it in a `solutioncomponent` record. In prose never shortened to "component" | `Component` as a prefix, as in Dataverse's `solutioncomponent` and `msdyn_componentlayer`: `ComponentIdentity`, `ComponentLayer`, `ComponentState` | A UI component, a component type |
| <a id="identity-key"></a>Identity key | The XML attribute that identifies a component element within its component instance, such as `id` of a form tab | | An alternate key |
| <a id="component-instance-id"></a>Component instance id | The value that identifies a component instance within its component type, as `solutioncomponent.objectid` does | `ComponentId` | An alternate key |
| <a id="root-component"></a>Root component | A component instance that a solution's manifest lists as included, with or without its subcomponents | `RootComponent` | |
| <a id="subcomponent"></a>Subcomponent | A component instance that belongs to another and has a component instance id of its own. A solution can include it without its parent. Examples: an attribute, a relationship or an alternate key of an entity, and the forms, views and charts that SolutionPackager stores under their entity. The child of a configured component type under a parent-child relationship is one too ([T12](../design/metadata/subcomponents.md#how-dataverse-does-it)); Dataverse's solution component framework calls it a child component. Dataverse's SDK uses the same word, as in `DoNotIncludeSubcomponents` of `AddSolutionComponent` | `Subcomponent` | A component element, a component instance related by a parental relationship |
| <a id="component-element"></a>Component element | A piece of a component instance without a component instance id of its own: a tab, a section or a cell of a form; an area, a group or a subarea of a sitemap. An identity key names it within its component instance | `ComponentElement` | A subcomponent, the child of a configured component type, a UI part, an XML element |
| <a id="solution-version"></a>Solution version | The four-part version of a solution, in its manifest | | A metadata version, a package version |
| <a id="effective-metadata"></a>Effective metadata | The metadata that results when the solution layers of every component instance in a workspace or an environment are resolved | `EffectiveMetadata` | |
| <a id="deployed-metadata"></a>Deployed metadata | Effective metadata without user layers, the same for everyone | | |
| <a id="metadata-version"></a>Metadata version | One immutable state of the effective metadata. A change builds the next one, which shares every component instance the change didn't touch ([MV-13](../design/versions/metadata-versions.md#mv-13)) | | A solution version, a package version |
| <a id="draft"></a>Draft | A change not saved yet, such as an editor's unsaved text. It serves only that editor's language features and never reaches the change feed ([CF-1](../design/versions/change-feed.md#cf-1)) | | A saved change |
| <a id="saved-change"></a>Saved change | A change that was written or applied: a saved file, an applied call to the backend's API, an applied workspace edit. It goes to the change feed. In an environment, Dataverse calls it an unpublished change ([O10](../design/changing/solution-operations.md#how-dataverse-does-it)) | | A draft, a published metadata version |
| <a id="published-metadata-version"></a>Published metadata version | The metadata version that a runtime reads in production ([PUB-2](../design/versions/draft-saved-and-published.md#pub-2)). Publishing moves the name "published" to another metadata version, and rolling back moves it back ([PUB-1](../design/versions/draft-saved-and-published.md#pub-1)). It is the kernel's counterpart of Dataverse's publish, which makes the unpublished changes of an environment take effect | | A nupkg published to a NuGet feed |
| <a id="metadata-delta"></a>Metadata delta | The component instances added, changed or removed between two metadata versions | `MetadataDelta` | An OData change set |
| <a id="metadata-snapshot"></a>Metadata snapshot | The effective metadata of one metadata version, written as files in a format the kernel already reads, so programs load it from static storage | `MetadataSnapshot` | An environment snapshot |
| <a id="workspace"></a>Workspace | The source of a workload: the solutions a repository builds, loaded together with the solutions they depend on | `Workspace` | A workload, an environment |
| <a id="workspace-edit"></a>Workspace edit | One named change to a workspace, such as adding an attribute, that the kernel performs and writes back to the source files. The command line offers them as `txc workspace` commands | | A solution operation |
| <a id="solution-operation"></a>Solution operation | Import, upgrade, update, stage for upgrade, patch, uninstall or export of a solution in an environment | | A workspace edit |
| <a id="metadata-source"></a>Metadata source | A loader of metadata into a workspace: a folder, a solution zip, a solution nupkg, a live environment | `…Source` | Source files |
| <a id="format"></a>Format | A file layout that metadata is read from and written to, such as the SolutionPackager folder | `…Format` | |
| <a id="runtime-profile"></a>Runtime profile | The facts that belong to one runtime rather than to the meta model, such as component type codes and the base language. The runtime's system entities and attributes come from its own solutions, loaded as solution dependencies. The Dataverse runtime profile is a nupkg of the kernel | `TALXIS.Platform.Metadata.Dataverse` | A protocol binding, a control binding, a connection profile of the command line |
| <a id="diagnostic"></a>Diagnostic | A problem the kernel reports, with a code, a severity, the component instance it concerns and a position in a file | `Diagnostic` | |
| <a id="validation-rule"></a>Validation rule | A check the kernel runs. Its diagnostics have the prefix `TXM` | | A business rule, a lint rule |
| <a id="data-model"></a>Data model | The entities, attributes and relationships of a workload | | A database schema, an XML or JSON schema, the meta model |
| <a id="solution-framework"></a>Solution framework | How Dataverse's solutions work: component types and component instances, solution layers, dependencies, and the solution operations that change them | | The meta model |
| <a id="contribution"></a>Contribution | What one solution's files say about one component instance, before its solution layers are stacked | `ComponentContribution` | A solution layer |
| <a id="contribution-change"></a>Contribution change | One solution's contribution to one component instance, added, changed or removed. The only kind of change the core takes ([MV-15](../design/versions/metadata-versions.md#mv-15)) | | A metadata delta, a workspace edit |
| <a id="difference"></a>Difference | A solution layer or a user layer that holds only changes against what lies beneath, such as a form over the managed layers beneath it | | A metadata delta |
| <a id="solution-being-built"></a>Solution being built | In a workspace, a solution whose source files the repository builds. It is the unmanaged layer where it is the target solution of an edit, and a managed layer where it lies beneath the target ([as developed](../design/layering/as-developed-and-as-installed.md#as-developed-and-as-installed), [solutions by concern](../design/workspace/workspace.md#solutions-by-concern)) | | A solution dependency |
| <a id="solution-dependency"></a>Solution dependency | One solution a workload depends on but doesn't build, by a project reference or a solution nupkg. The workspace loads it as managed layers, read-only | | A dependency between component instances, a PD package dependency |
| <a id="pd-package-dependency"></a>PD package dependency | A PD package a workload depends on, from AppSource or as a PD package nupkg. The workspace loads its solutions as managed layers, read-only. The recommended way to depend on another vendor's product, because the vendor keeps control of the upgrade | | A NuGet package reference |
| <a id="dependency"></a>Dependency | In Dataverse's sense: one component instance needs another, as a form needs the attributes it shows. What a workload needs from other solutions is a PD package dependency or a solution dependency | | A solution dependency |
| <a id="target-solution"></a>Target solution | The solution being built that a workspace edit changes | | A solution dependency |
| <a id="identity"></a><a id="address"></a>Identity, address | How a component element is found. Its identity names it in every solution layer, metadata source and change; its address locates it in one state and may count positions | | An identity key |
| <a id="origin"></a>Origin | Where a value was read from: a metadata source, and a place in it that only that metadata source interprets. Never a line or another absolute position ([ORG-2](../design/metadata/origin-of-a-component-instance.md#org-2)) | | A file path |
| <a id="coverage"></a>Coverage | Which questions the loaded metadata can answer. A lookup answers found, not found or unknown | | |
| <a id="capture"></a>Capture | Metadata loaded from a live environment, with what it covers and whether it holds solution layers | | A metadata snapshot, an environment snapshot |
| <a id="drift"></a>Drift | A difference between an environment and the source files it was deployed from, made directly in the environment | | A difference |
| <a id="partial-entity"></a>Partial entity | An entity that a solution includes without all its attributes, as root component behavior 1 or 2 allows | | |
| <a id="holding-solution"></a>Holding solution | Dataverse's newer solution version, imported beside the installed one until the upgrade is applied. Its unique name is the installed solution's with the suffix `_Upgrade` | | A patch |

## Dataverse names

These follow Dataverse's SDK and Web API.

| Term | Meaning | In code | Dataverse's UI says |
|---|---|---|---|
| <a id="entity"></a>Entity | A kind of record, with its metadata | `EntityMetadata` | Table |
| <a id="attribute"></a>Attribute | One property of an entity. Alone, always this: an attribute of an XML element is an XML attribute | `AttributeMetadata` | Column |
| <a id="attribute-type"></a>Attribute type | The kind of an attribute: string, lookup, option set and others | `AttributeTypeCode` | Data type |
| <a id="logical-name"></a><a id="schema-name"></a><a id="display-name"></a>Logical name, schema name, display name | The names of an entity or an attribute: lowercase for the APIs, Pascal case for code, localized for people | `LogicalName`, `SchemaName`, `DisplayName` | |
| <a id="record"></a>Record | One instance of an entity, with its values | C# `Entity`, as in the SDK; TypeScript `IRecord` | Row |
| <a id="primary-key"></a>Primary key | The attribute whose GUID identifies a record of an entity | `PrimaryIdAttribute` | |
| <a id="record-owner"></a>Record owner | The user or team in a record's `ownerid` | `OwnerId` | Owner |
| <a id="option-set"></a>Option set | A set of options, global or local to one attribute | `OptionSetMetadata` | Choice |
| <a id="relationship"></a>Relationship | A one-to-many or many-to-many link between two entities | `RelationshipMetadata` | |
| <a id="intersect-entity"></a>Intersect entity | The entity that holds the records of a many-to-many relationship | | |
| <a id="virtual-entity"></a>Virtual entity | An entity whose records stay in another service. Plug-ins registered for it, which Microsoft calls its data provider, read and write them | | `Virtual table` |
| <a id="alternate-key"></a>Alternate key | Attributes whose values identify a record | `EntityKeyMetadata` | Key |
| <a id="managed-property"></a>Managed property | A property of a component instance that its publisher allows or forbids others to change | | Managed properties |
| <a id="field-security"></a>Field security | Which callers may read or change an attribute, by field security profile | `FieldSecurityProfile`, `FieldPermission` | Column security |
| <a id="client-api"></a>Client API | The object model that Dataverse's UI gives scripts and code components, such as `Xrm` and `formContext` | | |

Table, column and row mean the storage of one database engine in the backend: database table, database column, database
row.

## Layers

Dataverse names a solution layer by how it was imported: managed or unmanaged. The terms below name a layer by whose it
is, seen from the environment owner. In the order they stack:

| Term | Meaning | In code | Not to be confused with |
|---|---|---|---|
| <a id="solution-layer"></a>Solution layer | One solution's content for one component instance. Solution layers stack in the order that [L18](../design/layering/solution-layer-order.md#how-dataverse-does-it) gives | `ComponentLayer`, `SolutionLayer` | A tier |
| <a id="system-layer"></a>System layer | The lowest solution layer: what the runtime builds in, such as Dataverse's system solution with its system entities | `SystemLayer` | |
| <a id="vendor-layer"></a>Vendor layer | A solution layer from someone other than the environment owner: a first-party product of Microsoft, such as Dynamics 365 Sales, or the product of an independent software vendor | `VendorLayer` | A publisher, which every solution has |
| <a id="customer-layer"></a>Customer layer | A solution layer of the environment owner's workloads, managed or unmanaged | `CustomerLayer` | A Customer attribute |
| <a id="user-layer"></a>User layer | A layer above the solution layers, owned by a user or a team, as Dataverse's user-owned `userquery` records (personal views) and `userform` records (personal dashboards) are. It is data, not a solution, and holds a difference against what lies beneath | `UserLayer` | |
| <a id="managed-layer"></a><a id="unmanaged-layer"></a><a id="active-layer"></a>Managed layer, unmanaged layer, active layer | Dataverse's kinds of solution layer: how a layer was imported, not whose it is. The active layer is the unmanaged layer, which Dataverse shows as Active on top of the managed layers | | A vendor layer, a customer layer |
| <a id="layer-merge-behavior"></a>Layer merge behavior | How the solution layers of one component instance combine, decided by its component type. The top solution layer wins, the solution layers are merged, or the component type has a rule of its own, as option sets and security roles do | `LayerMergeBehavior` | |

## Workloads and apps

| Term | Meaning | In code | Not to be confused with |
|---|---|---|---|
| <a id="workload"></a>Workload | The metadata and the code in one repository, deployed to environments together: entities and attributes, server logic, the frontend, app modules, code apps, automations, reports, agents. In Dataverse terms, a set of solutions and what is deployed beside them | | A workspace, an environment |
| <a id="app-module"></a>App module | One `appmodule` with its sitemap, which Dataverse's UI calls a model-driven app | `AppModule` | A code app |
| <a id="code-app"></a>Code app | An app built in code that renders its own pages with the UI components of the frontend, as Power Apps code apps are built | `CodeApp` | An app module |
| <a id="workload-contract"></a>Workload contract | What a caller may do in a workload, described so that any channel can present it | | |
| <a id="channel"></a>Channel | A way a workload is used: a graphical front end, a conversation, an API, an agent | | A surface of a UI component |
| <a id="coding-agent"></a>Coding agent | Software that changes the source files and the code of a workload or of a TALXIS repository, such as Claude Code or GitHub Copilot | | An AI agent |
| <a id="ai-agent"></a>AI agent | Software that uses a workload for a person, through the agent server or another channel | | A coding agent, a support engineer who works tickets |
| <a id="hot-reload"></a>Hot reload | A saved change to source files reaching an open screen without a restart. Each step does work in proportion to the change ([from an edit to the screen](local-development/from-edit-to-screen.md)) | | A restart, a deployment |
| <a id="update-handler"></a>Update handler | What the backend or the frontend runs for a change of one component type: clearing a cache, rendering again or reloading, for example ([ETS-3](local-development/from-edit-to-screen.md#ets-3)). Named after .NET's `MetadataUpdateHandler` | | A handler |
| <a id="runtime"></a>Runtime | What a workload is deployed to and does not modify. The TALXIS runtime is the backend and the frontend together; Dataverse with its own UI is another. Nothing smaller is called a runtime | | The .NET runtime, a controller |
| <a id="backend"></a><a id="frontend"></a>Backend, frontend | The two halves of the TALXIS runtime, each a repository. Written as one word | | "back end", "front end", written as two words, mean any server side and any UI |
| <a id="behavior"></a><a id="presentation"></a>Behavior, presentation | What a workload requires, allows, validates or computes; and how it lays out, orders and formats it | | A business rule |

## Environments

These follow the Power Platform admin center.

| Term | Meaning | In code | Not to be confused with |
|---|---|---|---|
| <a id="environment"></a>Environment | One instance of a runtime, with its data and its deployed metadata: a Dataverse environment, a TALXIS environment, a local environment | | A workspace, a runtime |
| <a id="local-environment"></a>Local environment | An environment of the backend on one machine, with a small database and sample data, which the command line starts. It stands in for a Dataverse environment in tests and prototypes | | A local host |
| <a id="local-process"></a>Local process | The process on a developer's machine that a local environment runs in, one for each instance. It runs the local stack, keeps the workspace loaded between commands and follows its files. TALXIS/cli builds it, and the command line starts and stops it ([running the local stack](https://github.com/TALXIS/cli/blob/master/docs/design/local-stack/running-the-local-stack.md)) | | A process host, which is any process that runs the kernel or the backend |
| <a id="local-stack"></a>Local stack | What runs a workload on one machine while people and coding agents change it: the local environment, the local host and a watcher for each code project in use ([running the local stack](https://github.com/TALXIS/cli/blob/master/docs/design/local-stack/running-the-local-stack.md)) | | A local environment |
| <a id="instance"></a>Instance | One workspace folder in which one user runs the local stack, with a name, a host name and ports of its own ([parallel instances and ports](https://github.com/TALXIS/cli/blob/master/docs/design/local-stack/parallel-instances-and-ports.md)) | | A component instance |
| <a id="development-environment"></a>Development environment | An environment of the development deployment stage, the only one whose metadata changes outside solution operations ([SO-4](../design/changing/solution-operations.md#so-4)) | | A local environment |
| <a id="solution-state"></a>Solution state | What the kernel keeps for an environment between solution operations ([EST-1](../design/changing/state-of-an-environment.md#est-1)) | | Effective metadata |
| <a id="file-store"></a>File store | Where an environment of the backend keeps the contents of file and image attributes, beside its database | | A file set |
| <a id="environment-owner"></a>Environment owner | The organization whose workloads an environment runs. Its solution layers are customer layers | | A record owner |
| <a id="environment-set"></a>Environment set | The environments one workload is deployed to, one for each deployment stage | | An environment group |
| <a id="deployment-stage"></a>Deployment stage | One step of an environment set, such as development, test, pre-production or production | | A pipeline stage, stage for upgrade |
| <a id="environment-group"></a>Environment group | Environments governed together by the same environment group rules | | An environment set |
| <a id="environment-group-rule"></a>Environment group rule | A setting that an environment group enforces on each of its environments | | A validation rule |

## Behind the APIs

| Term | Meaning | In code | Not to be confused with |
|---|---|---|---|
| <a id="data-api"></a>Data API | The Web API and the organization service over records. Forms, views and other component instances are read here as records of their entities, projected from the effective metadata | | The metadata API |
| <a id="data-service"></a>Data service | The service of the backend behind the data API. It follows the change feed | | The data API, a data provider |
| <a id="metadata-api"></a>Metadata API | The requests about entities, attributes, relationships and option sets, such as `EntityDefinitions` | | The data API |
| <a id="api-package"></a>API package | A nupkg of the kernel with the shapes of one API: the metadata API, the solution messages, the workload contract or the language features. No process, no transport | `…Protocols.…` | A protocol binding |
| <a id="protocol-binding"></a>Protocol binding | A nupkg of the backend that receives requests in one protocol and turns them into messages: the Web API, the organization service, an in-process call, the agent server | `…Binding` | An API package, a control binding |
| <a id="agent-server"></a>Agent server | The protocol binding of the backend that offers a workload to AI agents as resources and tools, from its workload contract | | The language server |
| <a id="handler"></a>Handler | What answers a message in MainOperation: the kernel's API packages for metadata and solution messages, the data service for records | | A plug-in |
| <a id="query-model"></a>Query model | A representation of a query that no notation dictates, which FetchXML and OData queries are parsed into. The backend plans queries in the query model of the kernel's query library; the frontend's data tier has its own | | A data model |
| <a id="message"></a>Message | One request in the backend's pipeline, with its name, parameters and caller | | |
| <a id="pipeline-stage"></a>Pipeline stage | One step of a message: PreValidation, PreOperation, MainOperation, PostOperation, and the authorization between the first two | | |
| <a id="odata-change-set"></a>OData change set | The requests of a `$batch` that succeed or fail together | | A metadata delta |
| <a id="entity-provider"></a>Entity provider | What answers for the records of one entity in the backend: the database, a projection from the effective metadata, computation, or a remote service | `…EntityProvider` | A data provider |
| <a id="storage-engine"></a>Storage engine | The database behind an environment of the backend, such as SQLite, SQL Server or PostgreSQL. A storage package runs the data service's plans in it | | A storage package |
| <a id="provisioner"></a>Provisioner | The part of the data service that turns each metadata delta of the change feed into a schema plan | | A storage package |
| <a id="schema-plan"></a>Schema plan | The changes to a database schema that one metadata delta needs, run by a storage package | | A migration written by hand |
| <a id="engine-test-suite"></a>Engine test suite | One set of schema plans, queries and changes with expected results, which every storage package passes | | The conformance corpus |
| <a id="database-table"></a><a id="database-column"></a><a id="database-row"></a>Database table, column, row | The storage of one engine, provisioned from the data model | | An entity, an attribute, a record |
| <a id="database-schema"></a>Database schema | The database tables and indexes in one engine | | A data model |
| <a id="environment-snapshot"></a>Environment snapshot | A saved copy of one local environment: its solutions and their solution layers, its database and its files | | A metadata snapshot |
| <a id="change-feed"></a>Change feed | The metadata deltas of saved changes in order, and an event for each publish. A consumer follows it to keep its copy of the metadata current | | An OData change set |
| <a id="metadata-version-stamp"></a>Metadata version stamp | The token a caller gives to ask what changed since one metadata version | | A solution version |
| <a id="resolution-context"></a>Resolution context | Who is asking, and in which app module: the scope that effective metadata and a workload contract are computed for | | An environment, a deployment stage |
| <a id="recording"></a>Recording | A test fixture captured from a Dataverse environment through its public API: the requests and the responses, or an exported solution | | A test written by hand, an environment snapshot |
| <a id="conformance-corpus"></a>Conformance corpus | The recordings that the backend replays as tests, to show that it answers as Dataverse does | | The engine test suite |
| <a id="connector-gateway"></a>Connector gateway | A service that calls other services' APIs for a caller, holds the secrets of their connections and decides what the caller may do | | A data provider |
| <a id="connectors-repository"></a>Connectors repository | The planned TALXIS repository of connectors to other services and of the connector gateway | | |

## User interface

| Term | Meaning | In code | Not to be confused with |
|---|---|---|---|
| <a id="ui-component"></a>UI component | A React component of the frontend | | A component instance |
| <a id="control"></a>Control | A UI component that can be bound to an attribute or a dataset, and shipped so that a host can load it | | |
| <a id="code-component"></a>Code component | A control built on the Power Apps component framework (PCF). The code component contract is its lifecycle, manifest and context | | |
| <a id="control-binding"></a>Control binding | Where a form, a view or a page names a control and the attribute or dataset it shows: the `<control>` XML element of FormXml, for example | | A protocol binding |
| <a id="parameter-binding"></a>Parameter binding | One parameter of a control binding: a static value, or an attribute it is bound to | `IParameterBinding` | |
| <a id="field-control"></a>Field control | A control for one attribute | | |
| <a id="field"></a>Field | One attribute of one record in the frontend: its value, whether it is visible, disabled or required, and its validation | `IField` | |
| <a id="composite"></a>Composite | A UI component made of others: a form, a grid, a gantt, a map | | |
| <a id="composition"></a>Composition | Building a UI component from others in React code, as the free mode does | | A composite |
| <a id="composite-definition"></a>Composite definition | The data that configures a composite: its structure, its switches (options that turn behavior on or off), the entities, attributes and views it shows, and the names of the code it uses. It has a JSON schema. It is carried by a component instance of Dataverse such as a form, or by the parameters of a control binding ([ACT-4](../design/metadata/adding-a-component-type.md#act-4)) | `I<Composite>Definition` | A component type definition |
| <a id="declaration"></a>Declaration | A screen described as metadata: a form, a view, a sitemap, an app module, commands or a composite definition | | A TypeScript declaration |
| <a id="renderer"></a>Renderer | The code of the frontend that turns one kind of declaration into UI components, such as the form composite from a form | | A React render function |
| <a id="strict-mode"></a><a id="free-mode"></a>Strict mode, free mode | The two ways a composite is used: the strict mode takes a composite definition and nothing else; the free mode exposes the UI components the composite is made of, for code to compose | | A tier |
| <a id="ui-part"></a>UI part | A named piece of a composite that a caller can replace | `parts` | A component element |
| <a id="data-provider"></a>Data provider | What reads and writes records for the frontend over one protocol, such as the Web API, or from one data source | `…Provider` | An entity provider; Dataverse's data provider, the plug-ins behind a virtual entity |
| <a id="metadata-provider"></a>Metadata provider | What reads metadata for the frontend | `IMetadataProvider` | |
| <a id="form-column"></a><a id="form-row"></a>Form column, form row | A column or a row of a form's layout | | A database column, a record |
| <a id="host"></a>Host | The web page a UI component runs in, and the services it gives the UI component: Dataverse's Unified Interface, the TALXIS host, a local host | | A process host |
| <a id="talxis-host"></a>TALXIS host | The frontend's own host: its shell, pages and host services, against Dataverse or the backend ([TALXIS repositories](repositories.md#repositories)) | | Unified Interface |
| <a id="local-host"></a>Local host | The shell and pages of the TALXIS host on one machine, against a local environment. The command line starts both | | A local environment |
| <a id="host-service"></a>Host service | A service that a host gives UI components: transport, data, metadata, navigation, the loading of controls and scripts, settings, theme. The frontend builds the Client API over them | | A process host |
| <a id="transport"></a>Transport | The host service that sends every request of the frontend. A host can replace it | | A protocol binding |
| <a id="test-harness"></a>Test harness | What runs UI components in tests, over the frontend's host services and the in-memory data provider and metadata provider. It has no shell, no pages and no back end, so it isn't a host | | A host |
| <a id="shell"></a>Shell | The frame of a host around its pages: navigation from the sitemap, the command bar, switching between app modules, notifications and panels | | A host, a page |
| <a id="page"></a>Page | What a host shows in its main area, a dialog or a side pane: a form, a view, a dashboard, a web resource, a custom page or a control page | | The web page of a host |
| <a id="page-input"></a>Page input | The TypeScript type of the frontend that addresses a page: what `Xrm.Navigation.navigateTo` takes, and control pages | | An address |
| <a id="form-logic"></a>Form logic | What holds on a form only, such as an event handler or a form script, never a rule for every caller | | A business rule scoped to the entity |
| <a id="theme"></a>Theme | What a customer chooses for the look: brand colors, logo, navigation layout, density and content width ([tokens and themes](https://github.com/TALXIS/frontend/blob/master/docs/design/design-system/tokens-and-themes.md)) | | A token |
| <a id="token"></a>Token | A named value for one drawn property, such as a color, a font or a space | | A sign-in token, a metadata version stamp |
| <a id="region"></a>Region | A part of the shell that a theme colors: navigation, command bar, page, form header, panel | | An area of a sitemap |
| <a id="process-host"></a>Process host | A process that runs the kernel or the backend: the command line, the build, an editor, a server | | A host |
| <a id="control-page"></a>Control page | A control shown as a whole page | | A custom page, which in Dataverse is a canvas page |
| <a id="controller"></a>Controller | The object that holds the state and the lifecycle of one control | `Controller`, `I<Composite>Controller`, `useController`, replacing `Runtime` | A runtime |
| <a id="extension-model"></a>Extension model | How code extends one control: its controller, modules, UI parts, services, hooks, slots, regions and adapters | | The levels of extension, from metadata to a code app |
| <a id="level-of-extension"></a>Level of extension | One of the six ways a workload gets a screen, from declarations (level 1) to a code app (level 6). Each costs more to own than the one below it ([extension levels](https://github.com/TALXIS/frontend/blob/master/docs/design/extending/extension-levels.md)) | | The extension model of a control |
| <a id="lint-rule"></a>Lint rule | A rule that runs on code using the frontend. Its diagnostics have the prefix `TXF` | | A validation rule |
| <a id="guidance-for-agents"></a>Guidance for agents | The instructions for coding agents that the npm package of the frontend carries, in the package version of the code they describe | | The design documents |

## Code structure

| Term | Meaning | In code | Not to be confused with |
|---|---|---|---|
| <a id="tier"></a>Tier | A level of a repository's structure that may use the tiers below it and none above | | A solution layer |
| <a id="solution-zip"></a>Solution zip | The zip file of a solution, which Dataverse imports | | A solution nupkg |
| <a id="nupkg"></a>Nupkg | A NuGet package, the `.nupkg` file | `NuPkg` | A solution zip, a PD package |
| <a id="solution-nupkg"></a>Solution nupkg | A nupkg that carries one solution zip, built by the build SDK | | A solution zip |
| <a id="metadata-only-solution-nupkg"></a>Metadata-only solution nupkg | A solution nupkg with only the metadata needed to check references to a solution, as a .NET reference assembly has signatures without code. Never installed | | A solution nupkg |
| <a id="pd-package-nupkg"></a>PD package nupkg | A nupkg that carries a PD package ([deploying solutions and PD packages](https://github.com/TALXIS/cli/blob/master/docs/design/environments/deploying-solutions-and-pd-packages.md)) | | A solution nupkg |
| <a id="npm-package"></a>npm package | A package of the npm registry | `NpmPackage` | |
| <a id="package-version"></a>Package version | The version of a nupkg or an npm package | | A solution version |
| <a id="xml-element"></a><a id="xml-attribute"></a>XML element, XML attribute | The parts of an XML document such as FormXml. Always written in full | | A component element, an attribute |
| <a id="consumer"></a>Consumer | A program that uses a nupkg of the kernel or the backend, or the npm package of the frontend: the command line, the build SDK, the backend, a code app | | |
| <a id="pd-package"></a>PD package | A package for Dataverse's Package Deployer, with solution zips and data | `PdPackage` | A nupkg |
| <a id="data-package"></a>Data package | The data files of Dataverse's Configuration Migration tool | `CmtPackage` | |
| <a id="core-package"></a><a id="format-package"></a><a id="source-package"></a><a id="rules-package"></a><a id="storage-package"></a><a id="compatibility-package"></a>Core package, format package, source package, API package, rules package, storage package, compatibility package | The nupkgs of the kernel and the backend, each named after what it holds | | |
| <a id="kernel"></a>Kernel | The C# library in TALXIS/metadata that reads, checks, merges and writes solution metadata | `TALXIS.Platform.Metadata` | The backend |
| <a id="extension"></a>Extension | A library that adds validation rules, format packages, metadata sources or runtime profiles to the kernel through one entry point | | The extension model of a control |
| <a id="seam"></a>Seam | A place where the kernel meets another program, such as the library API, the metadata API or the change feed | | An API package |
| <a id="file-set"></a>File set | The files a format package reads and writes: a folder, files in memory, or an editor's unsaved documents over a folder. A transactional file set discards every write if one fails | | A directory path |
| <a id="text-snapshot"></a>Text snapshot | The text of one file at one moment, immutable, with a stamp that changes with each change of the text. An editor's unsaved document is one. The format package reads every file from one ([FM-15](../design/formats/format-packages.md#fm-15)) | | A metadata snapshot, a parsed XML document |
| <a id="solution-project"></a>Solution project | The project in a repository that builds one solution | | A solution |
| <a id="project-type"></a>Project type | What a project builds, such as a solution, a plug-in assembly or a code component, as its MSBuild property says ([project types](https://github.com/TALXIS/sdk/blob/master/docs/design/project-types.md)) | `ProjectType` | A component type |
| <a id="build-integration"></a>Build integration | The part of the build SDK that knows how to build a solution project and resolve the solution nupkgs it depends on | | A pipeline |
| <a id="build-sdk"></a>Build SDK | The MSBuild SDK that builds solution projects into solution zips and solution nupkgs | | The .NET SDK |
| <a id="template-pack"></a>Template pack | The `dotnet new` templates that create solution projects and component instances, run by `txc workspace component create` | | A solution project |
| <a id="ratchet"></a>Ratchet | A check whose baseline of known violations may only shrink | | A budget |
| <a id="finding"></a>Finding | A review comment that cites one rule anchor | | A diagnostic |
| <a id="hole"></a>Hole | A problem a review finds that no rule covers. It is answered by a new rule or a deliberate "not a rule" | | A gap |
| <a id="pull-request-check"></a>Pull request check | The "Design review" check run: an agent workflow that reviews a pull request against the documents of the base branch | | Continuous integration |
| <a id="talxis-importer"></a>TALXIS importer | TALXIS's importer of data packages, which reads additions to the Configuration Migration tool's format such as `guidswap` | | The Configuration Migration tool, Package Deployer |

## Words never used alone

Checked by the kernel's analyzer in the documents and in type names. A word is accepted only inside one of the phrases
or identifiers listed. Plurals and possessives count. A row with no identifiers holds for prose only.

| Word | Allowed only as | In code, allowed only as |
|---|---|---|
| component | component type, component instance, component element, UI component, code component, React component, root component, component framework | |
| definition | component type definition, composite definition, flow definition, entity definition, attribute definition | `ComponentTypeDefinition`, `CompositeDefinition`, `FlowDefinition`, `ElementDefinition`, `AttributeDefinition` |
| binding | protocol binding, control binding, parameter binding, step binding | `ProtocolBinding`, `ControlBinding`, `ParameterBinding`, `StepBinding` |
| layer | solution layer, system layer, vendor layer, customer layer, user layer, managed layer, unmanaged layer, active layer, layer merge behavior | `ComponentLayer`, `SolutionLayer`, `SystemLayer`, `VendorLayer`, `CustomerLayer`, `UserLayer`, `LayerStack`, `LayerMergeBehavior` |
| merge behavior | layer merge behavior | `LayerMergeBehavior` |
| system | system layer, system solution, system entity, system attribute, system user, system administrator, system customizer, design system, file system, operating system, type system | |
| app | app module, code app, canvas app, Power Apps | `AppModule`, `CodeApp`, `CanvasApp` |
| application | application user, application lifecycle management | `ApplicationUser` |
| model | data model, meta model, query model, extension model, AI model, language model | `DataModel`, `MetaModel`, `QueryModel` |
| type | component type, attribute type, C# type, TypeScript type, project type | |
| element | component element, XML element, HTML element | |
| key | alternate key, primary key, foreign key, identity key, export key, API key | |
| version | solution version, metadata version, package version | |
| stage | pipeline stage, deployment stage, stage for upgrade | |
| owner | record owner, environment owner | |
| snapshot | metadata snapshot, environment snapshot, text snapshot | `MetadataSnapshot`, `EnvironmentSnapshot` |
| change set | OData change set | |
| provider | data provider, metadata provider, entity provider, identity provider, storage provider | `DataProvider`, `MetadataProvider`, `EntityProvider`, `IdentityProvider`, `StorageProvider` |
| package | PD package, npm package, package version, data package, core package, format package, source package, API package, rules package, storage package, compatibility package, generator package, Package Deployer, package manager | `PdPackage`, `CmtPackage`, `NpmPackage` |

## Words not used

| Word | Write instead | Except in |
|---|---|---|
| solution component | component instance | |
| declared component type | configured component type | |
| reference platform | Dataverse | |
| object id | component instance id | |
| model-driven app | app module | |
| intersect table | intersect entity | |
| virtual table | virtual entity | |
| choice column | option set attribute | |
| lookup column | lookup attribute | |
| tables and columns | entities and attributes | |
| form control | control binding | |
| protocol package | API package | |
| system metadata | deployed metadata | |
| effective state | effective metadata | |
| packed solution | solution zip | |
| packaged solution | solution nupkg | |
| solution package | solution zip, or solution nupkg for a nupkg | |
| deployment package | PD package | |
| NuGet package | nupkg | |
| runtime architecture | effective metadata | |
| data layer | data tier | |
| widget | composite | |
