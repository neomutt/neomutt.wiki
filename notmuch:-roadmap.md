## Known issues
 * `virtual-mailboxes` lack feature parity with `mailboxes`
   * `sync-mailbox` does not sync with notmuch database, only underlying file changes.
      * `modify-labels-then-hide` quasi-deletes messages for `sync-mailbox` to work. Needs a proper solution.
   * ~variables substitutions are unsupported~
     * ~Tracking: [#1042](https://github.com/neomutt/neomutt/issues/1042)~
 * Inaccurate message counting
   * For `type=threads` mailboxes. Affects: total count
     * Tracking: [#721](https://github.com/neomutt/neomutt/issues/721)
     * Patch: b71ac2b (Blocked: Extreme performance degradation)
   * For `limit=` mailboxes (edge case for small limits) Affects: unread/flagged
     * Limitation with `libnotmuch`. Unable to count unread/flagged within first X messages. Counts unread/flagged for query. Manual counting is expensive to call.
 * No proper mechanism to sync notmuch with underlying file changes
   * Tracking: [#1026](https://github.com/neomutt/neomutt/issues/1026)
   * Workaround: Use `folder-hook` or `inotify` (Linux only)
* ~`virtual-mailboxes` and `mailboxes` do not mix.~
   * ~`sidebar` can display either `mailboxes` or `virtual-mailboxes`, but never both~
   * ~Require different bindings for `change-folder` and `change-vfolder` to allow navigation~
 * ~Issues with sidebar integration~
   * ~Poor performance: sidebar triggers notmuch recount on every redraw.~
   * ~Flagged messages are not counted.~

## Goals
 * Bring `virtual-mailboxes` to feature parity with `mailboxes`
 * Improve ergonomics
   * Allow `folder-hook` on description as well as path.
   * Simplify query syntax
      * `notmuch://` is required for all queries so why force the user to type it?
      * Make `query=` implicit for simple queries
 * ~Make `virtual-mailboxes` and `mailboxes` become friends~

## Roadmap

0. Reduce redundant message count checking to improve performance (check in one place)
1. Extend `folder-hook` to work on description
2. Simplify `virtual-mailboxes` specification syntax

---

## Discussion

2018-10-10 (@Austin-Ray)

> They're integrated, now, so there's no need for the separation.

Agreed. `change-folder` and `change-vfolder` should be merged as well.

> This sounds like `$simple_search`.

The idea that I had was to simplify the declaration of `virtual-mailboxes` by introducing equivalent forms in a backwards compatible way.

Currently, declarations are `virtual-mailboxes "Inbox" "notmuch://?query=tag:inbox"`, which contains a lot of information that NeoMutt could add. NeoMutt knows a `virtual-mailboxes` corresponds to a `notmuch` query (because its the only virtual-mailbox backend) so it can handle adding `notmuch://` for the user. The declaration would reduce to `virtual-mailboxes "Inbox" "query=tag:inbox"`. It's better, but `query=` is redundant since it's the only qualifier. If we drop that, the declaration is simplified to `virtual-mailboxes "Inbox" "tag:inbox"` It reduces cognitive load for reading and writing large blocks of declarations (i use 30+ mailboxes for frequent queries.)


```vim
" All valid ways for a user to declare the same virtual mailbox.
virtual-mailboxes "Inbox" "tag:inbox"
virtual-mailboxes "Inbox" "query=tag:inbox"
virtual-mailboxes "Inbox" "notmuch://?query=tag:inbox"
```

My plan is to introduce a simple parser that functions like
```pseudocode
1. Read in query portion of `virtual-mailboxes`
2. Check if query starts with `notmuch://`
   1. If it does, exit parser. The query was written in long form by the user, it's in their hands.
   2. Otherwise, continue
2. Check for qualifiers.
   1. If no qualifiers, prefix with `query=`.
   2. Otherwise, continue.
3. Prefix `notmuch://?`
```
`vfolder-from-query` works in a similar manner since you only provide the query portion (and optionally `type=` qualifier.)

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
