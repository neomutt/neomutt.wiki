## How does NeoMutt interpret input?

Here are some things that NeoMutt treats differently:

- NeoMutt config variables, `$imap_user`
- Environment variables, `$HOME`
- Whitespace abbreviations, `\f`,`\n`,  `\r`, `\t`, `\ `
- Escape, `\e`
- Octal character abbreviations, `\123`

## What else affects input?

- Double-quoting, `"text"`
- Single-quoting, `'text'`
- Backticks, ``` `text` ```

