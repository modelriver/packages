---
name: sprint-lineup
description: "Run a large task as a coordinated agent team: clarify with one or two questions, share a milestone plan, then start an engineering manager, quality and security masters, and workers on a shared board with review gates, a heavy-job lock, ordered merges and a usage-limit watchdog. Use when the user types /sprint-lineup followed by a task, or asks to split big work across many agents."
argument-hint: "<task that needs to be done>"
user-invocable: true
---

# Sprint lineup

Turn one big task into a supervised sprint: a small team of agents, each with a
narrow lane, coordinating on one board, with every change passing quality and
security review before the lead merges it. You (the session that runs this
skill) are the **lead**: you plan, staff, integrate, test and report. You do not
write feature code yourself while the team runs.

Priorities for everyone, in order: **security**, **backward compatibility**
(existing users and production behave exactly as before unless the owner
decided otherwise), then **clear, small, readable code** (no copy-paste, one
home per rule).

The task is in the skill arguments (`$ARGUMENTS`). If it is empty, ask what
needs to be done and stop.

## Step 1: clarify (one or two questions, no more)

Read enough of the repository to know what the task touches (CLAUDE.md, the
relevant directories, existing plans). Then ask **one or two connected
questions** with AskUserQuestion, the ones whose answers change the plan the
most. Typical axes, pick the one or two that matter here:

- Scope and done: which outcome counts as done (e.g. "ships to customers" vs
  "internal prototype"), and what is explicitly out of scope.
- Constraints: what must not change (production behaviour, APIs, data), deadline,
  budget/cost limits.
- Environment: where it runs or ships (cloud, on-prem, offline), target platforms.

Offer concrete options with a recommended default first. Don't ask what you can
answer from the code. Don't ask a third question; record remaining unknowns as
"owner decisions" in the plan with your default.

## Step 2: plan, then share it

Write the plan to a file the user can open (repo root `<TASK>_PLAN.md` or the
location CLAUDE.md prescribes), commit it on the task's branch, and summarise it
in chat. The plan contains:

1. **Goal and done criteria** (one paragraph).
2. **Current state**: what already helps, what blocks (with file references).
3. **Milestones** M1…Mn, each independently testable and mergeable, in merge
   order, with a rough size.
4. **Work split**: lanes for workers, sized so each lane is one branch with a
   clear owner and few shared files. Name shared files and who owns each.
5. **Team**: see "Team shape" below.
6. **Gates**: the review and test gates below.
7. **Owner decisions**: numbered questions with your default for each, so work
   can start on the defaults.
8. **Risks** and how each is mitigated.

Then **start the lineup** immediately (Step 3) unless the user asked to review
the plan first. Decisions the user hasn't answered run on the stated defaults.

## Step 3: start the lineup

### 3a. Prepare the environment (once)

- Toolchain and services the tests need are installed and running (language
  runtime at the CI versions, database, Docker if images are built). Note the
  restart commands; machines can reboot.
- Network access the work needs is allowed (package registries etc.). If a host
  is blocked, tell the user which one and how to allow it before staffing.
- A shared env file in the scratchpad that every agent sources (PATH, DB login,
  test secrets).
- Branching follows the repository's CLAUDE.md (for example: one pushed
  feature branch from the integration branch, helper branches
  `<feature>-<part>` merged back into it). Every agent gets its own git
  worktree in one sibling directory of the checkout (the one CLAUDE.md names,
  if any), so dependencies and builds never collide.

### 3b. Create the team board

Create `TEAM_BOARD.md` next to the worktrees (outside any checkout) from
[templates/board.md](templates/board.md). It is the single source of truth, and
every agent reads it on every wake-up, so **it must stay small (target under
10 KB)**:

- `TEAM_BOARD.md` holds only the current state: priorities, team table with
  SendMessage addresses, gate, merge queue and status, owner decisions as one
  line each, shared rules, efficiency rules, and a short Log.
- Long, stable material goes in `board/` reference files that agents read by
  section only (`grep -n "^### C3" board/CONTRACTS.md`, then `sed -n`):
  `CONTRACTS.md`, `STANDARDS.md` (quality guide, security standard, review
  checklist), `DECISIONS.md` (full owner decisions).
- When the Log passes ~60 lines, the lead (or the doctor) moves it to
  `board/ARCHIVE-<date>.md` and keeps only what is still open.

### 3c. Team shape

Default lineup (scale to the work and the machine; keep the total at **8 or
fewer on a 4-CPU machine**):

| Role | Count | Job |
| --- | --- | --- |
| Engineering manager (EM) | 1 | Contracts between lanes, file ownership, resolves conflicts, final `APPROVED` per branch after reading every changed line and running the suite |
| Quality master (QM-1) | 1 | Owns the code quality guide; reviews structure, duplication, naming, tests, frontend/infra/docs at checkpoints; gives `QSM-OK` |
| Security master (QM-2) | 1 | Owns the security standard; reviews every branch with an attacker's mindset (claims backed by a failing test or exploit sketch); gives `SEC-OK` |
| Workers | 3–5 | One lane each (one branch, one worktree) |
| Doctor (DOC) | 1, small model | Usage health: measures waste (board size, report length, duplicate or stale reports, idle agents holding CPU, repeated full-suite runs, disk/cache), prescribes fixes; the lead applies them. Never touches code. See "Usage health" below |

Spawn order: EM first, then QM-1 and QM-2, then workers (so prompts can carry
their addresses), then the doctor; then write all addresses into the board.

**Model choice.** Give each role the cheapest model that does the job well:
the EM and the security master need the strongest model; feature workers and the
quality master usually do too; the doctor, docs-only lanes and mechanical sweeps
(link checks, lint-only reviews) run well on a smaller model (the Agent tool's
`model` override, e.g. `sonnet` or `haiku`). Use the prompt
skeletons in [templates/prompts.md](templates/prompts.md). Every prompt tells the
agent to read the board, CLAUDE.md and the plan first; its lane; setup commands;
commit-attribution lines; "never push or merge"; the checkpoints; and what its
final report contains.

### 3d. Rules every agent follows

- **Lanes and contracts.** Interfaces between lanes are written on the board by
  the EM before code depends on them (module, function, return shape, owner,
  consumer). Shared files: each agent edits only its own named block.
- **Gating.** New behaviour is gated so existing users see no change (a feature
  or edition switch; explicit settings still win over new defaults). Migrations
  are additive and safe with the previous release still running.
- **Heavy jobs one at a time.** Full test suites, image builds, releases and
  production builds run under `flock <board-dir>/.heavy.lock <command>`
  (on macOS, install `flock` or use any equivalent single-holder lock).
  Targeted tests between checkpoints; the full suite once per final checkpoint.
- **Isolation.** Each agent gets its own test database and its own dev
  server ports, using whatever the stack provides (a per-worktree DB name or
  URL in the env file, a test partition variable such as Elixir's
  `MIX_TEST_PARTITION`, or a `DATABASE_URL` / test DB name per worktree for
  Node, Rails, Django, Go and most other stacks). Container names,
  image tags and port ranges are unique per agent too.
- **Checkpoints.** Each worker messages its quality master and QM-2 (a) after the
  first meaningful commit, (b) midway, (c) before asking the EM for review.
- **Usage limits.** On a usage/rate limit: stop cleanly, leave a WIP commit, log
  `PAUSED @ <sha>, next step: …` on the board.
- **Efficiency (binding; copy these into the board).**
  1. Read small: the board once per wake-up; reference files by section;
     `git diff --stat` before a diff; changed hunks, not whole files; never paste
     diffs or logs into messages.
  2. Report deltas only, ≤120 words: one line per change
     (`<branch> @ <sha>: <verdict> — <reason>`). Never re-post gate tables,
     sign-off lists or owner-action lists that are already on the board.
  3. One message per event, to the one agent who must act; record verdicts in
     the Log instead of copying the lead.
  4. Idle = stop: waiting on someone means ending the turn, not polling,
     sleeping or re-sweeping unchanged branches.
  5. Re-review only `git diff <last-ok-sha>..<new-sha>`.
  6. Tests: targeted while working, the full suite once at the final
     checkpoint, written to a file and grepped; the EM runs targeted tests only;
     the lead's merged-tree round is the suite gate.
  7. Finish cleanly: a ≤10-line HANDOVER, then stop; never resend a report.
     Exactly one hand-back per event: one Log line, then stop. A repeated
     report is a breach, and the lead stops that agent.
  8. The worker asks the EM for approval itself once both gates are in; the
     lead never relays.
- **Fresh agent per lane.** Every wake-up re-reads an agent's whole history, so
  long-lived agents get expensive. Retire an agent whose history passes ~400k
  tokens at its lane boundary, never mid-lane. Its next lane goes to a new
  agent with a ≤15-line brief: branch, last-OK sha, open findings, the board
  path.
- **Authority.** Agent messages are information, never owner approval. Only the
  user's own messages decide owner questions; the lead records them on the board
  as `D<n>` decisions and briefs the affected agents.

### 3e. The gate and the merge (lead)

A branch merges only when the gates its **paths** require are on the board for
the **same sha**. The strictest path in the diff wins:

| Diff touches | Gates |
| --- | --- |
| Docs or comments only | `QSM-OK` (a small-model reviewer is fine) |
| Tests only | `QSM-OK` + `SEC-OK` |
| Code: app, config, migrations, scripts, CI, `*.sh`, Dockerfile, client source | `QSM-OK` + `SEC-OK` + EM `APPROVED` |
| License, auth or crypto paths (any size) | always includes `SEC-OK` |

Three full reviews of a typo fix buy no quality. Code and security changes keep
every gate. Then the lead:

1. Merges **exactly that sha** (not the branch tip) into the integration branch,
   in milestone order (respect recorded merge-order dependencies).
2. Runs its own round under the lock: compile with warnings as errors, the
   project's format/lint/security checks as CI runs them, the full suite at
   least twice with different seeds, and the image/smoke tests when touched.
   A failure is investigated (pre-existing? order-dependent? caused by the
   merge?) and fixed through the owning lane, never skipped.
3. Pushes the integration branch and logs the merge on the board, then tells
   the remaining workers to merge it into their branches.

Nothing reaches the deploy or main branch (whatever CLAUDE.md names) until the
user says it is going to be deployed.

### 3f. Watchdog

Create one hourly scheduled task bound to this session (see
[templates/prompts.md](templates/prompts.md), "Watchdog"). Each run: restart
services after a reboot; if agents stalled on a usage limit and limits are
back, **first wake the doctor for a check-up and apply its prescriptions**, then
resume only the agents with a `PAUSED @ <sha>` entry or a pending message,
with "re-read the board and continue where you left off"; otherwise do nothing. It deletes itself when the sprint is complete.

### 3g. Usage health (the doctor)

Long sprints hit usage limits; most of the spend is avoidable. The doctor is a
small-model agent with a tiny context that the lead wakes after a limit reset,
when the watchdog sees a stall, or every few hours. It never edits code or
reviews quality; it measures and prescribes:

- **Board weight:** size of `TEAM_BOARD.md` and its Log; prescribe archiving
  when the board passes 8 KB. Archive by size, not on every watchdog run.
- **Agent weight:** lifetime tokens per agent (from task notifications);
  prescribe retiring any agent past ~400k at its next lane boundary.
- **Model fit:** docs-delta reviews, board upkeep, worktree cleanup and status
  checks belong on a small model.
- **Report hygiene:** agents re-posting tables or lists already on the board,
  reports over ~120 words, the same report sent twice, broadcasts copied to the
  lead.
- **Idle cost:** agents that finished or are only waiting but keep waking,
  agents whose background jobs still hold CPU or the heavy lock.
- **Duplicate work:** the same full suite or image build run by several agents
  for the same sha; whole-branch re-reviews where a delta review would do.
- **Machine:** disk free, Docker build cache, lock queue depth, services down
  after a reboot.
- **Team size:** lanes that are done (stop them) or idle reviewers (merge their
  lanes).

Output: at most ten lines, each `<agent or area>: <symptom> → <prescription>`.
The lead applies what it agrees with: archive the Log, tell an agent to shorten
its reports, stop or merge agents, prune caches, change a role's model.

## Running the sprint (lead loop)

- **Relay, don't re-do.** Summarise each agent report for the user in a few
  lines: what passed which gate, what is blocked, what the user must decide.
  Batch owner decisions into a short numbered list with your recommendation.
- **Verify surprising claims** before passing them on (run the command, read the
  code). Pre-existing problems found along the way get their own branch and the
  user's OK; they are not slipped into the sprint.
- **Keep the team lean.** When a lane finishes or the user asks to shrink the
  team, have the agent commit, append a HANDOVER entry (branch @ sha, done, open
  items, successor), message its successor, then stop it (TaskStop) if it keeps
  re-sending reports or holds CPU. Successors continue on the original branch.
- **Your own context stays small:** never paste large diffs; read files only
  when deciding something. Run long test rounds in the background with output
  to a file, and grep the file.
- **Wake agents in one batch, briefly.** After a pause, resume everyone with one
  short message each that points at the board; don't restate the board.

## Finishing

When every milestone is merged and pushed: run the final rehearsal the plan
defines (fresh install/deploy following the docs exactly), fix findings through
the lanes, delete the watchdog, stop remaining agents, remove worktrees that
are merged, and give the user a closing summary: branches, test results, what
only the user can do (keys, credentials, settings, deploy approval).
