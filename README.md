# Hi, I'm Jeremy 👋

I work at Microsoft, building and thinking about **AI agents**: how they use tools, how to keep them safe, and how to know whether they actually work.

## What I care about

- Agent reliability: evaluating behavior (tool choice, ordering, guardrails), not just text
- Safety enforced in code, not in prompts
- Tool use and MCP integrations
- Practical, well-tested, well-documented code

## Projects

| Project | What it does |
|---|---|
| [agent-evals](https://github.com/JeremyTyra/agent-evals) | Assert on what tool-using agents *do*: tool choice, order, budgets, forbidden actions |
| [agent-guardrails](https://github.com/JeremyTyra/agent-guardrails) | Deterministic policy layer for tool calls: allow/deny, budgets, validators, approvals |
| [mcp-stdio-server](https://github.com/JeremyTyra/mcp-stdio-server) | Minimal, dependency-free MCP server over stdio; typed functions become tools |

All three are dependency-free Python with tests and CI, and they're designed to compose: build tools with MCP, constrain them with guardrails, verify behavior with evals.
