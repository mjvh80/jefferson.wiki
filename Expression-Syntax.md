Jefferson looks for `$$ expr $$` in text files. Expressions follow mostly C# expressions. Some differences are documented here.

Names are resolved against a current context object, "this", or can be looked up in e.g. a key-value store if a *variable binder* is used. By default if a name cannot be resolved an exception is thrown. This behaviour can be controlled using the syntax

```
$$? UNKNOWN + 1 $$
```

Here no exception is thrown and the variable resolves to null which (in this case) is converted to 0.

Expressions can be commented out using `// ..` syntax, `/* ... */` is **not** supported right now. This means you can also comment out a directive by using `$$//#define .... /$$`.

**Regex Literals**

Jefferson supports regex literals of the form `/regex/flags`. The regular expression syntax used is standard .NET. Flags supported include:

* i: match case insensitive (note: this may be the default depending on settings)
* g: global match
* todo

**=~ operator**

For example `foobar =~ /BAR/i` evaluates to true.


**and or**

`&&` and `||` have aliases `and` and `or`, in particular because they're nicer to use from within an XML document.


**single quotes**

Jefferson supports single quoted strings as an alternative to double quotes. As such the char literal is not supported.

**symbols**

Some symbols such as ∞, π, ≤ and ≥ are also supported. Use e.g. [SymWin](https://github.com/mjvh80/SymWin) to enter these easily.

## Type Coercion ##
Type coercion is more flexible than C#. In particular the following implicit conversions are performed:

* strings parse to enums
* numbers are always widened sometimes with some loss of precision
* null and 0 (including struct defaults) are considered false anything else true
* 'null' literal is converted to null of the right type where appropriate
* null is converted to 0 for value types
* todo: complete

## Notes ##
* Support for C# operators *may* be supported, but not currently tested.
* Casting is not supported right now. It can be worked around if required adding e.g. a method `Int32(...)` to the context.