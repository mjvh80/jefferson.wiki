The if directive can be used for conditional output. If the given expression evaluates to true its contents are output. Otherwise if there is an elif statement or an else statement these are executed and otherwise nothing is output.

***

## Syntax ##

```
$$#if <expr>$$
   ...
$$#elif <expr>$$
   ...
$$#elif <expr>$$
   ...
$$#else$$
   ...
$$/if$$
```

* May be **empty**: **no**
* May be **nested**: **yes**

Here `$$#else` is optional, and `$$#elif$$` can occur 0 or more times. `<expr>` denotes a usual expression evaluated against the current context/scope to a Boolean value.

The if directive does not introduce a new scope.

Note that the *expression* syntax also supports an if *expression*, e.g. consider

```
$$#if Check()$$
  Output if Check() returns true.
$$/if$$
```

*vs*

```
$$if Check() 'output if Check() returns true' /$$
```

## Notes
* The \#if directive allows for variables to not exist. E.g. `#$$ if UNKNOWN $$` won't throw an exception. This is useful in tandem with `#define`.