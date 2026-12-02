# Osysharp.Mail.Microsoft365 — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `GraphChange` → `Microsoft365Mailbox.GraphChange` (a class)
  - `GraphDeltaPage` → `Microsoft365Mailbox.GraphDeltaPage` (a class)
  - `GraphError` → `Microsoft365Mailbox.GraphError` (a class)
  - `GraphErrorBody` → `Microsoft365Mailbox.GraphErrorBody` (a class)
  - `GraphNotification` → `Microsoft365Mailbox.GraphNotification` (a class)
  - `GraphNotifications` → `Microsoft365Mailbox.GraphNotifications` (a class)
  - `GraphRemoved` → `Microsoft365Mailbox.GraphRemoved` (a class)
  - `GraphSubscription` → `Microsoft365Mailbox.GraphSubscription` (a class)
  - `GraphSubscriptionExpiry` → `Microsoft365Mailbox.GraphSubscriptionExpiry` (a class)
  - `GraphSubscriptionRequest` → `Microsoft365Mailbox.GraphSubscriptionRequest` (a class)
  - `GraphToken` → `Microsoft365Mailbox.GraphToken` (a class)
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Mail.Microsoft365@1;`, then the calls above.
