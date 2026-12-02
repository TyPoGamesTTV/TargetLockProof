# TargetLock Proof

The measured numbers behind one long Claude Code session: a single session that ran for **159 hours across 98
automatic compactions**, and inside it a single turn that ran **56.9 hours across 48 compactions without stopping**,
from one prompt on 30 November to its first stop on 2 December.
It was building **Colour Studio**, an Android colouring app by TyPoMooGames. The agent works with **TargetLock**, a
private tracker and MCP server of ours that holds the project's state (bugs, features, decisions, rulings, critic
findings) outside the model's context.

**This was real work on a real app,** not a benchmark or a demo loop. Colour Studio is in closed testing on Google Play
with real testers on real tablets, and goes public on **10 December 2026**. Every commit counted here went into it. See
what's been shipping in the changelog: **https://typomoogames.dev/changelog/**

This repo is here so anyone can check the claims. It holds numbers only: no source code, no prompts, nothing of how
TargetLock works inside. For more, email **hello@typomoogames.dev**.

All times are UTC. Snapshot: **2026-12-02 12:09 UTC**, 26 minutes after the turn ended. (The first version of this repo
was taken at 2026-12-01 19:01 UTC, while the turn was still running. Its numbers are in the git history.)

## The session and the turn

| | Session | The long turn |
|---|---:|---:|
| Started | 2026-11-25 20:51 | 2026-11-30 02:51 |
| Ended | still open at the snapshot | **2026-12-02 11:43** (its first stop) |
| Wall clock | **159.3 h** (6.6 days) | **56.9 h** |
| Working time (gaps of 30 min or less) | 150.0 h | 56.9 h |
| Longest pause | 174 min | **10 min** |
| Compactions | **98** | **48** (about one every 71 min) |
| Stops (the agent ending a turn) | 68 | **1**, the one that ended it |
| Prompts from the developer | 242 | 1, then 43 more sent while it worked |
| Tool calls | 19,649 | 6,061 |
| Subagents started | 120 | 32 |
| TargetLock calls (failed) | 4,358 (70, 1.6%) | 1,438 (3, 0.2%) |
| Commits | 272 | 57 |
| Size of the state summary given back after each compaction | 6,823 to 7,928 characters | 6,896 to 7,828 characters |

The model was Claude Opus 5.5 at effort `xhigh` for most of the session, including the first 52.8 hours of the turn.
On Dec 2 at 07:41 the developers moved it up to Claude Fable 5.2 (`claude-fable-5-2`) mid-turn, and the turn carried
on without stopping. That switch and two earlier ones on Nov 29 are in `data/session.json`. The session id `1a78a994-77a4-47d0-be6b-49f8ed0a0686` is the same from the first event to
the last. It was never cleared.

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
| Fixes sent back from verify | **4**, all in the first 17 hours (Nov 26), then none for 6 days |
| Closed items reopened by the developers | 0 |
| Checks failed at sign-off | 0 (of 41 sign-offs) |
| Features dropped or rejected by the developers | 0 |
| Revert commits | 0 |

The four send-backs were three bugs, one of them sent back twice. They were on task but not yet working on the real
tablet, and all were signed off the next day.

**Caught by the harness (counts for)**

| | |
|---|---:|
| Critic findings fixed before reaching the developers | **501** (plus 25 rejected with a reason, 43 moved to their own items, 3 duplicates; 4 still open) |
| Its own closed work reopened when it found a problem | 6 |
| Items it filed that already existed, then caught and closed itself | 4 of 4 |

**On task**

| | |
|---|---:|
| Commits naming the tracked item they serve | **271 of 272** (the other was a version bump for a store release) |
| Features it created that trace to a developer's request | **28 of 28** (21 from the developers' ideas, 6 quoting their words or an answered question, 1 split from a feature) |
| Rulings and decisions it recorded that carry the developers' words or answer | **71 of 71** |

**Context rot**

| | |
|---|---:|
| Questions it asked the developers | 82 |
| Asked twice | **0** |
| TargetLock calls failing, by day | 2.6%, 2.2%, 2.0%, 3.5%, 2.1%, **0.6%**, **0.2%**, **0%** (the last three are the turn's days; Dec 2 to the snapshot) |

## Across the house

Colour Studio's run isn't a one-off setup. The same harness runs every active project, so here are all three, over
everything each has recorded, from its first tracked session to the snapshot.

| | Brickfall | TablArt | Colour Studio |
|---|---:|---:|---:|
| Tracked since | Oct 24 | Nov 11 | Oct 26 |
| Sessions | 183 | 4 | 29 |
| Tool calls | 92,887 | 26,038 | 43,907 |
| Compactions | 128 | 56 | 162 |
| Longest session, working hours (wall clock) | **220.3** (375.7), 61 compactions | 142.7 (394.9), 40 compactions | 150.0 (159.3), 98 compactions |
| Longest turn | 5.9 h | 8.9 h | **56.9 h**, 48 compactions |
| Turns over 10 hours | 0 | 0 | 2 |
| Commits (naming a tracked item) | 1,571 (96.2%) | 477 (86.4%) | 826 (90.8%) |
| **Corrected by a human (counts against)** | | | |
| Fixes sent back | 2 | 0 | 25 |
| Checks failed at sign-off | 1 | 0 | 0 |
| Items dropped or rejected | 1 | 0 | 5 |
| Sign-offs | 64 | 9 | 247 |
| **Caught by the harness (counts for)** | | | |
| Critic findings fixed (rejected with a reason) | 1,918 (109) | 774 (29) | 1,088 (72) |
| Its own closed work reopened | 23 | 4 | 16 |
| Duplicates it filed, all caught and closed by itself | 157 | 4 | 6 |
| **On task, and context rot** | | | |
| Features it created, traced to a request automatically | 189 of 227 | 35 of 41 | 98 of 112 |
| Rulings it recorded, the owners' words found automatically | 721 of 1,007 | 229 of 256 | 336 of 363 |
| Questions asked (asked twice) | 453 (0) | 123 (0) | 266 (1) |
| TargetLock calls failed | 1.1% | 1.8% | 1.5% |

Together: 216 sessions, 162,832 tool calls, 346 compactions, 2,874 commits and 3,780 critic findings fixed, against 27
fixes sent back by a human in 320 sign-offs.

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

The files agree with each other. The hourly rows add up to the totals (19,649 tool calls, 4,358 TargetLock calls, 70
failed, 242 prompts, 100 starts, 68 stops, 28,723 events). The 100 rows of `compacts.csv` are 1 startup, 1 resume and 98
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
  The 6.8 to 7.9 thousand characters is TargetLock's state summary, given to the agent on top of it.
- **What kind of start it was, before Dec 1.** From Dec 1 each start records its kind (19 of the compactions). Before
  that it's worked out: the first start is the startup, a start after a session end is a resume, and every other start
  is a compaction.
- **The turn wasn't unattended.** The developers sent 43 messages while it worked, and it took them without stopping.
  It never tried to stop until the end: its one stop event, after 56.9 hours, is the one that ended it. TargetLock can
  hold a stop back to keep the agent on queued work, but it never did in this turn.

## Kept private

TargetLock's code, its database layout, the content of its state summary, the hooks and their setup, the prompts,
the critic's instructions, the project's source code, item titles, commit messages, and anything that names a person,
a machine or an address.
