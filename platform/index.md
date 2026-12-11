---
title: Platform Overview
---

# Mission Squad Platform UI

This section documents the Mission Squad Platform UI. It covers dashboard navigation, managing providers/models/agents, MCP tools, embeddings (vector stores and files), workflows, schedules, security, and troubleshooting. Each page includes API parity links to keep UI and API usage aligned.

- [Getting Started](/platform/getting-started)
- [API docs](/api/)
- [Endpoint Index](/api/reference/endpoint-index)

## Guides

- [Providers](/platform/providers) — connect and manage upstream AI providers
- [Models](/platform/models) — discover vendor models and save named configurations
- [Evals](/platform/evals) — compare models on your own examples and tune prompts and settings
- [Agents](/platform/agents) — create agents (prompts, models, tools, RAG)
- [MCP (Tools)](/platform/mcp) — connect tool servers and inspect available functions
- [Execution Environment](/platform/execution-environment) — give agents a private Linux workspace to run code and work with files (early access)
- [Prompt Studio](/platform/prompt-studio) — iterate prompts, stream events, save back to agents
- [Embeddings](/platform/embeddings) — upload files, manage vector stores, diagnostics
- [Workflows](/platform/workflows) — compose multi‑agent pipelines with data interpolation
- [Webhooks](/platform/webhooks) — trigger a saved run and receive its final result at your own endpoint
- [Factories](/platform/factories) — chain agents and workflows into schedulable pipelines
- [Video → Workflow](/platform/video-to-workflow) — analyze video and turn demos into workflows
- [Schedules](/platform/schedules) — run agents/workflows/factories on a cadence with delivery
- [Recipes](/platform/recipes) — opinionated end‑to‑end examples
- [Security & Isolation](/platform/security) — guarantees and best practices
- [Troubleshooting](/platform/troubleshooting) — common issues and quick checks
- [Hosting](/hosting/) — deploy the Platform API and MCP via Docker & Compose
- [Mission Squad MCP Server](/mcp-server/) — drive MissionSquad from any AI agent

## Concepts at a glance

- Providers: secure, per‑account credentials for model vendors (OpenAI, Google, Anthropic, Groq, OpenAI‑compatible runtimes).
- Models: named configurations per provider model (temperature, max tokens, etc.).
- Evals: run the same examples against several models and compare pass rate, speed, and cost; Improve mode tunes prompts and settings per model.
- Agents: model + system prompt with optional Tools (MCP) and RAG collections.
- MCP: Model Context Protocol servers that expose callable tools.
- Execution Environment: an MCP server that gives agents an isolated microVM workspace for commands, code, and files.
- Prompt Studio: scratchpad to test agents/models and watch tool events.
- Embeddings: files and vector stores used for RAG.
- Workflows: multi‑agent orchestration (helpers → main) with data interpolation.
- Factories: ordered pipelines that chain agents and workflows, carrying a payload forward.
- Schedules: recurring agent/workflow/factory runs with delivery.
