# quirk-ls

A language server for Quirk, written in Quirk. Any editor that speaks the
Language Server Protocol runs it and talks to it over stdin / stdout.

What it answers comes from the compiler (`quirk --symbols-json`, the
unsaved text on its stdin), asked again only when a file changed:

- **Hover**: a name's declaration as Quirk (`define helper(n: Int) -> Int`,
  `(field of Point) x: Int`, `p: Point`) and its docstring.
- **Go to definition**: where it's declared, in the file or one it imports —
  a struct's parent in its header (`struct PillButton : ui.Button`) and a
  `use` line's module too.
- **Outline** (document symbols): structs with their fields and methods,
  functions, top-level names.
- **Completion**: after a `.`, the members of the value's type — its
  struct's fields and methods, read from where the struct is written (the
  stdlib's `extern` methods too: `s.` on a String lists `split`, `upper`...);
  `self.` in a method; a chain of fields (`self.items.`); with what it gets
  from the structs it builds on (`struct PillButton : ui.Button`: Button's
  and Widget's). After a module's name (`ui.`, `w.` for `use .w`), the
  module's structs and functions. In a struct's body: `define`, and the
  methods of the structs it builds on that it can override — each put in
  whole, the cursor inside (`define draw(self, win: window.Window, t:
  ui.Theme) -> void { }`). Else the names in reach: the function's locals
  and parameters declared above, the file's top-level names, the modules
  it uses (`ui`, whose names come after `ui.`), what it takes by name
  (`from x use { a }`), what every file has (String, List, print,
  sleep...), keywords. While a line is half typed
  (`p.` doesn't compile), the last version that compiled stands in — read
  whenever the file compiles; a file opened with a half-typed line is read
  without that line.
- **References** and **rename**: where a declaration's name is used — a
  local or parameter in its function, a field or method of its struct
  (`self.x` too), a top-level name in every Quirk file of the folder (an
  import line too). With Quirk 7.82.0+ the compiler says where each name
  is used and what it means (`--symbols-json`'s usage table: a use inside
  a string's `${...}` too); with an older one, or a file that doesn't
  compile right now, the text is searched instead (strings, comments and
  docstrings left out) and a use counts when the name means that same
  declaration there. Rename refuses a keyword, a non-name, and a name
  declared outside the folder (the stdlib's).
- **Signature help**: in a call's arguments (after its `(` or a `,`), the
  function's signature with the parameter being typed (the commas before
  the cursor at the call's depth; strings, comments and nested calls
  skipped), and its docstring; a struct's call is its `__init` (no `self`).
- **Diagnostics**: what `quirk --check` finds in each open file (its
  unsaved text), published after a change — a burst of edits is checked
  once — and cleared when the file closes; each over the name it points
  at, with the compiler's code (Q0100). `initializationOptions:
  {"diagnostics": false}` turns them off (a client that checks itself).

A name means the local variable or parameter of the function it's in (the
nearest one above), else a top-level declaration of the file, else an
import's; after a `.`, a field or method.

## Run it

It comes with Quirk 7.81.0+ (the stdlib's `ls` package):

```
quirk lsp            # (= quirk module ls)
```

From a clone of this repo: `quirk run /path/to/quirk-ls/main.qk`. It asks
the compiler that runs it (else `$QUIRK_HOME/bin/quirk`, else `quirk` from
PATH). Needs the `lsp` library 0.2.1 (`lsp.Connection`, `on_idle`).

Quirk IDE uses `quirk lsp` for Quirk files (its bundled
`assets/languages/quirk.toml`). Another editor: run `quirk lsp` as the
language server for `.qk` / `.quirk` files.

## As a package

`src/index.quirk` is the package: `use ls` then `ls.serve()` (serve one
client until "exit"; the exit code). Its `main()` is what `quirk module ls`
runs.

## Tests

```
quirk test tests/
```
