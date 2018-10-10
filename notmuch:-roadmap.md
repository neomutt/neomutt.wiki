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

---

## Discussion

2018-10-10 (@flatcap)

> sidebar can display either mailboxes or virtual-mailboxes, but never both

The original Notmuch patch kept a separate list of mailboxes.
They're integrated, now, so there's no need for the separation.

My plan is to have an Account object for each _source_ of emails.
These accounts could be named and `$sidebar_accounts` could determine which are visible.

- `set sidebar_accounts = imap1,notmuch`  (unset implies all accounts)

> notmuch:// is required for all queries so why force the user to type it? 
> Make query= implicit for simple queries

This sounds like `$simple_search`.
If the user creates a search with no patterns `~X` in it, the search string is substituted into `%s`:

- `simple_search="~f %s | ~s %s"`