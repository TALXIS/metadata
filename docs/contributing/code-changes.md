# Code changes

A change to the code of a TALXIS repository follows the rules on this page, whether it is made in the kernel, the
command line, the backend or the frontend.

## Rules

- <a id="cod-1"></a>COD-1 DO extend what exists in this repository or those it builds on before adding a helper, a
  C# type, a [validation rule](../platform/glossary.md#validation-rule) or a UI component. A second implementation
  drifts from the first
- <a id="cod-2"></a>COD-2 DO name a breaking change to a public API in the pull request's description. Include the
  matching change for each [consumer](../platform/glossary.md#consumer), or a link to it
- <a id="cod-3"></a>COD-3 DO explain in a comment why the code does what it does, not what it does
- <a id="cod-4"></a>COD-4 CONSIDER deleting code before adding it
- <a id="cod-5"></a>COD-5 DO NOT approximate a behavior of Dataverse that the code lacks; refuse it with an error that
  says so. A success for a skipped effect, for one, lets a caller build on behavior that Dataverse doesn't have

## Related

- [Code rules](../code-rules/enforcement.md): how the kernel's C# code is written
- [Checks in the build](checks-in-the-build.md): what to do when a check blocks a change
- [Using glossary terms](using-glossary-terms.md): how code is named
- [Working across repositories](working-across-repositories.md): the order in which matching changes merge
