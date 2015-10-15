Directives adhere to the following syntax

```
directive ::= empty_directive | nonempty_directive

empty_directive ::= '$$#' name whitespace args '/$$'

nonempty_directive ::= '$$#' name whitespace args '$$' body '$$/define$$'

name ::= [a-zA-Z]+
args ::= any string not containing special markers
body ::= any string which may contain nested markers
whitespace ::= whitespace as defined by Char.IsWhiteSpace

```

As seen here an *empty* directive, is a directive without *body*, akin to empty xml tags.

A directive implements `IDirective`, in particular the `Compile` method. This is where the `args` and `body` strings are interpreted. See [[Custom Directives]] for more information.

## Examples ##

`$$#comment ignores this string /$$`

```
$$#define foo$$
   <bar qux='true' />
   $$ include $$
$$/define$$
```