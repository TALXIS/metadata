# Dataverse access library

The Dataverse access library signs in to Dataverse and talks with it. The command line and every
[process host](../../platform/glossary.md#user-interface) share this one library.

## How it works

The source package of live environments reads Dataverse through this library. The core package depends on none of
Dataverse's APIs ([NP-2](../structure/nupkgs.md#np-2)), and this library depends on nothing else in this repository. A
process host that works only against Dataverse, as the command line does for a user without source files, needs no
workspace and no other nupkg of the kernel.

## Rules

- <a id="dva-1"></a>DVA-1 DO sign in to and talk with Dataverse only through one library of this repository, which the
  command line and every process host share. A second implementation drifts from the first

## Related

- [Captures of environments](../workspace/captures-of-environments.md#captures-of-environments): what the kernel reads
  from an environment
- [Nupkgs](../structure/nupkgs.md): the tiers, and why the core package depends on no Dataverse SDK
- [Command line and build](../apis-and-tools/command-line-and-build.md): the process hosts that developers and agents
  run most
- [Syncing with a development environment](https://github.com/TALXIS/cli/blob/master/docs/design/environments/syncing-with-a-development-environment.md)
  in TALXIS/cli: what is delivered to an environment and pulled from it, and by which commands
  ([SYN-3](https://github.com/TALXIS/cli/blob/master/docs/design/environments/syncing-with-a-development-environment.md#syn-3))
