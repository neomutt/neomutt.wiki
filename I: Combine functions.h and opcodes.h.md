# Combine `functions.h` and `opcodes.h`

## Description

`functions.h` has 13 sets of `struct Binding` which define mappings between a
string function name, an integer opcode and a default keystroke, e.g.

```c
const struct Binding OpAlias[] = { /* map: alias */
  { "delete-entry",          OP_DELETE,                      "d" },
  { "undelete-entry",        OP_UNDELETE,                    "u" },
  { NULL,                    0,                              NULL },
};
```

`opcodes.h` maps the integer opcodes to a help string.  It begins:

```c
#define OPS_CORE(_fmt) \
  _fmt(OP_NULL,                           N_("null operation")) \
  _fmt(OP_ATTACH_COLLAPSE,                N_("toggle display of subparts")) \
  _fmt(OP_ATTACH_VIEW_MAILCAP,            N_("force viewing of attachment using mailcap")) \
  _fmt(OP_ATTACH_VIEW_TEXT,               N_("view attachment as text")) \
...
```

Of the 263 functions, 124 are repeated where the function is used my multiple
menus.

- merge the function string into `opcodes.h` to create a triple:
  "function-name", opcode, "help description"

- keep in alpha order (for binary searching)

- simplifies doc generation, too

