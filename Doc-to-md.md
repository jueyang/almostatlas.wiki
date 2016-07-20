Ah, the human language. Here is the current style guide for converting docx to md. These are but the general rules. Since poems often have irregular spacing, they might need a lot of manual adjustments as markdown files.

## File names

All lower case, no space. Use hyphen `-` to join phrases. Title and author name is joined by an underscore `_`. Eg: 

`dating-dysphoric_kofi-opam.md`

## Title and Author

Each entry begins with title and author name. The tags they are associated with (`#` and `##`, which converts to `h1` and `h2`) are for styling reasons. Eg:

```
# Dating Dysphoric
## Kofi Opam
```

## Main Content

See [syntax documentation](http://daringfireball.net/projects/markdown/syntax). Additional notes:

**To start a new line**

```
I’m not talking about bees
they shit honey But Frank
```

**To start a new paragraph**

Add an empty line in between paragraphs.

```
I’m not talking about bees
they shit honey But Frank

Musicality is visceral But Frank
Light doesn’t have a mind
```

## Multiple entries by the same author

Separate each entry with three hyphens `---`. Note that after each separator there should be a new title and author name. This allows entries of the same author to have the same background color. Eg:

```
# Unhelpable
## Ruth Baumann

To find you I had to navigate
the seas of terror Or the seas

(...)

---

# Love Poem with a Line from Frank Stanford
## Ruth Baumann

I’m not talking about bees
they shit honey But Frank

(...)
```