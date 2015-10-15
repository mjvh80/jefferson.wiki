Pragmas are directives for the parser or caller of the parser.

To support a custom pragma all you need to do is hook the `PragmaSeen` event of the `TemplateParser`, and parse the pragma string.

For example to support `$$#pragma foobar /$$`:

```c#
var parser = new TemplateParser(...);
parser.PragmaSeen += (_, args) => {
   if (args.Arguments == "foobar")
   {
      // do something
   }
};
```

For an example see how the `dontprocess` pragma is implemented in the [FileProcessor](https://github.com/mjvh80/jefferson/blob/master/Jefferson.FileProcessing/FileProcessor.cs).