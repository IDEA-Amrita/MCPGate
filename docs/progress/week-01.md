# MCPGate — Week 1 Progress Update

**Contributor:** Ranjith Raja B  
**Status:** Research, learning and preliminary prototyping

## Progress this week

- Reviewed the MCPGate project requirements, proposed architecture and local-first security/observability goals.
- Explored MCP fundamentals and JSON-RPC through small Python tool-dispatch and permission-checking experiments outside the production repository.
- Discussed existing gateway approaches, including Bastion, Permit MCP Gateway and MACAW, in a preliminary comparison.
- Identified schema pinning and drift detection, side-effect-free session replay, historical policy simulation and CI regression testing as potential areas of differentiation. These are proposals, not verified novelty claims.
- Prepared a seven-day MCP learning roadmap covering protocol fundamentals, servers, clients, transports, security, gateway architecture and regression testing.
- Reviewed the planned production stack: TypeScript/Node.js, the MCP SDK, SQLite, React/Vite and Vitest.

## Challenges and current status

Production implementation has not started. The initial focus is on understanding the protocol, validating the proposed differentiators and designing the gateway before writing production code. A more thorough competitor review and technical validation are still needed.

## Plan for next week

- Complete the MCP server/client learning exercises and explore the TypeScript SDK.
- Finalize the initial gateway scope and module responsibilities.
- Start a minimal stdio MCP proxy and basic deterministic policy enforcement.
- Plan tests for tool routing, schema drift and offline replay using synthetic tool calls.

## Project repository

https://github.com/IDEA-Amrita/MCPGate
