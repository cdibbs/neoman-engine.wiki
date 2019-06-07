## Contents

- [Folder structure overview](#folder-structure-overview)
- [Overview of template.json](#overview-of-templatejson)
- [List of first-level fields](#list-of-first-level-fields)

## Folder structure overview

All of Neoman's configuration resides within a single folder called .neoman.config. It's organized as follows:

* .neoman.config/
  * handlers/ (optional)
    * myInputHandler.js
    * myReplaceHandler.js
  * template.json (required)

It's also fine to have other folders, as needed. For example, you might also have a folder called "web" to store resources for customizing browser-based user input.

## Overview of template.json
The `template.json` file is the heart of a Neoman template. It lies at the root of the `.neoman.config/` folder. It specifies which files to include in the template, and how to transform them (internally and path-wise). It specifies how and what user input to gather, and how to use the input in transformations. It specifies which, if any, plugins to use for different file types.

Here is a simple example:

```
{
    "name": "My Project Template",
    "description": "My useful project template will lead many to triumph.",
    "author": "Noh Body",
    "identity": "myprojtmp",

    "input": {
        "define": {
            "namespace": "What will the root namespace of your project be?"
        }
    },

    "transform": [
        { "subject": "my.project.namespace", "with": "{{namespace}}" }
    ],

    "#": "Really, you don't need 'files' or 'ignore' if you want the 'transform' section to apply to all files",
    "files": ["**/*.ts"],
    "ignore": ["**/crusty_file.bin"]
}
```

Note that comments may appear anywhere in the file but they must be valid JSON. They take the form `"#": "your comment"` in order to stick to the JSON specification. Use arrays to make multi-line comments: `"#": [ "comments" ]`.

## List of first-level fields

[name, description, author, url, classifications, tags](informational-fields), [identity, shortName](#commandline-identifiers), [input](input-config-section), [transform](transform-section), [pathTransform](path-transform), [files, ignore](files-and-ignore-globs), [configurations](configurations-section).

