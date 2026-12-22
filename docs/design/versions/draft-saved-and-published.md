# Draft, saved and published

A change to metadata doesn't reach everyone at once. Its state, a draft, a saved change or a published metadata version,
decides who reads it.

## How it works

### The states of a change

A change passes through up to three states:

| State | Example | Who reads it |
|---|---|---|
| [Draft](../../platform/glossary.md#draft) | An editor's unsaved text | The language features of that editor only |
| [Saved change](../../platform/glossary.md#saved-change) | A saved file, an applied call to the backend's API, an applied workspace edit | The change feed, and through it the frontend's live preview and a runtime that follows saved changes |
| [Published metadata version](../../platform/glossary.md#published-metadata-version) | The metadata version that the name "published" points to | A runtime in production |

Dataverse has the last two: a saved change is what it calls an unpublished change, and its publish makes the change take
effect ([O10](../changing/solution-operations.md#how-dataverse-does-it)).

What a runtime follows is a setting ([PUB-2](#pub-2)), like the choice between a development and a production
environment. The production setting also brings the optimizations of production.

### Published and unpublished

An environment holds published metadata and, in its unmanaged layer, changes that wait to be published
([L21](#how-dataverse-does-it)). Publishable component types are some
[platform component types](../../platform/glossary.md#platform-component-type), such as forms and views, and
configured component types whose entity says so
([O10 and O21](../changing/solution-operations.md#how-dataverse-does-it)). Dataverse's metadata API answers with the
published state unless the caller asks for the unpublished changes (E01).

## Rules

- <a id="pub-1"></a>PUB-1 DO publish by moving the name "published" to a metadata version, and send one event to the
  change feed for it. Roll back by moving the name back
- <a id="pub-2"></a>PUB-2 DO make what a runtime follows a setting: saved changes when working or debugging locally,
  only the published metadata version in production
- <a id="pub-3"></a>PUB-3 DO keep the published and the unpublished state of a component instance apart where a metadata
  source holds both. Answer the published state by default, and the unpublished state to a caller that asks for it, as
  `RetrieveAsIfPublished` does (E01)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| E01 | The metadata API returns published metadata. With `RetrieveAsIfPublished`, it includes unpublished changes as they would look once published | Documentation: [retrieve published metadata](https://learn.microsoft.com/power-apps/developer/data-platform/best-practices/work-with-metadata/retrieve-published-metadata) |
| L21 | An unmanaged change to a publishable component instance is held as an unpublished record above the published one until it is published ([O10](../changing/solution-operations.md#how-dataverse-does-it), [L13](../changing/solution-operations.md#how-dataverse-does-it)) | Observed |

## Acceptance

- For an environment read with an unpublished change, the default answer equals what its metadata API returns. The
  answer with unpublished changes equals what `RetrieveAsIfPublished` returns

## Related

- [The change feed](change-feed.md): how saved changes and publishes reach the consumers
- [Metadata versions](metadata-versions.md): the states that the name "published" points to
- [From an edit to the screen](../../platform/local-development/from-edit-to-screen.md): how a running development
  environment applies a saved change
- [Solution operations](../changing/solution-operations.md): publish in an environment
- [Metadata API](../apis-and-tools/metadata-api.md): the published and the unpublished state for callers
