---
name: "ans-router"
description: "Identifies which Ars Nova production and branch a request belongs to, loads that production's HANDOFF and the branch's HANDOFF or guide from the ars-nova-wiki repo, and for anything visual or audience-facing also loads the season style sources and the matching build standard, before any other action. Runs first on any Ars Nova work; also on \"what branch is this\", \"route this\", \"ans-router\"."
---

# Ars Nova — Router

Say which branch a request belongs to, out loud, before doing anything else. Routing used to be
silent and manual: a session was supposed to read `claude/WIKI.md` and match the request to a
branch, but nothing forced it or made the decision visible. This skill is the fix. It runs first,
and its output is always a plain statement of the branch and the docs being loaded.

## Where the docs live
The operating docs live in GitHub: **ArsNovaSingers/ars-nova-wiki, folder `claude/`, main
branch**. Read them from there (ars-nova-github-max connector, or `gh` on PULSE). The Claude
Project's knowledge files are a frozen 2026-10-15 snapshot; never read or cite them.

## Connector firewall
If a request needs live-state confirmation to route correctly (rare), use **Ars Nova connectors
only**, acting as your own @arsnovasingers.org identity. Never `aromis-*`, `personal-google`, or
default `gmail`.

## Workflow

**1 — Read the branch table.** Read `claude/WIKI.md`'s branch table if it hasn't been read this
session. Eight branches: Website, Ticketing, Portal, Marketing, Graphic Design, Plugins, Season
Ops, Infra. Each has its own status doc (`claude/<branch>/HANDOFF.md`; the Plugin Build Registry
for Plugins; `claude/season-ops/` for Season Ops). The Season Tracker is Kim's season dashboard,
not a status doc or a task tracker. If WIKI.md lists a branch this skill does not,
the WIKI wins: route by it and flag this skill as stale.

Also read WIKI.md's **Productions** table (one row per concert or project, each with its own
`claude/productions/<slug>/HANDOFF.md`) and its **Content guides** list.

**2 — Match the request to a branch.** Read the actual request, not keywords in isolation: "fix
the checkout button" is Ticketing even without the word "ticket." Then check for a production:
does the request name a concert or project, or clearly belong to one? A request can have both a
production and a branch; the branch is the type of work.

**3 — State it plainly.** First line of the response: *"Branch: Website — loading
`claude/website/HANDOFF.md`."* Not optional narration. The point is that the routing decision is
visible and can be caught if it's wrong. With a production: *"Production: Darkness & Light,
Branch: Marketing — loading `claude/productions/darkness-and-light/HANDOFF.md`, then
`claude/marketing/EMAIL-GUIDE.md`."* If the work runs under a Local PM ticket, name it in the
same line: *"Ticket: DKL-14."*

**4 — Load before acting.** Read these before any other action:
- **Local PM ticket:** if the request names one, read it first. Local PM is the record of done
  (`PROJECT_RULES.md` §1); the ticket number carries the work and `ans-signoff` closes it. If
  there is no ticket yet, say so in the routing line; `ans-signoff` files one at close-out.
- **Production named:** its HANDOFF first, then the guide for that type of work. If no guide
  exists, load the branch HANDOFF instead. If the production has no row or no HANDOFF yet, say
  so in the routing line, route by branch, and offer to create it at sign-off.
- **No production:** the branch HANDOFF, then the guide if the work matches one.

Exception: a
request fully answered by a `PROJECT_RULES.md` non-negotiable doesn't need a full HANDOFF load;
cite the rule and skip to step 7.

**5 — Creative output: load the style layer too.** If the request produces anything an audience
or a funder will see (an email, a social post, an ad, a poster or other print piece, a web page
or its copy, a video title card, a text message), the HANDOFF alone is not enough. Also load:
- **Season style:** the Google Doc "ArsNova_26-27_Season_Styles"
  (`18UghnYM4W2qAdheXuCCs4I7lPaWIak4crk_GFWhQN1I`): fonts (Cinzel display, Montserrat body) and
  colors. For look and materials, the "Confluence — Creative Brief (26-27)".
- **Voice:** the Ars Nova Writing Style Guide (Operations shared drive → SOP Library → Branding &
  Design).
- **The build standard for that medium.** Email: `claude/marketing/Email_Build_Standard.md`
  (Cinzel titles must be images; Gmail and Outlook drop web fonts). Print and design-tool work:
  `claude/graphic-design/HANDOFF.md`. If no standard exists for the medium, say so in the
  routing line and offer to create one at sign-off.
State it in the routing line: *"Branch: Marketing — loading `claude/marketing/HANDOFF.md`, plus
the season style and `Email_Build_Standard.md`."*

**6 — Ambiguous or multi-branch: ask, don't guess.** If the request could belong to more than
one branch, or clearly spans branches (a marketing push tied to a ticketing deadline), ask which
apply via AskUserQuestion rather than picking one. A production plus one type of work is not
ambiguous; don't ask about that.

**7 — Proceed.** Once the branch (or branches) is named and its docs are loaded, do the work.

## Guardrails
- **Never skip stating the branch.** Even a one-line answer gets a one-line branch statement
  first, unless it's a pure `PROJECT_RULES.md` lookup.
- **Never skip the style layer for creative output.** Season emails went out with titles in
  Georgia for weeks because routing loaded only the Marketing HANDOFF, where the style was one
  pointer at line ~1027, and the template's note about web fonts sat in an HTML comment.
- **Never guess on ambiguity.** Ask.
- **Light touch for pure Q&A.** Don't force a full HANDOFF read for a one-line factual answer
  already in `PROJECT_RULES.md` or `WIKI.md`.
- No emoji. Dates ISO.

## Related skills / refs
- `ans-signoff` — the closing counterpart: this skill loads state at the start, `ans-signoff`
  saves it at the end (Local PM ticket first, then the HANDOFFs).
- `ans-wiki-lint` — periodic health check across all docs.
- `season-pm`, `ans-task-runner`, `project-secretary`, `ars-nova-secretary`, `ars-nova-web`,
  `ans-blog-writing` — the branch-specific skills this routes into.
- `claude/WIKI.md` — the branch and Productions tables this skill reads every time.
- `claude/How_We_Run_Claude.md` — the SOP that defines productions and guides.
- `claude/marketing/Email_Build_Standard.md` — the email standard loaded in step 5.