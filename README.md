# quirk-ls

A language server for Quirk, written in Quirk. Any editor that speaks the
Language Server Protocol runs it and talks to it over stdin / stdout.

What it answers comes from the compiler (`quirk --symbols-json`, the
unsaved text on its stdin), asked again only when a file changed:

- **Hover**: a name's declaration as Quirk (`define helper(n: Int) -> Int`,
  `(field of Point) x: Int`, `p: Point`) and its docstring.
- **Go to definition**: where it's declared, in the file or one it imports.
- **Outline** (document symbols): structs with their fields and methods,
  functions, top-level names.
- **Completion**: after a `.`, the members of the value's type — its
  struct's fields and methods, read from where the struct is written (the
  stdlib's `extern` methods too: `s.` on a String lists `split`, `upper`...);
  `self.` in a method; a chain of fields (`self.items.`). Else the names in
  reach: the function's locals and parameters declared above, the file's
  top-level names, what it imports (not their `_private` ones), keywords.
  While a line is half typed (`p.` doesn't compile), the last version that
  compiled stands in.

A name means the local variable or parameter of the function it's in (the
nearest one above), else a top-level declaration of the file, else an
import's; after a `.`, a field or method.

## Run it

```
quirk run /path/to/quirk-ls/main.qk
```

It asks `$QUIRK_HOME/bin/quirk`, else `quirk` from PATH. Needs Quirk 7.80.0
(`File.read_some`) and the `lsp` library 0.2.0 (`lsp.Connection`).

In Quirk IDE: copy [editors/quirk-ide.toml](editors/quirk-ide.toml) to
`~/.quirk-ide/languages/quirk.toml` and set the path.

## Tests

```
quirk test tests/
```
