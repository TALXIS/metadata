# Where local state lives

A process host keeps some state on the machine between runs, outside the repository. This page says what it keeps,
where, and what a cleaned folder costs.

## How it works

A process host keeps what it fetched from environments, and the solution state of a development environment
([LST-3](#lst-3)), in a temporary folder ([LST-1](#lst-1), [LST-2](#lst-2)). A cleaned folder costs only a rebuild:
captures are fetched again, and the next delivery sends the whole solution
([SYN-6](syncing-with-a-development-environment.md#syn-6)).

## Rules

- <a id="lst-1"></a>LST-1 DO keep what a process host fetches from environments in a temporary folder, never in the
  repository, and rebuild it when the folder was cleaned
- <a id="lst-2"></a>LST-2 DO store everything in that folder under the user account and tenant, environment, connection
  profile, repository and branch it belongs to. Nothing then mixes between them
- <a id="lst-3"></a>LST-3 DO keep the solution state of a development environment in the temporary folder of
  [LST-1](#lst-1), never in the repository

## Related

- [Live environments and captures](../../design/workspace/captures-of-environments.md#captures-of-environments): what is
  fetched from an environment
- [The state of an environment](../../design/changing/state-of-an-environment.md#the-state-of-an-environment): what the
  kernel keeps for the next solution operation
- [Syncing with a development environment](syncing-with-a-development-environment.md#delta-delivery): the deliveries
  that use the solution state
- [Parallel instances and ports](parallel-instances-and-ports.md): the ports of an instance, kept in the user profile
