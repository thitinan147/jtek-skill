---
name: jt-review
description: Run only when explicitly invoked to review a PR/MR diff — read-only review that posts one structured MUST-FIX comment per round, capped at 3 rounds. Never edits code, commits, pushes, approves, enables auto-merge, merges, or deploys.
---

# jt-review — Review a PR/MR diff

## Rules & Eligibility
- Priority on conflict: brief > repo rules > jt-review; jt's Never rules and jt-review's read-only limits cannot be overridden.
- Reviewer must be another vendor than the writer; if none is available, use a different model in a separate session.
- Never self-review in the same session that wrote the code.
- Stay strictly read-only on code: never edit files, commit, push, approve, enable auto-merge, merge, or deploy.
- Never touch `.env`, secrets, or production; never put secrets or personal data in review comments.

## MUST-FIX Definition
- Flag only correctness bugs, security issues, data loss risks, broken contracts, missing important tests, unmet brief requirements, or out-of-brief changes.
- Do not flag style nits or personal preferences as MUST-FIX.

## Review Process
- Read the brief or PR/MR intent first, then prior review comments and replies.
- Inspect the PR/MR diff directly at the latest commit (`<sha>`), reading surrounding repo code as needed for context.
- Check CI or PR/MR verification evidence on every round, including round 1 (no need to run checks yourself); flag missing or failing verification as MUST-FIX.
- On round 2 or 3, verify that earlier MUST-FIX items are really fixed and check what changed since the last reviewed commit.
- Cap review at 3 rounds, then stop and hand back to the owner.
- On a repeated MUST-FIX or writer disagreement, still post this round's comment first, then stop and hand back to the owner.

## Comment Format
- Post exactly one comment per round on the PR/MR, even when `MUST-FIX` is `0`.
- First line of the comment: `Review <n>/3: <cli> (<model>, <effort>) @ <sha> | MUST-FIX: <count>`
- Omit unreadable `<model>` or `<effort>`; never guess. Derive `<n>` from prior `Review <n>/3:` comments on the PR/MR (`1` + earlier count); past round 3, do not review or post.
- Below the header, list each MUST-FIX as a numbered item with `file:line`, the problem, and the required fix.
- Optional `NIT:` list (max 3 non-blocking items; fix not required before merge; omit if none).

## Reply
After posting, reply to the caller with exactly 3 lines:

```text
Review <n>/3: <cli> (<model>, <effort>) @ <sha> | MUST-FIX: <count>
Comment: <link to the comment>
Next: review passed | back to writer | back to owner
```

Pick one `Next` (in order): `review passed` if `MUST-FIX` is `0` (even on round 3); else `back to owner` on round 3, repeated MUST-FIX, or writer disagreement; else `back to writer`.
