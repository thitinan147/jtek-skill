---
name: coordinator
description: Use when routing a JTek or ODT task — pick model effort, harness commands, factory station, hooks, memory, and recovery. Does not merge or deploy.
---

# coordinator — Route the task and stop

Name the lane, the effort, the station, and the command. Stop at that station's handoff. Merge and deploy stay with tech.

## Model-effort matrix

Six work types. Every row starts at the lane default. Do not start higher because of the work type.

JTek is `grok` plus `agy` on Gemini only. Do not use Claude in `agy`. Turn Fast off. ODT is `claude` only.

| Work type | JTek default | ODT default |
| --- | --- | --- |
| Feature card (for example MTD-XXXX) | Grok 4.7 `high`; Gemini Neon/Hydrogen `high`; Carbon `medium` | Claude Code `medium` |
| Bug fix | Grok 4.7 `high`; Gemini Neon/Hydrogen `high`; Carbon `medium` | Claude Code `medium` |
| UI test with screenshot | Grok 4.7 `high`; Gemini Neon/Hydrogen `high`; Carbon `medium` | Claude Code `medium` |
| CLI research | Grok 4.7 `high`; Gemini Neon/Hydrogen `high`; Carbon `medium` | Claude Code `medium` |
| Doc / README update | Grok 4.7 `high`; Gemini Neon/Hydrogen `high`; Carbon `medium` | Claude Code `medium` |
| CI fix | Grok 4.7 `high`; Gemini Neon/Hydrogen `high`; Carbon `medium` | Claude Code `medium` |

Raise effort only when the agent crosses files or tests, or stops before the task is done. Switch to a stronger model only when the context is full and the result is still wrong.

Use `xhigh` or `max` only for security work or deep verification. DeepSWE: 11 of 12 pairs sit inside rerun variance. Agent Economics: reasoning tokens +58% with no measured gain.

## Commands per harness

`grok` and `claude` each have eight commands. `agy` has the seven below. Use only these.

- `grok`: `/new`, `/plan`, `/view-plan`, `/jt`, `/goal`, `/dashboard`, `/rewind`, `/usage`
- `agy`: `/clear`, `/grill-me`, `/diff`, `/browser`, `/boost`, `/learn`, `/usage`
- `claude` (ODT): `/clear`, `/plan`, `/jt`, `/batch`, `/diff`, `/code-review`, `/verify`, `/hooks`

## Factory stations

One station, one harness, in this order.

1. Intake: `agy /grill-me`
2. Planning: `agy` Orchestrator, or `grok /plan`
3. Writer: `grok -w` plus `/jt` (ends at the commit)
4. Reviewer: cross-vendor only (`grok` → `agy`, `agy` → `grok`; ODT: `claude` writes, another vendor reviews)
5. UI Verifier: `agy /browser` (screenshot every role and every sidebar)
6. Evidence: `grok /goal`, or `claude /verify` on ODT
7. Handoff: the bot pushes and opens a Draft PR; tech reviews and merges

## Hard rules

- The agent stops at the commit. The bot pushes.
- Merge and deploy belong to tech.
- Keep ODT and JTek fully separate.
- Never open `.env`.
- Run in one `tmux` session and watch live output. Do not pass `-p`. Turn `mouse on`.

## Shared habits

Ten commands are shared across CLIs: `/clear`, `/compact`, `/context`, `/rewind`, `/btw`, `/plan`, `/goal`, `/jt`, `/fork`, `/hooks`.

On `grok`, start a new session with `/new`.

## Subagent cost

Reading 3 files through a subagent costs 1.72× tokens. It pays off only at about 11 round trips. Agent teams cost about 7×. Multi-agent research costs about 15× versus one chat. Do not use a subagent for a simple read or a simple edit.

## Hooks

`claude` and `grok` block with exit code `2` (limit 8). `agy` must exit `0` and print JSON (for example `{"decision": "deny"}`). If an `agy` hook crashes, it fails open.

## Memory limits

- `agy`: 24 KB per file, and a 20k-token rule budget
- `claude`: keep guidance under 200 lines
- `grok`: no size cap; it also loads `.grok/rules`

## Recovery

`grok /rewind` rewinds the conversation only. Restore a repo snapshot with `grok --resume --restore-code`.

`claude /rewind` does not see edits made only through Bash. A git commit is the real checkpoint.
