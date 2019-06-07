- [File Filter Glob Basics](#file-filter-glob-basics)
- [Applications](#applications)
  * [Transform rule globs](#transform-rule-globs)
  * [Configuration globs](#configuration-globs)
  * [Global globs](#global-globs)

## File Filter Glob Basics

Neoman accepts file filter globs in multiple places, in the configuration file. They always have the same format:

```json
    files: [ "**/+(*.ts|*.js)" ],
    ignore: [ "**/*.swp", "node_modules", ".git" ]
```

Within an individual application of `files` and `ignore`, only files identified by the `files` globs are included, but `ignore` can further constrain these. Think of it like a set subtraction: files - ignore = operational set.

## Applications

Globs are used in three places: the transform section, the configuration section, and as top-level elements in the template.json, which are used as a global filter.

### Transform rule globs

In the transform section, globs can be used to further constrain the scope of individual transformation rules. For example, the following rule applies only to .html files:

```
    { "subject": "My Unique Title", "with": "{{title}}", "files": ["**/*.html"] }
```

If the global files and ignore globs include non-html files, those will be excluded from the above transformation rule.

### Configuration globs

In a configuration section, you define a configuration name and a plugin. You can also specify the files to which the configuration applies using files and ignore globs. Then, when referencing the configuration in a transform rule, those globs filter the files to which the transform rule applies. The configuration filter occurs prior to transform-rule-specific files and ignore globs.

```json
    "configurations": {
        "#": "Configuration keys should be short but descriptive. ",
        "html": {
            "files": ["**/*.html"],
            "plugin": "xml",
```

### Global globs

The top-level globs in a configuration file specify which files will be included in the template. If you do not use a files and ignore section, all files will be included.
If you specify a files glob, only those files will be included, minus any specified in the ignore globs list.

Here is an example for a nodejs project:

```json
    files: [ "**/+(*.ts|*.js)" ],
    ignore: [ "**/*.swp", "node_modules", ".git" ]
```

