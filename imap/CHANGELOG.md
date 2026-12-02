# Osysharp.Mail.Imap — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `ImapPage` → `ImapMailbox.Page` (a class)
  - `ImapRawMessage` → `ImapMailbox.RawMessage` (a class)
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Mail.Imap@1;`, then the calls above.
