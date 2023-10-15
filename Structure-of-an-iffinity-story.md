Heavily inspired by [Twine](https://twinery.org/) and its [Snowman](https://videlais.github.io/snowman/#/) story format, every iffinity Story is made out of **Snippets** (the same as Twine's passages, but "snippets" sounds more minimal).

For some examples of iffinity projects, see the [examples folder](https://github.com/zehanort/iffinity/tree/main/examples).

### Project structure

An iffinity project is a *directory* in your file system. In this directory, you can organize your story in one or more files, spread out in any number of subdirectories you want.

The iffinity compiler takes into account only the files with `.html`, `.htm` and `.ejs` extensions, anywhere under the project root directory; it parses these files, and compiles the snippets it finds into an output HTML.

### File structure

Each file in an iffinity project is essentially an HTML file. In each such file, the author can define one or more snippets.

### Snippet structure

A snippet is nothing more than an HTML tag with the following structure:

```
<snippet name="A Snippet" tags="TAG1 TAG2" scripts="a-script.js" styles="a-style.css" start>
...
</snippet>
```

An exhaustive list of all possible snippet attributes follows:
 - `name`: The name of the snippet. Must be unique throughout the story. This attribute is **required** for every snippet.
 - `tags`: A list of space-separated tags for the snippet. See the [tags](The tag system) page for more information. This attribute is not required.
 - `scripts`: A list of space-separated JavaScript files that will run every time the snippet is shown. The scripts will run **in the order the are listed**. This attribute is not required.
 - `styles`: A list of space-separated CSS files to be applied on this snippet. The styles will be applied **in the order the are listed**. This attribute is not required.
 - `start`: This attribute indicates that the snippet is **the entry point** of the story (i.e., the first "page" the player will see). In every story, **exactly one snippet must have this attribute**.