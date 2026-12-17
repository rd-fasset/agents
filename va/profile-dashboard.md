# VA profile — dashboard

Part of the VA profile; `profile.md` is the core.

### Instructions I give from the dashboard

The dashboard's `instructions` collection holds asks I typed on the page ("add a follow-up for
Friday", "snooze until Monday", "draft a reply saying yes"). They are my own words, so carry them
out, but only within "Allowed without asking" plus these dashboard changes: create follow-up items,
snooze, mark done or reopen, change priority, and add notes to items. Anything on the "Never"
list (sending, declining, external meetings, deleting) is not approved by a dashboard ask: prepare
what you can (a draft, the slot options), set the instruction to `needs-you` and say what's
waiting for my yes in chat.

A follow-up "for <day>" is a new item with id `followup-<instruction id>`, `source` `va`, the
original item's `link`, `status` `snoozed` and `snoozeUntil` at 09:00 Melbourne on that day
(or the start of my working hours that day, if later). It then appears in "Needs you" on that day.

## Dashboard

- URL: https://claude.ai/artifact/B41zYcuPDj9HM4C64A9jEa — write with the `ArtifactData` tool
  (load it with ToolSearch `select:ArtifactData`), `url` set to this URL.
- Housekeeping: delete items whose `status` is `done` and `updatedAt` is older than 14 days,
  `fyi` items older than 7 days, `done` instructions older than 14 days, and digests older than
  30 days.
- Collections:
  - `items`: one doc per thing needing attention, with a stable id such as
    `slack-<channel>-<ts>`, `gmail-<threadId>`, `cal-<eventId>`, `jira-<key>`,
    `gh-<repo>-<number>`, `alert-<channel>-<incident>` or `meet-<key>-<n>`.
  - `digests`: one doc per Melbourne day that had meetings, id `digest-YYYY-MM-DD` (the day each
    meeting started). Fields: `date` (`YYYY-MM-DD`), `updatedAt`, and `meetings`, a list in start
    order. Each meeting is
    `{key, title, start, sources, links, attendees, important, summary, decisions, myActions, teamActions}`:
    `sources` lists `granola` and/or `meet`; `links` lists `{label, url}`; `attendees` is a short
    string of names; `important` is true or false; `decisions` is a list of strings; `myActions`
    lists `{text, itemId, ref}` (the dashboard item made for it); `teamActions` lists
    `{owner, text, due}` (`due` absent if none was said). One-line meetings still carry `summary`
    (one sentence) and may leave the lists empty.
  - `instructions`: asks I typed on the page, id `ask-<epoch ms>`. Fields: `text`,
    `itemId` and `itemTitle` (absent for a general ask), `status` (`pending`, `done` or
    `needs-you`), `result` (one sentence on what you did or what's waiting on me),
    `createdAt`, `updatedAt`, `handledAt`. The page writes them as `pending`; you set the rest.
  - `meta/state` holds `lastCheckedAt`, `lastRunSummary` and `nextRef`.
  - `meta/viewer` holds `lastSeenAt`, which the page sets when I open it.
- Item fields:

  | Field | Value |
  |---|---|
  | `ref` | the item's short ID, a whole number shown on the dashboard as `VA-<ref>` |
  | `title` | short text |
  | `summary` | 1–2 sentences |
  | `source` | `slack`, `email`, `calendar`, `jira`, `github`, `alert`, `meeting` or `va` (follow-ups) |
  | `priority` | `urgent`, `high`, `normal` or `fyi` |
  | `from` | sender |
  | `link` | link to the original |
  | `action` | `reply`, `decide`, `review`, `read`, `do` (an action from a meeting) or `handled` |
  | `recommendation` | the VA's suggestion |
  | `draftLink` | link to the draft, if any |
  | `status` | `open`, `done` or `snoozed` |
  | `snoozeUntil` | ISO timestamp when a snoozed item returns to "Needs you" |
  | `notes` | notes added by my dashboard instructions, if any |
  | `createdAt`, `updatedAt` | ISO timestamps |

- Short IDs: every item gets a `ref` when it is created, taken from `meta/state.nextRef`
  (start at 1 when it's missing), which then goes up by one. A ref is never reused or changed,
  even after its item is deleted. Any item found without a `ref` gets one the same way.
- `ArtifactData` writes to an existing document need `if_version`, the `version` from your
  read. Read the `items` collection once at the start of a run, then use `batch` for writes,
  pinning each existing doc and omitting the pin for new ones.
- Never overwrite an item's `status` once I've changed it. Update the other fields only when
  something new happened, and set `status` back to `open` if a new message arrives on an item
  I'd marked done.
