**English** · [日本語](SH-XXXX-session-progress-page.ja.md)

# SH-XXXX — A progress page for each session

<!-- SH-METADATA -->
| Field | Value |
|---|---|
| Proposal | SH-XXXX |
| Author | [@0x0c](https://github.com/0x0c) |
| Status | **Proposed** |
| Topic | Protocol |
| Implementing PR | — |
| Related | [SH-0024](../SH-0024-session-overview/SH-0024-session-overview.md) |
<!-- /SH-METADATA -->

## Introduction

We add a progress page to the dashboard: a *Progress* tab in the detail panel that shows one
session's work item. A work item is the piece of work that the session carries out, such as one
proposal or one issue. The page holds:

- a heading
- the item's status
- links
- a short description
- a numbered list of workflow steps
- a work log

To feed the page, we extend the messages that a sub-session pushes to the hub with a few optional
fields. A workflow updates the page with one `session-hub report` command at each checkpoint.

## Motivation

A person who runs a multi-step workflow in a session wants to answer three questions at a glance:
what the work is, which step the session is on, and what happened so far. The dashboard answers none
of the three well today:

- The task list is not a step list. The to-do hooks own that list: TodoWrite replaces the whole list
  with the agent's current to-do items, and TaskCreate and TaskUpdate mix those items into it. A
  workflow therefore cannot keep its own numbered steps there.
- A summary holds 80 characters, and each new summary replaces the previous one. No field holds a
  description of the work, the status of the item (for example "Approved"), the name of the
  workflow, or a link other than the pull request (PR).
- The feed mixes every event of the session, so the milestones are hard to pick out.

The common workaround is a hand-built status page that the agent rewrites at each checkpoint. The
agent has to read the old page and write the whole new page, which costs far more tokens than a
one-line command.

Once the change ships, a user can select a session, open the *Progress* tab, and see the
description, the current step, and every logged milestone. The tab updates in real time, and each
update costs the agent one command.

## Detailed design

The change touches four parts:

- the event schema
- the command-line interface (CLI)
- the dashboard page
- the reporting skill

It adds no event type, no server endpoint, and no stored file.

### New fields

A `start` or `report` event may carry the following optional fields. All are plain text.

| Field | CLI option | Limit | Meaning |
|---|---|---|---|
| `item_title` | `--item-title` | 120 characters | Heading of the page |
| `item_state` | `--item-state` | 40 characters | Status of the item, in the workflow's own words |
| `item_tone` | `--item-tone` | `done`, `active`, or `neutral` | Color of the status badge; `neutral` when absent |
| `workflow` | `--workflow` | 40 characters | Name of the workflow that drives the work |
| `about` | `--about` | 600 characters | One paragraph that describes the work |
| `links` | `--link LABEL=URL` | 5 links; label 40, address 500 characters | Named links |
| `step_updates` | `--step ID=STATE[:TITLE]` | title 80 characters | Changes to the step list |
| `steps_reset` | `--reset-steps` | flag | Empty the step list before the changes apply |
| `log` | `--log` | 200 characters | One work log entry |

The rules for the fields are these:

- **Last value wins.** `item_title`, `item_state`, `workflow`, and `about` keep their last value. An
  empty string clears the field. A send with `item_state` and no `item_tone` resets the tone to
  `neutral`, so an old color never describes a new status. A send
  with `item_tone` and no `item_state` recolors the current status.
- **Links replace.** A send with `links` replaces the whole list. A single `--link ""` empties the
  list. In any other value, the label ends at the first `=`, so an address may contain `=`; the
  command rejects a value without `=` or with an empty label. A link address must start with `http://` or `https://`; the hub rejects any other address.
  `links` is a list of `{"label", "url"}` objects.
- **Log entries accumulate.** Each `log` stays on its event, and the page lists every entry.
- **Limits.** The hub clips over-long text with an ellipsis, as it does for the summary. When it
  records an event, it rejects a link address over 500 characters or without `http://` or
  `https://`, a sixth link, a 61st step, and an unknown `item_tone`. When it reads a stored event, it
  applies the same checks, drops each new field that fails one, keeps the rest of the event, and
  clips over-long text as on recording.

### Steps

The hub folds the step list into `steps` in the session's status, a list of `{"id", "t", "s"}`
objects. The list is separate from `tasks`, so the to-do hook never changes it.

- `id` is a dotted number such as `5` or `6.1`. It has one to four parts joined by dots, and each
  part is a number from 1 to 999 without a leading zero; any other id is malformed. The page sorts steps by the numbers in the id, so
  `6.10` follows `6.9`.
- `s` is one of the task states: `todo`, `doing`, `done`, or `skip`. A state of `-` removes the
  step. Removing an id that the list does not hold changes nothing.
- `TITLE` is required when the id is new, and optional afterwards. The state ends at the first
  colon, so a title may contain colons.
- The list holds at most 60 steps.

The hub applies `step_updates` to the current list when it records the event, the same way it
applies the task updates of `--task`, and stores the resulting `steps` on the event. As with `task_updates`, the stored event holds the result
and not `step_updates` or `steps_reset`; reading a stored event drops a malformed `steps` list. The hub rejects
a new id without a title, a malformed id, and an unknown state.

A workflow sends the list once and then sends the changes alone:

```bash
session-hub report --workflow implement --item-title "SH-0007 — Group sessions by project" \
  --item-state "In progress" --item-tone active --about "Group the session list by project." \
  --link "Proposal=https://example.com/SH-0007.md" \
  --step "1=doing:Plan" --step "2=todo:Implement" --step "3=todo:Verify"
session-hub report --step 1=done --step 2=doing --log "Confirmed the plan with the user."
```

To expand step 2 into units, the workflow removes `2` and adds `2.1` and `2.2`:

```bash
session-hub report --step 2=- --step "2.1=doing:Schema" --step "2.2=todo:Dashboard"
```

### The Progress tab

The tab follows the *Overview* tab of the detail panel. It shows the selected session, and asks the
user to select a session when none is selected. From top to bottom it holds:

1. The heading: `item_title`, or the session's name when `item_title` is empty.
2. One line with the status badge, the workflow name, the links, and the time of the last update.
3. *About*: the `about` paragraph.
4. *Steps*: one row per step with a mark for its state. The page indents a dotted id by one level for each
   dot, whether or not the list holds the parent step.
5. *Work log*: the session's `log` entries with their local times, the newest first.

The page omits a part that has no value. When the session has no `item_title`, `item_state`,
`workflow`, `about`, `links`, `steps`, or `log` entry, the page shows the heading and one line, "No
progress reported yet". The type filters, the heartbeat checkbox, the search box, and the order controls are
hidden in the tab. The page writes every value as text, never as markup, and opens links in a new
window without a reference to the dashboard. Every label has an English and a Japanese entry in
`MESSAGES`, and the playbook gains a story for each state of the page.

The feed shows the `log` text on its event row, so that a report with a log entry alone is not
blank. A report that changes the steps or any other new field also shows a chip on its row that
names what changed. A snapshot exported with `session-hub export` carries the page with it.

### Reporting skill and token cost

The `session-hub-report` skill gains a short section: use the new options when the work follows a
numbered workflow, and send them with the report that the checkpoint needs anyway. The `ask`, `pr`, `ready`,
`done`, and `fail` commands take none of the new options. At a checkpoint that uses one of these
commands, the workflow sends a separate `session-hub report` when the page has to change. The hooks stay as
they are. The output that a parent session reads (`session-hub attention`, `session-hub log`,
`session-hub status` without `--json`, and the `[HUB/1]` lines) does not include the new fields. A
report that carries only new fields still adds one line without text to `session-hub log`, so the
skill asks the agent to send the new fields with a report that the checkpoint needs anyway. The
other outputs do not grow. `session-hub status --json` prints the whole status and therefore includes the new
fields; the orchestration skill does not call it.

### Compatibility

All fields are optional, and an older command keeps working with a newer hub. A newer command that
talks to an older running hub loses the step changes: the older hub stores `step_updates` and
`steps_reset` on the event without applying them, and the newer hub ignores both keys when it reads a
stored event. After an upgrade, stop the hub with `session-hub stop` and start it again with
`session-hub serve` (with `HUB_AUTOSTART=1`, the next session start launches it). After the restart, send the step list
again with titles: until then, the hub rejects a title-less change to a step it does not hold, and
with it the whole report. The skill says both.

### Tests

The tests cover each new rule:

- folding and clearing of every field, and the tone rules
- rejected link addresses
- over-limit values, and malformed fields in stored events
- chips for changed fields
- step merging, ordering, reset, and every rejected step form
- the CLI options
- the presence of the tab's labels in both languages

A browser check with demo data confirms the page's layout.

### Out of scope

- A page that joins several sessions that work on one item.
- A page that a person without access to the machine can open.
- Filling steps or log entries from hooks without a command.

## Alternatives considered

- **One page per work item across sessions.** The page would follow an item from design to review,
  but the hub would need an item identifier as a second axis beside the session. We chose the
  session, which the store, the filters, and the detail panel already use.
- **Reuse `tasks` for the steps.** The design would need no new list, but the to-do hooks replace
  the tasks, or mix the agent's to-do items into them.
- **Build the work log from summaries.** The agent would send nothing extra, but hooks also set the
  summary, so the log would mix milestones with passing activity.
- **Reuse `note` for log entries.** `report --note` already stores free text, and the `command`
  event uses `note` for the parent's instruction. The work log would then pick up every existing note
  and would have to filter out instructions.
- **A new collection view.** Collections project events into cards or tables. The page needs a
  header, an ordered list, and a log for one session, which neither view can express.
- **A separate page at its own address.** A bookmarkable page is closer to a standalone document,
  but it repeats the dashboard's styles, localization, and live connection.

## Progress

- [ ] Design approved
- [ ] Implementation with tests
- [ ] Documentation updated (README.md, docs/DESIGN.md, skills)

## References

- [`session_hub/schema.py`](../../session_hub/schema.py) — field limits, validation, and folding.
- [`session_hub/core.py`](../../session_hub/core.py) — `merge_tasks()` and `record()`.
- [`session_hub/cli.py`](../../session_hub/cli.py) — the `start` and `report` commands.
- [`session_hub/hooks.py`](../../session_hub/hooks.py) — `todo()`, which replaces the task list.
- [`session_hub/templates/dashboard.html`](../../session_hub/templates/dashboard.html) — the tabs of
  the detail panel.
- [`skills/session-hub-report/SKILL.md`](../../skills/session-hub-report/SKILL.md) — the reporting
  skill.
