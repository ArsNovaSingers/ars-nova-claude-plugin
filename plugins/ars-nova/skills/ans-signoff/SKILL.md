---
name: ans-signoff
description: Closes out a unit of Ars Nova work. First closes the Local PM ticket (comment with outcome and output paths, subtasks, status), because Local PM is the record of done (PROJECT_RULES.md §1). Then updates the relevant production HANDOFF, branch HANDOFF.md or content guide (and claude/WIKI.md's one-line status, if it materially changed) to match what actually happened, with the diff shown for approval before writing. Companion to ans-router: router opens a session by loading state, this skill closes it by saving state, so neither the tickets nor the wiki go stale. Trigger on "sign off", "wrap this up", "update the handoff", "close this out", "ans-signoff", or when a task visibly ships, resolves, or is explicitly finalized within a session. The Season Tracker is no longer a task tracker; it is Kim's season dashboard, and this skill never writes to it.
---

# Ars Nova — Signoff

Update the record to match what actually happened, before the session ends. Two layers, one home
each (PROJECT_RULES.md §1, "do not dual-write"):

- **Local PM** is the record of done: what was asked, what happened, what is left. The ticket
  number is what everyone refers to; the project prefix is only a general type of work.
- **The wiki** (`ArsNovaSingers/ars-nova-wiki`, folder `claude/`) holds what stays true: decisions
  and their reasons, specs, traps, how-tos, current state of a production or branch.

The **Season Tracker** (Google Sheet) is deprecated as a tracker. It is now only Kim's season
dashboard: the concert calendar, board-facing deadlines and cross-team dates. It is not a mirror of
Local PM and is never where "done" is recorded.

This skill exists because nothing else forces the record to reflect finished work. Docs went stale
silently (the People Directory shipped while two HANDOFFs still called it unstarted). `ans-router`
fixes the read side; this skill fixes the write side.

## Connector firewall
Local PM through the Ars Nova Local PM connector. Wiki docs in **ArsNovaSingers/ars-nova-wiki,
folder `claude/`**, on a branch with a PR. If you need to look at the Season Tracker (only to see
whether a dashboard date is affected), use **Ars Nova connectors only** (Ars Nova Google), acting as
your own @arsnovasingers.org identity, and only to *read*.

## Workflow

**1 — Confirm what happened.** Summarize the session's actual outcome from the conversation itself:
what shipped, what was decided, what is now blocked or resolved. Never invent or assume progress
that wasn't actually confirmed in this session.

**2 — Close the Local PM ticket.** This is the record of done; do it first.
- Find the ticket the work ran under (`ans-router` or the request named it). If the work had no
  ticket, file one now in the project that fits the general type of work (create a project if none
  fits and say so), so the outcome has a home.
- Post a comment: what was done, output paths or links, what is not done or not verified, any PR
  link. Tick the subtasks that are done. Set the status (DONE, REVIEW, BLOCKED...) to match reality;
  never mark DONE what this session did not confirm.
- Anything left over becomes a subtask or its own ticket, not a line in a doc.

**3 — Identify the docs touched.** Usually what `ans-router` named at the start: a production, a
branch, or both. A session can touch more than one (e.g. a plugin change that also updates the
website branch). Many sessions need only step 2; touch the wiki only when something that stays
true changed.

**4 — Draft the update, per doc.** Read the current file. Draft only the lines that need to change.
- **Production HANDOFF** (`claude/productions/<slug>/HANDOFF.md`): update Status and its date,
  Decisions, Open questions and Content status, and add one Session log line. Next actions are
  tickets: link the Local PM ticket IDs rather than copying their status. If the production has no
  HANDOFF yet, offer to create one from `claude/Production_HANDOFF_Template.md`.
- **Content guide:** only when the session proved a reusable pattern or taught a lesson. Add a
  dated line. Most sessions don't touch a guide.
- **Branch HANDOFF:** only for what changes how the branch works overall.
- No facts that expire (versions, counts, publish statuses) per PROJECT_RULES.md §14; no ticket
  statuses copied into docs.

**5 — Show, then confirm.** Per `PROJECT_RULES.md` §10, edit the live file and make no backup copy:
git is the history. Show the actual diff or a clear before/after summary and get explicit
confirmation before writing, always. Commit on a branch, open a PR, and put the PR link on the
Local PM ticket.

**6 — Update `WIKI.md`'s one-liner, if it moved.** Only if the one-line summary in `WIKI.md`'s
branch or Productions table is now wrong or meaningfully incomplete. Not for cosmetic changes.

**7 — Check whether any provider changed.** Ask: did this session adopt, drop, trial, reject or
switch any outside service, platform, plugin, mail route, host or paid tool (for Ars Nova or CCN)?
If yes, add a dated row to `claude/infra/Systems_History.md` in the same PR: the current-providers
table if what we use now changed, and always a timeline line with what changed and why. Unknown
details go in as a reasonable placeholder marked [CONFIRM], never left out. If nothing changed,
say so in one line in the report. Moving to a tool we already list (a new feature of an existing
provider) is not a change.

**8 — Flag Kim's dashboard only if a season-level date moved.** If the work changed a concert date,
a board-facing deadline or a cross-team commitment that Kim's Season Tracker dashboard shows, say
so plainly in the report and point to `season-pm` (or Kim) for the dashboard edit. Ordinary task
progress never goes there. This skill never writes to the Tracker.

**9 — Report.** A short summary: the Local PM ticket ID and its new status, which doc(s) changed,
the PR link, whether `WIKI.md` was touched, whether a provider changed (and the Systems_History
row if so), and whether Kim's dashboard needs a date change.

## Guardrails
- **Never invent completed work.** Only record what the conversation actually confirms happened.
- **Local PM first, one home per item.** Status lives on the ticket; lasting knowledge in the wiki.
  Link between them, never copy.
- **Never make a backup copy** unless `PROJECT_RULES.md` §10's narrow exception applies.
- **Never write to the Season Tracker.** It is Kim's dashboard; this skill only flags date changes.
- **Never skip the provider check.** It is how `Systems_History.md` stays true.
- **Don't fire on every small edit.** This is for a genuine unit-of-work close-out, not a running
  commentary after each tool call.
- No emoji. Dates ISO.

## Related skills / refs
- `ans-router` — the opening counterpart; loads state at the start of a session.
- `ans-wiki-lint` — periodic cross-doc health-check, separate from a single session's close-out.
- `season-pm` — keeps Kim's Season Tracker dashboard current (season dates and board-facing
  deadlines only).
- `ans-plugin-publisher` — if the shipped work was a skill/plugin change, that's the pipeline to
  actually ship it; this skill only updates the docs describing it.
- `claude/PROJECT_RULES.md` §1 (Local PM is the record), §10 (backups), §14 (no expiring facts).
- `claude/infra/Systems_History.md` — the provider history step 7 keeps current.
- `claude/How_We_Run_Claude.md` — the SOP that defines productions and guides.
