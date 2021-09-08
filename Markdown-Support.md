The following markdown formatting is supported (Note we use Markdig):

### Abbreviations

Abbreviation definition will be removed from the original document. Any Abbreviation label found in literals will be replaced by the abbreviation description:

```
*[HTML]: Hypertext Markup Language

Later in a text we are using HTML and it becomes an abbr tag HTML
```

### Auto Linking

Any link (http(s)://, ftp://, etc.) will automatically be converted into links when parsed.


### Custom Containers

We support the use of custom containers so that you can theme custom content.

```
:::custom-class-name
This will be converted into <div class="custom-class-name"></div> when parsed
:::
```

Using this feature we already theme the following custom containers:

```
:::info
This is an information block
:::

:::warning
This is a warning block
:::

:::error
This is an error block
:::
```

### Diagrams

Both the Mermaid and nomnoml diagrams are supported for use.

`````
```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

```nomnoml
[example|
  propertyA: Int
  propertyB: string
|
  methodA()
  methodB()
|
  [subA]--[subB]
  [subA]-:>[sub C]
]
```
`````

### Emphasis

The following additional Emphasis is allowed:

- Strike Through `~~`
- Subscript `~`
- Superscript `^`
- Inserted `++`
- Marked `==`

### Emoji and Smiley

Github styled Emoji and Smiley's are parsed.

```
:apple:
```

### Footnotes

You can use footnotes to reference materials and information when needed.

```
Here is a footnote reference,[^1] and another.[^longnote]

This is another reference to [^1]

[^1]: Here is the footnote.

And another reference to [^longnote]

[^longnote]: Here's one with multiple blocks.

    Subsequent paragraphs are indented to show that they
belong to the previous footnote.

    > This is a block quote
    > Inside a footnote

        { some.code }

    The whole paragraph can be indented, or just the first
    line.  In this way, multi-paragraph footnotes work like
    multi-paragraph list items.

This paragraph won't be part of the note, because it
isn't indented.
```

### Tables

Both pipe tables and Grid tables are parsed into HTML tables

Pipetable
```
a | b
-- | -
0 | 1
```

Grid table
```
+---------+---------+
| Header  | Header  |
| Column1 | Column2 |
+=========+=========+
| 1. ab   | > This is a quote
| 2. cde  | > For the second column 
| 3. f    |
+---------+---------+
| Second row spanning
| on two columns
+---------+---------+
| Back    |         |
| to      |         |
| one     |         |
| column  |         | 
```

### Lists

Markdown fully supports list, in addition the parser can also understand alphanumeric list.

```
- This is
- a regular
- list
```

```
a. This
b. is
c. also
d. a list
```

```
i. This is
ii. also
iii. another list
```

```
- List types
  a. can be
  b. combined
    i. as
    ii. well
```

### Mathematics

The parser can render Latex into the mathematical formulas.

```
$$
\begin{equation}
  \int_0^\infty \frac{x^3}{e^x-1}\,dx = \frac{\pi^4}{15}
  \label{eq:sample}
\end{equation}
$$
```

### Media Links

Links to media such as YouTube, Spotify, etc. will automatically be converted into their embedded IFrames.

### Code Highlighting

Staat supports code highlighting by using Prism.js

`````
```php
<?php
echo "This is php";
?>
```
`````


### Links

All links in Staat will automatically get the `nofollow, noreferrer` tags added.

### Task List

Staat supports the rendering of task list, but not updating them from the frontend itself, only updating the markdown itself.

```
- [ ] This is an item that's not completed
- [x] This is an item that has been completed
```


### Generic Attributes

This feature allows you to massively customize your markdown using custom CSS by setting IDs and other HTML attributes. It's recommended to [review the spec from MarkDig](https://github.com/xoofx/markdig/blob/master/src/Markdig.Tests/Specs/GenericAttributesSpecs.md) to understand this feature fully.