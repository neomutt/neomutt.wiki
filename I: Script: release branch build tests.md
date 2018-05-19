## Notes

release branch, travis

perform all the tests that are required before making a release

- default build
- everything build

- make install
  compare against list
- make uninstall
  no files left behind

- out-of-tree build

- check po/POTFILES.in
- check translations
- make update-po

- make docs
  - with --full-doc
  - without --full-doc
- validate docs

- lua test
  `neomutt -B -F contrib/lua/test_lua-api_runner.neomuttrc`

- check for whitespace errors
- make test

use travis fold functions
