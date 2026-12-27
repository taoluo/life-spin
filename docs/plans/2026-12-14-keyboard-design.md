# Keyboard access to daily work

[Product scenarios](../README.md#场景与覆盖) · [Shortcut guide](../USER-GUIDE.md) · [Keyboard acceptance criteria](LifeLoop_Action_Loop_UX_Consolidated_Addendum_v2.md#sec-9)

## Two entry points

Quick Actions keeps Capture, Find Task, Process Inbox, Plan Today, Close Today and Review visible.
Promote Now, selection capture, recovery and due plans in context. Search also finds page reviews,
Life Overview and the last search from the first keystroke. More actions expands the same picker.

A plain Inbox item takes two choices to schedule, or three to include a project. An existing task
can go directly to Task Actions and remain pending. Keep source markers in the original.
Today's plan, its backlog and Upcoming offer Set as Now and open after the safe preview.
Waiting leads with a separate follow-up. Find and project summaries reuse the latest direct Next cue.

Task Actions opens a single native Quick Pick for an explicit source task. Put execution actions
first. Typing searches all available items immediately. Clearing the search restores the short
list. More actions expands the same picker for browsing. Enter confirms, Escape cancels.
Keep the existing command IDs for bindings. Rename Task edits the title directly. A Resume Cue
adds text, Add Subtask creates a child, and an independent follow-up leaves a Waiting task in place.

Keep edit and planning actions off completed rows in Task Actions, Quick Fix and Review.
Retain reopening, source access, relevant relationships and binding inspection or detachment.
Only offer a project when the task has one, including its own project page and inherited links.
The Inbox omits the project step entirely when no projects exist. One result count per query opens
its read-only result. The palette command uses the fence at the cursor.

## Sidebar navigation

Show the tree on explicit enable and leave startup layout to VS Code.
Use one native tree for Today, Inbox, Projects and contextual groups. Expanding a group
inserts its children into the same scrolling list. Collapsing separate panels only reduces
the number of scroll targets while they stay closed. A custom webview would duplicate
VS Code’s keyboard navigation and accessibility support. Leave Explorer and Foam layout
to the user. Keep six keyboard bindings and use native arrow keys inside the tree.

Stable group IDs preserve expansion across count changes. Scope task display IDs to each
branch, and keep the original source handle on each copy. Today and Show Mentions reveal
the relevant group, even after Collapse All. Process Inbox in the toolbar menu receives
no item. The row action continues to receive the full item.

## Key choices and safety

On macOS use Ctrl+Cmd with L, C, /, N, A and Enter. On Windows and Linux use Ctrl+K followed
by L, Q, /, N, A and period. Limit the first four bindings to Markdown, LifeLoop results and
LifeLoop lists in a folder workspace. Require a single local Markdown cursor for the last two,
and an editable buffer for cycling. Leave ordinary typing, line insertion and build to VS Code.
A dedicated shortcut for every command would increase conflicts and memorization.

Keep the original signed handle when the editor is ahead of the index. Reuse the semantic
parser for live menu context and the guarded mutation API for writes. Keep Now after an edit
only if the original session choice is still current and the exact new line and position match.
Completion or parking clears the matching Now. Choosing a new Now never authorizes a write to it
from an older prompt. Keep scheduling, deadlines and Now independent. Never auto-advance to a
guessed task. Escape from a continuous Inbox planning step returns to that item. A single-item
cancellation ends the operation.

## Acceptance

Use disposable Markdown and isolated profiles with Apple access blocked. Compare the first screen
for plain, Waiting and completed tasks. Cover inherited tags and projects, stale edits, changed
Now targets, cancelling after search, editing titles and links, query selection and empty Inbox
project choices. Check both the development extension and the packaged entry with and without
Foam. Separately send keyboard events to a dedicated VS Code window to check IME composition,
acceptance, cancellation, menu expansion, and focus restrictions. Keep platform and live-service
gaps explicit.

## Returning to the current decision

Find restores a valid selection on cancellation, and keeps the query even when no tasks match.
Review uses the same searchable task menu with a short list of actions for the current scope.
Only offer Skip without a filter. A navigation row clears its own search term. Changing the
scope or returning from preview keeps the user's query. Preserve the chosen project and verify
its source before applying a status. Keep the original Inbox page attached to a failed draft.

Only show the parked deadline row when a Waiting or Someday task has a valid deadline through
the planning date. Separate dates through today from tomorrow when planning tomorrow.
Keep inherited tags and count each task once. Enter opens the matching tasks and Escape
returns to the same list. Inspecting the list never changes the task or schedules a notification.

## In-place guidance and visibility

Use the native keybinding labels where available. Mark static defaults explicitly in Quick Actions
and provide a direct link from the Capture status item to its Keyboard Shortcuts entry.
Tree actions require a row receipt. Enter opens the source where editor bindings apply.
Keep all six default bindings and avoid collecting usage data.

Disambiguate same-page, same-title list entries using the source line, nearest indexed heading
and containing list item. These are search hints only. The signed handle remains the write target.
Run the default host gates in Light Modern with automatic theme switching disabled in the isolated
test profile. Preserve full theme text contrast for binding attributes and in previews, including
completed and empty rows. Omit zero counts so a narrow sidebar shows the relevant deadline first.
