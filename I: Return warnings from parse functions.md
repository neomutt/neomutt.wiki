# Return warnings from `parse_*()` functions

## Description

All of NeoMutt's commands are defined in `init.h`  
Each command has a associated parsing function.

```c
const struct Command Commands[] = {
    { "alias", parse_alias, 0 },
};
```

```c
static int parse_alias(struct Buffer *buf, struct Buffer *s, unsigned long data, struct Buffer *err);
```

Many functions return messages which are displayed as errors.

### Part 1: Change the Return Type to an enum

Define an enum for the return: success, warning, error.

### Part 2: Turn some of the Errors into Warnings

Guideline: When something's gone wrong:

- Warning: Tell the user how to avoid the problem next time, e.g.
  "color: too few parameters"

- Something's gone wrong, but we don't know how to fix it
  "parse error: file x, line y"

