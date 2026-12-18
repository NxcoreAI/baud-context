# baud-context

![Baud Context](assets/icon.png)

An Agent Skill and Claude Code plugin that lets an agent read the user's Baud context ledger on demand: maintained memories, project state, people, timeline, agent-session history and chat evidence. It returns small, cited results when a task needs context that is not in the conversation or the repository.

## What it runs

- **A local MCP server.** `plugin.json` declares one server, `baud`, which starts `scripts/mcp.mjs` with Node.js from the plugin folder. The server speaks MCP over stdio and forwards each tool call to Baud's local gateway at `127.0.0.1`, which Baud writes to a file while it is running. In a local agent it does not contact a remote server, and it sends no data off the computer. A user who configures the cloud-agent connection separately accepts that the returned context reaches that cloud service.
- **One helper module.** `scripts/client.mjs` finds the Baud app, requests the user's read-only approval, waits for the answer, and calls the tools. It has no dependencies and is installed with the plugin.
- **No hooks, no background processes, no package installs.** Nothing runs until the user or the agent invokes the plugin's skill.

## Data it reads

Baud writes two small files into its own data directory. The plugin reads `baud-local.json` to find the local gateway, and `agent-context.json` for the connection that the user approved. It does not open Baud's database and does not use the app's memory or gateway tokens. The user can revoke approval in Baud at any time.

## Install

Claude Code, from this repository's marketplace:

```bash
claude plugin marketplace add NxcoreAI/baud-context
claude plugin install baud-context@nxcore-ai
```

The plugin loads on Claude Code only. The skill needs the local `baud` server, which claude.ai chat and cloud Cowork sessions do not run, so use it in Claude Code on the computer where Baud is installed.

Codex or any other agent that reads a skills directory: copy this folder to `~/.agents/skills/baud-context` or `$REPO/.agents/skills/baud-context`, then connect the `baud` MCP server in that agent.

## Requirements

1. Install the Baud desktop app on the same computer.
2. Start Baud and connect its tools for the agent you use: Baud → **Connectors → Baud Skills**.
3. On the first call, approve the read-only dialog that Baud shows. Approval is remembered for this computer until it expires or the user revokes it.

## License

MIT. See [LICENSE](LICENSE).