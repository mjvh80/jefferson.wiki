Jefferson looks for `$$ expr $$` in text files. Expressions follow mostly C# expressions. Some differences are documented here.

Names are resolved against a current context object, "this", or can be looked up in e.g. a key-value store if a *variable binder* is used. By default if a name cannot be resolved an exception is thrown. This behaviour can be controlled using the syntax

```
$$? UNKNOWN + 1 $$
```

Here no exception is thrown and the variable resolves to null which (in this case) is converted to 0.

Expressions can be commented out using `// ..` syntax, `/* ... */` is **not** supported right now. This means you can also comment out a directive by using `$$//#define .... /$$`.

In template expressions the *namespaces* `$x` where `x` is a digit can be used to move up the "scope chain". Here `$0 == this`, `$1` is the parent scope etc. Note that whenever any name `foo` is resolved the context/scope chain is always walked from current to top level until a binding is found. If that is not possible an error is thrown.

## Extensions to C# Syntax ##

#### Regex Literals ####
Jefferson supports regex literals of the form `/regex/flags`. The regular expression syntax used is standard .NET. Flags supported include:

* i: match case insensitive (note: this may be the default depending on settings)
* g: global match
* todo

#### =~ and !~ operators ####
For example `foobar =~ /BAR/i` evaluates to true. `!~` negates.

#### and / or ####
`&&` and `||` have aliases `and` and `or`, in particular because they're nicer to use from within an XML document.

#### strings ####
Jefferson supports single quoted strings as an alternative to double quotes. As such the char literal is not supported.
Jefferson uses backtick `` ` `` as escape character, not `\`.

#### if else ####
Jefferson supports if *expressions*. Syntax is `if (predicate) ... else ...`.

#### symbols ####

Some symbols such as ∞, π, ≤ and ≥ are also supported. Use e.g. [SymWin](https://github.com/mjvh80/SymWin) to enter these easily. ∞ can be useful if e.g. supported for ordering components, it currently maps to `Double.PositiveInfinity`.

## Type Coercion ##
Type coercion is more flexible than C#. In particular the following implicit conversions are performed:

* strings parse to enums
* numbers are always widened sometimes with some loss of precision
* null and 0 (including struct defaults) are considered false anything else true
* 'null' literal is converted to null of the right type where appropriate
* null is converted to 0 for value types
* todo: complete

## Restrictions ##
* Casting is not supported
* Indexers are currently limited to one argument
* No support for using statements (i.e. names must be fully qualified)
* There is no method overload resolution, although parameters are converted
* `??` is not currently supported

It is fairly easy to support most of the above (save perhaps overload resolving but XSLT extensions don't do this either). Feel free to open a PR with any of these implemented otherwise they may appear on a as-needed basis. I would prefer to keep things simple so I'm not sure if casting or overload resolution should ever be supported.

## Case Sensitivity and Cultures

By default Jefferson is case insensitive in how variables resolve and things like string comparison. This can be made case sensitive using a `TemplateOptions` instance passed to the constructor of the parser, however, no more granular control (e.g. case insensitive resolution but case sensitive string matching) is currently possible.

It is also possible to use a non-invariant culture, i.e. the current Thread's culture using another option.

E.g. in the `NL-nl` locale and cultures enabled

`$$ 1.2 $$`

outputs

`1,2`

## Notes ##
* Support for C# operators *may* be supported, but not currently tested.
* Casting is not supported right now. It can be worked around if required adding e.g. a method `Int32(...)` to the context.