# baud-context

One Agent Skill for reading the user's Baud context ledger: memories, project state, people, timeline, agent-session history and chat evidence.

## Install

Claude Code (plugin marketplace in this repository):

```bash
claude plugin marketplace add NxcoreAI/baud-context
claude plugin install baud-context@nxcore-ai
```

Codex, or any agent that reads a skills directory: copy this folder to `~/.agents/skills/baud-context` or `$REPO/.agents/skills/baud-context`.

## Requirements

- The Baud desktop app must be installed and running; this skill reads from it through its local MCP tools.
- The `baud` MCP server must be connected for the agent in use (Baud → Connectors → Baud Skills).

## Files

- `SKILL.md`: the skill instructions.
- `scripts/`: helper scripts used by the local MCP server.
