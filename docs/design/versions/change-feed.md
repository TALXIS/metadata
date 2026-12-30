# The change feed

The change feed is the [metadata deltas](../../platform/glossary.md#solutions-and-metadata) of saved changes in order,
and an event for each publish. A consumer follows it to keep its copy of the metadata current.

## Example

In the [support desk](../purpose.md#example), a developer changes the display name of `sd_priority`, and the kernel
builds metadata version 42 ([metadata versions](metadata-versions.md#example)). The language server checks again only
what reads that attribute, such as the main form of tickets. The metadata API answers "what changed since 41" with the
attribute. The backend's data service finds no database schema change.

## How it works

| Consumer | Turns a metadata delta into |
|---|---|
| Language server | Refreshed diagnostics |
| [Metadata API](../apis-and-tools/metadata-api.md) | A new metadata version stamp, and the answer to "what changed since" |
| Data service of the backend | Database schema changes |

The change feed follows Dataverse's metadata change tracking (V01). A caller presents the metadata version stamp it has,
and receives what was added or changed and the ids of what was deleted. A metadata version is kept while a reader holds
it. A caller whose metadata version is no longer kept gets Dataverse's error for an expired stamp, and loads everything
again (V02).

## Rules

- <a id="cf-1"></a>CF-1 DO NOT send a draft to the change feed. It serves only the language features of its editor
- <a id="cf-2"></a>CF-2 DO send a saved change to the change feed as atomic changes, one for each component instance and
  component element it changes

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| V01 | `RetrieveMetadataChanges` with a `ClientVersionStamp` returns the metadata added or changed since then. With `DeletedMetadataFilters` it also returns the ids of deleted metadata | Documentation: [cache schema data](https://learn.microsoft.com/power-apps/developer/data-platform/cache-schema-data#detect-changes) |
| V02 | Dataverse keeps changes for `Organization.ExpireSubscriptionsInDays`, 90 days by default. An older stamp gets the error `ExpiredVersionStamp` (`0x80044352`), and the caller loads everything again | Documentation: [cache schema data](https://learn.microsoft.com/power-apps/developer/data-platform/cache-schema-data#manage-expired-cache) |

## Acceptance

- A consumer of the change feed can derive every database schema change between two metadata versions

## Related

- [Metadata versions](metadata-versions.md): how a change builds a metadata version and its metadata delta
- [Draft, saved and published](draft-saved-and-published.md): which changes reach the change feed
- [Metadata API](../apis-and-tools/metadata-api.md): metadata version stamps and "what changed since" for callers
- [Language server](../apis-and-tools/language-server.md): diagnostics refreshed from the change feed
