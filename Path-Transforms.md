- [Path Transforms](#path-transforms)
- [Inputs and outputs](#inputs-and-outputs)

## Path Transforms

The `pathTransform` section of your `template.json` operates in much the same way as the `transform` section. It defines a series of `subject`/`with`-based match-and-replace operations. The operations are executed in the order they were defined, and if latter subjects match earlier `with` output, multiple transforms might be applied to the same path.

Here is an example:

```json
    "pathTransform": [
        "/myfile.(\\d{4})-(\\d{2})-(\\d{2}).txt/yourfile\\1\\2\\3.txt/i",
        { "subject": "(.*\\)index\\.htm", "with": "\\1index.html", "ignore": [ "**/temp/**" ] },
        { "subject": ".*", "with": { "handler": "unsimpleTransformScript" } },
        { "subject": "(.*\\.txt)", "with": "\\1.bak", "using": "myconfig", "params": {} }
    ],
```

As you can see, elements in the `pathTransform` array can be either an object, or a string defining a two-part javascript-compatible regular expression.

In the case of objects, `subject` fields are always regular expressions (unless using a [configuration](Plugin-Configuration) whose plugin interprets it differently). `With` fields always define either a replacement string based on grouping references to the subject regexp, or they define a handler that will return a replacement value.

## Inputs and outputs

Every input and output path will always be relative to the template output directory. However, no path security is applied, so be mindful of this when using '..'.

