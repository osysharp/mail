# Osysharp.Mail.Gmail — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `FromBase64Url(…)` → `GmailMailbox.FromBase64Url(…)`
  - `GmailAdded` → `GmailMailbox.Added` (a class)
  - `GmailHistory` → `GmailMailbox.HistoryEntry` (a class)
  - `GmailHistoryPage` → `GmailMailbox.HistoryPage` (a class)
  - `GmailMessageRef` → `GmailMailbox.MessageRef` (a class)
  - `GmailProfile` → `GmailMailbox.Profile` (a class)
  - `GmailPushData` → `GmailMailbox.PushData` (a class)
  - `GmailRaw` → `GmailMailbox.RawMessage` (a class)
  - `GmailSent` → `GmailMailbox.Sent` (a class)
  - `GmailToken` → `GmailMailbox.Token` (a class)
  - `GmailWatch` → `GmailMailbox.Watch` (a class)
  - `GmailWatchRequest` → `GmailMailbox.WatchRequest` (a class)
  - `PubSubMessage` → `GmailMailbox.PubSubMessage` (a class)
  - `PubSubPush` → `GmailMailbox.PubSubPush` (a class)
  - `PushSenderOf(…)` → `GmailMailbox.PushSenderOf(…)`
  - `ToBase64Url(…)` → `GmailMailbox.ToBase64Url(…)`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Mail.Gmail@1;`, then the calls above.
