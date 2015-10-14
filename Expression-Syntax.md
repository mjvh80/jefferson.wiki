Expressions follow mostly C# expressions. Some differences are documented here.

Expression can be commented out using `// ..` syntax, `/* ... */` is **not** supported right now. This means you can also comment out a directive by using `$$//#define .... /$$`.

**Regex Literals**

Jefferson supports regex literals of the form `/regex/flags`. The regular expression syntax used is standard .NET. Flags supported include:

* i: match case insensitive (note: this may be the default depending on settings)
* g: global match
* todo

**=~ operator**

For example `foobar =~ /BAR/i` evaluates to true.


**and or**

`&&` and `||` have aliases `and` and `or`, in particular because they're nicer to use from within an XML document.

## Type Coercion ##
Type coercion is more flexible than C#. In particular the following implicit conversions are performed:

* strings parse to enums
* numbers are always widened sometimes with some loss of precision
* null and 0 (including struct defaults) are considered false anything else true
* 'null' literal is converted to null of the right type where appropriate
* null is converted to 0 for value types
* todo: complete

## Notes ##
Support for C# operators *may* be supported, but not currently tested.