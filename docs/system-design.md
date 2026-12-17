# System Design — Agentic

## Overview

Agentic is organized around one `Runtime` that is shared by the CLI, dashboard/API, scheduler, Telegram channel, and any future surfaces. The runtime owns the settings, tool registry, approval gate, head registry, provider cache, memory store, event bus, browser session, and MCP clients.

## Architecture diagram

```mermaid
flowchart LR
    subgraph Surfaces
        CLI[CLI]
        API[REST API]
        Dash[Mission Control]
        TG[Telegram]
        Sch[Scheduler]
    end

    CLI --> Runtime
    API --> Runtime
    Dash --> Runtime
    TG --> Runtime
    Sch --> Runtime

    Runtime --> Store[(SQLite: memories, runs, events, chats, schedules)]
    Runtime --> Events[EventBus]
    Events --> Store
    Events --> CLI
    Events --> Dash
    Events --> TG

    Runtime --> Head[Head loop]
    Runtime --> Swarm[Swarm orchestrator]
    Swarm --> Planner[Planner]
    Swarm --> Workers[Worker heads]
    Swarm --> Critic[Critic]
    Swarm --> Synth[Synthesizer]

    Head --> Provider[Provider adapter]
    Provider --> Ollama[Ollama]
    Provider --> OpenAI[OpenAI-compatible API]
    Provider --> Anthropic[Anthropic API]

    Head --> Registry[ToolRegistry]
    Registry --> Gate[ApprovalGate]
    Gate --> Human[Terminal/dashboard/Telegram approver]
    Registry --> Files[Workspace file tools]
    Registry --> Shell[Shell and Python tools]
    Registry --> Web[Web fetch/search]
    Registry --> Browser[Playwright browser]
    Registry --> Desktop[Desktop/UIA/OCR/input]
    Registry --> MCP[MCP stdio tools]
```

The same diagram is available as [`diagrams/agentic-architecture.mmd`](diagrams/agentic-architecture.mmd).

## Component design

### Runtime

`Runtime` is the dependency container and lifecycle boundary. It creates the workspace and SQLite store, registers built-in tools, loads Markdown head profiles, loads task-relevant skills, starts MCP clients, and caches provider instances. `Runtime.run` creates the run record, emits `run.start`, dispatches to a head or swarm, persists the result, and emits `run.finish`.

### Heads

A head is a Markdown profile with YAML front matter: name, description, allowed tool patterns, provider, optional step budget, and temperature. Built-in heads cover assistant, planner, researcher, coder, analyst, operator, navigator, writer, critic, and synthesizer roles. A custom `heads/*.md` file can add a new head or override a built-in profile.

### Swarm orchestration

The planner is prompted for a JSON task graph. `normalize_plan` treats that response as untrusted input: it drops unusable tasks, normalizes IDs, maps unknown heads to `assistant`, and only retains dependencies on earlier task IDs. Execution then starts all dependency-ready tasks up to `limits.max_parallel`. Failed tasks do not crash the swarm; dependents receive a marked incomplete context.

The critic returns an approval verdict and a `redo` list. Revision rounds are bounded by `limits.max_revisions`. The synthesizer merges task outputs into the final answer, unless the plan has only one task.

### Tools and approval boundary

Every tool call goes through `ToolRegistry.call` in this order:

1. Resolve the tool and check that the head is allowed to call it.
2. Validate arguments against the tool schema.
3. Evaluate the permission tier through `ApprovalGate`.
4. Run the handler with a timeout.
5. Truncate output and return it to the model.

Permission tiers are `read`, `memory`, `network`, `write`, `execute`, `schedule`, `desktop`, and `browser`. Policies are `auto`, `ask`, or `deny`. Without an approver, `ask` denies the call. Scheduled origins only receive the tiers listed in `scheduler.unattended_permissions`.

### Providers

Provider implementations translate neutral `Message`, `ToolSpec`, and `ImagePart` objects into provider-specific payloads. Ollama, OpenAI-compatible APIs, and Anthropic are implemented without vendor SDKs. `PromptToolProvider` wraps a provider when a small model cannot use native tool calling; it describes tools in the system prompt and parses one JSON tool call per model response.

### Persistence

`Store` owns one SQLite file at `<data_dir>/agentic.db`. It stores:

- `memories` and the `memories_fts` FTS5 index.
- `runs` and `events` for replayable run history.
- `chat_messages` for persistent conversational sessions.
- `schedules` for interval/cron automation.

The store uses WAL mode and a lock so blocking tools in worker threads can share it safely.

### Event flow

`EventBus.emit` persists events and fans them out to subscribers. Subscribers include the CLI renderer, the gateway's SSE queue, and notification hooks. A broken subscriber is logged but cannot break a run.

## Run sequence

```mermaid
sequenceDiagram
    participant User
    participant Surface as CLI/API/Telegram/Scheduler
    participant Runtime
    participant Planner
    participant Worker as Worker head
    participant Tools as ToolRegistry + ApprovalGate
    participant Critic
    participant Synthesizer
    participant Store

    User->>Surface: Submit goal
    Surface->>Runtime: run(goal, mode="swarm")
    Runtime->>Store: create_run + run.start event
    Runtime->>Planner: Ask for JSON task graph
    Planner-->>Runtime: Unnormalized plan
    Runtime->>Runtime: normalize_plan()

    loop Dependency-ready tasks up to max_parallel
        Runtime->>Worker: Run task with dependency context
        Worker->>Tools: Call tool
        Tools->>Tools: Validate args + approval policy
        Tools-->>Worker: Tool result
        Worker-->>Runtime: HeadResult
    end

    Runtime->>Critic: Review goal and results
    alt Revision needed
        Critic-->>Runtime: redo task instructions
        Runtime->>Worker: Re-run selected tasks with feedback
    else Approved
        Critic-->>Runtime: approval verdict
    end

    Runtime->>Synthesizer: Merge results into final answer
    Synthesizer-->>Runtime: Final output
    Runtime->>Store: finish_run + events
    Runtime-->>Surface: RunOutcome
```

## Data flow

User input enters through a surface and becomes a run record. The head's system prompt combines the profile, environment, trust rules, selected skills, and relevant memories. Provider responses either finish the run or produce tool calls. Tool output is returned to the model as untrusted data and stored in the event log. Swarm task outputs become bounded context for dependent tasks, critic review, and final synthesis.

## Security boundaries

- Workspace path resolution prevents file tools from escaping the configured workspace.
- Web tools reject private, loopback, link-local, and non-HTTP targets, including after redirects.
- Browser route handlers apply the same network policy to subresources.
- Destructive shell patterns are rejected before execution.
- Approval prompts are required by default for write, execute, schedule, desktop, and browser actions.
- Scheduled runs cannot prompt; they use a stricter unattended permission set.
- The gateway binds locally by default, checks `Origin` and `Host`, and requires a bearer token before listening on a non-loopback interface.
- Telegram only responds to configured chat IDs.

These controls reduce blast radius but do not create a hardened sandbox. High-risk use should run inside a VM or container.

## Deployment model

The project is primarily a local runtime. `agentic serve` starts the dashboard/API process. The frontend under `agentic-app/frontend` is a separate Vite application for the earlier lightweight chat surface. No managed infrastructure is required for the core runtime besides an Ollama server or an external model provider.

## Engineering changes in this derivative

- Added stricter schema validation for nested objects, arrays, strings, and non-finite numbers.
- Made documented development installation match the full test suite.
- Improved Ollama diagnostics in `agentic doctor`.
- Made the legacy backend tolerant of invalid concurrency environment values.
- Awaited cancelled gateway jobs during shutdown.
- Refreshed frontend development dependencies to clear npm audit findings.
- Updated packaging to the SPDX `MIT` license expression.
