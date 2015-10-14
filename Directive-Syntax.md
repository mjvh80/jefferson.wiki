Directives adhere to the following syntax

```
directive ::= empty_directive | nonempty_directive

empty_directive ::= '$$#' name whitespace args '/$$'

nonempty_directive ::= '$$#' name whitespace args '$$' body '$$/define$$'

name ::= [a-zA-Z]+
args ::= any string
body ::= any string
whitespace ::= defined by Char.IsWhiteSpace

```

A directive implements `IDirective`, in particular the `Compile` method. This is where the `args` and `body` strings are interpreted.

## Examples ##

`$$#comment ignores this string /$$`

```
$$#define foo$$
   <bar qux='true' />
   $$ include $$
$$/define$$
```