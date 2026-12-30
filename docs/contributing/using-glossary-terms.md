# Using glossary terms

The terms of every document and of the code have the meanings the [glossary](../platform/glossary.md) gives. One concept
then has one word, in every repository.

## Example

A coding agent names a new C# type `FormDefinition` in the kernel. The build fails with TXA001, because the glossary
allows that word in code only in names such as `ComponentTypeDefinition` ([TRM-2](#trm-2)). The agent renames the
C# type after the glossary's term ([TRM-4](#trm-4)). Adding the name to the analyzer's baseline instead would weaken the
check ([CHK-1](checks-in-the-build.md#chk-1)).

## How it works

The kernel's analyzer checks C# type names and documents against the glossary
([code rules](../code-rules/enforcement.md#enforcement)). The backend runs the same analyzer over its documents, also
before it has code. The frontend's lint rules check its names in code.

## Rules

- <a id="trm-1"></a>TRM-1 DO use each term in the sense the glossary gives, in its full form where a shorter one reads
  two ways
- <a id="trm-2"></a>TRM-2 DO NOT use a word of the glossary's table "Words never used alone" outside its phrases, or a
  word of "Words not used"
- <a id="trm-3"></a>TRM-3 DO add a term to the glossary before using a new word for a concept, and never give a concept
  a second word
- <a id="trm-4"></a>TRM-4 DO name code after the glossary's term, as its column "In code" gives it: C# and
  TypeScript types, members, namespaces, folders and nupkgs. One search then finds the code and the documents
- <a id="trm-5"></a>TRM-5 DO use the names of Dataverse's SDK, Web API, [Client API](../platform/glossary.md#client-api)
  and [code component](../platform/glossary.md#code-component) contract, such as entity, attribute, record, option set,
  `EntityMetadata` and `formContext`, never the UI's table, column, row and choice
- <a id="trm-6"></a>TRM-6 DO use Microsoft's name for Microsoft's product, such as Dataverse or Unified Interface, and a
  TALXIS term only where it covers more than one product

## Related

- [Glossary](../platform/glossary.md): the terms of every repository, and the words never used alone
- [Checks in the build](checks-in-the-build.md): what to do when the analyzer blocks a change
- [Writing style](writing-style.md): the other words that documents avoid
