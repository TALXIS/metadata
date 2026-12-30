# Managed and unmanaged builds

A managed and an unmanaged [solution zip](../../platform/glossary.md#code-structure) are packed from the same source
files. A form that managed and unmanaged exports hold alike then needs only one file.

## How it works

A folder extracted as both managed and unmanaged holds a second file with the suffix `_managed` where the two exports
differ (F18, F19). An older extract held a form with a managed layer beneath twice: a whole copy, and the difference in
its `_managed` file (F29). A form's managed and unmanaged exports hold the same difference
([M38](../platform-component-types/form-differences-in-a-workspace.md#how-dataverse-does-it)), so one file per form is
enough.

| In the source files | Holds |
|---|---|
| `Entities/sd_ticket/FormXml/main/{form id}_managed.xml` | The main form of tickets: whole in the solution that creates it, a difference in a solution above it |
| `Other/Solution.xml` | `Managed` 2, so SolutionPackager packs a managed solution zip from the files (F31) |

The build packs from these files a managed solution zip for test and production, or an unmanaged one from a staging copy
([MUB-3](#mub-3)). The choice is a parameter of the build (F30).

## Rules

- <a id="mub-1"></a>MUB-1 DO load a form from its `_managed` file where one exists, and from its other file otherwise.
  Report a form that both files hold, and load it once (F29)
- <a id="mub-2"></a>MUB-2 DO take managed or unmanaged as a parameter of the pack, and never change a source file to
  switch between them (F30)
- <a id="mub-3"></a>MUB-3 DO pack an unmanaged solution zip from a staging copy that also holds each form's `_managed`
  file under its plain file name. SolutionPackager leaves the form out otherwise (F32)

## How Dataverse does it

| Id | Behavior | [Evidence](../../contributing/recording-dataverse-behavior.md#evidence) |
|---|---|---|
| F18 | With `/packagetype:Both`, SolutionPackager extracts the unmanaged and the managed solution zip of one solution into one folder and keeps their differences. Packing that folder makes either solution zip, or both. Packing it without `/packagetype` makes only the unmanaged solution zip | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#managed-and-unmanaged-solutions) |
| F19 | Where the two differ, such a folder holds a second file with the suffix `_managed`, such as `Other/Solution_managed.xml` and `Other/SiteMap_managed.xml`. This happens for the solution manifest, the files of an entity, the sitemap, app modules and app module sitemaps. Packing the managed solution zip takes the `_managed` file where one exists. The option `useUnmanagedFileForMissingManaged` of `pac solution pack` packs the managed solution zip from the unmanaged file where there is no `_managed` one, for forms, app modules and app module sitemaps | Documentation for the option: [pac solution pack](https://learn.microsoft.com/power-platform/developer/cli/reference/solution#pac-solution-pack); the list of `_managed` files is assumed |
| F29 | Source files from which managed solution zips are packed can hold a form only as its `_managed` file: whole where the form has no managed layer beneath, a difference otherwise. An extract of both kinds made while an unmanaged export still wrote such a form whole holds it twice: whole in the file without the suffix, the difference in the `_managed` file | Observed |
| F30 | SolutionPackager turns no solution zip into one of the other kind; only an import into Dataverse and an export of the other kind can. It packs either kind from one folder: `/packagetype` chooses. A solution project chooses with `SolutionPackageType`, or else by its build configuration, Debug unmanaged and Release managed | Documentation: [SolutionPackager tool](https://learn.microsoft.com/power-platform/alm/solution-packager-tool#managed-and-unmanaged-solutions), [solution projects](https://learn.microsoft.com/power-platform/alm/component-framework#package-and-deploy-a-code-component) |
| F31 | `Managed` in `Other/Solution.xml` is 0 for an unmanaged solution and 1 for a managed one. SolutionPackager packs a managed solution zip from source files whose `Solution.xml` says 2. With 0 it complains | Observed |
| F32 | Packing an unmanaged solution zip from a folder that holds a form only as its `_managed` file succeeds, and leaves the form out. The zip then holds an empty `FormXml` XML element. With `Managed` 1 in `Other/Solution.xml`, the unmanaged pack fails with exit code 2 and no message | Observed: recording of 9.2.26112, 2026-12, SolutionPackager run through txc |

## Acceptance

- A folder extracted with `/packagetype:Both` loads the managed solution from its `_managed` files where they exist, and
  the unmanaged one from its other files. A form loads once, from its `_managed` file (MUB-1)
- Source files with one file for each form pack into a managed and an unmanaged solution zip, with no file changed
  between builds. Dataverse imports both

## Related

- [SolutionPackager layout](solutionpackager-layout.md#the-solutionpackager-folder): where the folder holds each
  component type
- [Format packages](format-packages.md): how a format package reads and writes the folder
- [Writing back](writing-back.md): which file of a form a change writes
- [Build steps](../apis-and-tools/build-steps.md#what-a-build-changes): what else a build decides
- [As developed and as installed](../layering/as-developed-and-as-installed.md#as-developed-and-as-installed):
  managed layers and the unmanaged layer
