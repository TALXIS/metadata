# What a workspace can answer

Coverage says which questions the metadata loaded into a [workspace](workspace.md) can answer. Each loaded solution
records what it covers.

## How it works

A lookup in a workspace answers found, not found or unknown. Unknown means that the loaded metadata does not cover the
question. A solution it depends on may lie outside the workspace, or a metadata-only solution nupkg or a
[capture](captures-of-environments.md#captures-of-environments) may hold only part of a solution.

## Rules

- <a id="cov-1"></a>COV-1 DO answer "not found" only when the workspace covers the question, and "unknown" otherwise. A
  report that something does not exist, when its solution was not loaded, sends a person after a false error
- <a id="cov-2"></a>COV-2 DO NOT certify a workload as sound when one of its checks got the answer unknown. A check that
  passed on partial metadata can still fail at import

## Related

- [Workspace](workspace.md): the solutions that a workspace holds
- [Captures of environments](captures-of-environments.md#captures-of-environments): metadata of a live environment that
  fills in what a workspace lacks
- [Solution nupkgs](solution-nupkgs.md): how a metadata-only solution nupkg records what it covers
- [Validation rules](../checking/validation-rules.md): how a check reports incomplete coverage
