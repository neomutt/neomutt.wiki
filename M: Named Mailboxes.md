## Description

Add a "named-mailboxes" command to give mailboxes a descriptive display name.

- `named-mailboxes MAILBOX DESCRIPTION`

### Part 1: Add a named-mailboxes command

This should "eat" two parameters at a time from the config line.

### Part 2: Check the interactions with NeoMutt

Make sure the descriptive name is displayed and can be used to select a mailbox.

- Sidebar display/sorting/indenting
- Browser display/sorting
- `unmailboxes` should work with either name
- Change mailbox / save to mailbox

