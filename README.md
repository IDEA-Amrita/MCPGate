# MCPGate

**A local-first security and observability gateway for the Model Context Protocol (MCP).**

MCPGate sits between your AI client (Claude Desktop, Cursor, Cline and others) and your MCP servers. It checks every tool call against your rules before it runs, and records everything so you can inspect, debug and replay agent sessions.

> **Status: early development.** MCPGate is not usable yet. This README describes what v1 will do. Commands and configuration shown here are planned and may change.

---

## Why MCPGate?

MCP makes it easy to connect AI agents to tools. It does not make it easy to control what those agents actually do.

- **All-or-nothing permissions.** Connecting a server gives the agent every tool on it. You cannot say "read GitHub issues, but never delete a repository".
- **No safety net for destructive actions.** Deletes, writes and network calls run as soon as the agent asks.
- **Black-box execution.** It is hard to see which tool was called, with what arguments, how long it took, or how many tokens it used.
- **Bugs you cannot reproduce.** LLMs behave differently on every run, so failures are hard to catch twice.
- **Silent tool changes.** A server update can change a tool's description or schema without telling you, which can change agent behaviour or hide a prompt injection.
- **Scattered configuration.** Every client keeps its own list of servers, with no single view of what is connected.

MCPGate adds one transparent layer that handles all of this, without changing your client or your servers.

## Features (planned for v1)

**Permissions**
- Rules at server, tool and argument level (for example, only allow file writes under `/tmp/`)
- Three outcomes for every call: `allow`, `deny`, or `ask` (pause and wait for a human)
- Approval options: Allow once, Allow for this session, Always allow, Deny
- Dry-run mode to test rules without blocking anything
- Fail-safe by default: if anything goes wrong, the call is denied, never silently passed
- Starter rule presets for popular servers

**Tool pinning**
- Fingerprints every tool's name, description and input schema
- Alerts you and holds the tool if its definition changes between sessions

**Observability**
- Logs every call: arguments, result, errors, duration and policy decision
- Groups calls into sessions so you can follow a full agent run
- Estimates token usage per call and for the whole tool list
- Redacts secrets (API keys, tokens, passwords) before anything is saved

**Replay and testing**
- Replay recorded sessions offline, with no network and no API cost
- `mcpgate test` turns a recorded session into a regression test for CI

**Interfaces**
- A local web dashboard for live calls, approvals, drift alerts and session history
- A full CLI that works in terminals, over SSH and in CI
- Plain-text YAML configuration you can keep in Git

## How it works

```text
┌──────────────┐        ┌──────────────────────────────────────┐        ┌─────────────────┐
│  AI client   │        │               MCPGate                │        │   MCP servers   │
│              │  MCP   │                                      │  MCP   │                 │
│ Claude       │ ─────► │  router → schema guard → policy ───► │ ─────► │ GitHub (stdio)  │
│ Desktop,     │ ◄───── │              │                       │ ◄───── │ Filesystem      │
│ Cursor, ...  │        │           logger → SQLite            │        │ Remote (HTTP)   │
└──────────────┘        │              │                       │        └─────────────────┘
                        │      dashboard (localhost) + CLI     │
                        └──────────────────────────────────────┘
```

To your AI client, MCPGate looks like a single MCP server. To your real MCP servers, it looks like a client. Every message passes through it:

1. The **router** maps a namespaced tool (for example `github__create_issue`) to the right server.
2. The **schema guard** checks that the tool's definition has not changed since you approved it.
3. The **policy engine** decides `allow`, `deny` or `ask`.
4. Allowed calls are forwarded to the real server, and the response comes back the same way.
5. The **logger** redacts secrets and saves the call to a local SQLite database.

Denied calls never reach the server. The agent receives a clear, structured error so it can try another approach.

## Quick start (planned)

> Not available yet. These steps show the intended setup.

**1. Install**

```bash
npm install -g mcpgate
```

**2. Create a config file**

```bash
mcpgate init
```

**3. Point your AI client at MCPGate**

Replace the individual servers in your client config with one MCPGate entry. For Claude Desktop (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "mcpgate": {
      "command": "mcpgate",
      "args": ["start", "--config", "/path/to/mcpgate.yaml"]
    }
  }
}
```

Remove any direct entries for servers that MCPGate manages. Calls that go directly to a server bypass the gateway and are not protected.

**4. Open the dashboard**

```bash
mcpgate ui
```

## Configuration

MCPGate is configured with a single YAML file. Example:

```yaml
mode: enforce            # or: dry-run

defaults:
  read: allow
  write: ask
  destructive: deny
  unknown: deny

servers:
  github:
    transport: stdio
    command: npx
    args: ["-y", "<github-mcp-server-package>"]
  filesystem:
    transport: stdio
    command: npx
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/home/me/projects"]

rules:
  - id: no-repo-delete
    tool: github__delete_repository
    action: deny
    reason: Deleting repositories is not allowed

  - id: github-writes-ask
    tool: github__create_*
    action: ask

  - id: fs-writes-only-tmp
    tool: filesystem__write_file
    when:
      path: { startsWith: "/tmp/" }
    action: allow
    else: deny

redaction:
  extraPatterns:
    - "AKIA[0-9A-Z]{16}"   # AWS access keys
```

The exact format will be finalised during development.

## CLI (planned)

| Command | Description |
| --- | --- |
| `mcpgate init` | Create a starter `mcpgate.yaml` |
| `mcpgate start` | Run the gateway |
| `mcpgate ui` | Open the local dashboard |
| `mcpgate approve` | Answer pending approval requests in the terminal |
| `mcpgate sessions` | List recorded sessions |
| `mcpgate replay <id>` | Replay a session offline |
| `mcpgate test <file>` | Run a recorded session as a regression test (exit code 0 on match) |
| `mcpgate policy check` | Validate the config and rules |

## Tech stack

- **TypeScript / Node.js 20+** with the official MCP TypeScript SDK
- **SQLite** (embedded, no setup required)
- **React + Vite** for the local dashboard
- **Vitest** for tests, **GitHub Actions** for CI

## Project structure (planned)

```text
mcpgate/
  packages/
    proxy/       # transports, routing, namespacing, interceptor pipeline
    policy/      # rules, evaluation, dry-run, classification
    store/       # SQLite logging, redaction, fingerprints
    replay/      # offline replay and test runner
    cli/         # mcpgate commands
    dashboard/   # React + Vite UI
  presets/       # ready-made rule files for popular servers
  test-server/   # a controllable MCP server for testing
  docs/
```

## Roadmap

**v1**
- [ ] Pass-through proxy for stdio servers
- [ ] Streamable HTTP transport, with SSE fallback
- [ ] Multiple servers behind one gateway, with namespaced tools
- [ ] Policy engine: `allow`, `deny`, `ask`, dry-run
- [ ] Argument-level rules
- [ ] Tool fingerprinting and drift alerts
- [ ] Call logging with secret redaction
- [ ] Token estimates
- [ ] Offline replay and `mcpgate test`
- [ ] Local dashboard
- [ ] Starter presets
- [ ] npm package

**Later**
- [ ] Live replay against real servers
- [ ] Side-by-side session diff
- [ ] Policy simulation against past logs
- [ ] Listing on the official MCP Registry

## What MCPGate is not

- **Not a sandbox.** MCPGate controls MCP protocol messages, not what a server process does on your machine. Use OS-level isolation (containers, VMs) for untrusted server binaries.
- **Not a cloud service.** Everything runs locally. No accounts, no telemetry.
- **Not a billing tool.** Token counts are estimates for engineering awareness.
- **Not a tool rewriter.** MCPGate never changes tool definitions, apart from adding namespace prefixes.

## Security notes

- MCPGate only protects calls that are routed through it. Make sure your AI client connects to MCPGate, not directly to the servers.
- Logs are stored on your local disk. Redaction removes common secret patterns, but you are responsible for protecting the log files.
- Approval prompts need a person to answer them. For unattended agents, use explicit `allow` or `deny` rules so calls do not wait forever.

## Contributing

MCPGate is in early development. Issues, ideas and pull requests are welcome once the first version of the repository is set up.

1. Fork the repo and create a branch (`feat/your-feature`)
2. Add tests for your change
3. Open a pull request

## License

MIT
