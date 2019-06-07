## What is Neoman?

Neoman is a project template engine that stays out of your way. It takes a high-quality code base you wish to reuse and, with a drop-in configuration folder, turns it into a project template.

More precisely, Neoman follows the [Seperation of Concerns (SoC)][1] principle of software engineering. By keeping your code free of engine-specific markup, you achieve faster and more pain-free project template development cycles, better testability (no code gets broken by the template-making process), and therefore more resilient templates.

## How is Neoman different?

Many existing project generators violate the Separation of Concerns principle when they require altering a project's source code and littering it with engine-specific markup. For example, you might have to add PHP-like `<% ... %>` tokens wherever you want to insert user input. This practice breaks your project, and results in tedious development and maintenance cycles in which you have to run your template, modify the output, test it, then re-add the `<%` `%>` tags or other decorators. 

Essentially, you have to remake the template each time you want to change it.

With Neoman, your template configuration resides entirely within a .neoman.config/ folder, not scattered throughout your project's source code. Token substitution instead uses pattern matching via regular expressions and language-specific parsers.

**Note:** This is not to say you can't add `<% ... %>` tokens, if you want. In some cases, that might make sense. If you do, just add a rule like the following to your `transform` section:

```json
"transform": [
   { "subject": "<% MY_TOKEN %>", "with": "{{myUserInput}}", "simple": true }
]
```

## Okay, I want to tinker and try this out!

Great! Please review our [Getting Started](Getting-Started) section, as well as the [Configuration Overview](Configuration-Overview) section for a general idea of how to begin.

[1]: https://stackoverflow.com/questions/98734/what-is-separation-of-concerns
