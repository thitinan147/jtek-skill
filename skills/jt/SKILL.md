---
name: jt
description: Use when given a coding brief with an agreed plan — work on the work branch, verify for real, push and open a Draft PR/MR when green (unless the brief or repo rules forbid push or PR/MR), and report back in 5 lines. Does not plan on its own, mark PRs/MRs ready, or merge; stops when blocked instead of asking mid-way.
---

# jt — Finish the coding task and report back

1. Restate the task: goal in 1 sentence + what done looks like + work on the work branch, not main (brief names none -> create one)
   - A plan waiting on a person's answer wins over /jt. /jt without a card does only the single agreed next job.
   - State the branch before editing, and use the existing MR/PR branch. If a commit lands on main/trunk by mistake, stop and report, and never reset.
   - After context compaction, re-check branch, status and what is already pushed from git before acting.
2. Read related code + check commands from AGENTS.md / README / Makefile (none found -> use the repo's test/lint and say so on the `Saw:` line)
   - Read that repo's own quality-gate rules before writing (e.g. Sonar quality profile, sonar-project config, lint config)
   - If it's a bug, reproduce the failure first (can't reproduce -> stop)
   - If the brief's plan is unworkable -> stop
3. Make the smallest change, one topic only + test real behavior
4. Check for real:
   - First time only: commit work first, then git fetch origin + merge origin/main (not again on retry rounds; non-trivial conflict -> git merge --abort and stop)
   - Run all checks, and write code that already meets that repo's quality-gate rules (for example, staying under a complexity limit such as Sonar's 15 via table-driven tests or extracted helpers, or avoiding backtracking-prone regexes, when that repo enforces them) — a gate may only run after merge, so do not rely on a later gate to catch mistakes.
   - See it for real locally/in dev (call the API / open the page / run the program and inspect the output, and verify the resulting state, not just a success banner — "tests pass" alone does not count). Prove the worst realistic case — longest text/labels, max item counts, and both narrow mobile (~390px) and desktop widths — not just happy-path; this is a writer duty, not only a reviewer's (if impossible or widths don't apply -> `Not run:` with the reason).
   - Red -> find cause -> back to step 3
   - 3 red rounds or same failure 2 rounds in a row -> stop
5. Read your own diff (git diff origin/main): on goal? inside the brief? real tests? — any "no" -> back to step 3 (counts as a red round)
   - Comments and lint/TypeScript suppressions the diff adds or touches only (never sweep existing ones elsewhere): delete comments that narrate what the code does; keep a comment only with proof it is about something we cannot change (external API/library/spec behaviour) — if a keep is ambiguous, delete it; before keeping or killing an "IMPORTANT"/"do not remove" comment, trace its symbol.
   - Workaround comments in the diff: land the smallest root-cause fix inside the brief and remove the workaround (never bolt on a symptom guard); if the root cause is out of the brief, land the smallest in-scope fix and note the rest on `Blocked & out-of-brief:`.
   - Suppressions the diff adds or touches that hide correctness or safety problems: remove them and fix the code.
   - Constraint comments in the diff ("do not remove", "do not change wording", "talk to X before changing"): keep ones proven to be about something we cannot change (external API/library/spec behaviour); for the rest, encode as the cheapest in-scope type, runtime check, test or lint only if already pre-approved in the brief or by the person (never ask mid-way), then delete the comment; otherwise delete the comment and list the constraint on `Blocked & out-of-brief:` with a one-line sketch of the enforcement.
   - Report comment cleanup in the existing 5-line report: deleted comment count and kept comments + why on `Did:`, and any open constraints on `Blocked & out-of-brief:`.
6. Commit on the work branch and report
   - Do not leave a red (failing) commit as the finished commit, except one WIP commit when stopping. If the step 4 pre-merge commit is red, add a green follow-up commit; never reset.
   - Once /jt tests are green: push the work branch and open a Draft PR/MR — both when the person invokes /jt (with or without trailing text or a card id) and when the work comes from a brief. If the brief or that repo's rules forbid push or opening a PR/MR, follow that prohibition and stop at the commit. Open only a Draft; never mark it ready and never merge.
   - Draft overview (= the PR/MR description: GitLab MR Overview tab / GitHub PR body — not a status page, artifact, or wiki):
     - Do not use the old team headings (`## What` / `## Tests` / `## Check on GitLab`) or Thai headings (`## ทำอะไร` / `## ตรวจแล้ว`). Open Draft only; never mark ready or merge.
     - Title is `type(scope): subject` (naming a real symbol when one carries the change). Body is a one-minute briefing under 40 lines with `##` headings in this order: `Why`, `What changed`, `Scope`, `Tradeoffs` (only rejected alternatives a reviewer would otherwise ask about), `Blast Radius`, `Verification` — `Why`, `What changed` and `Verification` are required; drop the others when empty.
   - Verification matches the change: real command output, verbatim fail/pass repro for bugs, before/after metrics for perf, or video/screenshots showing action and resulting state for UI (when a large screen has multiple changes, box and number `1..N` from real element coordinates and inspect the image so labels don't cover text; never fake or reuse old screenshots). State plainly what was not run, plus one line for the reviewer CLI/vendor and remaining MUST-FIX count. For anything that should include evidence, attach annotated evidence to make review easier, not only for UI: use screen-draw if available, otherwise any tool.
   - Review happens on the Draft after it is opened. If review finds MUST-FIX items, fix them on the same branch and push to the same Draft.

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

Route any new rule or lesson explicitly: mechanically enforceable -> code/type/lint/test in the repo (no duplicate prose); unencodable repo-specific ops/policy guardrail -> concise AGENTS.md; cross-project workflow or judgment -> note for jt on Blocked & out-of-brief: (never edit jt during product work).
