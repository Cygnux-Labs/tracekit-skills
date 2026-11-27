# Tracekit skills

Agent skills for [Tracekit](https://github.com/Cygnux-Labs/Tracekit), the open-source evidence and approvals layer for
AI agents: every tool call is signed and hash-chained by a signer the agent can't control, costly actions wait for a
person's approval, and anyone can verify the record offline.

## Install

```bash
npx skills add Cygnux-Labs/tracekit-skills
```

Then tell your coding agent: "set up Tracekit".

## Skills

| Skill | What it does |
|---|---|
| [`tracekit-setup`](skills/tracekit-setup/SKILL.md) | Sets Tracekit up for the person who runs the agent: it explains what Tracekit does, starts with a read-only look at the past week, asks for a yes, then installs the hooks for your agent (Claude Code, Codex, Copilot CLI, Cursor, Gemini CLI, OpenCode, goose and others) and checks them. When Tracekit holds a call, the agent waits for you and never answers the hold itself. |
| [`tracekit-holds`](skills/tracekit-holds/SKILL.md) | What the agent does when Tracekit stops a call: on a HELD call it tells you what the call was for and the commands to answer it, then waits and makes the same call again once you approve; on a BLOCKED one it tells you why, and may take the step the message suggests instead. |
| [`tracekit-explain`](skills/tracekit-explain/SKILL.md) | Answers questions about what Tracekit did from its signed record: why a call was held or blocked, what happened in the last session, and whether the record is intact. Read-only. |
| [`tracekit-graph`](skills/tracekit-graph/SKILL.md) | Answers questions about what agents did across runs (which runs changed a file, who approved them, which hosts they reached) from `tracekit graph build`'s graph, citing the signed record behind each answer. |

Requires Tracekit 1.7.0 or later (`pip install -U tracekit-ai`).

## License

MIT, as Tracekit.
