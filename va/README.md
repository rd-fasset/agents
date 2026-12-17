# va: Rikesh's virtual assistant

This is a Claude Code assistant. It triages Slack, Gmail, Google Calendar, Jira and GitHub into a
private dashboard, drafts replies for approval, and auto-accepts meetings that pass the rules
in `profile.md`. It also reads Granola notes and Google Meet transcripts (from Drive). It keeps a
daily meeting digest on the dashboard's Meetings tab and turns each action of yours into an item.
Team members' actions appear only in the digest.

| File | What it is | Where Claude reads it from |
|---|---|---|
| `profile.md` (+ `profile-meetings.md`, `profile-calendar.md`, `profile-dashboard.md`) | People, hours, priorities and autonomy in the core; meeting, calendar and dashboard rules in the parts, read only when needed. Edit these to change behaviour. | Read directly by the two below |
| `scheduled-task/SKILL.md` | The check: probe, stop if quiet, else gather, act, write the dashboard | `~/.claude/scheduled-tasks/va-check/SKILL.md` (and `va-check-offhours` if present; copies, by `install.sh`) |
| `skill/SKILL.md` | The `/va` command: catch-up, scheduling, rule changes | `~/.claude/skills/va` (symlink to `skill/`) |
| `install.sh` | Copies `scheduled-task/SKILL.md` into `~/.claude`. Git hooks run it after every commit, pull and branch switch. | Run by hand or by `../githooks` |
| `dashboard.html` | Source of the dashboard page | Published at https://claude.ai/artifact/B41zYcuPDj9HM4C64A9jEa |

## Setting it up on a new machine

```bash
git clone <this repo> ~/scripts/agents
```

Create the scheduled task in the Claude app first: id `va-check`, on Sonnet, cron `0 10-18 * * 1-5`
(hourly, 10:00–18:00 Melbourne, weekdays), with the folder set to `~/scripts/agents/va` (a code repo's
CLAUDE.md and hooks would load on every run otherwise). For a check between runs, use the task's
**Run now** in the app, or `/va`. The dashboard has no run button: a page can't start a check.

`install.sh` also supports an optional `va-check-offhours` task (same prompt, e.g. hourly at
`0 6-8,20-22 * * 1-5`). It exists on the current machine but is paused.

Then link the skill, install the task prompt and turn on the git hooks:

```bash
ln -s ~/scripts/agents/va/skill ~/.claude/skills/va
bash ~/scripts/agents/va/install.sh --hooks
```

The app only reads the scheduled task's prompt from `~/.claude/scheduled-tasks/va-check/SKILL.md`, and
refuses to open it if it's a symlink (the task then fails every run without saying so). That's why
`install.sh` copies it. The skill can stay a symlink. With the hooks on, committing or pulling a
prompt change updates the installed copy; without them, run `install.sh` after each change.

## Notes

- If you edit the task's prompt in the app, the app writes over the installed copy, and your next commit
  or pull puts the repo version back. Make prompt changes in `scheduled-task/SKILL.md`.
- To republish the dashboard after editing `dashboard.html`, ask Claude to publish it **to the
  existing URL** above. Publishing without that URL creates a new page with an empty database.
- The dashboard's items and meeting digests (`items` and `digests` collections) live in the
  artifact's database, not in this repo. Ask `/va` for a "meeting digest" to build it now.
- To give the VA an instruction, type it in the dashboard: **Tell the VA…** on a card, or the box
  under the header. The next check carries it out and shows the result next to it. Ask `/va` to
  "do my dashboard asks" to run them now.
- `profile.md` names colleagues and internal systems. Keep the repo private.
