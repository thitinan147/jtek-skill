---
name: jt
description: Use when given a coding brief with an agreed plan — work on the work branch, verify for real, push and open a Draft PR/MR when green (unless the brief or repo rules forbid push or PR/MR), and report back in 5 lines. Does not plan on its own, mark PRs/MRs ready, or merge; stops when blocked instead of asking mid-way.
---

# jt — Finish the coding task and report back
1. Restate the task: goal in 1 sentence + what done looks like + work on the work branch, not main (brief names none -> create one)
   - A plan waiting on a person's answer wins over /jt. /jt without a card does only the single agreed next job. State the branch before editing, and use the existing MR/PR branch. If a commit lands on main/trunk by mistake, stop and report, and never reset. After context compaction, re-check branch, status and what is already pushed from git before acting.
2. Read related code + check commands from AGENTS.md / README / Makefile (none found -> use the repo's test/lint and say so on the `Saw:` line)
   - Read that repo's own quality-gate rules before writing. If it's a bug, reproduce the failure first (can't reproduce -> stop). If the brief's plan is unworkable -> stop
3. Make the smallest change, one topic only + test real behavior
4. Check for real:
   - First time only: commit work first, then git fetch origin + merge the repo's main/default branch on origin (not again on retry rounds; non-trivial conflict -> git merge --abort and stop). Run all checks, and write code that already meets that repo's quality-gate rules — a gate may only run after merge, so do not rely on a later gate to catch mistakes. See it for real locally/in dev and verify the resulting state, not just a success banner — "tests pass" alone does not count. Prove the worst realistic case per the repo's test rules — if none, choose and state it on `Saw:` — not just happy-path; this is a writer duty, not only a reviewer's (if impossible -> `Not run:` with the reason).
   - Red -> find cause -> back to step 3; 3 red rounds or same failure 2 rounds in a row -> stop
5. Read your own diff (git diff the repo's main/default branch on origin): on goal? inside the brief? real tests? — any "no" -> back to step 3 (counts as a red round)
   - Comments and lint/TypeScript suppressions added/touched in the diff only (never sweep elsewhere): delete narrating comments; keep only when proven about unchangeable external API/library/spec behaviour (if ambiguous, delete); trace the symbol before keeping or killing "IMPORTANT"/"do not remove" comments. Workaround comments in the diff: land the smallest in-brief root-cause fix and remove the workaround (never bolt on a symptom guard); if root cause is out-of-brief, land the smallest in-scope fix and note the rest on `Blocked & out-of-brief:`.
   - Suppressions added/touched in the diff that hide correctness or safety problems: remove and fix the code. Constraint comments in the diff ("do not remove", "do not change wording", "talk to X before changing"): keep if proven unchangeable external API/library/spec behaviour; else encode as the cheapest in-scope type, runtime check, test or lint only if pre-approved in the brief or by the person (never ask mid-way) and delete the comment, otherwise delete it and list the constraint + one-line enforcement sketch on `Blocked & out-of-brief:`. Report comment cleanup in the existing 5-line report: deleted comment count and kept comments + why on `Did:`, and any open constraints on `Blocked & out-of-brief:`.
6. Commit on the work branch and report
   - Do not leave a red (failing) commit as the finished commit, except one WIP commit when stopping. If the step 4 pre-merge commit is red, add a green follow-up commit; never reset. Once /jt tests are green: the person invoking /jt (with or without a card) or sending a brief counts as permission to commit, push the work branch and open a Draft PR/MR; if the brief or that repo's rules forbid push or opening a PR/MR, follow that prohibition and stop at the commit.
   - Draft overview (= the PR/MR description: GitLab MR Overview tab / GitHub PR body — not a status page, artifact, or wiki): Title is `type(scope): subject` (naming a real symbol when one carries the change). Body is a one-minute briefing under 40 lines with `##` headings in this order: `Why`, `What changed`, `Scope`, `Tradeoffs` (only rejected alternatives a reviewer would otherwise ask about), `Blast Radius`, `Verification` — `Why`, `What changed` and `Verification` are required; drop the others when empty.
   - Verification matches the change: real command output, verbatim fail/pass repro for bugs, before/after metrics for perf, or video/screenshots showing action and resulting state for UI. Multi-change screens: box and number `1..N`, check labels don't cover content; never fake or reuse old screenshots. State plainly what was not run, plus one line for the reviewer CLI/vendor and remaining MUST-FIX count. For anything that should include evidence, attach annotated evidence to make review easier, not only for UI: use screen-draw if available, otherwise any tool. Review happens on the Draft after it is opened. If review finds MUST-FIX items, fix them on the same branch and push to the same Draft. Draft review must be done by a vendor/model different from the one that wrote the code.

## Never
- Loosen tests or checks
- Change an existing test's expected values without the reason on the `Did:` line
- Touch .env / secrets / production data or systems
- Merge into main, push to main, force-push
- Open a non-Draft PR/MR, mark a Draft ready, merge a PR/MR, push or open a PR/MR when the brief or repo rules forbid it, or deploy
- Change anything outside the brief (note it instead)
- Edit jt itself during product work (note it under `Blocked & out-of-brief:` instead)

## Stop
On stop: if mid-merge, git merge --abort first (not a reset) -> commit any uncommitted work as WIP on the work branch (never delete or reset) -> send the 5-line report with the blocker on the `Blocked & out-of-brief:` line.

## Report
Write the report in the language of the brief (Thai brief -> Thai report, English brief -> English report). Keep the 5 labels in English exactly as below; commands, paths and output stay as-is. Use exactly these 5 lines, in order, one topic each (also when stopped):

- Goal: one sentence
- Did: files + commit (+ any existing test expectation changed, with reason; comments deleted count, comments kept + why)
- Saw: checks run + results + worst-case output seen in the running program
- Not run: what (including non-applicable width checks), and why
- Blocked & out-of-brief: what blocked + out-of-brief items noted + open constraints (with one-line enforcement sketch)

Route any new rule or lesson explicitly: mechanically enforceable -> code/type/lint/test in the repo (no duplicate prose); unencodable repo-specific ops/policy guardrail -> the instruction file the repo already uses (AGENTS.md or CLAUDE.md); cross-project workflow or judgment -> note for jt on Blocked & out-of-brief: (never edit jt during product work).
