# TargetLock Proof

The measured numbers behind one long Claude Code session: a single session that ran for **142 hours across about 91
automatic compactions**, and inside it a single turn that ran **40+ hours across 41 compactions without stopping**.
It was building **Colour Studio**, an Android colouring app by TyPoMooGames. The agent works with **TargetLock**, a
private tracker and MCP server of ours that holds the project's state (bugs, features, decisions, rulings, critic
findings) outside the model's context.

This repo is here so anyone can check the claims. It holds numbers only: no source code, no prompts, nothing of how
TargetLock works inside. For more, email **hello@typomoogames.dev**.

All times are UTC. Snapshot: **2026-12-01 19:01 UTC**. The turn was still running when it was taken.

## The session and the turn

| | Session | Current turn |
|---|---:|---:|
| Started | 2026-11-25 20:51 | 2026-11-30 02:51 |
| Wall clock to the snapshot | **142.2 h** (5.9 days) | **40.2 h** |
| Working time (gaps of 30 min or less) | 132.8 h | 40.2 h |
| Longest pause | 174 min | **10 min** |
| Compactions | **91** | **41** (about one every 59 min) |
| Stops (the agent ending a turn) | 67 | **0** |
| Prompts from the developer | 232 | 1, then 37 more sent while it worked |
| Tool calls | 17,708 | 4,411 |
| Subagents started | 111 | 23 |
| TargetLock calls (failed) | 3,734 (70, 1.9%) | 957 (3, 0.3%) |
| Commits | 261 | 46 |
| Size of the state summary given back after each compaction | 6,823 to 7,928 characters | 6,896 to 7,828 characters |

The model was Claude Opus 5.5, at effort `xhigh` when the snapshot was taken (two model or effort switches, on Nov 29,
are in `data/session.json`). The session id `1a78a994-77a4-47d0-be6b-49f8ed0a0686` is the same from the first event to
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
| Fixes sent back from verify | **4**, all in the first 17 hours (Nov 26), then none for 5 days |
| Closed items reopened by the developers | 0 |
| Checks failed at sign-off | 0 (of 32 sign-offs) |
| Features dropped or rejected by the developers | 0 |
| Revert commits | 0 |

The four send-backs were three bugs, one of them sent back twice. They were on task but not yet working on the real
tablet, and all were signed off the next day.

**Caught by the harness (counts for)**

| | |
|---|---:|
| Critic findings fixed before reaching the developers | **471** (plus 24 rejected with a reason, 38 moved to their own items, 3 duplicates) |
| Its own closed work reopened when it found a problem | 6 |
| Items it filed that already existed, then caught and closed itself | 3 of 3 |

**On task**

| | |
|---|---:|
| Commits naming the tracked item they serve | **260 of 261** (the other was a version bump for a store release) |
| Features it created that trace to a developer's request | **27 of 27** (20 from the developers' ideas, 6 quoting their words or an answered question, 1 split from a feature) |
| Rulings and decisions it recorded that carry the developers' words or answer | **57 of 57** |

**Context rot**

| | |
|---|---:|
| Questions it asked the developers | 72 |
| Asked twice | **0** |
| TargetLock calls failing, by day | 2.6%, 2.2%, 2.0%, 3.5%, 2.1%, **0.6%**, **0.2%** (lowest on the last two days) |

## The data

| File | What it holds |
|---|---|
| `data/session.json` | The session's totals. |
| `data/turn.json` | The current turn's totals. |
| `data/compacts.csv` | Every start of the session: time, kind (startup, resume, compact), the summary's size, minutes since the one before, whether it's in the turn. |
| `data/activity-hourly.csv` | Every hour from the first to the last (quiet hours as zeros): tool calls, TargetLock calls and failures, prompts, starts, stops. |
| `data/daily.csv` | The same by day, with the critic's reviews and findings. |
| `data/tools.csv` | Calls by tool type, for the session and the turn. MCP servers are grouped by server. |
| `data/commits.csv` | Every commit in the window: time, short hash, type (feat, fix, perf, test, ...), whether it names a tracked item. No messages. |
| `data/drift-scorecard.json` | The drift scoring above, with the time of each correction. |
| `SHA256SUMS` | Hashes of these files and of the database snapshot they were taken from. |

The files agree with each other. The hourly rows add up to the totals (17,708 tool calls, 3,734 TargetLock calls, 70
failed, 232 prompts, 93 starts, 67 stops, 25,515 events). The 93 rows of `compacts.csv` are 1 startup, 1 resume and 91
compactions, and 41 of the compactions are in the turn.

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
- **What kind of start it was, before Dec 1.** From Dec 1 each start records its kind (12 of the compactions). Before
  that it's worked out: the first start is the startup, a start after a session end is a resume, and every other start
  is a compaction.
- **The turn wasn't unattended.** The developers sent 37 messages while it worked, and it took them without stopping.
  It never tried to stop: there was no stop event in 40 hours.

## Kept private

TargetLock's code, its database layout, the content of its state summary, the hooks and their setup, the prompts,
the critic's instructions, the project's source code, item titles, commit messages, and anything that names a person,
a machine or an address.
