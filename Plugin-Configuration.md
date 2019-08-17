## Plugin Configuration

Be forewarned: this is a work in progress.

The plugin configuration section with the top-level key `configurations` provides a way to identify Neoman plugins to use in file transformations. It lets you specify the files to which a specific plugin applies, as well as provide parameters to that plugin. You may even use the same plugin in multiple configurations. For instance, the xml plugin could be configured for both an `html` and an `xml` section.

```json
    "#": "Optional section to define configurations per file type.",
    "configurations": {
        "#": "Configuration keys should be short but descriptive. ",
        "xml": {
            "files": ["**/config.xml"],
            "plugin": "xml"
        },
        "html": {
            "files": ["**/*.html"],
            "plugin": "xml",
            "#": "No origin means it defaults to looking on neoman.io/plugins/"
        },
        "myown": {
            "files": ["**/*.csv"],
            "originUri": "http://example.com/neoman-plugins/mine.js"
        },
        "json": {
            "files": ["**/*.json"],
            "plugin": "json",
            "pluginOptions": { }
        }
    }
```

The `xml`, `html`, and `json` keys in the above example can then be referenced within the `transform` rules of your `template.json` with the `using` option in those rules.

Additionally, you can omit the `plugin` field and use configuration sections to organize unwieldy globs:

```
    "configurations": {
        "icky_files": {
            "files": ["0131407.data", "01629704.xml"],
            "ignore": ["*.dll", "*.mpg", "**\monstrous.xls"]
        },
```