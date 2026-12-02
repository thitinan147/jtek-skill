---
name: jt-orchestrator-flow
description: Use when an orchestrator bot runs a client's coding cards end to end with local coding agents on its own box — plan, brief, writer agent in a tmux worktree, one cross-vendor read-only review, draft MR with a Verified section, board updates, owner merges, feedback log. Records the flow that was actually used, with the real brief and reviewer prompts. Answer any "what is the flow / what is the prompt" question from this file.
---

# jt orchestrator flow — local coding agents + board + draft MRs

This file records, in one place, the coding flow that was **actually used** on a multi-card epic (one epic, chained cards, a backend repo and a frontend repo, a company board, a company GitLab): local coding agents on the orchestrator bot's box, one worktree per card per repo, `jt` as the writer's rulebook, one cross-vendor review, a draft MR, board updates, and a feedback log after the owner merges.

`jt` ([`../jt/SKILL.md`](../jt/SKILL.md)) is only the **writer's** step. Everything before and after it lives here.

## 0. Where this came from, and what is not captured

Every block below was copied from files on the bot's box (or from its shell history) and then stripped of client data, except the few interactive commands marked `[NOT CAPTURED]`. Sources:

| Section | Source (real files on the box) |
| --- | --- |
| Queue, claims, ordering | `<reviews>/<epic>-queue.md`, `<reviews>/<epic>-queue-claims.md` |
| Brief template | `<reviews>/<card>/brief-be.md`, `brief-fe.md` |
| Run scripts, steer scripts | `<reviews>/<card>/run-be.sh`, `run-fe.sh`, `<reviews>/steer-agy.sh`, `steer-claude.sh` |
| Reviewer prompts | `<reviews>/review-grok.sh`, `review-claude.sh`, `review-agy.sh` |
| MR body | `<reviews>/<card>/mr-be.md`, `mr-fe.md` (two cards compared) |
| Writer report | `<reviews>/<card>/report-be.md` |
| Model / effort / flags | card-to-pr skill (`SKILL.md`, `references/local-agent.md`, `references/model-effort.md`) |
| Lessons, board after merge, feedback method | `jt-feedback/log.md`, `jt-feedback/grokbot-skill-feedback.md` |
| Worktrees, branches, how scripts were invoked | `git worktree list`, `git reflog` of the card branches, the bot's shell history |

**Placeholders.** Client hosts, GitLab group/project paths, board product/epic/card numbers, people, emails and domain details are replaced:

| Placeholder | Meaning |
| --- | --- |
| `<gitlab-host>`, `<gitlab-group>`, `<be-repo>`, `<fe-repo>` | the GitLab host, group path, backend and frontend project names |
| `<flo-host>`, `<flo-product>`, `<EPIC>` | the board host, product id, epic key |
| `<CARD>`, `<PREV-CARD>` | a card key (for example `ABC-123`) and the card it chains from |
| `<SUBTASK-BE>`, `<SUBTASK-FE>` | the card's BE and FE coding subtasks |
| `<reviews>` | the bot's per-queue notes folder (briefs, contracts, reports, review output) |
| `<work-root>` | the folder holding all worktrees |
| `<main-clone-be>`, `<main-clone-fe>` | the long-lived clones that worktrees are created from |
| `<author-name>`, `<author-email>` | the git identity the writers commit with |

**Not captured in any file on the box** (marked `[NOT CAPTURED]` where it appears — confirm before relying on it):

1. The exact `git worktree add`, `git push`, `glab mr create` and `tmux new-window` invocations (run through the bot's own shell tool, not saved). The forms below are the closest real ones: the branch reflog says `branch: Created from <previous branch>`, and the `glab mr create` flags were checked against `glab mr create --help`.
2. The exact `git log` command used for the post-merge comparison (the method is in the feedback log; the command form is the obvious one).
3. The name of the tag put on a card when it moves to In progress.
4. Worktree cleanup after merge: no worktree of a merged card has been removed yet.

## 1. Rules that apply to every step

**Who may do what** (owner's standing settings, as recorded in the card-to-pr skill):

- The bot may, without asking: read repos, run review, edit code, commit, push to its own card/MR branch, open a **draft** MR, move board cards, and run coding agents in worktrees of the project repos.
- The bot must ask first, every time: merge, approve, comment on an MR, edit an MR description, force-push. Because editing the MR description needs approval, **the Verified section is written when the MR is first opened.**
- Only the owner merges. The bot never merges and never moves a card to Done.
- Never touch: `.env*` files (never read, never print), the main clones (work only in worktrees), tokens (never print a token value or the contents of a token file; `glab` uses the token already configured on the box).

**Vendors, models, effort** (from `references/local-agent.md` and `references/model-effort.md`):

- Each vendor's models run only through that vendor's own CLI: Claude → `claude`; Gemini → `agy`; Grok → `grok` or `cursor-agent`; Composer → `cursor-agent`. Do not call Claude inside `agy` or inside Cursor.
- **The reviewer is a different vendor from the writer.** One table serves both writing and reviewing; the only locked rule is different vendors.
- **Fast is always off** (including `grok-4.7-build-fast`). Normal context only (no 1M window, nothing over 256K). Never use an "Auto" model.
- **`claude` on the box is logged in to a client/employer account.** Use it **only** for that client's work. Never use it for the owner's own repos (including this one) or for personal projects. For everything else use `cursor-agent`, `agy` or `grok`, and review with `agy` ↔ `grok`/`cursor-agent`. Do not log out or change the `claude` account.
- Pick the cheapest model/effort likely to pass in one round (the ladder is below). A miss caused by skipped files / not running tests / quitting early → raise effort one step. A miss with full context and real effort → move up one model. Try raising effort before changing model.
- Report the choice every round: which model/effort and why.

Ladder (cheapest first; verbatim from the card-to-pr skill, translated):

| Work | Models → effort |
| --- | --- |
| Quick read/explain, trivial | Haiku · Hydrogen · Composer 2.5 · Grok 4.7 → low |
| Small and clear / review of a small diff | Sonnet · Composer 2.5 · Hydrogen · Grok 4.7 → medium |
| Mid feature following an existing pattern or contract (CRUD, list) | Sonnet · Hydrogen · Grok 4.7 → medium |
| Bug fix / special cases / a review that must verify | Sonnet · Neon · Grok 4.7 → high |
| Permissions, auth, DB, migration, data model, deleting code / review of a large or auth/data diff | Opus · Neon · Grok 4.7 → high |

`xhigh` or Fable (Fable only inside `claude`) only when a miss was caused by too little thinking, or for genuinely multi-hour work. Do not push Sonnet to `xhigh`/`max` before trying Opus. To save Claude quota: routine frontend = Hydrogen through `agy`; complex frontend = Neon; work that does not need Claude = Grok or Composer 2.5 inside `cursor-agent`.

**Flags that skip permission prompts inside a worktree** (from each CLI's `--help`, checked on the box):

| CLI | Flag |
| --- | --- |
| `claude` | `--dangerously-skip-permissions` (the run scripts below use `--permission-mode bypassPermissions` plus deny rules) |
| `agy` | `--dangerously-skip-permissions` |
| `cursor-agent` | `--force --trust` (`--yolo` is an alias of `--force`) |
| `grok` | `--always-approve` |

Do not use `--worktree` of a CLI when the card already has a worktree (it would create another). Do not use `-p`/`--print` for card work **unless** the run is meant to end in one command; the real writer scripts below do use print mode so that one script = one finished run, with output tee'd to a log.

## 2. The flow at a glance

```mermaid
flowchart TD
    P["1 Plan with the owner: queue file, contract, claims"] --> B["2 Brief the writer (jt brief template)"]
    B --> W["3 Worktree + branch chained from the previous card"]
    W --> R["4 Writer agent in tmux, stops at a commit (jt)"]
    R --> V["5 One different-vendor read-only review"]
    V -->|"MUST-FIX"| S["steer the same writer, then re-review"]
    S --> V
    V -->|"none"| M["6 Push + draft MR with ## Verified"]
    M --> F["7 Board: card + subtasks"]
    F --> O["8 Owner merges"]
    O --> D["Card to 'Ready to deploy' (not Done)"]
    D --> L["9 Feedback log: compare commits after the agent's last SHA"]
    L --> C["10 Cleanup"]
```

1. **Plan** with the owner → queue file, shared contract, claims log.
2. **Brief** → one brief file per card per side, containing the jt instruction.
3. **Worktree** per card per repo, branch chained from the previous card.
4. **Writer** runs in a tmux window in that worktree and **stops at a commit**.
5. **Review**: exactly one cross-vendor, read-only review of the full diff.
6. **Push and open a draft MR** whose body has `## Verified`.
7. **Board**: card and coding subtasks.
8. **Owner merges** → card moves to *Ready to deploy*.
9. **Feedback log** from what the owner changed after the agent's last commit.
10. **Cleanup.**

## 3. Step 1 — Plan with the owner

Files, all under `<reviews>/`:

- `<epic>-queue.md` — the queue. Header lines: the board and epic, the sprint, and the night's rules. The rules the owner confirmed: **"end at a draft MR, no merge; if stuck, take the most reversible option and note it in the MR; a card that waits for an earlier card branches from it."** Then one table per group with the columns: order · card · title · side (BE/FE/both, with subtask numbers) · size (S/M/L — a bot-made label, cards have no estimate) · dependency · blocked on data/decision? QA and automation subtasks are excluded; the dev lane does only the BE/FE coding subtasks. Open decisions are listed as "Note A, B…" with the reversible default chosen.
- `<epic>-queue-claims.md` — one line per event, so two runs never work the same card: `HH:MM executor: CLAIM <CARD> <BE|FE> (wt-<card>-<side> from jtek/<PREV-CARD>-<side>, <cli> <model>-<effort>) ev:<window>`. Check it before starting a card.
- `<card>/card.md` — the card text copied verbatim (what/why, "waits for", AC with the source card of each AC group).
- `<card>/api-contract.md` — **one shared contract for BE and FE**, pasted verbatim into both briefs. It kept both sides' field names aligned with no back-and-forth.
- `<card>/run-be.sh`, `run-fe.sh` — the run scripts (section 6).

Before starting any card: `git fetch origin` in the main clone first — the local `main` was stale on the first night — and re-check numbered files (migrations, SQL packs) against `origin/main`; the card's number and the owner's number were both already taken.

## 4. Step 2 — The brief (copy-paste template)

One file per card per side, `<reviews>/<card>/brief-be.md` (and `brief-fe.md`). **This is the real wording** of the last backend brief, with client facts replaced. Where the original had client specifics, they were removed and the structure kept.

The writer reads `jt` itself. On the box the skill is symlinked as `~/.claude/skills/jt/SKILL.md`, which `claude`, `cursor-agent` and `grok` all read; `agy` reads its own link (`~/.gemini/config/skills/jt`) — see the README's install table. The brief only has to say "follow it" and override what differs.

```markdown
# Brief <CARD> BE (<be-repo>, subtask <SUBTASK-BE>) — writer: <CLI + model + effort> (Fast off). Why: <one line: why this model/effort for this card>.

Follow the jt skill exactly (~/.claude/skills/jt/SKILL.md). Commit WIP early and often (`wip(<scope>): ... (<CARD>)` after each green step, ~every 15 min) so an interrupt loses nothing; no amend/rebase/reset. jt ends at a commit: do NOT push, do NOT open an MR, do NOT use glab. Brief overrides jt where they differ.

- Worktree: <work-root>/wt-<card>-be, branch jtek/<CARD>-be, from jtek/<PREV-CARD>-be (<what the previous card already contains>). Work only here. Never open .env*. Never touch the main clone or other worktrees.
- Card: https://<flo-host>/products/<flo-product>/items/<n> (<which AC groups apply>; full text <reviews>/<card>/card.md). Commits `feat(<scope>): ... (<CARD>)`; lefthook scope one word.
- Goal: <one sentence, user-visible>.

## Agreed approach
Implement exactly <reviews>/<card>/api-contract.md (below) in <domain dir>, extending <the previous card's code> (same <rule>, same port; no duplicated rules). Read how <the existing code that the edge case depends on> works before writing <the edge-case logic>. Godoc + swag, commit docs/. Existing test expectations may change only where the contract changes them (<list them>); list each in the report.

## Done — each needs a test
<AC ids from the card>. Unit + e2e (//go:build e2e, real Postgres).

## Checks
GOTOOLCHAIN=go1.26.11 golangci-lint run ./... (and --build-tags e2e ./e2e/...), go test -race ./..., swag twice no diff. Docker at DOCKER_HOST=tcp://127.0.0.1:2375: own containers <card>-pg :<own-port> (+ minio :<own-port> if needed), remove at end; never bind the shared dev ports. See it for real: server + dev tokens, curl <the endpoints> as <dev-user-A>, <dev-user-B>, <dev-admin>; evidence under <main-clone-be>/.git/worktrees/wt-<card>-be/jtek-evidence/.
Before final: git fetch origin && git merge origin/main only if main moved. Stop after 3 red rounds or the same failure twice.

## Escape / Never
<what to do when an AC cannot pass without a migration or a behaviour change: "pick the most reversible option, note it">. Never: read .env*, print secrets, weaken/skip tests, --no-verify, files outside this card, push/MR/glab/rebase/force-push, change <other cards' behaviour>, add a migration.

## Report
5-line jt report in English; also write it to <reviews>/<card>/report-be.md.

## Contract (verbatim)
<paste <reviews>/<card>/api-contract.md here, unchanged>
```

Frontend variant — only these lines differ (real wording):

```markdown
# Brief <CARD> FE (<fe-repo>, subtask <SUBTASK-FE>) — writer: <CLI + model + effort> (Fast off). Why: <one line>.
...
- Worktree: <work-root>/wt-<card>-fe, branch jtek/<CARD>-fe, from jtek/<PREV-CARD>-fe (...). Work only here. Read AGENTS.md first. `pnpm install --frozen-lockfile` allowed (COREPACK_HOME="$HOME/.cache/corepack"). Never open .env*.
...
## Agreed approach
<the FE part of the contract>. Mirror <the existing page> and reuse its generic pieces instead of copying; don't change its behaviour. <mapping/format logic> in utils/*.ts with *.test.ts; service tested (incl. 403/500). Repo rule: *.test.ts only, no render tests, no source-grep tests; keep coverage floor.

## Done (card AC) — unit test or Not run line each
<AC ids>.
Checks: pnpm lint, pnpm type-check, pnpm test, pnpm build. See it for real: `pnpm exec next dev -p <own-port>` + curl <the list and one detail route> (200, no __next_error__); click-through and 375px need BE/session -> Not run.
Before final: git fetch origin && git merge origin/main only if main moved.

## Escape / Never
An AC cannot pass -> pick the most reversible option and note it. Never: read .env*, print secrets, weaken/skip tests, --no-verify, files outside this card, push/MR/glab/rebase/force-push, install packages.
```

**A second brief form was used for a restart** ("CONTINUATION #n"): when a writer died mid-task with uncommitted work, the next brief began with "uncommitted work from earlier writers is in the worktree (git status / git diff). You are the writer: <CLI model effort>. FIRST: inspect the diff, delete scratch/debug files unless they are real tests, then IMMEDIATELY commit the current state as `wip(<scope>): ... in progress (<CARD>)` (allowed even if red)", followed by the original brief.

**Known gaps to close in the brief next time** (from the feedback logs; not yet in the briefs that were used — see section 10):

- New or expanded tests, helpers included, must stay under Sonar cognitive complexity 15 (table-driven tests or extracted helpers); no backtracking regex.
- Test fixtures must mirror the real seed/API data shape, not an idealised one (an item number that restarts at 1 in each category was hidden by a fixture numbered 1..N across categories).
- No tests that grep source files; untestable wiring goes on the `Not run:` line.
- Run the repo formatter on touched files (`gofmt -l`, `prettier --check`) before commit.
- Export `GIT_AUTHOR_*` and `GIT_COMMITTER_*` in the run script (one run committed under the box default identity).
- Commit only when green; keep red work uncommitted unless the writer is stopping (a red WIP commit landed because amend/rebase were forbidden). The continuation brief above is the exception.
- State box facts correctly: Docker is at `DOCKER_HOST=tcp://127.0.0.1:2375` (own container names and ports); no `make` on the box → run the recipe lines and say so; `pnpm` needs `COREPACK_HOME=$HOME/.cache/corepack`; `golangci-lint` needs `GOTOOLCHAIN=go1.26.11`.
- Answer in the brief any contract-vs-card question the writer would otherwise flag (a flagged product question left open became an owner commit).

## 5. Step 3 — Worktree, branch, tmux conventions (as actually used)

- **One worktree per card per repo**: `<work-root>/wt-<card>-be` and `<work-root>/wt-<card>-fe` (a single-repo card: `wt-<card>`). Created from the main clone, which is **never touched** (the owner's rule: do not touch the main clones until merge).
- **Branch name** `jtek/<CARD>-be` / `jtek/<CARD>-fe`. A card that depends on an earlier one is **branched from the earlier card's branch**, not from `main`, so the chain is `main ← <CARD-1> ← <CARD-2> ← …`. The reflog of every chained branch reads `branch: Created from jtek/<PREV-CARD>-be`.
- Form used (card-to-pr "Cloud prompt" form; the exact typed command for the chained branches is `[NOT CAPTURED]`):

  ```bash
  git -C <main-clone-be> fetch origin
  git -C <main-clone-be> worktree add <work-root>/wt-<card>-be -b jtek/<CARD>-be jtek/<PREV-CARD>-be
  ```

  For the first card of a chain, start from `origin/main` instead of the previous branch.
- **tmux**: one session for all agents, named `ev` (the epic's short name — any single name works). Killing the last pane of a session ends the session, so keep one session. Windows are named by role: `w<card><side>` = writer (`w<card>fe`), `r<card><side>` = reviewer (`r<card>be`), `f<card><side>` = fix round (`f<card>fe`). Pane `ev:0.0` was used for a writer too. Another session (`jt-live`) existed and was left untouched. The run, review and steer scripts were started by typing the script path in a pane (shell history); how the windows were created is `[NOT CAPTURED]`, the names are from the claims log.
- **Ports and containers**: each card uses its own Docker container names and ports (never the shared dev ports) and removes them at the end.
- **Evidence** goes under `<main-clone>/.git/worktrees/wt-<card>-<side>/jtek-evidence/` — inside `.git`, so it never lands in a commit. It is for use during the work only and is deleted after merge.
- **Never launch a second run on the same branch.** Check `ps` and `<reviews>/` for a running writer or reviewer first (a duplicate reviewer and a push race both happened once).

## 6. Step 4 — The writer (run scripts)

One script per run. Each: `cd` to the worktree, export the git identity (and `COREPACK_HOME` for the frontend), print start time and `HEAD`, run the agent with the brief as the prompt, `tee` the output to `writer-<side>.log`, print the exit code.

**Claude writer** (client work only; real script; the card used `sonnet` medium):

```bash
#!/bin/bash
cd <work-root>/wt-<card>-be || exit 1
export GIT_AUTHOR_NAME="<author-name>" GIT_AUTHOR_EMAIL="<author-email>" GIT_COMMITTER_NAME="<author-name>" GIT_COMMITTER_EMAIL="<author-email>"
echo "<card> be writer (claude sonnet medium) start $(date) @ $(git rev-parse --short HEAD)"
claude -p --model sonnet --effort medium --permission-mode bypassPermissions "$(cat <reviews>/<card>/brief-be.md)" 2>&1 | tee -a <reviews>/<card>/writer-be.log
echo "=== <card> be writer exit ${PIPESTATUS[0]} $(date) ===" | tee -a <reviews>/<card>/writer-be.log
```

A stricter form was used for harder cards (replaces only the `claude -p` line of the script above):

```bash
claude -p --permission-mode bypassPermissions --model opus --effort high -n "<CARD> BE" \
  --disallowedTools "Bash(git push:*)" "Read(**/.env*)" "Bash(cat .env*)" "Bash(glab:*)" "Bash(git rebase:*)" "Bash(git reset --hard:*)" \
  -- "$(cat <reviews>/<card>/brief-be.md)" 2>&1 | tee <reviews>/<card>/writer-be.log
```

**`agy` writer** (the usual frontend writer; real script):

```bash
#!/bin/bash
cd <work-root>/wt-<card>-fe || exit 1
export GIT_AUTHOR_NAME="<author-name>" GIT_AUTHOR_EMAIL="<author-email>" GIT_COMMITTER_NAME="<author-name>" GIT_COMMITTER_EMAIL="<author-email>"
export COREPACK_HOME="$HOME/.cache/corepack"
echo "<card> fe writer start $(date) @ $(git rev-parse --short HEAD)"
agy --model gemini-4-hydrogen-medium --dangerously-skip-permissions --print-timeout 0 --settings '{"permissions":{"deny":["read_file(**/.env*)"]}}' -p="$(cat <reviews>/<card>/brief-fe.md)" 2>&1 | tee <reviews>/<card>/writer-fe.log
echo "=== <card> fe writer exit ${PIPESTATUS[0]} $(date) ===" | tee -a <reviews>/<card>/writer-fe.log
```

`-p` must come **after** the other flags and be written `-p="<prompt>"`; `agy -p --model …` takes `--model` as the prompt and exits 2. Models used: `gemini-4-neon-high` for the bigger frontend cards, `gemini-4-hydrogen-medium` for routine ones.

**`cursor-agent` writer** (Grok; real script):

```bash
#!/bin/bash
cd <work-root>/wt-<card> || exit 1
export GIT_AUTHOR_NAME="<author-name>" GIT_AUTHOR_EMAIL="<author-email>" GIT_COMMITTER_NAME="<author-name>" GIT_COMMITTER_EMAIL="<author-email>"
echo "<card> writer start $(date) @ $(git rev-parse --short HEAD)"
cursor-agent -p --force --trust --workspace <work-root>/wt-<card> --model grok-4.7-medium --output-format text \
  "$(cat <reviews>/<card>/brief.md)" 2>&1 | tee <reviews>/<card>/writer.log
echo "=== <card> writer exit ${PIPESTATUS[0]} $(date) ===" | tee -a <reviews>/<card>/writer.log
```

Models used: `grok-4.7-medium` (a one-line scope change) and `grok-4.7-xhigh` (a backend restart while the Claude quota was exhausted). `cursor-agent`'s own deny rules were added in its config for: reading `.env`, `git push`, `glab`, `git rebase`, `git reset`.

**What the writer does:** follows `jt`, commits WIP as it goes, and ends with the 5-line jt report (also written to `<reviews>/<card>/report-<side>.md`). The report looks like:

```text
- Goal: <one sentence>
- Did: <branch, commits, what changed; changed test expectations with the contract reason>
- Saw: <lint 0 issues; tests ok; e2e on own containers; what the live server returned>
- Not run: <what and why>
- Blocked & out-of-brief: <red tests that fail identically on the base; pre-existing format issues>
```

**Fix round (steer the same agent, do not start over).** After a reviewer's MUST-FIX, run a steer script with the review text as the prompt, in the same worktree. Real `agy` form:

```bash
#!/bin/bash
# usage: steer-agy.sh <worktree> <steer-prompt-file> <log> <label>
wt=$1 pf=$2 log=$3 label=$4
cd "$wt" || exit 1
export GIT_AUTHOR_NAME="<author-name>" GIT_AUTHOR_EMAIL="<author-email>" GIT_COMMITTER_NAME="<author-name>" GIT_COMMITTER_EMAIL="<author-email>"
export COREPACK_HOME="$HOME/.cache/corepack"
echo "$label steer start $(date) @ $(git rev-parse --short HEAD)"
agy --model gemini-4-neon-high --dangerously-skip-permissions --print-timeout 0 \
  --settings '{"permissions":{"deny":["read_file(**/.env*)"]}}' \
  -p="$(cat "$pf")" 2>&1 | tee "$log"
echo "=== $label steer exit ${PIPESTATUS[0]} $(date) ===" | tee -a "$log"
```

The steer prompt (real shape): "Follow-up round N on <CARD> <side> (same task as <reviews>/<card>/brief-<side>.md — read it again; jt rules still apply: smallest change, real checks, commit on jtek/<CARD>-<side>, no push/MR, never open .env*). Worktree <work-root>/wt-<card>-<side>. Cross-vendor reviewer MUST-FIX (fix all): 1. `<file>` (~<lines>): <what is wrong and why> <what to do>. 2. … Also (small): <NICE item worth taking>. Re-run <the checks>. Commit `fix(<scope>): ... (<CARD>)`. Reply with the 5-line jt report and also overwrite <reviews>/<card>/report-<side>.md." A `steer-claude.sh` with the same shape exists for `claude` (client work only).

Stop rules from the brief and `jt`: after 3 red rounds or the same failure twice, the writer stops with WIP committed and the blocker on the last report line. If a writer dies with uncommitted work, restart it with the continuation brief (section 4).

## 7. Step 5 — Review: one different-vendor, read-only run

Rules: exactly **one** review run per round; different vendor from the writer; read-only; the reviewer is not given `jt`. The bot does not read the whole diff itself ("lean review"): it checks `git diff --stat <base-ref>...HEAD` (every file is in the brief; a file outside the brief → ask the writer), runs only the card's own Done checks, and **reads only the reviewer's MUST-FIX**.

**`<base-ref>`** is the branch this card was cut from: `origin/main` for the first card of a chain, otherwise the previous card's branch (`jtek/<PREV-CARD>-<side>`), so the review sees only this card's diff. Real invocations (from the shell history):

```bash
<reviews>/review-agy.sh   <work-root>/wt-<card>-be jtek/<PREV-CARD>-be <reviews>/<card>/review-be.md <reviews>/<card>/ctx-review-be.md
<reviews>/review-grok.sh  <work-root>/wt-<card>-fe jtek/<PREV-CARD>-fe <reviews>/<card>/review-fe.md <reviews>/<card>/ctx-review-fe.md
<reviews>/review-claude.sh <work-root>/wt-<card>-fe jtek/<PREV-CARD>-fe sonnet high <reviews>/<card>/review-fe.md <reviews>/<card>/ctx-review-fe.md
<reviews>/steer-agy.sh    <work-root>/wt-<card>-fe <reviews>/<card>/steer-fe-1.md <reviews>/<card>/steer-fe-1.log <card>fe-r1
```

A re-review after a steer round writes new files (`review-fe-r2.md`, `ctx-review-fe-r2.md`, then `-r3`); `review-claude.sh` is for client work only.

Reviewer input = a context file `<reviews>/<card>/ctx-review-<side>.md`, built by concatenating: `## Card <CARD> <SIDE> brief` + the brief file; then (backend) `## Writer report` + the writer's report, or (frontend) `## Card text`, `## <code state>` (the `main` SHAs the writer started from) and `## <source>` (links). The three review scripts below append that file to the prompt.

**Pick the reviewer:** a different vendor from the writer. Pairs seen in the real runs: `claude` writer → `agy` reviewer; `agy` writer → `cursor-agent` Grok (or `claude`) reviewer; Grok writer → `agy` (or `claude`) reviewer. When Claude's quota was out, reviewers were `agy` for Grok work and Grok for `agy` work. For non-client repos (no `claude`) the pair is `agy` ↔ Grok.

**Grok reviewer** (`cursor-agent`, read-only via `--mode ask`; real, default model `grok-4.7-high`):

```bash
#!/bin/bash
# usage: review-grok.sh <worktree> <base-ref> <out.md> <context-file> [model]
wt=$1 base=$2 out=$3 ctx=$4 model=${5:-grok-4.7-high}
cd "$wt" || exit 1
prompt="You are the cross-vendor code reviewer for a draft MR. READ-ONLY: do not edit, create or delete any file, do not commit, do not push. Review the full diff: git diff $base...HEAD (and git log $base..HEAD). Brief / card AC / contract below. Check: correctness vs AC and contract, bugs, races/stale state, security/auth, data integrity, tests that really test behaviour (not weakened), repo conventions (AGENTS.md), out-of-brief changes, slop. Never open .env*. Output EXACTLY: 'MUST-FIX:' numbered list of real defects (file:line + why + fix), or 'none'; then 'NICE:' at most 3 lines. Nothing else.

$(cat "$ctx")"
cursor-agent -p --mode ask --trust --workspace "$wt" --model "$model" --output-format text "$prompt" 2>&1 | tee "$out"
echo "=== review exit ${PIPESTATUS[0]} $(date) ===" | tee -a "$out"
```

**Gemini reviewer** (`agy`, writes denied by settings; real):

```bash
#!/bin/bash
# usage: review-agy.sh <worktree> <base-ref> <out.md> <context-file>
wt=$1 base=$2 out=$3 ctx=$4
cd "$wt" || exit 1
prompt="You are the cross-vendor code reviewer for a draft MR. READ-ONLY: do not edit, create or delete any file, do not commit, do not push. Review the full diff: git diff $base...HEAD (and git log $base..HEAD). Brief / card AC / contract below. Check: correctness vs AC and contract, bugs, SQL/transaction/race, security/auth, data integrity, tests that really test behaviour (not weakened), repo conventions (AGENTS.md), out-of-brief changes, slop. You may run read-only commands and targeted go test. Never open .env*. Output EXACTLY: 'MUST-FIX:' numbered list of real defects (file:line + why + fix), or 'none'; then 'NICE:' at most 3 lines. Nothing else.

$(cat "$ctx")"
agy --model gemini-4-neon-high --dangerously-skip-permissions --print-timeout 0 \
  --settings '{"permissions":{"deny":["read_file(**/.env*)","write_file(**)","edit_file(**)"]}}' \
  -p="$prompt" 2>&1 | tee "$out"
echo "=== review exit ${PIPESTATUS[0]} $(date) ===" | tee -a "$out"
```

**Claude reviewer** (client work only; real; read-only through allow/deny lists):

```bash
#!/bin/bash
# usage: review-claude.sh <worktree> <base-ref> <model> <effort> <out.md> <context-file>
wt=$1 base=$2 model=$3 effort=$4 out=$5 ctx=$6
cd "$wt" || exit 1
prompt="You are the cross-vendor code reviewer for a draft MR. Work read-only. Review the full diff: git diff $base...HEAD (also git log $base..HEAD). Context / brief / card AC are below. Check: correctness vs the AC and contract, bugs, security/auth, data integrity, tests that really test behaviour (not weakened), repo conventions (AGENTS.md), out-of-brief changes, slop (needless abstraction/comments). You may run read-only commands and the repo's targeted tests. Never open .env*. Output EXACTLY: 'MUST-FIX:' numbered list of real defects (file:line + why + fix), or 'none'; then 'NICE:' at most 3 lines. Nothing else.

$(cat "$ctx")"
timeout 2400 claude -p --model "$model" --effort "$effort" --permission-mode bypassPermissions \
  --allowedTools "Bash(git diff:*)" "Bash(git log:*)" "Bash(git show:*)" "Read" "Grep" "Glob" "Bash(go test:*)" "Bash(go vet:*)" "Bash(gofmt -l:*)" "Bash(pnpm exec jest:*)" "Bash(pnpm test:*)" "Bash(pnpm type-check:*)" "Bash(pnpm lint:*)" \
  --disallowedTools "Read(**/.env*)" "Edit" "Write" "Bash(git push:*)" "Bash(glab:*)" \
  -- "$prompt" 2>&1 | tee "$out"
echo "=== review exit ${PIPESTATUS[0]} $(date) ===" | tee -a "$out"
```

Reviewer lessons: a `claude -p` reviewer in default permission mode cannot run `pnpm`/`jest` (needs approval) and reviews by reading only — use `bypassPermissions` with `Edit`/`Write` denied. `--allowedTools "Write(path)"` is ignored for file writes (it needs `Edit(path)`), so rely on the `tee`'d log. Review output may contain connection-retry noise before the verdict; the verdict is the `MUST-FIX:` block.

**Reading the result.** `MUST-FIX: none` → proceed. A numbered MUST-FIX → one steer round (section 6), then re-review; 3 rounds that do not pass → Waiting on the owner. NICE items are optional (a fix round may take the small ones). In the real runs most reviews returned `none`; a real MUST-FIX (for example an item number that restarted per category) led to one steer round.

## 8. Step 6 — Push and open a draft MR with `## Verified`

Pushing a card/MR branch and opening a **draft** MR needs no approval. The bot does it after the review is clean. Chained MRs targeted `main`; the MR body states the merge order.

```bash
git -C <work-root>/wt-<card>-be push -u origin jtek/<CARD>-be
glab mr create --repo <gitlab-group>/<be-repo> --source-branch jtek/<CARD>-be --target-branch main \
  --draft --title "<CARD> BE (<SUBTASK-BE>): <summary>" --description-file <reviews>/<card>/mr-be.md --no-editor --yes
```

`[NOT CAPTURED]` — the typed command was not saved. These flags exist (`glab mr create --help` on the box). `glab` uses the token already configured on the box; never print it or read its file.

**MR body** (`<reviews>/<card>/mr-be.md`; written in the team's language — Thai in the real files — and written **at creation**, because editing it later needs approval). Real structure:

```markdown
<CARD> BE (subtask <SUBTASK-BE>) — <one line: what the user can now do / what changes>

FLO: https://<flo-host>/products/<flo-product>/items/<n> · contract: <endpoints or pages>

- <behaviour bullet 1 — what the code now does, in the contract's words>
- <behaviour bullet 2>
- Changed existing test expectations (contract-driven): <each test and why>
- Known: <what this card leaves for the next card>
- **Merge order:** branched from `jtek/<PREV-CARD>-be` (!<prev-mr>) → !<mr> → … → this MR (the diff shrinks to this card once the earlier MRs are in main)

## Verified
- Done <AC ids>: <how each was proven — e2e on real Postgres/MinIO; curl against a real local server as <dev-user-A>, <dev-user-B>, <dev-admin>>
- `go test -race ./...` pass · golangci-lint 0 (incl. e2e tag) · swag twice no diff · I re-ran `go test <targeted packages>` myself, pass
- CI: https://<gitlab-host>/<gitlab-group>/<be-repo>/-/pipelines?ref=jtek%2F<CARD>-be (Sonar: read the result in the pipeline)
- Not run: <what and why — including any red test that is red on the base too>
- Out of brief: <items noted, not changed> (or "none")
- writer: <CLI model effort> · reviewer: <CLI model effort> (MUST-FIX: none)
```

`## Verified` is at most ~6 lines: each Done check with its result · CI link · Not run with reason · out-of-brief · writer and reviewer model/effort. The frontend body has the same shape; its Verified lists `pnpm lint` / `type-check` / `test` (with the coverage figure) / `build`, plus the dev-server curl.

**What "CI passed" means (a hard-won rule).** A green push pipeline is not CI. On the backend project the **merge_request pipeline** adds `migration_rules` and `sonarqube-check`; a branch push pipeline runs only `secret_scan`, `lint`, `test`. Report CI as passed only from the `merge_request_event` pipeline **including `sonarqube-check`**. If it has not finished or it failed → say "not verified / blocked", never "CI passed". Chain rule: when MR B is based on MR A, a Sonar failure on A blocks B even after B's own fix; after A merges, merge `origin/main` into B and wait for a new MR pipeline **before** marking B ready or asking the owner to merge. Do not un-draft a chained MR while it still contains an old parent and has not merged `origin/main`.

## 9. Step 7 — Board: card and subtasks

The board is the company's FLO board, driven by the board tools (`move_item` for the card's column, `update_item` for a subtask's status). Real sequence, from the claims log:

| When | Card | Coding subtasks |
| --- | --- | --- |
| Cards chosen for the night | `move_item` into *To do · Sprint N* (card text untouched, no comment) | — |
| Writer starts | `move_item` → *In progress* + a tag `[NOT CAPTURED — tag name]` | `update_item` → `in_progress` (BE and FE) |
| Draft MR(s) open | `move_item` → *Review MR* | `update_item` → `done` |
| Owner merges both sides | `move_item` → **Ready to deploy** (not Done) | already done |
| QA / automation | **leave as is** (todo) | do not tick QA; do not invent a merge subtask |

Done is the owner's, after verification. A card with no board item (a task folded into another card) is noted and its MR is still opened. The bot's own Notion ship-queue (statuses Backlog → Todo → Doing → Human Review PR → post-merge check → Done) is separate from the company board and follows its own skill.

## 10. Step 8 — Owner merges; Step 9 — Feedback log

After the owner merges, the bot:

1. Confirms the merge on both sides (`glab mr view <n>`; the MR page and merge time) and that the head MR pipeline included `sonarqube-check` and passed.
2. Moves the card to *Ready to deploy* (section 9).
3. Appends to the feedback log (`jt-feedback/log.md` for `jt` / writer lessons, `jt-feedback/grokbot-skill-feedback.md` for orchestrator-skill lessons). **Never edit a skill from the log**; each suggestion cites the MR, commit or pipeline it comes from, and skill changes go through the owner.

**The comparison that produces the feedback:** GitLab discussion threads are usually empty (reviewers left none; no approvals), so compare **commits added after the agent's last SHA** on each merged branch — authored by the owner under a different git identity than the bot's — and read their subjects. Method (command form `[NOT CAPTURED]`; the method is from the log): `git fetch origin && git log --format='%h %an %ad %s' <agent-last-sha>..origin/jtek/<CARD>-be`, then the MR's pipeline jobs. Every such commit is a lesson: what the brief or the review should have caught.

Log entry shape (real headings):

```markdown
## <date> post-merge review (<cards>) — <owner> merged, then we compared later commits
- Worked: <what merged as written>
- What the owner had to change after the last agent SHA: <MR>: `<sha>` <subject> — one line each
- Friction: <tooling/box problems>
- Gap vs SKILL.md: <what the skill/brief did not say>
- Suggest: <numbered, each with its source>
- Result: <merged where, board moved>. Did not edit SKILL.md.
```

Lessons already recorded (what the owner kept fixing after the agent's last commit):

1. **CI** = the MR pipeline with `sonarqube-check` (section 8).
2. **Tests stay within Sonar cognitive complexity 15**: table-driven tests or extracted helpers, test helpers included. The same failure came back on several cards. No backtracking regex.
3. **Chained MRs**: merge `origin/main` into the child after the parent merges; do not un-draft a child with a stale failed pipeline.
4. **Board**: after merge → *Ready to deploy*, not Done; coding subtasks were already done at the draft MR; leave QA todo.
5. **Design fidelity**: numbering and headings must match the design file (item numbering restarts at 1 in each category; a generated-document heading row carries no category number). Review did not catch it.
6. **Out-of-brief product questions** the writer flags must be answered in the brief or a follow-up before mark-ready.
7. **Tests**: fixtures mirror real data; no source-grep tests; run the formatter; field-level asserts in new tests (whole-file exact-JSON tests force every later card to edit earlier tests).

## 11. Step 10 — Cleanup

- During the work: keep evidence files only under `.git/worktrees/<wt>/jtek-evidence/`; remove your own Docker containers when the card ends; remove scratch files before opening the MR; archive any cloud agent after merge.
- After merge: delete the evidence files; confirm no writer/reviewer window is still running before closing a tmux window (never kill the `ev` session's last pane).
- Worktrees and branches of merged cards: `[NOT CAPTURED]` — none were removed during the first epic. Deleting is a destructive step: ask the owner first (for example `git -C <main-clone-be> worktree remove <work-root>/wt-<card>-be` then delete the merged branch), and do it only after the owner says so.

## 12. Report format back to the owner

Short, in the owner's language; ends with "Remaining: …" or "Nothing remaining". For a card: PR/MR links, SHAs, what was verified and what was not, writer and reviewer model/effort and why, the reviewer's MUST-FIX and how it was handled. Anything not run is "not run", never invented.
