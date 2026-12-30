# References from outside a solution

Documents outside a solution refer to component instances too. An acceptance test names an app module, a tab or an
attribute. A script or a plug-in names an entity and its attributes. A description of a business process names the
component instances that carry it out.

## Example

In the [support desk](../purpose.md#example), renaming `sd_priority` also renames it in an acceptance test that names
it.

## How it works

Code outside the kernel finds each such reference in its document. It hands the kernel the document, the position and
the identity of the component instance, and the kernel resolves the reference against the effective metadata.

## Rules

- <a id="dpo-1"></a>DPO-1 DO report a reference from outside a solution that resolves to nothing as a diagnostic at its
  position in its document
- <a id="dpo-2"></a>DPO-2 DO include references from outside a solution in impact analysis and in renames
- <a id="dpo-3"></a>DPO-3 DO NOT make the kernel read the format of a document outside a solution. Each format would add
  a parser to the kernel

## Acceptance

- A step of an acceptance test that names an attribute that does not exist is reported before the test runs

## Related

- [Dependency graph](dependency-graph.md): the references inside solutions, impact and renames
- [Diagnostics](../checking/diagnostics.md): how a problem and its position are reported
- [Code generation](../apis-and-tools/code-generation.md): code that refers to component instances
