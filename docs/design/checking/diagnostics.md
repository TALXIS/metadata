# Diagnostics

A [diagnostic](../../platform/glossary.md#solutions-and-metadata) is how the kernel reports a problem: a
diagnostic code, a severity, the component instance concerned and the place in its source. Readers, validation rules and
every other check report the same diagnostics.

## Example

In the [support desk](../purpose.md#example), the main form of tickets binds a control to `sd_prioirty`, an attribute
that does not exist:

| Part | Value |
|---|---|
| Diagnostic code | The `TXM` code for a reference that resolves to nothing |
| Severity | Error |
| Component instance | The main form of tickets |
| Path | Tab "Details", section "Triage", the control binding of `sd_prioirty` |
| Position | The form's file, line 42, columns 31 to 41 |
| Fix | The workspace edit that binds the control to `sd_priority` |

## How it works

### What a diagnostic holds

| Part | Meaning |
|---|---|
| Diagnostic code | Names the kind of problem and keeps its meaning for good ([DCO-3](../../contributing/diagnostic-codes.md#dco-3)) |
| Severity | Error or warning |
| Component instance | The one the problem is about |
| Path | Optional: the [component element](../metadata/component-elements.md) inside it, by its identity |
| Position | A range in the source the component instance was read from |
| Message | Text for people. Its wording can change |
| Fix | Optional: the [workspace edit](../changing/workspace-edits.md) that fixes the problem |

### Where a position points

At design time a position points into a source file. At run time a diagnostic about a query stored in a record points
into the query text, and names no file.

A problem in what a build produced, such as a code component's bundle, points to the span in the source files that
produced it ([DG-8](#dg-8)). The build's copy of the source files and its output are never a position.

### Descriptors

A descriptor holds the diagnostic code, the title and the default severity of one validation rule's diagnostics. Tools
list, document and configure validation rules from their descriptors without running them.

## Rules

- <a id="dg-1"></a>DG-1 DO report every problem as a diagnostic with a diagnostic code, its component instance and a
  position with a range in its source
- <a id="dg-2"></a>DG-2 DO report the diagnostics of readers, validation rules and every other check as the one C# type
  `Diagnostic`
- <a id="dg-3"></a>DG-3 DO give every validation rule one descriptor with its diagnostic code, title and default
  severity
- <a id="dg-4"></a>DG-4 DO name the workspace edit that fixes a diagnostic, where one exists
- <a id="dg-5"></a>DG-5 DO use the severities error and warning only, and let build settings and validator options set
  the severity of each code
- <a id="dg-6"></a>DG-6 DO NOT decide anything from the message of a diagnostic; decide from its code
- <a id="dg-7"></a>DG-7 DO report each mistake once: one check owns each kind of mistake, and other checks leave it
  alone. Two diagnostics for one mistake hide whether one fix ends both
- <a id="dg-8"></a>DG-8 DO report a problem in what a build produced at the span in the source files that produced it. A
  person fixes the source files, and the next build replaces its copy and output

## Acceptance

- The control binding of the example is reported at the attribute's name in the form's file, with a range
- Validation of the support desk reports every reference that resolves to nothing, of every kind, each with its
  component instance and position
- A diagnostic about a query stored in a record points into the query text and names no file

## Related

- [Validation rules](validation-rules.md): the checks that report most diagnostics
- [Component elements](../metadata/component-elements.md): the identity a path uses
- [Workspace edits](../changing/workspace-edits.md): the fixes a diagnostic names
- [Language server](../apis-and-tools/language-server.md): diagnostics while a file changes
- [Diagnostic codes](../../contributing/diagnostic-codes.md): the families of diagnostic codes and their prefixes
- [Query diagnostic codes](../libraries/query-diagnostic-codes.md#query-diagnostic-codes): the `TXQ` codes of queries
