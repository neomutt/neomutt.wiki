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

Info    - there are tips or information that a user can benefit from.
Success - an action was performed successfully.
Warning - an action is out of the ordinary or might not be desired.
Danger  - the system has failed to perform an action, or when the user has made an error.

Information  Calls attention to a harmless condition.
Warning      Warns about a condition that might cause harm in the future.
Error        Reports a problem that has already happened.
Confirmation Asks users to confirm an action.
