# Apple sync and application status

[Product scenarios](../README.md#场景与覆盖) · [Setup and permissions](../USER-GUIDE.md#11-apple-notesreminders-与-calendar) · [Ownership and handoff](LifeLoop_Integration_Architecture_Alternatives_and_Codex_Handoff.md) · [Mobile sync evidence](../CAPABILITY-MATRIX.md#2026-12-15-手机捕获日历关联和窗口检查) · [Handoff regressions](../CAPABILITY-MATRIX.md#2026-12-15-十项修复与回归验证)

Keep Markdown authoritative for commitments. Calendar owns scheduling and Reminders owns alerts.
Use the existing AppleScript adapters and shared writer. A new native service would add deployment
and authorization costs without addressing identity or Notes fidelity. An extra confirmation on
every write would slow down normal use and still permit a wrong target.

[Mobile capture](2026-12-15-mobile-capture-design.md) extends setup with a pinned Reminders Inbox,
explicit one-off event selection and coalesced activation and focus checks.

On a local trusted Mac, default the timer to on. Respect an explicit off setting. Show the running
state of each app separately from item access and the last sync outcome. A process check cannot
establish permission. Never launch an app from a timer. Confirm the physical vault and destinations
once before background item access. A workspace setting cannot grant that consent. A single command
and status bar item expose scope, report and conflict review. Use the native read-only diff for long
conflicts, with an explicit second choice and fresh validation. Keep private content out of logs.

Create a new per-vault Reminders list, calendar and Notes folder only through explicit setup.
Keep a native ID for each and require a unique matching name plus that ID on every operation.
Names include a short physical vault fingerprint, so the same label in another vault stays separate.
A shared default destination could expose unrelated entries. A name alone cannot distinguish
a replacement, and existing objects never have to be moved or deleted. A user can connect just
one app. Notes and new reminder capture also pin the local Inbox page. The automatic timer cannot authorize a destination.

Require one live semantic binding. Revalidate completion and titles before writing, keep Notes that
cannot round-trip read-only, and never turn an imported example into another active binding.
Retain unbound external creations and their IDs. Pause on uncertain effects without takeover or
automatic replay. Optional alert times use local minutes and reject nonexistent or ambiguous times.
Native show commands must address one verified object or stop.

Process Inbox uses the shared writer only for pending Notes. Recheck the saved Markdown entry,
the sync baseline, any paused conflict and the exact Note in its dedicated folder before processing.
Read that Note again after the local save. If the result is uncertain, keep both copies and pause
the writer. Ordinary captures and explicitly detached entries remain usable offline.

Calendar and Reminder creation require an open task. Before binding, persist the validated
provider ID with the current writer's operation. Clear it when the binding and observations
are committed. A crash before that record is saved can leave only the operation name.
Never retry a creation to discover its ID.

Test with synthetic providers, disposable Markdown and Light Modern VS Code profiles, including
Foam and the packaged extension. Native application dictionaries and script compilation establish
interface availability only. No personal Apple objects are part of qualification.
