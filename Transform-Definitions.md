## Transform definitions

The `transform` section of your `template.json` file is an Array of [ITransform][#ITransform]. Each ITransform specifies how to process file content in your template project. It can contain filters unique to itself, or rely on configuration, or global file glob filters.

With respect to transform type, the `using` field can specify a configuration section to apply. Configuration can override default behaviors for a transform, such as how the `subject` field should be interpreted.

### Regular Expression Transforms (the default)

Barring a configuration override, Neoman will interpret the `subject` field as a regular expression, and the `with` field as an interpolated string with two levels of interpolation. First, double brackets (`{{mykey}}`) are replaced by user input values, if available. If unavailable, they are left verbatim. Normal Javascript RegExp grouping replacements then comprise the second level of interpolation.

To clarify, consider the following:

```json
"input": {
    "define": {
        "mykey": "Tell me something"
    }
},
"transform": [
    { "subject": "(hello)(.*world)", "with": "{{mykey}}\\2" }
]
```

If a file contains "hello world", the transform will match, and a replacement will begin. Let's say the user has entered "\1 howdy" in response to "Tell me something". The following intermediate transform states will occur:

1. "{{mykey}}\2" (starting string)
2. "\1 howdy\2" ({{mykey}} replaced by user input "\1 howdy")
3. "hello howdy world" (\1 and \2 replaced by "hello" and "world" due to regular expression grouping replacement)

The above regular expression transform can also be specified in the form of a single string using the common, triple-forward-slash notation:

```
"transform": [
    "/(hello)(.*world)/{{mykey}}\\2/"
]
```

### Simple Transforms

If you specify `"using": "simple"` on your transform, then the `subject` field will not be interpreted at all. Instead, Neoman will search for it as a simple string, and will only do the first level of interpolation on the `with` field (i.e., the double-curly-bracketed input interpolation).

For example, `"subject": ".*"` will match only the literal string comprised of a period followed by an asterisk.

```json
"transform": [
    {
        "using": "simple",
        "subject": "something simple?",
        "with": "{{someinput}} and static data"
    }
]
```

### Configuration/Using Transforms
The `using` field can also refer to a configuration key from the `configurations` section. It is used to augment or replace built-in transform behaviors.

For example, in the following case, a configuration is used which causes the `subject` field to be interpreted as an XPath rather than a regular expression or simple string. 

```json
"transform": [
    { "subject": "html>body table th>span", "with": "{{mytitle}}", "using": "xml", "params": { "type": "text" } }
]
"#": "...",
"configurations": {
    "xml": {
        "files": "**/*.html",
        "plugin": "xml"
    }
}
```

## More Examples

The simplest templates might only want to do one regular expression replacement:

```json
    transform: "/my.template.namespace/{{userInputNamespace}}/i",
```

Or, one with a custom handler:

```json
    transform: { "subject": "weird.*", "with": { "handler": "myhandler" } },
```

It can also be an array of a mixture of these, to be applied in order:

```json
   transform: [
       "/my.template.namespace/{{userInputNamespace}}/i",
       { "subject": "weird.*", "with": { "handler": "myhandler" } },
       { "subject": "r[Ee]g[Ee]*x", "with": "Reggie!" },
       { "subject": "non-regex", "with": "a new token", "using": "simple" }
   ]
```

And each can specify file globs to which it does and does not apply:

```json
       { "subject": "something", "ignore": [ "**/*.md" ], "#": "...", "#": "(btw, this is effectively a comment)" }
```

Or rely on configurations (which can also specify file globs):

```json
       {
         "subject": "h1>span.title",
         "with": "{{title}}",
         "using": "xml",
         "params": { "type": "text" }
       }
```

The only required field in an object replace definition (as opposed to a regex string) is `subject`. Even `with`
can be omitted by some plugins (for example, the JSON plugin's 'remove' action).

## Section Specification

In the root of your `template.json`, the `transform` section should conform to `TransformsDefinition`:

```typescript
export interface ITemplate {
    // ...
    replace?: ReplacementsDefinition;
    // ...
}
```

Where `TransformsDefinition` is defined as:

### TransformsDefinition
```typescript
export type TransformsDefinition = string | ITransformDefinition | (string | ITransformDefinition)[];
```

### ITransform
```typescript
export interface ITransform extends IReplacementFilter {
    subject: string;
    section?: IReplacementFilter;
    with?: string | IWithDefinition;
    regexFlags?: string;
    params?: any;
}
```

### IReplacementFilter
```typescript
export interface IReplacementFilter {
    using?: string;
    files?: string[];
    ignore?: string[];
}
```