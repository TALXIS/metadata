# Classes and folders

The kernel's C# code has one class for each job and one folder for each component type, so that a name tells where its
code is.

## Rules

- <a id="clf-1"></a>CLF-1 DO give a class one job for one component type: it reads, writes or checks. Limits on the
  size, complexity and coupling of a C# type and a method check it
- <a id="clf-2"></a>CLF-2 DO keep interfaces small: what only some component types have, such as merging or
  component elements, is an interface of its own
- <a id="clf-3"></a>CLF-3 DO define in the core package the C# types that formats, metadata sources and runtime profiles
  implement, and take implementations as arguments, never looking one up. The reference graph check keeps the
  core package from depending on any of them
- <a id="clf-4"></a>CLF-4 DO name the folder and the namespace of a component type after it, in the plural, such as
  `Entities`. Use the same folder name in every nupkg. An analyzer checks that each namespace matches its folder. One
  name then finds the reader, the writer and the validation rules of a component type
- <a id="clf-5"></a>CLF-5 DO keep the component types of subcomponents, and component elements, in the folder of their
  parent component type, such as attributes under `Entities`
- <a id="clf-6"></a>CLF-6 DO NOT use static abstract members in the core package. They need .NET 7 or later, and the
  core package also targets netstandard2.0 and net462

## Related

- [Component types](../design/metadata/component-types-in-csharp.md#one-folder-for-each-built-in-component-type): one
  folder for each component type, and no branching on it
- [Nupkgs](../design/structure/nupkgs.md): the tiers that the interfaces of the core package serve
- [Single ownership](single-ownership.md#single-ownership): one home for each piece of knowledge
- [Enforcement](enforcement.md#enforcement): the checks behind the code rules
