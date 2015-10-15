Variable binding is the process of binding a name to a value given a typed context value. By default Jefferson looks up names against the current context (aka "this"). This process can be controlled by implementing `IVariableBinder`. Implementing this interface implements 3 operations:

1. read a variable
2. write a variable
3. delete a variable

For an example see [`IndexerVariableBinder`](https://github.com/mjvh80/jefferson/blob/master/Jefferson.Core/Binders/IndexerVariableBinder.cs), which implements reading and writing by using an indexer on the context class (e.g. using a `Dictionary<,>`).

Variable binders are also used internally to support Jefferson functionality. For example the `#block` directive adds a binder to establish a block scope.

Note that e.g. the `#let` directive does not *write* variables but uses an internal store to bind a name to value and as such only implements the *read* operation.

The *delete* operation is currently only used by the `#undef` directive.