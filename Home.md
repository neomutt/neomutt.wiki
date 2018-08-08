**Development Area** -- You probably want our [website](https://neomutt.org)

## I: Ideas / Investigation

**Ideas**:

- STAILQ (hard)
  - Body
  - Address
  - Buffy
  - HashElem
  - MuttThread (double)
- Encapsulate auto-completion
- Summary pages:
  about, bind, changelog, color, credits, help, messages, pattern, scripts, set, tips, version
- Eliminate pgpewrap using `%(...)` expando
- Validator for config format strings
- Fix places where `mutt_expando_format()` requires `Mutt*Window`
- Matcher for Index, Sidebar, Key lists, etc
- De-dupe and test address functions
- Log the caller of file (un)lock
- Tab-completion for shell commands
- Log level for file ops?

**Investigations**:

- [Add functions to the mailbox API](I%3A%20Add%20functions%20to%20the%20mailbox%20API)
- [Combine functions.h and opcodes.h](I%3A%20Combine%20functions.h%20and%20opcodes.h)
- [mutt_question()](I%3A%20mutt_question)
- [Replace mutt_bgrun with file locking and PID watching](I%3A%20Replace%20mutt_bgrun%20with%20file%20locking%20and%20PID%20watching.md)
- [Return warnings from `parse_*()` functions](I%3A%20Return%20warnings%20from%20parse%20functions)
- [Script: release branch build tests](I%3A%20Script%3A%20release%20branch%20build%20tests)
- [Standardise: mbtowc(), mbrtowc()](I%3A%20Standardise%3A%20mbtowc(),%20mbrtowc())
- [Standardise: strsep(), strtok(), strtok_r()](I%3A%20Standardise%3A%20strsep(),%20strtok(),%20strtok_r())

## E: Easy [![good-first-issue](labels/good-first-issue.png)](https://github.com/neomutt/neomutt/labels/good%20first%20issue)

> This is an "easy" task ([find more](https://github.com/neomutt/neomutt/issues?q=label:"good%20first%20issue"+is:open)) and it's open to everyone, [_read more..._](https://neomutt.org/dev/easy-tasks)

**Active**:

- [X] [issue](https://github.com/neomutt/neomutt/issues/1178) [Add :set Summary Page](E%3A%20Add%20%3Aset%20Summary%20Page)
- [X] [issue](https://github.com/neomutt/neomutt/issues/1179) [Convert Keymaps to use STAILQ](E%3A%20Convert%20Keymaps%20to%20use%20STAILQ)
- [ ] [issue](https://github.com/neomutt/neomutt/issues/1224) [Convert Pattern to use STAILQ](E%3A%20Convert%20Pattern%20to%20use%20STAILQ)
- [X] [issue](https://github.com/neomutt/neomutt/issues/1222) [Convert RegexList to use STAILQ](E%3A%20Convert%20RegexList%20to%20use%20STAILQ)

**Prepared**:

- [Convert SmimeKey to use STAILQ](E%3A%20Convert%20SmimeKey%20to%20use%20STAILQ)

## M: Medium [![help-wanted](labels/help-wanted.png)](https://github.com/neomutt/neomutt/issues?q=label%3A%22help+wanted%22+-label%3A%22good+first+issue%22)

> Looking for something easier?  ([try these](https://github.com/neomutt/neomutt/issues?q=label:"good%20first%20issue"+is:open))

**Active**:

- [ ] [issue](https://github.com/neomutt/neomutt/issues/1180) [Encapsulate the Progress Bar](M%3A%20Encapsulate%20the%20Progress%20Bar)
- [ ] [issue](https://github.com/neomutt/neomutt/issues/1181) [Style Menu Options](M%3A%20Style%20Menu%20Options)

**Prepared**:

- [Add :bind Summary Page](M%3A%20Add%20%3Abind%20Summary%20Page)
- [Add :color Summary Page](M%3A%20Add%20%3Acolor%20Summary%20Page)
- [Driving NeoMutt](M%3A%20Driving%20NeoMutt)
- [Named Mailboxes](M%3A%20Named%20Mailboxes)

## Q: Questionable

These issues are in a limbo state: awaiting more work, more thinking or some good ideas.

- [issue](https://github.com/neomutt/neomutt/issues/1165) [pull](https://github.com/neomutt/neomutt/pull/1176) [Refactor mktemp() to mkstemp()](Q%3A%20Refactor%20mktemp()%20to%20mkstemp())

## X: Completed

- [issue](https://github.com/neomutt/neomutt/issues/1153) [pull](https://github.com/neomutt/neomutt/pull/1174) [Convert Aliases to use STAILQ](X%3A%20Convert%20Aliases%20to%20use%20STAILQ)
- [issue](https://github.com/neomutt/neomutt/issues/1177) [pull](https://github.com/neomutt/neomutt/pull/1187) [Convert GroupContexts to use STAILQ](X%3A%20Convert%20GroupContexts%20to%20use%20STAILQ)
- [issue](https://github.com/neomutt/neomutt/issues/1154) [pull](https://github.com/neomutt/neomutt/pull/1158) [Convert Myvars to use STAILQ](X%3A%20Convert%20Myvars%20to%20use%20STAILQ)
- [issue](https://github.com/neomutt/neomutt/issues/1150) [pull](https://github.com/neomutt/neomutt/pull/1184) [Eliminate static variable in mutt_addr_mbox_to_udomain()](X%3A%20Eliminate%20static%20variable%20in%20mutt_addr_mbox_to_udomain())
- [issue](https://github.com/neomutt/neomutt/issues/1151) [pull](https://github.com/neomutt/neomutt/pull/1171) [Eliminate static variable in mutt_file_dirname()](X%3A%20Eliminate%20static%20variable%20in%20mutt_file_dirname())
- [issue](https://github.com/neomutt/neomutt/issues/1148) [pull](https://github.com/neomutt/neomutt/pull/1169) [Move IDN version string to library](X%3A%20Move%20IDN%20version%20string%20to%20library)
- [issue](https://github.com/neomutt/neomutt/issues/1182) [pull](https://github.com/neomutt/neomutt/pull/1274) [Relative Source Files](X%3A%20Relative%20Source%20Files)
- [issue](https://github.com/neomutt/neomutt/issues/1238) [pull](https://github.com/neomutt/neomutt/pull/1239) [Remove PgpSignature](X%3A%20Remove%20PgpSignature)
- [issue](https://github.com/neomutt/neomutt/issues/1152) [pull](https://github.com/neomutt/neomutt/pull/1201) [Script the deployment of Code Docs](X%3A%20Script%20the%20deployment%20of%20Code%20Docs)
- [issue](https://github.com/neomutt/neomutt/issues/1147) [pull](https://github.com/neomutt/neomutt/pull/1157) [Split up mutt_file_lock() and mutt_file_unlock()](X%3A%20Split%20up%20mutt_file_lock()%20and%20mutt_file_unlock())
- [issue](https://github.com/neomutt/neomutt/issues/1149) [pull](https://github.com/neomutt/neomutt/pull/1233) [Split up mutt_resize_screen()](X%3A%20Split%20up%20mutt_resize_screen())

