# The state of an environment

For an environment the kernel keeps what the next
[solution operation](../../platform/glossary.md#solutions-and-metadata) needs: its
[solution state](../../platform/glossary.md#solution-state).

## How it works

For each installed solution, the solution state is its solution version, its solution layers and the content it was
installed from. With the content an upgrade knows what to delete, and an uninstall restores what lies beneath. An update
or an upgrade can then process only the component instances that changed, as Dataverse does for managed solutions (O15).

For a development environment, the kernel also keeps the content hashes of what
[delta delivery](https://github.com/TALXIS/cli/blob/master/docs/design/environments/syncing-with-a-development-environment.md)
last sent there
([LST-3](https://github.com/TALXIS/cli/blob/master/docs/design/local-stack/where-local-state-lives.md#lst-3)). They only
keep the next delivery minimal, and nothing else depends on them.

## Rules

- <a id="est-1"></a>EST-1 DO keep, for each environment, the state that the next solution operation needs, as a value
  that a process host saves and loads

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| O15 | An update or an upgrade of a managed solution compares the incoming solution with the copy of the previous solution version that the environment keeps. It processes only the component instances that are new or changed; an upgrade still deletes what the new solution version lacks. A first install, the import of a holding solution and every unmanaged import skip the comparison. Overwrite Customizations turns it off, as do texts in a language that the environment has and the previous import lacked, and a kept copy that is missing or of another solution version. Configured component types are always compared; Dataverse enables the comparison of built-in component types one by one. Where the comparison meets an error, the import processes every component instance instead, so the comparison never fails an import | Observed: [making solution imports fast](https://blog.networg.com/making-solution-imports-fast/) |

## Related

- [Solution operations](solution-operations.md): the operations that read this state and change it
- [Syncing with a development environment](https://github.com/TALXIS/cli/blob/master/docs/design/environments/syncing-with-a-development-environment.md)
  in TALXIS/cli: the deliveries whose content hashes are kept
- [Where local state lives](https://github.com/TALXIS/cli/blob/master/docs/design/local-stack/where-local-state-lives.md)
  in TALXIS/cli: the folder that holds the state on a developer's machine
- [Metadata versions](../versions/metadata-versions.md): the content hash of a component instance
