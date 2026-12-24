---
name: daily-watch
description: "Daily unattended research run for SafeAI.watch: scan labs, evaluators, governments, courts, preprints, news, and X and Bluesky for early signals of new AI safety and security events, keep only what clears the publish bar, open or update one PR through the add-source workflow, and merge it after Codex and Neon reviews. Most days it publishes nothing. Use for /daily-watch or when the safeai-daily-watch scheduled task fires."
---

# Daily watch

Research every day; publish only when something clears the bar in
[bar.md](references/bar.md). A run that finds nothing worth adding writes its report and
stops. That is the expected outcome on most days.

The run is unattended. Nobody answers questions, so never ask: when a candidate is unclear,
skip it and record why in the run report. Topics and day briefs cannot be skipped, because the
build fails without them. When a topic, a summary or a Five to read pick is a close call, make
the call add-source `references/topics.md` supports best and list it in the PR
body under "Judgment calls", with the option you passed over, so the user can change it
with a follow-up after the merge. Invocation authorizes reading, a branch, commits,
push, opening or updating one PR, and step 10's review and merge. The owner decided on
2026-12-24 that this routine merges its own PR after review; a merge to `main` publishes the
site through Vercel. It does not authorize pushing to `main` directly, force-pushing,
merging any other PR, or deleting anything on GitHub. Run `/codex-review` and `/neon-review`
only in step 10.

## Rules

- Every rule in `.claude/skills/add-source/SKILL.md` ("Rules that do not bend") applies to
  every entry this run drafts. At the start of each run, read from `origin/main` that file,
  its `references/entries.md`, `references/sourcing.md`, `references/placement.md`, and
  `references/topics.md` (topics and day briefs), each via `MSYS_NO_PATHCONV=1 git -C
  C:/Users/Home/CoreWise/SafeAI.Watch show origin/main:.claude/skills/add-source/<file>`.
- The routine edits only `src/data/events.json`, `src/data/days.json` and the README files
  generated from the record (`README.md`, `assets/readme/*`). Homepage features, page copy
  and layout stay as they are; suggest changes in the PR body instead.
- No per-run limit: publish everything that clears the bar, and nothing that does not.
  The bar decides, not the count.
- Subagents inherit the session model; omit `model`.
- Paths are absolute in every command (Bash cwd resets each call). Prefix `git show
  <rev>:<path>` with `MSYS_NO_PATHCONV=1`. Never use EnterWorktree or Agent `isolation`.
- X and Bluesky reads go through `scripts/x-signals.mjs` (free routes first, paid X search
  only while twitterapi.io has credit). Never curl the twitterapi.io API directly and never
  run two searches at once.

## State

State lives outside the repo so it survives across runs and worktrees:
`D:\CoreWise\_artifacts\SafeAI.Watch\daily-watch\`. If `D:\` is missing or not writable,
use `C:\Users\Home\CoreWise\_artifacts\SafeAI.Watch\daily-watch\` and say so in the report.

| File | Holds |
|---|---|
| `last-run.json` | `{ "date": "YYYY-MM-DD" }` of the last finished run |
| `seen.jsonl` | One line per judged candidate: `leadUrl`, `primaryUrl`, `title`, `eventDate`, `found`, `verdict` (`published`, `pr`, `held`, `skipped`), `reason`, and `pr` (number) for `pr` verdicts. Append only; the latest line for an event wins. |
| `runs/<date>/` | Lane outputs (`lane-*.jsonl`, `x-raw.jsonl`, `x-gaps.jsonl`), this run's `verdicts.jsonl` (same fields as `seen.jsonl`, moved there only after delivery) and `report.md` |
| `runs/<date>/bin/` | This run's copy of the skill's `scripts/` folder |
| `tracked.jsonl` | Items still in motion (bills, suits, motions, investigations, rulemakings, order deadlines): `entryUrl`, `title`, `kind`, `jurisdiction`, `id` (bill or docket number, or null), `statusUrl` (official page to check), `status`, `statusDate`, `added`, `lastChecked`, `open` (false once final). Append only; the latest line for an `entryUrl` wins. |

## Workflow

1. **Window and base.** `git -C C:/Users/Home/CoreWise/SafeAI.Watch fetch origin`. Every
   run scans the same rolling window: the 30 days up to and including today, whatever the
   last run covered and whatever dates the record already has entries for. Sources publish,
   get indexed and get covered late, and a day with entries can still hold events the
   record missed; the record and `seen.jsonl` keep repeats out. One exception: X account
   timelines start three days before `last-run.json` `date` (the full 30 days on the first
   run), because posts do not appear in a timeline after the fact. Check for an open
   routine PR:
   `gh pr list --repo ryanportfolio/SafeAI.Watch --state open --json number,headRefName,url,body`
   and keep the PR whose `headRefName` starts with `daily-watch/`.
   The record to dedupe against is `origin/main`'s `events.json` plus that PR branch's, if
   one is open. Export the skill's scripts from `origin/main` into `runs/<date>/bin/`
   (`x-signals.mjs`, `x-handles.json`, each via `MSYS_NO_PATHCONV=1 git show
   origin/main:.claude/skills/daily-watch/scripts/<file> > <bin>/<file>`) and check each
   file is non-empty. `<skill-dir>/scripts/` in [watchlist.md](references/watchlist.md)
   means that `bin` folder.
2. **Scan.** Launch the five lanes in [watchlist.md](references/watchlist.md) and one
   follow-ups lane as parallel research subagents in one message. The follow-ups lane gets
   every open item in `tracked.jsonl` and, for each, checks its `statusUrl`, the court
   docket or legislature's status page, and a WebSearch for the item since `statusDate`.
   It reports each decisive step with its official source as a candidate (the outcome is
   the event; date it by the source), records other changes of status (party filings,
   scheduling, cosponsors) in the item's status without a candidate, notes unchanged
   items in one line each, and
   writes `runs/<date>/lane-followups.jsonl`. The "Follow-ups" rules in
   [bar.md](references/bar.md) apply. Give each scan lane the window, its lane, the candidate format,
   the sensitive-material rule, and the state folder path; each writes
   `runs/<date>/lane-<name>.jsonl`. Only the signals lane runs `x-signals.mjs`. Give each
   lane the path to `seen.jsonl`: lanes may leave out events whose latest verdict is
   `skipped` or `published`, and must still report `held` ones, since a new route may have
   opened. Every lane also searches the shared themes in watchlist.md, AI and biology
   first.
3. **Recall check.** Before triage, test the lanes against the widest net. Take every
   `aggregators` and `people` post in the window with at least 500 likes, plus every post
   of any size that touches theme 1 (AI and biology). Each one must match a lane candidate,
   an event already in the record or `seen.jsonl`, or get a one-line dismissal in
   `report.md` (off topic, market chatter, duplicate). Anything left over is a miss: trace
   it now as a candidate (find who said or did what, and the open original), and list
   every miss in the report and PR body with the lane that should have caught it, so the
   watchlist can be fixed.
4. **Triage.** Merge the lanes and dedupe across them. Then drop, matching by any URL
   (lead or primary) and by event (the same happening from another source or outlet).
   Follow-ups are the exception: a status change from the follow-ups lane is a new event
   even when its source is a page the record already links (a docket, a bill's status
   page), so match those by item and status step, not by URL, and prefer a URL specific to
   the new step (the order, the vote record) where one exists. Drop:
   - anything already in the record;
   - events whose latest `seen.jsonl` verdict is `skipped` or `published`;
   - `pr` events whose PR is still open or was merged. A `pr` event whose PR was closed
     without merging counts as `skipped` (the user declined it); do not re-propose it
     unless a later development makes it a new event.
   Re-judge `held` events: publish if a route opened, keep holding while the first hold is
   under seven days old, then mark `skipped`. Judge the rest against
   [bar.md](references/bar.md), including its paywall routine. Everything that passes
   goes into this run's PR; there is no per-run limit. With more than about ten, draft
   them in parallel subagents grouped by theme (add-source fan-out mode), each writing its
   entries to its own file, then merge them into `events.json` in date order. Write every
   judged candidate's verdict to this run's `runs/<date>/verdicts.jsonl`, not to
   `seen.jsonl`: verdicts reach the ledger only in step 11, after delivery, so a run that
   fails partway leaves nothing suppressed and the next run judges those candidates again.
5. **Nothing passes.** Append `verdicts.jsonl` to `seen.jsonl`, write `report.md`, update
   `last-run.json`, update `tracked.jsonl` for the items the follow-ups lane checked, and
   stop. No worktree, branch, commit or PR.
6. **Workspace.** If a routine PR is open, add a worktree on its branch:
   `git -C C:/Users/Home/CoreWise/SafeAI.Watch worktree add -B <headRefName> C:/Users/Home/CoreWise/_wt/SafeAI.Watch/daily-<date> origin/<headRefName>`,
   then merge `origin/main` into it (no rebase, no force-push). On a conflict in
   `events.json`, resolve it only when each side of every conflicting hunk holds entries
   that side added since the merge base: keep both sides' additions in date order. In
   `days.json`, take either side for a conflicted date and rewrite that date's brief in step 7.
   When a hunk removes or changes an entry that the merge base had (main may have deleted or
   corrected it on purpose), or a conflict is in any other file, run `git merge --abort`,
   stop and report. After any merge, conflicted or not, compare the entries main added since
   the merge base with this branch's own entries, by URL and by event: where both hold the
   same event, remove this branch's copy (main's is already merged) and say so in the PR
   body. Note every date whose entry count the merge or a removal changed. Otherwise
   `worktree add -b daily-watch/<date> <same path> origin/main`. If the path already exists
   from a crashed run, remove that worktree first. Run `npm ci` there.
7. **Draft.** For each kept candidate, run add-source workflow steps 2 to 5 (get the content,
   trace and check claims, select and draft) with this run's sources as the material. Every
   entry gets 1 to 3 `topics` from add-source `references/topics.md`
   (Bio, Cyber, Rogue agents, Alignment, Superintelligence, Harm to people, Military,
   Lab conduct). Save source checks under `<worktree>/.tmp/add-source/<slug>/`. Step 6
   (placement) becomes suggestions in the PR body, except the day briefs, which this run
   writes. Once all entries are in `events.json`, write or update the brief in
   `src/data/days.json`, per topics.md, for every date that gained or lost entries in this
   run or in step 6 (the merge and any duplicate removed), and every date where an existing entry's title changed (its
   slug changes) or it gained or lost the Bio topic: a summary once the date has 3 or more
   entries, and the Five to read (`highlights`) once it has 6 or more, re-picked from all of
   that date's entries, not only this run's. Nobody
   reviews the pick before the PR, so apply topics.md's significance ranking and Bio rule
   yourself and record, per date, why each of the five made it and what ranked just below.
8. **Verify.** add-source step 7: one fresh subagent per run re-fetches every source and
   checks every claim and quote in the drafted entries, and checks that every fact in each
   day summary this run wrote or changed is stated in that date's entries; fix or drop what
   fails. Dropping an entry changes its date's count, so redo that date's brief per step 7.
   Then, in the worktree, `npm run build` (it also validates topics and day briefs),
   `node scripts/readme/build.mjs` (regenerates the README
   and masthead from the record), `node scripts/readme/build.mjs --check` and
   `node scripts/readme/meta.mjs --lint` (the PR-side README gate). The README CI job fails on stale output, and
   `npm run build` does not catch it. If a check fails and the cause is not in the drafted
   entries or the day briefs this run wrote, stop and report; do not touch other files to
   make it pass.
9. **Deliver.** Commit `src/data/events.json`, `src/data/days.json` and the regenerated
   `README.md` and `assets/readme/*` only, with the repo trailer, message in a `.tmp` file and
   `git commit -F`. Push. With no open PR:
   `gh pr create --head daily-watch/<date> --base main --body-file <file>`, title
   `Daily watch: <date>`. With an open PR: push to its branch and append a dated section to
   its body (`gh pr edit --body-file`). Body sections per run: window and lanes scanned;
   entries added (date, category, topics, title, source, why it cleared the bar); day briefs
   written or changed, and for each Five to read the reasoning from step 7; judgment calls
   (close topic, summary or Five to read decisions, each with the option passed over); held and skipped
   candidates worth the user's attention, with reasons; paywall routes tried; placement
   suggestions; checks run. End with the PR attribution line.
10. **Review and merge.** The owner decided on 2026-12-24 that this routine reviews and
   merges its own PR. This is the normal review path, not `/merge` merge mode: do not open
   `.claude/skills/merge/SKILL.md`, whose merge mode needs a typed command. Check the PR
   from step 9 with `gh pr view <n> --repo ryanportfolio/SafeAI.Watch --json
   headRefName,author,files,body`: its head branch starts with `daily-watch/`, its author is
   this machine's `gh` login, and it changes only `src/data/events.json`,
   `src/data/days.json`, `README.md` and `assets/readme/*`. If any check fails, or the body
   already has an `Auto-merge: blocked` section from an earlier run, skip to step 11 and
   leave the PR open; this run still adds its entries to a blocked PR (step 6) but spends no
   reviews on it until the owner resolves it. Nobody is present to answer or waive anything,
   so every "stop and ask" in a review skill, and every "stop and report" in steps 6 and 8
   reached from this step, means the PR is blocked.
   - **Round.** Run `/codex-review` and `/neon-review` (`gemini-4-neon-high`) in parallel, one
     subagent each, on the PR's branch diff (`--base origin/main`) at the current head.
     Both reviewers only report: tell each to make no edits, commits or pushes, whatever its
     skill says about fixing, and wait for both before any fix. Verify every finding as each
     skill says. A reviewer that does not complete (after Codex's one retry; Neon has none)
     blocks the PR.
   - **Fix.** Fix confirmed 🔴 and 🟡 findings only, never 🟢, inside the four allowed files
     and under every rule above (add-source rules, entries.md, topics.md). A finding that an
     entry is unsupported, wrong or misleading is fixed by correcting the entry from its
     source or dropping it; never argue it away. A fix that changes or drops an entry redoes
     that date's brief per step 7. Then rerun step 8's checks (`npm run build`, the README
     build, `--check` and `--lint`), commit, push. A finding that needs any other file, or an
     unproven security or data-loss concern, blocks the PR.
   - **Main moved.** Before each round and before merging, `git fetch origin`. If
     `origin/main` has commits the branch lacks, merge it in exactly as step 6 says (the same
     abort, duplicate and brief rules), rerun step 8's checks, and push; the next round
     reviews that head.
   - **Cap.** At most 3 rounds. A round that pushed anything is followed by another round at
     the new head. Pass = the latest round ran at the current head, both reviewers completed,
     and no confirmed 🔴 or 🟡 remains. No pass after 3 rounds blocks the PR.
   - **Merge.** On a pass, check CI on that head (`gh pr checks <n> --repo
     ryanportfolio/SafeAI.Watch`): `Node`, `Firmware` and `README` must each be listed and
     pass; pending: wait up to 15 minutes; missing, failing or still pending: blocked. Then
     `gh pr merge <n> --repo ryanportfolio/SafeAI.Watch --squash --match-head-commit <head>`
     and confirm with `gh pr view <n> --repo ryanportfolio/SafeAI.Watch --json
     state,mergeCommit`. A refused merge or a state other than `MERGED`: blocked. Vercel
     deploys production on its own.
   - **Blocked.** Discard any fix not yet pushed so the worktree is clean, append a dated
     `Auto-merge: blocked` section to the PR body with the open findings and the reason, and
     go to step 11. The PR waits for the owner.
11. **Close out.** Write `report.md` (window, counts per lane, verdicts, follow-up changes,
   topics assigned to each new entry, day briefs written or changed, PR link, merged or
   blocked with the reason, and per step 10 round: the reviewers that ran, the findings
   that survived verification, and what was fixed) and write today's date to `last-run.json`. Only now, with the
   push and PR confirmed, append `verdicts.jsonl` to `seen.jsonl`: entries in the PR as `pr`
   with its number (`published` once it merged), entries dropped at verification or by a
   step 10 fix as `held` or `skipped` with the reason (also when an earlier run added the
   entry), and the
   rest as judged. If delivery failed, append nothing and say so in the report. Append to `tracked.jsonl`: a line
   for every new entry in the PR that bar.md says to track (with its official status page
   and current status), an updated line for every tracked item checked this run (status,
   `lastChecked`), and `open: false` for items whose outcome is now final. Drop items whose
   only entry was in a PR closed without merging. Remove the worktree with `git worktree remove <path>` once the PR
   merged or was left blocked (its `node_modules` is a real folder from `npm ci`, not a
   link). Close any browser you opened. End the run with a four-line summary: entries added,
   each with its topics; day briefs written or updated, by date, or "none"; PR link with
   "merged" or "blocked: <reason>", or "no PR"; notable held items.
