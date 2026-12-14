# Jeremy Tyra

**Customer-facing AI deployment and architecture.** I'm a Cloud Solution Architect at Microsoft with nearly six years of experience helping enterprises move AI from pilot to production, combining hands-on prototyping, human-centered design, and governance.

[LinkedIn](https://www.linkedin.com/in/jeremy-tyra-199740151/) · [FreshTrack](https://freshtrackbyjeremy.netlify.app/)

## Background

- **Microsoft, Cloud Solution Architect.** Enterprise AI deployment, solution architecture, customer discovery, adoption, automation, governance and executive engagement. Azure OpenAI, Copilot Studio, Power Platform, Dataverse, REST APIs and Python. Supported a $60M Copilot engagement involving 30,000+ licenses, delivered $617K in net-new professional services, and delivered enterprise solutions supporting 1,000+ users.
- **Northwestern University, M.S. in Information Systems (Artificial Intelligence).**
- **Northrop Grumman, Principal Human Factors and UX Engineer.**
- **Georgia Tech Research Institute, UX Research Scientist.**
- **U.S. Air Force veteran.**

## Flagship project: [civic-agent-platform](https://github.com/JeremyTyra/civic-agent-platform)

A reference implementation of a citizen-services conversational agent for a **fictional county with synthetic data**. It is not a government system and makes no accreditation claims. Citizens can ask about services, look up permit requirements, check application status, book mock appointments and escalate to a human, with answers grounded in a knowledge base and every tool call passing a policy check.

```
User → Agent orchestration → Policy enforcement → MCP tool execution → Response → Evaluation + audit
```

It runs fully offline in a clearly labelled simulation mode, and has an optional ElevenLabs live-voice path. The dashboard shows workflow, tool calls, guardrail decisions, sources, approvals, evals and metrics from real session activity.

The three smaller repos are the working components of it, installed as pinned dependencies:

| Repo | Role in civic-agent-platform |
|---|---|
| [agent-guardrails](https://github.com/JeremyTyra/agent-guardrails) | Deterministic policy engine: role permissions, tool allowlists, call budgets, approval requirements, argument checks |
| [mcp-stdio-server](https://github.com/JeremyTyra/mcp-stdio-server) | Minimal MCP server/client over stdio that exposes and executes the agent's tools |
| [agent-evals](https://github.com/JeremyTyra/agent-evals) | Behavioural eval harness; the platform ships a 19-case suite covering grounding, injection, PII and escalation |

## Other work

- **[FreshTrack case study](https://github.com/JeremyTyra/freshtrack-case-study)**: an independent consumer app I conceived and built to reduce household food waste.

## What I bring to AI deployments

- Owning the customer outcome from discovery through rollout and adoption.
- Building functional prototypes and integrating APIs, not just writing slides.
- Designing for the person using the system, from a human-factors background.
- Governance that is enforced in code and tested, not only documented.

**Technical:** Python, FastAPI, Pydantic, SQLite, Model Context Protocol, retrieval (BM25), structured tool calling, pytest, GitHub Actions, Docker, Azure OpenAI, Copilot Studio, Power Platform, Dataverse.

## Responsible AI

- Enforce policy deterministically outside the model; the model is not the security boundary.
- Ground answers in sources and say "I don't know" when they don't cover the question.
- Require human approval for sensitive actions and give a clear path to a person.
- Keep audit trails with PII redacted, and test the failure paths: injection, budgets, tool errors.
- Be explicit about what a demo is not.

*Views and projects here are my own. They use no employer code or data.*
