# Technical Audit — Agentic

| Field | Value |
| --- | --- |
| Source repository | https://github.com/divyanshu-iitian/Agentic |
| Audited commit | `3f76318` (`feat: computer use - desktop eyes and hands, real browser, vision (v0.3.0)`) |
| License | MIT, copyright Divyanshu (2026) |
| Audit result | README claims are broadly consistent with the implementation; local validation found and fixed a documented-dev-install test gap |
| Derivative maintainer | Maintained and extended by Cyrus |

## 1. What the project does

Agentic is a local-first Python runtime for single-agent and multi-agent work. A user submits a goal through a CLI, HTTP API, dashboard, chat channel, or scheduler. The runtime routes that goal either to one specialist head or to a swarm where a planner creates a task graph, worker heads execute it, a critic reviews the results, and a synthesizer produces the final answer.

The implementation also includes optional computer-use and browser tools. The computer-use layer can inspect Windows UI Automation, capture annotated screenshots, OCR the screen, send mouse and keyboard input, draw shapes, and manage windows. The browser layer uses Playwright with numbered interactive elements and a persistent browser profile.

## 2. Why it exists

The project addresses a practical agent-runtime problem: a single generalist prompt is weak at long, multi-step work. Agentic separates planning, execution, review, and synthesis, and gives the heads controlled access to tools. Its approval tiers and workspace confinement are the main safety boundaries for operations that write files, run commands, schedule jobs, or drive the desktop/browser.

## 3. Main features verified in code

- CLI commands: `init`, `doctor`, `chat`, `run`, `swarm`, `serve`, `heads`, `tools`, `runs`, `schedule`, and `memory`.
- Multi-head orchestration in `agentic/swarm.py` with normalized JSON plans, dependency ordering, parallel task execution, critic revisions, and synthesis.
- Provider abstraction for Ollama, OpenAI-compatible APIs, Anthropic, and prompt-mode tool calling.
- Tool registry with schema validation, permission tiers, timeouts, output truncation, and MCP tools.
- SQLite persistence for memories, runs, events, chats, and schedules; FTS5 memory search with a LIKE fallback.
- FastAPI gateway with dashboard, REST API, SSE event stream, approval endpoints, scheduler lifecycle, and Telegram integration.
- Desktop and browser tools, imported lazily so the core runtime works without a GUI.
- Markdown-based custom heads and task-selected skills.
- Destructive-command guard, SSRF checks, host/origin checks, token support for non-loopback serving, and unattended-run permission restrictions.

## 4. Architecture and execution flow

The central object is `Runtime` in `agentic/runtime.py`. It loads settings, heads, skills, providers, tools, memory, and the event bus. Every surface calls `Runtime.run`, so runs share the same event and persistence path.

A single-head run executes the loop in `agentic/agent.py`: build the prompt, call the provider, execute tool calls through `ToolRegistry`, append observations, and stop on a final answer, step-budget exhaustion, provider error, or emergency halt.

A swarm run executes `agentic/swarm.py`:

1. The planner returns untrusted JSON.
2. `normalize_plan` removes empty tasks, normalizes IDs, maps unknown heads to `assistant`, and only accepts dependencies on earlier task IDs, which prevents cycles.
3. Ready tasks run concurrently up to `limits.max_parallel`.
4. The critic may return task-specific revision instructions.
5. The synthesizer writes the final response.

Tool calls pass through `ToolRegistry.call`, which validates arguments, checks `ApprovalGate`, runs the handler with a timeout, truncates output, and converts exceptions into tool results the model can read.

## 5. Important modules

| Module | Responsibility |
| --- | --- |
| `agentic/cli.py` | Terminal commands, event rendering, interactive approvals, `doctor` diagnostics |
| `agentic/runtime.py` | Shared runtime wiring and run/chat lifecycle |
| `agentic/agent.py` | One head's think/tool/observe loop |
| `agentic/swarm.py` | Plan normalization, parallel execution, critic loop, synthesis |
| `agentic/tools/base.py` | Tool schema validation, approval checks, execution, timeouts |
| `agentic/tools/files.py` | Workspace-confined file operations |
| `agentic/tools/system.py` | Shell/Python execution and destructive-command guard |
| `agentic/tools/web.py` | URL policy, web search/fetch/render helpers |
| `agentic/tools/browser.py` | Stateful Playwright browser with numbered elements |
| `agentic/tools/desktop.py` | Screen observation, Windows UI Automation, input, drawing |
| `agentic/tools/mcp.py` | Stdio MCP client and dynamic tool registration |
| `agentic/store.py` | SQLite persistence and memory search |
| `agentic/gateway.py` | FastAPI app, dashboard/API/SSE/approval/schedule endpoints |
| `agentic/scheduler.py` | Interval and cron execution for unattended runs |
| `agentic/channels/telegram.py` | Telegram channel and remote approvals |
| `agentic-app/` | Earlier React/FastAPI chat surface retained for compatibility |

## 6. Dependencies and integrations

Core dependencies are intentionally small: `requests`, `pyyaml`, `pydantic`, `fastapi`, and `uvicorn`. Optional extras add Playwright for browser control and desktop libraries such as `pyautogui`, `pillow`, `keyboard`, `pytesseract`, and Windows-only `uiautomation`.

External integrations:

- Ollama `/api/chat`, `/api/tags`, and `/api/show`.
- OpenAI-compatible `/chat/completions` APIs.
- Anthropic Messages API.
- Stdio MCP servers.
- Telegram Bot API.
- Local SQLite storage.
- Windows UI Automation and Tesseract OCR for desktop observation.

## 7. Configuration and secrets

Primary configuration is `agentic.yaml`, generated by `agentic init`. Provider API keys are referenced by environment-variable names (`api_key_env`) and are not stored in YAML. The gateway token comes from `AGENTIC_TOKEN` by default. Telegram uses `TELEGRAM_BOT_TOKEN` by default. The legacy backend uses `agentic-app/backend/.env.example` for Ollama, Groq, voice, CORS, and concurrency settings.

No secrets were found in the tracked source at the audited HEAD. `agentic.yaml`, `.env`, `.agentic`, browser profiles, and virtual environments are excluded by `.gitignore`.

However, the audit of the upstream commit history found real-looking credentials committed in earlier revisions: a Hugging Face user access token and a Groq API key in a tracked `.env`, and the same Hugging Face token in `PERSONAPLEX_SETUP_COMPLETE.md` (both later deleted upstream, but still present in history). GitHub push protection correctly rejected publishing that history. The derivative repository's history was therefore sanitized with `git filter-branch` to remove `.env` and `PERSONAPLEX_SETUP_COMPLETE.md` from every commit; all other files, commit messages, authors, and dates are unchanged. The exposed upstream tokens should be treated as compromised and rotated by their owner.

## 8. Tests and CI

The repository has a meaningful deterministic test suite. Local validation after the implemented fixes produced:

- `python -m pytest`: 131 passed, 1 skipped, 1 third-party deprecation warning.
- `python -m ruff check .`: passed.
- `python -m compileall -q agentic core execution llm perception planning safety ui agentic-app/backend`: passed.
- `agentic --version` and `agentic heads`: passed.
- Frontend `npm run lint`: passed.
- Frontend `npm run build`: passed.
- Frontend `npm audit`: 0 vulnerabilities after dependency refresh.

The Playwright browser test was skipped locally because the optional Playwright extra was not installed. Live Ollama/model execution, Telegram delivery, Windows desktop automation, and real browser automation were not exercised end-to-end in this environment.

## 9. Findings addressed by Cyrus

1. **Development dependency mismatch.** The documented `pip install -e ".[dev]" loguru` setup did not include `python-dotenv`, so the backend API tests failed. The dev extra now includes both `python-dotenv` and `loguru`, the README uses the simpler dev command, and CI no longer installs `loguru` separately.
2. **Tool-argument validation gap.** The schema validator rejected unknown top-level fields and basic type errors, but it did not reject non-finite numbers or enforce nested/array/string constraints. Validation now covers finite numbers, `minLength`, `pattern`, `minItems`, `maxItems`, `items`, nested `required`, nested `properties`, and nested `additionalProperties`.
3. **Operational diagnostics.** `agentic doctor` now distinguishes Ollama connection errors, HTTP errors, and invalid JSON responses.
4. **Legacy backend configuration.** Invalid `MAX_CONCURRENT_GENERATIONS` values now log a warning and fall back to 1 instead of crashing at import time.
5. **Gateway lifecycle.** Shutdown now awaits cancelled background and run tasks so resources finish their cancellation path before browser/MCP cleanup.
6. **Frontend security hygiene.** The lockfile was refreshed with `npm audit fix`; the frontend audit is clean. `vite.config.ts` now uses `import.meta.dirname`, removing the future native-config-loader warning.
7. **Packaging metadata.** The project now uses the SPDX `MIT` license expression and setuptools 77+, eliminating deprecated license-table build warnings.
8. **Exposed secrets in upstream history.** Earlier upstream commits contained a tracked `.env` with a Hugging Face token and a Groq API key, plus a setup note repeating the Hugging Face token. Those two files were removed from every commit in the derivative's published history (see section 7).

## 10. Remaining limitations

- Model quality remains the main correctness limit; the critic can miss errors, especially with small local models.
- Shell execution is guarded but not sandboxed. Approved commands can still reach anything the user account can reach.
- Prompt injection is mitigated by instructions and approvals, not eliminated.
- Desktop automation is most capable on Windows because UI Automation is Windows-specific.
- MCP support is stdio-only.
- `web_search` depends on DuckDuckGo HTML markup and can break or be rate-limited.
- The browser/desktop paths need real GUI and optional dependencies for full verification.
- FastAPI's test client emitted a Starlette deprecation warning under the installed versions.

## 11. Attribution and license assessment

The MIT license permits modification, redistribution, and publication provided the copyright and permission notice remain included. `LICENSE` is unchanged. Original authorship remains attributed to Divyanshu Mishra in `pyproject.toml`; Cyrus is identified only as maintainer for the derivative work.
