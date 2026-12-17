# Security

## What the plugin does

- Starts one local MCP server from `scripts/mcp.mjs` with Node.js.
- Connects to Baud's local gateway at `127.0.0.1` only, using the address Baud writes to `baud-local.json` while it runs.
- Reads `agent-context.json` for the connection the user approved in Baud.
- Sends each tool call to Baud and returns its result. Nothing goes to a remote server.

## What it never does

- It does not open Baud's database directly.
- It does not read, store or forward Baud's memory or gateway tokens.
- It does not install packages, run hooks, or start background processes.

## Report a problem

Open an issue at https://github.com/NxcoreAI/baud-context/issues. Do not include private context data in a report.