## Description

Perform lots of automatic build tests.

Making a release is time-consuming.  It involves a **lot** of testing to make
sure that simple things haven't been forgotten.  Checklists are good, but
automation is better.

This would live in a permanant 'release' branch in the neomutt repo.

### Part 1: Travis build script

Change `.travis.yml` to run a script in the `.travis` dir (new).
If this script returns 1, then the travis build will fail.
See the `translate` branch for examples.

### Notes

The script should have:
- a separate function for each test
- Fold markers around each test
  See the exports in the `.travis.yml` in the master branch
- set -o errexit # set -e
- set -o nounset # set -u
- Start with a clean dir each time
  `git clean -xdf`

### Part 2: Tests (lots)

- default build
  No options

- everything build (2)
  - curses + openssl
  - slang + gnutls

- make install
  compare the files/dirs against a list

- make uninstall
  no files left behind

- out-of-tree build

- check po/POTFILES.in
  compare against a list of all source files

- check translations
  see `.travis/stats.sh` in the translation branch

- make update-po

- make docs
  - with --full-doc
  - without --full-doc

- validate docs
  `make validate-doc`

- lua test
  `neomutt -B -F contrib/lua/test_lua-api_runner.neomuttrc`

- check for whitespace errors
  - trailing whitespace
  - tabs (excluding `mutt/queue.h`)

- run acutest checks
  `make test`

### Part 3: Save a reference copy

Copy the scripts to a new dir in the management repo.

