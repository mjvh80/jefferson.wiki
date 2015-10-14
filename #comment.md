Can be used as a comment in any source, simply ignores its arguments and body. Cannot be nested.

## Syntax ##

```
$$#comment This text is completely ignored /$$

$$#comment$$
   as is this...
$$/comment$$
```

* May be **empty**: **yes**
* May be **nested**: **no**

This can be useful for adding comments to files that do not support native comments or if comments should not exist in a final processed file.