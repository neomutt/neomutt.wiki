## Description

NeoMutt's `source` command works relative to the file it's in.
Extend this behaviour to four more config variables:
- `alias_file`
- `certificate_file`
- `history_file`
- `ssl_ca_certificates_file`

### Part 1: Make them relative

We should store the absolute path for these files.

If they're specified as relative paths, then expand them using
- Current config file's location (if reading from a config file)
- Current working directory of NeoMutt (if the user enters a command)

