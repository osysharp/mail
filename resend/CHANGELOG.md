# Osysharp.Mail.Resend — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `ResendDeliveryReported()` → `ResendSender.DeliveryReported()`
  - `TakeResendReport(…)` → `ResendSender.TakeReport(…)`
- `Report(…)` is no longer public: it is the class's own step of `ResendSender.TakeReport(…)`.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Mail.Resend@1;`, then the calls above.
