# Syncing with a development environment

Syncing keeps a development environment and the source files of a workload in step. A delivery sends the environment
what changed in the source files, and a pull brings the environment's state back to them.

## How it works

### Development environments

Each developer has a development environment of their own. A development environment that several developers share gets
no special support, and the design doesn't optimize for it.

### Delta delivery

A development environment needs only what changed. An import takes as long for one changed form as for the whole
solution (V03). So a delivery imports once for all its changes, and publishes only the entities they touch. Delta
delivery sends a solution that holds only the changed component instances
([delta solutions](../../design/changing/delta-solutions.md)). A delivery uses the environment commands of the command
line (`txc env`), such as solution import, publish and export ([SYN-3](#syn-3)).

A delivery overwrites what was changed in the environment ([SYN-2](#syn-2)).

### Pull

A pull overwrites the source files with what the environment holds, and Git then shows the difference and merges it
([SYN-4](#syn-4)). Before a pull, the command line can list what the pull would overwrite, changing nothing
([SYN-5](#syn-5)).

## Rules

- <a id="syn-1"></a>SYN-1 DO NOT deliver a metadata delta outside a development environment. Test and production get
  whole solution versions through [solution operations](../../design/changing/solution-operations.md)
- <a id="syn-2"></a>SYN-2 DO NOT compare a development environment with the source files before a delivery, or merge
  their changes part by part. The delivery overwrites the environment's own unmanaged changes, and the only merges are
  Dataverse's import and Git's
- <a id="syn-3"></a>SYN-3 DO NOT write a component instance to an environment through the Web API; deliver and read only
  through the environment commands of the command line
- <a id="syn-4"></a>SYN-4 DO overwrite the source files with the state of the environment on a pull, and leave showing
  and merging the difference to Git. Stop before overwriting a file with uncommitted changes, as `git pull` does
- <a id="syn-5"></a>SYN-5 DO let a pull first list the files it would overwrite and what changes in each, and change
  nothing. A pull overwrites, and nothing merges before Git
- <a id="syn-6"></a>SYN-6 DO deliver the whole solution to a development environment whose solution state is lost

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| V03 | In a development environment, an import of an unmanaged solution took 16 to 26 s, whether it held the whole solution or one changed form. `PublishXml` for one entity took 2.9 s, and `PublishAllXml` 11.2 s. An export of the whole solution took 16 s, and of a temporary solution holding one form 24 s | Observed: recording of 9.2.26112, 2026-12, medians of three runs |
| V04 | The records of component instances carry `versionnumber`, which every change moves, and every import moves too, also where nothing changed. A form has no `modifiedon`. Change tracking works for forms and views; for forms, only published changes appear in it. Unpublished changes to forms, sitemaps and app modules are read only through `RetrieveUnpublished` and `RetrieveUnpublishedMultiple`; ordinary reads, the solution layers and an export give the published state | Observed: recording of 9.2.26112, 2026-12 |
| V05 | Two exports of an unchanged solution, a minute apart or around an import of the same solution, extract to byte-identical files. The zip files differ in the times of their entries | Observed: recording of 9.2.26112, 2026-12 |

## Acceptance

- A change to one component instance reaches a development environment as an import of that component instance alone

## Related

- [Delta solutions](../../design/changing/delta-solutions.md): how a metadata delta becomes the solution that a delivery
  imports
- [Comparing two states](../../design/versions/comparing-states.md#how-it-works): drift between the source files and an
  environment
- [Solution operations](../../design/changing/solution-operations.md): how whole solution versions reach test and
  production
- [Where local state lives](where-local-state-lives.md): where the solution state of a development environment is kept
