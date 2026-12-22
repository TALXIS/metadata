# Parallel instances and ports

Several folders of one machine can each run the local stack at the same time. This page says how the command line tells
them apart, and how each is reached.

## How it works

Several agents may work on one machine, each in a folder of its own. Each folder that runs the local stack is one
instance ([INS-2](#ins-2)). Its listeners take free ports the first time it starts, and keep them on later starts while
they are free ([INS-1](#ins-1)). Dataverse's SDK for .NET ignores the port in the address it is given
([microsoft/PowerPlatform-DataverseServiceClient#523](https://github.com/microsoft/PowerPlatform-DataverseServiceClient/issues/523)).
So each instance gets a host name of its own. The command line sends its own calls, and those of the tools it starts, to
the instance's port through a proxy setting ([INS-3](#ins-3), BLA-1 in TALXIS/backend). An agent finds its instance's
addresses in the JSON output of the command line's status command.

## Rules

- <a id="ins-1"></a>INS-1 DO give an instance's listeners free ports at its first start, record them in the user
  profile, and keep them on later starts while free. An address that changes on every start breaks what tools and
  browsers keep
- <a id="ins-2"></a>INS-2 DO name an instance by a hash of its folder's real path, labeled with the folder's name or a
  given one, never by Git. People use other source control, or lay out folders in other ways
- <a id="ins-3"></a>INS-3 DO route the command line's SDK client and every tool it starts to an instance through a proxy
  setting for the instance's host name only, and leave every other host's proxy setting as it is. Dataverse's SDK for
  .NET ignores the port, and a proxy setting needs no administrator, certificate or network

## Acceptance

- Two agents in two folders of one machine each run an instance on free ports, and the status command gives each its own
- An instance that is stopped and started again has the same addresses
- Package Deployer, started by the command line, imports a PD package into an instance with no administrator step

## Related

- [Running the local stack](running-the-local-stack.md#the-development-loop): what an instance runs, and the launch lock
- [Where local state lives](where-local-state-lives.md): the other state a process host keeps on the machine
- [Local environment](../glossary.md#local-environment): what answers at an instance's addresses
