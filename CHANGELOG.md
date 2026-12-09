# Osysharp.Mail — changes

## 1.1.0
- `MailSetup.FromNow`: a default sender worked out each time mail is sent (`FromNow = () => "Acme <" + SupportAddress.Current() + ">"`),
  for an app whose address is a record an admin sets. Given, it is asked instead of `From`, so the setting reads no data.
  `MailSetup.DefaultFrom()` answers the sender in force. Nothing else changes; `From` works as before.

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AddressPart(…)` → `Mailboxes.AddressOf(…)`
  - `Addresses(…)` → `Mailboxes.AddressesIn(…)`
  - `EraseMailTo(…)` → `OutgoingMail.EraseTo(…)`
  - `ForgetSentMail(…)` → `OutgoingMail.Forget(…)`
  - `MailboxAt(…)` → `Mailboxes.WithAddress(…)`
  - `ParseMail(…)` → `MailMessage.Parse(…)`
  - `RawOf(…)` → `MailMessage.BytesOf(…)`
  - `ReplyTo(original, …)` → `original.Reply(…)`
  - `SendMail(…)` → `OutgoingMail.Send(…)`
  - `SendRendered(…)` → `OutgoingMail.SendRendered(…)`
  - `SplitReply(…)` → `ReplySplit.OfMessage(…)`
  - `UndeliveredSentence(m)` → `m.UndeliveredSentence()`
  - `UndeliveredTo(…)` → `OutgoingMail.UndeliveredTo(…)`
- No longer public, so a project cannot call them: `ForgetSent(…)`, `IsAddress(…)`, `MessageOf(…)`, `NewMessageId(…)`, `RecordMailDelivery(…)` (it answers `MailDeliveryReported` by itself), `RetryWaitOf(…)`, `SplitText(…)` (`ReplySplit.OfMessage` reads both). They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Mail@1;`, then the calls above.
