## Known issues

 * `virtual-mailboxes` lack feature parity with `mailboxes`
   * `sync-mailbox` does not sync with notmuch database, only underlying file changes.
   * variables substitutions are unsupported
 * `virtual-mailboxes` and `mailboxes` do not mix well together.
   * `sidebar` can display either `mailboxes` or `virtual-mailboxes`, but never both
   * Require different bindings for `change-folder` and `change-vfolder` to allow navigation
 * Improve ergonomics
   * `folder-hook` searches on `virtual-mailboxes` query and not name.
   * Simplify query syntax
      * `notmuch://` is required for all queries so why force the user to type it?
      * Make `query=` implicit for simple queries

## Goals
 * bring `virtual-mailboxes` to feature parity with `mailboxes`
 * make `virtual-mailboxes` and `mailboxes` become friends

## Roadmap

TODO