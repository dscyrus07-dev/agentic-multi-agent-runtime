# Market Requirements Document — Agentic

## Purpose

This document frames the market problem Agentic addresses. It is based on the repository's actual capabilities and clearly separates observations from assumptions.

## Target users

- Developers and technical users who want a local-first AI automation runtime.
- AI engineers experimenting with multi-agent orchestration, tool use, and computer use.
- Teams evaluating local agent workflows before committing to hosted agent platforms.
- Advanced users who need approvals and persistent audit trails around agent actions.

## Market problem

General-purpose chat models are limited when a task requires several steps, tool use, verification, and recovery. Existing agent frameworks often emphasize model orchestration but leave local execution, approvals, persistent memory, and desktop/browser control to separate tools.

## User pain points

- Long tasks need decomposition and progress visibility.
- Agents need controlled access to files, shell commands, browsers, desktops, and MCP servers.
- Users need a way to approve consequential actions without manually supervising every step.
- Local model users need predictable prompts and tool protocols for smaller models.
- Teams need run history and event logs to understand what an agent did.

## Existing alternatives

- General agent frameworks and SDKs that orchestrate LLM calls.
- Browser automation tools such as Playwright used directly.
- Desktop automation libraries such as PyAutoGUI and platform accessibility APIs.
- Hosted agent products with managed tool sandboxes.
- Standalone MCP clients and tool servers.

Agentic's differentiation is the combination of local-first execution, multi-head task graphs, approvals, persistent memory, MCP, desktop control, browser control, and a shared runtime across CLI/API/dashboard/Telegram.

## Product positioning

Agentic is a developer-oriented local agent runtime rather than a polished consumer product. It is best positioned for users who are comfortable installing models, approving actions, and operating a local service.

## Market assumptions

These are assumptions, not verified market research:

- Some developers prefer local inference for privacy, cost control, or experimentation.
- MCP adoption increases the value of a runtime that can safely mount external tools.
- Computer-use agents need stronger approval and audit controls than chat-only agents.
- A deterministic scripted-provider test suite is valuable for maintainers who cannot rely on live model calls in CI.

## Opportunities

- Add container or VM isolation for shell and Python execution.
- Add MCP Streamable HTTP support.
- Add cross-platform accessibility-tree support beyond Windows.
- Add per-head budgets, usage accounting, and evaluation reporting.
- Package the runtime for easier installation.

## Limitations

- Local model quality can make swarm planning and critic review unreliable.
- Desktop control is currently strongest on Windows.
- Approval prompts protect users but add friction.
- Shell execution is not sandboxed, so high-risk use requires an external isolation layer.
