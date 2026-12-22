# Comparing states

The kernel compares two states of the metadata, such as the source files and an environment, and answers with what
differs. Reviews, drift, upgrade previews and delta delivery all use the same comparison.

## How it works

Any two states that resolve to effective metadata can be compared. A state is a working tree, a commit, a
package version of a solution nupkg, an environment or a metadata snapshot. The result is a metadata delta in
component instances and component elements, not lines of text. Both states are compared with the same build parameters
applied ([what a build changes](../apis-and-tools/build-steps.md#what-a-build-changes), [CMP-2](#cmp-2)). A stamped
solution version or a publisher that the project sets is then no drift.

| Use | States compared |
|---|---|
| Review | The base and the head of a pull request |
| Drift | The source files and an environment |
| Upgrade preview | The installed solution version of a solution and the next one |
| Delta delivery | The state to deliver and the state last delivered ([state of an environment](../changing/state-of-an-environment.md#the-state-of-an-environment)) |

## Rules

- <a id="cmp-1"></a>CMP-1 DO compare states from different metadata sources, such as a commit with an environment or a
  solution nupkg with a working tree
- <a id="cmp-2"></a>CMP-2 DO compare two states, as for drift or a pull, only with the same build parameters applied to
  both. A stamped solution version would otherwise show as drift
- <a id="cmp-3"></a>CMP-3 DO name in the result of a comparison every component type it could not compare, and fail
  where the caller asks for a complete one. A comparison that skips a component type in silence reports no drift where
  there is some

## Related

- [Metadata versions](metadata-versions.md): the metadata delta that a change gives without a comparison
- [Captures of environments](../workspace/captures-of-environments.md): the environment's side when drift is looked for
- [Delta solutions](../changing/delta-solutions.md): a metadata delta made into a solution
- [Syncing with a development environment](https://github.com/TALXIS/cli/blob/master/docs/design/environments/syncing-with-a-development-environment.md)
  in TALXIS/cli: deliveries and pulls
- [Metadata snapshots](../formats/metadata-snapshots.md): a state of the metadata saved as files
