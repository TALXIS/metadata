# Delta solutions

[Delta delivery](https://github.com/TALXIS/cli/blob/master/docs/design/environments/syncing-with-a-development-environment.md)
sends a development environment, and no other
([SYN-1](https://github.com/TALXIS/cli/blob/master/docs/design/environments/syncing-with-a-development-environment.md#syn-1)),
a solution that holds only the changed component instances. The kernel makes this delta solution from a
[metadata delta](../../platform/glossary.md#solutions-and-metadata).

## How it works

Dataverse accepts a solution that holds part of an entity ([O12](solution-operations.md#how-dataverse-does-it)). An
import leaves alone what the solution doesn't hold ([O13](solution-operations.md#how-dataverse-does-it)), and
unmanaged changes take effect only when published ([O10](solution-operations.md#how-dataverse-does-it)).

## Rules

- <a id="dlt-1"></a>DLT-1 DO turn a metadata delta into a solution of only the changed component instances, in the shape
  Dataverse accepts for an update. Send two lists with it: the component instances to delete and those to publish. Carry
  a form as a difference; the import replaces the environment's own unmanaged changes to the form either way
  ([M19](../platform-component-types/form-merging.md#how-dataverse-does-it))

## Related

- [Syncing with a development environment](https://github.com/TALXIS/cli/blob/master/docs/design/environments/syncing-with-a-development-environment.md)
  in TALXIS/cli: when a delta solution is delivered, and pulls
- [Comparing states](../versions/comparing-states.md): where the metadata delta of a delivery comes from
- [The state of an environment](state-of-an-environment.md): what the last delivery sent
- [Solution operations](solution-operations.md): the import and the publish of a solution
