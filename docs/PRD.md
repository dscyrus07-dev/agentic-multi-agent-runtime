# Product Requirements Document — Agentic

## Product objective

Provide a local-first runtime that turns a user goal into auditable work by one specialist agent or a coordinated team of agents, with controlled access to files, shell, browser, desktop, MCP tools, memory, schedules, and approval workflows.

## User personas

### Local AI engineer

Needs deterministic control over models, prompts, tools, logs, and testability. Values the provider abstraction, event history, and scripted-provider tests.

### Automation-focused developer

Needs agents that can use real applications and browsers. Values Playwright integration, desktop tools, approvals, and emergency stop.

### Technical evaluator/reviewer

Needs to verify what the agent did. Values run history, event replay, tool policies, and the `doctor` command.

## Core user stories

1. As a user, I can run a one-off goal with a chosen head.
2. As a user, I can run a swarm where a planner creates a task graph and specialist heads execute it.
3. As a user, I can approve or deny consequential tool calls.
4. As a user, I can inspect prior runs and their event logs.
5. As a user, I can add custom heads and skills without changing Python code.
6. As a user, I can connect MCP servers and expose their tools under controlled permissions.
7. As a user, I can schedule recurring unattended goals under a stricter permission policy.
8. As a user, I can interact through a terminal, dashboard, API, or Telegram.

## Functional requirements

- Load configuration from `agentic.yaml` with safe defaults.
- Support Ollama, OpenAI-compatible APIs, Anthropic, and prompt-mode tool calling.
- Normalize planner JSON into an acyclic bounded task graph.
- Execute independent swarm tasks concurrently up to a configured limit.
- Support critic-requested task revisions with a bounded revision count.
- Validate tool arguments before approval or execution.
- Route consequential calls through a permission policy and optional approver.
- Confine file tools to the configured workspace.
- Persist memories, runs, events, chats, and schedules in SQLite.
- Provide REST, SSE, CLI, and Telegram surfaces over the same runtime.
- Provide emergency stop for desktop/computer-use sessions.

## Non-functional requirements

- No mandatory cloud dependency for the default path.
- Deterministic tests should not require model calls or internet access.
- Optional desktop and browser dependencies must not prevent core runtime use.
- Tool failures must be returned as model-readable results rather than crashing a head.
- No secrets may be stored in the checked-in configuration.
- Public network exposure requires a bearer token.

## Core workflows

### Single-head run

1. User submits `agentic run`.
2. Runtime creates a run record and emits `run.start`.
3. Head builds a prompt from profile, environment, skills, and memories.
4. Provider returns either tool calls or a final answer.
5. Tool calls are validated, approved, executed, and returned to the model.
6. Runtime stores output and emits `run.finish`.

### Swarm run

1. Planner receives the goal and worker-head catalogue.
2. Runtime normalizes the returned task graph.
3. Ready tasks execute concurrently.
4. Critic reviews results and optionally requests revisions.
5. Synthesizer writes the final answer.
6. Runtime stores the result and event log.

### Approval workflow

1. Tool registry validates the call.
2. ApprovalGate evaluates the tier policy.
3. If the policy is `ask`, the active approver receives a request.
4. Approval can be one-time or remembered for the run.
5. Denial and timeout return a model-readable refusal.

## Acceptance criteria

- `agentic --version` returns the package version.
- `agentic heads` lists built-in heads.
- `python -m pytest` passes without a model or network dependency.
- `python -m ruff check .` passes.
- `python -m compileall` passes for Python packages and backend modules.
- Frontend lint and production build pass.
- `npm audit` reports no vulnerabilities for the refreshed lockfile.
- Unknown tool arguments and non-finite numeric values are rejected before tool execution.
- Gateway shutdown waits for cancelled tasks before closing browser/MCP resources.

## Constraints

- Desktop accessibility-tree support is Windows-specific.
- MCP transport is stdio-only.
- Shell execution is guarded but not sandboxed.
- Small models may fail to produce valid plans or useful critiques.
- Telegram and cloud providers require external credentials and connectivity.

## Future scope

- Streamed model output.
- Streamable HTTP MCP transport.
- Sandboxed command execution.
- Cross-platform accessibility trees.
- Per-head token/cost budgets and dashboard totals.
- Evaluation harness for task completion and unsafe-action rejection.
