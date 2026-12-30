# Single ownership

Duplication is the main defect in this repository's code: an agent that can't find the existing helper writes a new one
([COD-1](../contributing/code-changes.md#cod-1)). These rules give each piece of knowledge one home.

## Rules

- <a id="own-1"></a>OWN-1 DO give every piece of knowledge one home, in the lowest tier that may know it. A rule of the
  solution framework, a fact about Dataverse, a detail of a file layout and a helper each have one
- <a id="own-2"></a>OWN-2 DO ban a low-level API that invites a second implementation everywhere but in its home. Banned
  this way: reading files, loading XML, comparing names and component instance ids, normalizing identifiers, resolving
  labels, detecting line endings and encodings
- <a id="own-3"></a>OWN-3 DO NOT clone code. Bodies that are the same once identifier names and literals are ignored
  fail the build within a nupkg, and a check across nupkgs
- <a id="own-4"></a>OWN-4 DO NOT keep dead code or compatibility shims: an unused member is an error, and code that
  nothing calls is deleted. An agent reads dead code as an example and copies it
- <a id="own-5"></a>OWN-5 DO share fixtures and builders between tests, so that a test states only what is particular to
  it

## Related

- [Enforcement](enforcement.md#enforcement): the checks behind the code rules
- [Code changes](../contributing/code-changes.md): what every TALXIS repository asks of a change to code
- [Nupkgs](../design/structure/nupkgs.md): the tiers, and what each may know
- [Classes and folders](classes-and-folders.md#classes-and-folders): where the code of one component type is
