# Public API

The public API of a [nupkg](../design/structure/nupkgs.md) is what other repositories, extensions and the kernel's other
nupkgs build on. These rules keep it small, documented and compatible from one release to the next.

## Rules

- <a id="api-1"></a>API-1 DO keep a member internal unless it is meant to be used
- <a id="api-2"></a>API-2 DO list the public surface of every nupkg in a file in the repository. A change to it is then
  a line in the diff
- <a id="api-3"></a>API-3 DO label every public API as stable, preview or experimental
- <a id="api-4"></a>API-4 DO NOT make an undeclared incompatible change to a stable API. A check compares each nupkg
  with its previous release and fails on one
- <a id="api-5"></a>API-5 DO announce the removal of a stable API one release ahead, with its replacement
- <a id="api-6"></a>API-6 DO document every public member: a public member without a documentation comment is an error
- <a id="api-7"></a>API-7 DO make a C# type sealed and read-only unless it holds options. Unsealing it or adding a
  setter later is compatible, while the reverse breaks consumers
- <a id="api-8"></a>API-8 DO NOT remove or renumber a value of an enum; only add values
- <a id="api-9"></a>API-9 DO NOT let a production assembly see the internals of another. What one nupkg needs from
  another is public API, the same that an extension gets. A test over `InternalsVisibleTo` checks it

## Related

- [Nupkgs](../design/structure/nupkgs.md): the nupkgs whose public API this is
- [Extensions](../design/structure/extensions.md): code outside the kernel that uses the same public API
- [Enforcement](enforcement.md#enforcement): the checks behind the code rules
- [Single ownership](single-ownership.md#single-ownership): one home for each piece of knowledge
