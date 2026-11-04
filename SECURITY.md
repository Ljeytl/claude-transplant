# Security

Report a vulnerability privately, never in a public issue, through the advisory form:

https://github.com/vitaliyhayda/claude-transplant/security/advisories/new

Expect a reply within a week.

Local moves make no network calls. The menubar asks `https://registry.npmjs.org` for the latest version at launch and every 6 hours, and the request carries no account or machine details. Remote Control reconciliation, enabled by `--cloud` and by the menubar, reads Claude Desktop's cookie database and its Safe Storage key from macOS Keychain. Cookies are decrypted only in memory, sent only to `https://claude.ai`, and never printed or persisted by claude-transplant. This path reads private session metadata and history, then archives or restores a source Remote Control row only after local verification. It fails closed on authentication, organization, status, history, or response-shape changes.


The `sections` CLI reads only explicitly supplied JSON files and emits plans or browser scripts. It does not access the Claude profile or credentials and makes no network requests. Running its generated backup script reads the three supported sidebar localStorage keys and downloads a local JSON file. Running a generated restore or undo script changes those keys, saves recovery metadata in localStorage, and reloads the application frame after verified writes. Backups, plans, and receipts can contain section names, conversation identifiers, and paths; keep them private and do not attach them to public issues or pull requests. Multiple active application windows are not covered by a storage transaction; pause other activity during restore and undo.
