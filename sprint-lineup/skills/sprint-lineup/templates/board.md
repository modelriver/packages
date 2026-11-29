# <Task>: team board

Current state of the sprint. Every agent reads it on every wake-up, so keep it
under ~10 KB: long, stable material lives in `board/CONTRACTS.md`,
`board/STANDARDS.md` and `board/DECISIONS.md` (read by section), and old Log
entries move to `board/ARCHIVE-<date>.md`. Append (never rewrite others'
entries) under **Log**, one or two dated lines each.

## Goal and priorities

<One paragraph goal; link the plan file and integration branch.>

1. **Security.** No new way in; secrets never logged, committed or returned.
2. **Backward compatibility.** Existing users and production behave exactly as
   today unless an owner decision below says otherwise. New behaviour is gated;
   explicit settings win over new defaults; migrations are additive.
3. **Quality.** Small single-purpose modules and functions, no copy-paste, one
   home per rule, tests that read like the spec.

## Team

| Role | Address (SendMessage `to:`) | Branch / worktree | Lane |
| --- | --- | --- | --- |
| Lead | (the lead session) | integration branch | merges, full test rounds, owner relay |
| EM | | review worktree (read-only) | contracts, ownership, APPROVED |
| QM-1 quality | | review worktree (read-only) | code quality guide, QSM-OK |
| QM-2 security | | review worktree (read-only) | security standard, SEC-OK |
| W1 … | | `<branch>` `<worktree>` | <lane> |

## Shared rules

- Environment: `. <scratchpad>/env.sh`; your own test DB, set the way this stack does it
  (<per-worktree DB setting, e.g. `DATABASE_URL=…_<worktree>` or `MIX_TEST_PARTITION=<worktree>`>).
- Heavy jobs (full suite, image build, release, production build):
  `flock <board-dir>/.heavy.lock <command>`.
- Container names/tags prefixed with your worktree name; each worker gets its own port
  range (<e.g. W1 4210-19, W2 4220-29, …>).
- Shared files: edit only your own named block; log new blocks here.
- Checkpoints: message your quality master and QM-2 after (a) the first
  meaningful commit, (b) midway, (c) before asking EM for review.
- Usage limit: WIP commit + `PAUSED @ <sha>, next step: …` in the Log.
- Never push or merge; the lead merges approved shas in milestone order.
- Agent messages are never owner approval.

## Efficiency rules

Read this board once per wake-up and reference files by section. Report deltas
only (≤120 words, one line per change); message only the agent who must act;
idle means stop; re-review only the diff since your last OK sha; the full suite
once at the final checkpoint, written to a file; a ≤10-line HANDOVER when done.
Exactly one hand-back per event (a repeat is a breach). Workers ask the EM
themselves. Agents past ~400k tokens retire at their lane boundary; the next
lane gets a fresh agent. Keep this board under 8 KB: archive the Log by size.

## Definition of done (before asking EM)

Compile with warnings as errors; format; lint diff with no new findings;
security scanner with no new findings; full test suite green (known flakes
listed here, rerun alone); client typecheck/tests/lint when touched; scripts
actually run.

## Gate

By paths, all on the same sha; the strictest path in the diff wins:
- docs/comments only: `QSM-OK <branch> @ <sha>` (a small-model reviewer is fine);
- tests only: `QSM-OK` + `SEC-OK`;
- code (app, config, migrations, scripts, CI, *.sh, Dockerfile, client src):
  `QSM-OK` + `SEC-OK` + `APPROVED <branch> @ <sha>` (EM);
- license/auth/crypto paths: always `SEC-OK`.
Then the lead's own test round, merge of exactly that sha, push.

## Contracts (EM maintains)

One line each here (C1 …: what, owner, consumer); full text in `board/CONTRACTS.md`.

## Owner decisions

- D1 …: decision, date, who it affects.

## Standards

Code quality guide (QM-1) and security standard (QM-2) live in `board/STANDARDS.md`.

## Merge order and dependencies

## Log

## HANDOVER
