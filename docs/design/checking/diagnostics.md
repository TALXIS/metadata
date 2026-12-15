# Diagnostics

A [diagnostic](../../platform/glossary.md#solutions-and-metadata) is how the kernel reports a problem: a
diagnostic code, a severity, the component instance concerned and the place in its source. Readers, validation rules and
every other check report the same diagnostics. An editor, the command line and a coding agent then find and fix problems
the same way.

## Example

The main form of tickets binds a control to `sd_prioirty`, an attribute that does not exist:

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
| Diagnostic code | Names the kind of problem and keeps its meaning for good ([contributing](../../platform/contributing.md)) |
| Severity | Error or warning |
| Component instance | The one the problem is about |
| Path | Optional: the [component element](../metadata/component-elements.md) inside it, by its identity |
| Position | A range in the source the component instance was read from |
| Message | Text for people. It may be reworded |
| Fix | Optional: the [workspace edit](../changing/workspace-edits.md) that fixes the problem |

Readers and validation rules report the same C# type, `Diagnostic`.

### Where a position points

At design time a position points into a source file. At run time a diagnostic about a query stored in a record points
into the query text, and names no file.

### Descriptors and severity

Every validation rule has one descriptor: the diagnostic code, the title and the default severity of its diagnostics.
Tools list and document validation rules from their descriptors without running them.

The kernel's severities are error and warning. Build settings and validator options change the severity of a code, so a
team can make a warning fail its build.

## Rules

- <a id="dg-1"></a>DG-1 DO report every problem as a diagnostic with a diagnostic code, its component instance and a
  position with a range in its source. A person or an agent can fix only a problem they can locate
- <a id="dg-2"></a>DG-2 DO report the diagnostics of readers, validation rules and every other check as the one C# type
  `Diagnostic`. A second C# type for results makes every consumer convert, and one of them then drops a field
- <a id="dg-3"></a>DG-3 DO give every validation rule one descriptor with its diagnostic code, title and default
  severity. Without it, tools can't list, document or configure a validation rule without running it
- <a id="dg-4"></a>DG-4 DO name the workspace edit that fixes a diagnostic, where one exists. An editor or an agent then
  applies the fix instead of guessing it
- <a id="dg-5"></a>DG-5 DO use the severities error and warning only, and let build settings and validator options set
  the severity of each code. A team then changes what fails its build without a change to the validation rule
- <a id="dg-6"></a>DG-6 DO NOT decide anything from the message of a diagnostic; decide from its code. Messages are
  reworded, while a code keeps its meaning
- <a id="dg-7"></a>DG-7 DO report each mistake once: one check owns each kind of mistake, and other checks leave it
  alone. Two diagnostics for one mistake hide whether one fix ends both

## Acceptance

- A control binding to an attribute that does not exist is reported at the attribute's name in the form's file, with a
  range
- Validation reports every unresolved reference with its diagnostic code, component instance and position, as data a
  program reads without parsing messages
- A diagnostic about a query stored in a record points into the query text and names no file
- Raising a code to error in the build settings fails the build, with no change to the validation rule

## Related

- [Validation rules](validation-rules.md): the checks that report most diagnostics
- [Component elements](../metadata/component-elements.md): the identity a path uses
- [Workspace edits](../changing/workspace-edits.md): the fixes a diagnostic names
- [Language server](../serving/language-server.md): diagnostics while a file changes
- [Contributing](../../platform/contributing.md): the families of diagnostic codes and their prefixes
- [Query library](../libraries/query.md): the `TXQ` codes of queries
