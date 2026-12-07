# Osysharp.Mail.Receiving — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `EraseMailFrom(…)` → `ReceivedMail.EraseFrom(…)`
  - `MailboxConnectUrl(…)` → `MailboxWatch.ConnectUrl(…)`
  - `MailboxPushed(…)` → `MailboxPush.Receive(…)`
  - `MailboxViews()` → `MailboxView.All()`
  - `RetryReceivedMail(mail)` → `mail.Retry()`
  - `SendMailThroughAgain(mail)` → `mail.SendThroughAgain()`
  - `StartWatchingMailbox(…)` → `MailboxWatch.StartAt(…)`
  - `StopWatchingMailbox(watch)` → `watch.Stop()`
  - `StopWatchingMailboxAt(…)` → `MailboxWatch.StopAt(…)`
  - `WatchMailbox(…)` → `MailboxWatch.Start(…)`
- No longer public, so a project cannot call them: `Clip(…)`, `EndPush(…)`, `FirstPollAfter(…)`, `HandBackoff(…)`, `HandReceived(…)`, `KeepMessage(…)`, `KeepPushAlive(…)`, `NotePush(…)`, `NotifyUrlFor(…)`, `OriginalName(…)`, `PollEveryFor(…)`, `PollMailbox(…)`, `PollUntilCaughtUp(…)`, `ProviderName(…)`, `PushIsLive(…)`, `TakeNotice(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Mail.Receiving@1;`, then the calls above.
