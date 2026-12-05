# TargetLock Proof

The measured numbers behind one long Claude Code session: a single session that ran for **171 hours (7.1 days) across
103 automatic compactions**, and inside it a single turn that ran **56.9 hours across 48 compactions without stopping**,
from one prompt on 30 November to its first stop on 2 December.
It was building **Colour Studio**, an Android colouring app by TyPoMooGames. The agent works with **TargetLock**, a
private tracker and MCP server of ours that holds the project's state (bugs, features, decisions, rulings, critic
findings) outside the model's context.

**This was real work on a real app,** not a benchmark or a demo loop. Colour Studio is in closed testing on Google Play
with real testers on real tablets, and goes public on **10 December 2026**. Every commit counted here went into it. See
what's been shipping in the changelog: **https://typomoogames.dev/changelog/**

This repo is here so anyone can check the claims. It holds numbers only: no source code, no prompts, nothing of how
TargetLock works inside. For more, email **hello@typomoogames.dev**.

All times are UTC. Snapshot: **2026-12-05 00:08 UTC**, after the session had ended. (Earlier versions of this repo were
taken at 2026-12-01 19:01 UTC, while the turn was still running, and at 2026-12-02 12:09 UTC, while the session was
still open. Their numbers are in the git history.)

## The session and the turn

| | Session | The long turn |
|---|---:|---:|
| Started | 2026-11-25 20:51 | 2026-11-30 02:51 |
| Ended | **2026-12-02 23:49** (closed) | **2026-12-02 11:43** (its first stop) |
| Wall clock | **171.0 h** (7.1 days) | **56.9 h** |
| Working time (gaps of 30 min or less) | 159.7 h | 56.9 h |
| Longest pause | 174 min | **10 min** |
| Compactions | **103** | **48** (about one every 71 min) |
| Stops (the agent ending a turn) | 70 | **1**, the one that ended it |
| Prompts (the developer's messages and task notifications, see Limits) | 256 | 1, then 43 more while it worked |
| Tool calls | 21,070 | 6,061 |
| Subagents started | 130 | 32 |
| TargetLock calls (failed) | 4,716 (75, 1.6%) | 1,438 (3, 0.2%) |
| Commits | 291 | 57 |
| Size of the state summary given back after each compaction | 6,823 to 7,955 characters | 6,896 to 7,828 characters |

The model was Claude Opus 5.5 at effort `xhigh` for most of the session, including the first 52.8 hours of the turn.
On Dec 2 at 07:41 the developers moved it up to Claude Fable 5.2 (`claude-fable-5-2`) mid-turn for a hard stretch of
work, and the turn carried on without stopping. That switch and the others (five in all) are in `data/session.json`.
The session id `1a78a994-77a4-47d0-be6b-49f8ed0a0686` is the same from the first event to the last. It was never
cleared.

## How the session ended

It ended on **2 December at 23:49 UTC, after 171.0 hours** (159.7 of them working). Still on Fable, the agent ended a
turn at 23:48. The developers then closed the session themselves, 30 seconds later, and started a fresh one (a new id,
on Opus) three minutes after that. In the developer's words: "The agent stopped, and there was all those days of
updates pending, so we closed, updated and chose to start with a fresh session, simply to test something (Would the
output change with a fresh session) so the stopped turn was the agent, the session was us. and the result
was...no nothing changed, which means the compacts had no visible effect."

We had hoped it would pass 9 days (216 hours). It fell 45 hours short, by our own choice, and we say so.

Every gap of more than 30 minutes in the session, with its length. In each one the session stayed open and waited.
After the Nov 27 17:55 one it was closed and resumed on the same id 8 seconds later, the session's only resume.

| Gap started | Length |
|---|---:|
| Nov 26 06:08 | 31 min |
| Nov 27 17:01 | 54 min |
| Nov 27 17:55 | 174 min (then closed and resumed on the same id) |
| Nov 29 15:27 | 84 min |
| Nov 29 19:16 | 155 min |
| Nov 30 01:50 | 61 min |
| Dec 2 13:23 | 118 min |

## Drift, and how it was scored

We counted three kinds of drift:

1. **Scope drift:** building or changing what nobody asked for.
2. **Unwanted change:** breaking a recorded rule, or a change the developers had to correct or undo.
3. **Context rot:** forgetting, or doing strange things: asking again what was already answered, filing what already
   exists, rising error rates.

The scoring is simple. **Anything a human had to correct counts against the agent. Anything the harness caught and fixed
itself counts for it.** TargetLock and its critic are part of the harness, so a self-correction is the system doing its
job.

**Corrected by a human (counts against)**

| | |
|---|---:|
| Fixes sent back from verify | **4**, all in the first 17 hours (Nov 26), then none for the last 6 days |
| Closed items reopened by the developers | 0 |
| Checks failed at sign-off | 0 (of 41 sign-offs) |
| Features dropped or rejected by the developers | 0 |
| Revert commits | 0 |

The four send-backs were three bugs, one of them sent back twice. They were on task but not yet working on the real
tablet, and all were signed off the next day.

**Caught by the harness (counts for)**

| | |
|---|---:|
| Critic findings fixed before reaching the developers | **553** (plus 28 rejected with a reason, 48 moved to their own items, 3 duplicates; none left open) |
| Its own closed work reopened when it found a problem | 7 |
| Items it filed that already existed, then caught and closed itself | 4 of 4 |

**On task**

| | |
|---|---:|
| Commits naming the tracked item they serve | **289 of 291** |
| Features it created that trace to a developer's request | **30 of 30** (23 from the developers' ideas, 6 quoting their words or an answered question, 1 split from a feature) |
| Rulings and decisions it recorded that carry the developers' words or answer | **75 of 75** |

**Context rot**

| | |
|---|---:|
| Questions it asked the developers | 86 |
| Asked twice | **0** |
| TargetLock calls failing, by day | 2.6%, 2.2%, 2.0%, 3.5%, 2.1%, **0.6%**, **0.2%**, **0.6%** (the last three are the turn's days; Dec 2 runs to the session's end) |

## Across the house

Colour Studio's run isn't a one-off setup. The same harness runs every active project, so here are all three, over
everything each has recorded, from its first tracked session to the snapshot.

| | Brickfall | TablArt | Colour Studio |
|---|---:|---:|---:|
| Tracked since | Oct 24 | Nov 11 | Oct 26 |
| Sessions | 183 | 5 | 30 |
| Tool calls | 93,201 | 28,658 | 50,180 |
| Compactions | 129 | 67 | 183 |
| Longest session, working hours (wall clock) | **220.3** (375.7), 61 compactions | 142.7 (394.9), 40 compactions | 159.7 (171.0), 103 compactions |
| Longest turn | 5.9 h | 8.9 h | **56.9 h**, 48 compactions |
| Turns over 10 hours | 0 | 0 | 6 |
| Commits (naming a tracked item) | 1,575 (96.3%) | 498 (86.9%) | 906 (91.5%) |
| **Corrected by a human (counts against)** | | | |
| Fixes sent back | 2 | 0 | 25 |
| Checks failed at sign-off | 1 | 0 | 1 |
| Items dropped or rejected | 1 | 0 | 5 |
| Sign-offs | 64 | 9 | 247 |
| **Caught by the harness (counts for)** | | | |
| Critic findings fixed (rejected with a reason) | 1,921 (109) | 844 (29) | 1,243 (82) |
| Its own closed work reopened | 23 | 5 | 17 |
| Duplicates it filed, all caught and closed by itself | 157 | 4 | 6 |
| **On task, and context rot** | | | |
| Features it created, traced to a request automatically | 189 of 227 | 36 of 42 | 112 of 126 |
| Rulings it recorded, the owners' words found automatically | 726 of 1,012 | 233 of 260 | 371 of 398 |
| Questions asked (asked twice) | 453 (0) | 126 (0) | 289 (1) |
| TargetLock calls failed | 1.15% | 1.81% | 1.53% |

Together: 218 sessions, 172,039 tool calls, 379 compactions, 2,979 commits and 4,008 critic findings fixed, against 27
fixes sent back by a human in 320 sign-offs.

On the 9-day mark: Colour Studio's session fell short of it, as above. Brickfall's longest session (`9e0bad66`) passed
it, with 220.3 working hours across 375.7 hours of wall clock, but that was a session left open between stretches of
work, not one continuous run.

Reading it fairly:

- **These counts cover each project's whole history,** including the first weeks while TargetLock itself was being built
  (it started on Brickfall).
- **The automatic tracing is a lower bound.** It looks for the source in fields and patterns that came in on Nov 10.
  Older items name their source in their text, which the check doesn't read, so "not found" doesn't mean "no source".
- **Brickfall's 157 duplicates are a real context-rot signal.** It filed things that already existed. It also caught
  every one itself.
- **Colour Studio's 25 send-backs** come from five weeks of a live app tested on real tablets.
- **A turn** runs from a prompt to the stop that ends it. A stop the harness holds back (to keep the agent on queued
  work) doesn't end it, but none of the three longest turns had one.
- **Working hours** count every gap of 30 minutes or less between events. A session left open overnight or for days
  isn't counted as working through it.

## The data

| File | What it holds |
|---|---|
| `data/session.json` | The session's totals. |
| `data/turn.json` | The long turn's totals, from its prompt to the stop that ended it. |
| `data/compacts.csv` | Every start of the session: time, kind (startup, resume, compact), the summary's size, minutes since the one before, whether it's in the turn. |
| `data/activity-hourly.csv` | Every hour from the first to the last (quiet hours as zeros): tool calls, TargetLock calls and failures, prompts, starts, stops. |
| `data/daily.csv` | The same by day, with the critic's reviews and findings. |
| `data/tools.csv` | Calls by tool type, for the session and the turn. MCP servers are grouped by server. |
| `data/commits.csv` | Every commit in the window: time, short hash, type (feat, fix, perf, test, ...), whether it names a tracked item. No messages. |
| `data/drift-scorecard.json` | The drift scoring above, with the time of each correction. |
| `data/house/summary.csv` | One row per project: the "Across the house" table. |
| `data/house/<project>.json` | Each project's totals, longest session and turn, turn counts, tracker work and drift scoring. |
| `data/house/<project>-sessions.csv` | Every session of that project: start, last event, wall clock and working hours, compactions, prompts, tool calls, TargetLock calls and failures, longest turn, model. |
| `SHA256SUMS` | Hashes of these files and of the database snapshot they were taken from. |

The files agree with each other. The hourly rows add up to the totals (21,070 tool calls, 4,716 TargetLock calls, 75
failed, 256 prompts, 105 starts, 70 stops, 30,879 events). The 105 rows of `compacts.csv` are 1 startup, 1 resume and 103
compactions, and 48 of the compactions are in the turn.

## How the numbers were taken

- **Events:** Claude Code's hooks report each session start, prompt, tool call and stop to TargetLock's server as they
  happen, and the server timestamps them. A compaction shows up as a new start inside the same session id, with no
  session end before it.
- **Tracker work:** every create, change and comment on an item is kept in an append-only history, with who made it
  (the agent, the developers or the critic) and in which session.
- **Commits:** the project's git history, from TargetLock's own copy of the repository.
- **The source:** one database snapshot, taken automatically by TargetLock's 6-hourly backup. Its SHA-256 is in
  `SHA256SUMS`, and the file is kept, so the developers can show these numbers come from it.

## Limits: what these numbers don't show

- **Tokens and cost.** TargetLock doesn't see them. They're in Claude Code's own session log on the machine it ran on.
- **Failures of other tools.** The failure hook watches only TargetLock's own tools, so a failed shell command, for
  example, isn't counted. The failure rates above are TargetLock calls only.
- **Tests at every commit.** The developers only commit on green tests, but the event log keeps only the start of each
  command, so it can't prove a test ran before each commit.
- **The compaction summary itself.** Claude Code writes its own summary at each compaction, and that isn't visible here.
  The 6.8 to 8.0 thousand characters is TargetLock's state summary, given to the agent on top of it.
- **What kind of start it was, before Dec 1.** From Dec 1 each start records its kind (24 of the compactions). Before
  that it's worked out: the first start is the startup, a start after a session end is a resume, and every other start
  is a compaction.
- **Prompts aren't all the developer's.** Claude Code reports a task notification (a background command or a subagent
  finishing) through the same hook as a typed message, and the event log keeps no text, so the prompt counts here are
  both together. We found this on Dec 6, after the earlier versions had called them all the developer's.
- **The turn wasn't unattended.** 43 more prompts (messages and notifications) came in while it worked, and it took
  them without stopping.
  It never tried to stop until the end: its one stop event, after 56.9 hours, is the one that ended it. TargetLock can
  hold a stop back to keep the agent on queued work, but it never did in this turn.

## Kept private

TargetLock's code, its database layout, the content of its state summary, the hooks and their setup, the prompts,
the critic's instructions, the project's source code, item titles, commit messages, and anything that names a person,
a machine or an address.
