---
name: google-adk-agent-engineering
description: Build, deploy, scale, operate and evaluate production AI agents with Google ADK (Agent Development Kit) on Vertex AI Agent Engine. Use when designing an ADK agent tree, writing callbacks, tools or MCP integrations, managing session state, deploying to Agent Engine, adding LLM failover, connecting services (Gemini, MCP servers, BigQuery, Firestore, Valkey/Redis, Cloud Run APIs, Secret Manager, GCS, Cloud Trace), writing agent prompts, testing, or building an evaluation framework for a tool-using agent.
---

# Google ADK agent engineering

A field guide for building production agents with Google ADK on Vertex AI Agent Engine. It is distilled from a mature multi-agent system that turns natural-language questions into validated data queries, runs them, and returns tables, summaries and a provenance trail. Every pattern below is generic: replace the example names (`my_agent`, `submit_result`, `example-project`) with your own.

ADK moves fast. Patterns here were verified on ADK 2.x with `google-cloud-aiplatform` 1.16x and `google-genai` 2.x. Re-check any behaviour marked **Verify** against the version you pin.

---

## Contents

1. Core principles
2. Project setup and tooling
3. Choosing agent types
4. Composing the agent tree
5. Callbacks
6. Session state
7. Tools
8. MCP integration
9. Prompts and instructions
10. Structured output
11. LLM resilience
12. The custom app on Agent Engine
13. Streaming protocol and response contract
14. Deployment
15. Configuration
16. Connected services
17. Security
18. Observability
19. Performance and scaling
20. Deterministic replay and cancellation
21. Testing
22. Evaluation
23. Gotchas
24. Checklists

---

## 1. Core principles

| Principle | What it means in practice |
|---|---|
| **LLM only where judgement is needed** | Routing, retrieval prefetch, execution, formatting and replay are plain code (`BaseAgent`). The LLM builds the query, chats and summarises. |
| **Validate, then let the model retry** | Never trust a model-built artifact. Validate it in a callback and feed precise errors back in a bounded loop. |
| **Tools return errors, never raise** | A returned `{"status": "error", "message": ...}` lets the model recover. A raised exception ends the run. |
| **State is the contract** | Agents communicate through named state keys with one documented writer each. |
| **Contracts are additive** | Never rename or remove response fields or event types. Add new ones beside the old. |
| **Least privilege per agent** | Each agent gets only the tools it needs (tool allowlists per agent). |
| **Degrade, don't fail** | Optional dependencies (persistence, enrichment, cancellation store) fail soft with a flag in the response. |
| **Measure everything** | Every response carries timing, model routing and status. Every run is traced. Every change is evaluated. |

---

## 2. Project setup and tooling

### Recommended stack

| Concern | Choice |
|---|---|
| Package manager | `uv` only. Pin `required-version`; no pip, poetry or hand-written `requirements.txt` |
| ADK install | `google-adk[gcp,mcp,otel-gcp]` pinned to an exact version |
| Platform SDK | `google-cloud-aiplatform` (Agent Engine), `google-genai` (Gemini client) |
| Resilience | `tenacity` (retries), `pybreaker` (circuit breaker) |
| Validation | `pydantic` v2, `pydantic-settings` (declare it directly; do not rely on transitive installs) |
| SQL safety | `sqlglot` read-only guard if the agent ever emits SQL |
| Quality | `ruff` (line length 100), a type checker, `codespell`, pytest + pytest-asyncio + pytest-timeout + pytest-mock |

### Layout

```text
my-agent/
  my_agent/
    custom_app.py           # AdkApp subclass: the deployed entry point
    app_utils/              # request handling, event translation, persistence
    agents/
      root.py               # root agent (code-only dispatcher)
      <agent>/agent.py      # one folder per agent
      <agent>/callbacks.py
      <agent>/tools.py
      <agent>/prompts/<agent>_prompt.md
    shared/
      models/               # LLM router (failover)
      mcp/                  # MCP toolset manager
      tools/                # shared tools, instruction loader
      validation/
      auth/
      observability/
      messages.py           # every user-facing string
    testing/                # mirrors the source layout
  config/
    settings.py             # pydantic-settings + YAML source
    profiles/default/*.yaml
  deploy.py
  pyproject.toml
  .python-version
  AGENTS.md
  .docs/
```

### pytest.ini essentials

```ini
[pytest]
asyncio_mode = auto
asyncio_default_fixture_loop_scope = function
timeout = 30
addopts = --strict-markers -ra --tb=short
markers =
    unit: fast, offline
    integration: calls real services
    e2e: full agent against live services
    slow: long-running
```

Offline suite: `uv run pytest -m "not integration" --ignore=my_agent/testing/e2e`.

### Python version guard

The deploy script should check that the local interpreter's major.minor matches `.python-version` **and** is in the Agent Engine SDK's supported list. A mismatch fails at cloudpickle time with an obscure error.

---

## 3. Choosing agent types

| Agent type | Use for | Avoid for |
|---|---|---|
| `LlmAgent` | Reasoning, tool selection, building artifacts, chat, summaries | Anything deterministic |
| `BaseAgent` (custom, `_run_async_impl`) | Execution, retrieval prefetch, formatting, replay, any code step | Decisions that need language understanding |
| `SequentialAgent` | Fixed pipelines; code-only routing via skip callbacks | Dynamic branching the model must decide |
| `LoopAgent` | Build-validate-retry cycles with a hard `max_iterations` | Unbounded autonomy |
| `ParallelAgent` | Independent enrichment steps that write disjoint state keys | Steps that read each other's output |
| Autonomous `LlmAgent` with sub-agents | Open-ended multi-step analysis | Simple, repeatable flows (cost, variance) |

**Rule of thumb:** if you can write the step as a function with a unit test, it is a `BaseAgent`, not an LLM call.

### Minimal custom BaseAgent

```python
from google.adk.agents import BaseAgent
from google.adk.events import Event, EventActions
from google.genai import types


class ExecutionAgent(BaseAgent):
    async def _run_async_impl(self, ctx):
        query = ctx.session.state.get("built_query") or {}
        try:
            result = await run_query(query)          # your code, no LLM
            delta = {"table_data": result, "pipeline_error": ""}
        except Exception as exc:                     # noqa: BLE001
            delta = {"table_data": {}, "pipeline_error": str(exc)[:500]}
        yield Event(
            invocation_id=ctx.invocation_id,
            author=self.name,
            branch=ctx.branch,
            content=types.Content(role="model", parts=[types.Part.from_text(text="Executed.")]),
            actions=EventActions(state_delta=delta),
        )
```

The `state_delta` is what persists and what downstream parsers see. Mutating `ctx.session.state` directly is visible in-process only.

---

## 4. Composing the agent tree

### Reference architecture

```text
root (SequentialAgent, code only)
  before: inject_task_from_request      after: clear_task_after_run
  |
  +-- replay_workflow (SequentialAgent)       before: run_only_if_task
  |     +-- execution (BaseAgent)
  |     +-- provenance (BaseAgent)
  |
  +-- orchestrator (LlmAgent)                 before: [skip_if_task, init_state]
        output_key="final_response"
        +-- information_agent (LlmAgent, disallow_transfer_to_parent=True)
        +-- data_pipeline (SequentialAgent)   <- or an autonomous agent, chosen at build time
              +-- retrieval_prefetch (BaseAgent, no LLM)
              +-- builder_loop (LoopAgent, max_iterations=5)
              |     +-- builder (LlmAgent)    after: validate_and_maybe_escalate
              +-- execution_pipeline (SequentialAgent)  before: skip_if_build_failed
                    +-- execution (BaseAgent)
                    +-- enrichment (ParallelAgent)      before: skip_if_execution_failed
                          +-- provenance (BaseAgent)    after: [ensure_defaults, add_footer]
                          +-- summary_header (LlmAgent, output_schema=...)
```

### Pattern: code-only routing with skip callbacks

Do not spend an LLM call deciding "replay or chat". Each branch of a `SequentialAgent` decides in its `before_agent_callback` whether to run.

```python
from google.genai import types

def _skip(msg: str = "") -> types.Content:
    return types.Content(role="model", parts=[types.Part.from_text(text=msg)])

def run_only_if_task(callback_context):
    return None if callback_context.state.get("pending_task") else _skip()

def skip_if_task(callback_context):
    return _skip() if callback_context.state.get("pending_task") else None
```

Returning `types.Content` skips the agent. Returning `None` runs it.

### Pattern: build-time branch selection

Pick mutually exclusive sub-agents once, when the tree is built, from configuration. One deployment never carries both branches, and prompt placeholders such as `{data_agent_name}` follow the same switch so `transfer_to_agent` targets stay valid.

```python
def build_orchestrator(settings) -> LlmAgent:
    data_agent = (build_autonomous_agent() if settings.mode == "multi_source"
                  else build_pipeline_agent())
    return LlmAgent(name="orchestrator", model=router_model(),
                    instruction=make_instruction_provider("orchestrator_prompt.md",
                                                          extras_fn=lambda ctx: {"data_agent_name": data_agent.name}),
                    sub_agents=[build_information_agent(), data_agent],
                    output_key="final_response")
```

### Pattern: retrieval prefetch

Run vector search before the LLM loop in a no-LLM agent and inline the results into the builder prompt via `extras_fn`. That saves at least one LLM turn per request. Always write the state key (`{}` when skipped) so the previous turn's results never leak in.

### Pattern: build-validate loop

```python
async def validate_and_maybe_escalate(callback_context):
    state = callback_context.state
    if state.get("clarification_question"):
        callback_context.actions.escalate = True        # terminal: stop the loop
        return None
    result = await validate(state.get("built_query"))
    if result.ok:
        state["generated_sql"] = result.sql
        callback_context.actions.escalate = True        # success: exit loop
        return None
    return types.Content(role="model", parts=[types.Part.from_text(
        text=f"[FAILED] {result.message}\nFix: {result.hint}")])   # next iteration self-corrects
```

Put cheap structural validation in the tool, and expensive semantic validation (schema membership, SQL generation, dry run) in the loop's `after_agent_callback`. On a schema mismatch allow exactly **one** metadata refresh, never nested retries.

### Pattern: terminal tools

Tools that end a turn (`submit_result`, `ask_clarification`, `answer_from_catalog`) set:

```python
tool_context.actions.escalate = True
tool_context.actions.skip_summarization = True
```

Tell the model there are exactly N terminal tools and it must call exactly one, exactly once.

### Pattern: transfers

- Parent to child via ADK's auto `transfer_to_agent`.
- Leaf agents set `disallow_transfer_to_parent=True` and `disallow_transfer_to_peers=True` so they cannot bounce control around.
- An autonomous agent "finalises" by transferring to its own enrichment sub-agent, whose `description` is written like tool guidance: "Call this when analysis is complete. Preconditions: ...".

### Pattern: ParallelAgent

Branches must write **disjoint** state keys (no write races). Merge defaults in the parallel agent's `after_agent_callback`.

### Pattern: step budgets for autonomous agents

```python
BUDGETS = {"light": {"budget": 20, "nudge_at": 18, "hard_cap": 25},
           "deep":  {"budget": 40, "nudge_at": 35, "hard_cap": 50}}
TERMINAL = {"transfer_to_agent", "ask_clarification", "submit_result"}
```

- `after_model_callback`: count one step per LLM response that contains at least one non-terminal function call (a parallel batch costs one step).
- `after_tool_callback`: attach `budget_warning` to the tool result at `nudge_at`.
- `before_tool_callback`: past `hard_cap`, return `{"status": "budget_exhausted", "message": "Finalise now."}` instead of running the tool.
- Terminal tools are always exempt.
- Also set a global ceiling: `RunConfig(max_llm_calls=50)`.

---

## 5. Callbacks

### Signatures

```python
from typing import Any, Optional
from google.adk.agents.callback_context import CallbackContext
from google.adk.models import LlmRequest, LlmResponse
from google.adk.tools import BaseTool, ToolContext
from google.genai import types

def before_agent(callback_context: CallbackContext) -> Optional[types.Content]: ...
def after_agent(callback_context: CallbackContext) -> Optional[types.Content]: ...
async def before_model(callback_context, llm_request: LlmRequest) -> Optional[LlmResponse]: ...
async def after_model(callback_context, llm_response: LlmResponse) -> Optional[LlmResponse]: ...
async def on_model_error(callback_context, llm_request: LlmRequest, error: Exception) -> Optional[LlmResponse]: ...
async def before_tool(tool: BaseTool, args: dict[str, Any], tool_context: ToolContext) -> Optional[dict]: ...
def after_tool(tool: BaseTool, args: dict[str, Any], tool_context: ToolContext, tool_response: Any, **kw) -> Optional[dict]: ...
def on_tool_error(tool: BaseTool, args: dict[str, Any], tool_context: ToolContext, error: Exception) -> Optional[dict]: ...
```

Sync or async both work. A list of callbacks runs in order. Returning a non-`None` value short-circuits (replaces) the step.

Plugins (`BasePlugin`, registered on the app) use keyword-only variants and apply to every agent: `before_agent_callback(self, *, agent, callback_context)`, `before_model_callback(self, *, callback_context, llm_request)`, `before_tool_callback(self, *, tool, tool_args, tool_context)`, `after_tool_callback(self, *, tool, tool_args, tool_context, result)` and so on.

### What each hook is for

| Hook | Use it for |
|---|---|
| `before_agent` | Init per-turn state (`setdefault` contract keys, reset bookkeeping); skip logic; warm caches with `asyncio.gather`; skip an LLM entirely when a rule decides the answer |
| `after_agent` | Validate and escalate loops; split structured output into keys; ensure defaults and coerce types; append deterministic footers; emit an invocation-summary span; clear one-shot keys |
| `before_model` | Inject request config; cancellation checks |
| `after_model` | Step counting; routing metadata |
| `on_model_error` | For **non-critical** LLMs only: record `state[f"_{agent}_error"]` and return an empty `LlmResponse` so the turn continues |
| `before_tool` | Start timers; clamp arguments (`args["limit"] = min(args.get("limit") or MAX, MAX)`, mutate in place); enforce budgets |
| `after_tool` | Record durations; normalise MCP `isError` results into `{"error": "Tool x failed: <500 chars>"}`; trim oversized results in place and return `None` so later callbacks still run |
| `on_tool_error` | Return `{"error": str(error)}` so the model retries instead of crashing |

---

## 6. Session state

### Conventions

| Kind | Naming | Example |
|---|---|---|
| Public contract keys (parsed into the response) | `snake_case` | `intent`, `built_query`, `generated_sql`, `table_data`, `final_response`, `follow_up_questions`, `clarification_question`, `pipeline_error` |
| Internal bookkeeping | leading underscore | `_tool_durations`, `_tool_timeline`, `_step_count` |
| Soft errors | `_<agent>_error` | `_summary_header_error` |

Keep one table in the docs listing every key, its single writer, and its meaning.

### Error-flow contract

- `pipeline_error` is `""` when OK; non-empty makes downstream agents skip.
- `table_data` is `{}` on error.
- `clarification_question` (or another terminal key) short-circuits execution.

### Moving data between agents

| Mechanism | When |
|---|---|
| `output_key` on `LlmAgent` | The agent's final text (or schema dict) goes to one key |
| `tool_context.state[...]` | A tool records its result |
| `EventActions(state_delta=...)` from a `BaseAgent` | Code steps |
| `extras_fn(ctx: ReadonlyContext)` in the instruction provider | Inline state into a downstream prompt so no tool call is needed |

### Writing state from outside a run

Append a system event to the session (for example to inject a user token or a replay task before the run):

```python
import time
from google.adk.events import Event, EventActions

event = Event(invocation_id="state_injection", author="system",
              actions=EventActions(state_delta={"user_token": token}),
              timestamp=time.time())
await session_service.append_event(session=session, event=event)
```

From sync code, run it with `asyncio.run`, or on a one-worker thread pool when a loop is already running.

### Turn hygiene (the most common state bug)

State is **session-scoped**: values survive across turns. Therefore:

1. Reset every turn-scoped key at turn start (`init_state`), or make its writer always write it.
2. Write per-turn ids every turn, `None` when unknown.
3. Build the response from **this run's** `state_delta`s only, never from the whole session state.
4. `temp:` keys appended outside a run are trimmed before persisting (**Verify** on your ADK version). Use plain keys for pre-run injection and clear them in an `after_agent_callback`.

Treat the session store as sensitive if it holds user tokens.

---

## 7. Tools

### FunctionTool pattern

```python
import json
from google.adk.tools import FunctionTool, ToolContext

async def submit_result(payload: str, example_id: str, scenario: str,
                        tool_context: ToolContext, explanation: str = "") -> dict:
    """Submit the final query for validation. Call exactly once.

    Args:
        payload: JSON string with keys model, source, fields, filters, sorts, limit.
            Example: {"source": "orders", "fields": ["orders.id"], "filters": {"orders.status": "open"}}
        example_id: ID of the curated example used, or "" if none.
        scenario: "A" reuse example, "B" adapt example, "C" build from schema.
        explanation: One sentence on why.
    """
    try:
        data = QueryInput.model_validate(json.loads(payload))
    except Exception as exc:                                     # noqa: BLE001
        return {"status": "error",
                "message": f"payload must be valid JSON with keys model, source, fields, filters: {exc}"}
    tool_context.state["built_query"] = data.model_dump()
    tool_context.state["clarification_question"] = ""            # clear competing terminal keys
    tool_context.actions.skip_summarization = True
    return {"status": "success", "message": "Submitted for validation."}

submit_tool = FunctionTool(submit_result)
```

Rules:

- The docstring **is** the tool description. Treat it as prompt text and include a full example payload.
- Return a dict with `status` and `message`. Catch everything; never raise.
- Pass complex nested structures as a **JSON string** when keys contain dots or other characters that function-declaration schemas mangle.
- Values the model must not control (tenant, allowed models, scopes) come from settings, never from arguments. Reject anything outside an allowlist.
- Enable JSON-schema function declarations where your ADK version needs it (`ADK_ENABLE_JSON_SCHEMA_FOR_FUNC_DECL=true`), in code and in the deployed env.

### "Guide files as tools"

Keep rare rules out of the main prompt. A tool such as `get_follow_up_rules()` returns a loaded Markdown guide plus the relevant prior state only when the model needs it.

---

## 8. MCP integration

### Remote server (streamable HTTP)

```python
from google.adk.tools.mcp_tool import McpToolset
from google.adk.tools.mcp_tool.mcp_session_manager import StreamableHTTPConnectionParams

toolset = McpToolset(
    connection_params=StreamableHTTPConnectionParams(
        url=MCP_URL, timeout=30, sse_read_timeout=600, terminate_on_close=True,
        httpx_client_factory=pooled_httpx_factory,      # HTTP/2, max_connections=20, keepalive, custom SSL ctx
    ),
    tool_filter=["list_sources", "describe_source", "run_query"],   # allowlist
    header_provider=CachedHeaderProvider(MCP_URL, ttl=30),          # Bearer ID token + X-Correlation-ID
)
```

### Local server (stdio) for development

```python
from google.adk.tools.mcp_tool.mcp_session_manager import StdioConnectionParams
from mcp import StdioServerParameters

StdioConnectionParams(server_params=StdioServerParameters(command="my-mcp-server", args=["--stdio"], env=creds_env), timeout=30)
```

### Production patterns

| Pattern | Detail |
|---|---|
| **One toolset per (agent, allowlist) per process** | Cache under a `threading.Lock` keyed by `(agent_name, tuple(sorted(set(tools))))`. Router agent: discovery only. Builder: schema reads. Executor: run tools only. |
| **Cache the tool list for the process lifetime** | Concurrent first callers across event loops share one `concurrent.futures.Future` (`asyncio.shield(asyncio.wrap_future(f))`). Never cache a failed load. Expose `invalidate_cache()`. |
| **Refresh auth headers independently** of the toolset (header provider with a short TTL). |
| **Header-provider gotcha** | ADK may skip `header_provider` when `readonly_context is None` (initial tool listing). Pass a truthy sentinel context. **Verify.** |
| **Normalise errors** | MCP results with `isError: true` are rewritten in `after_tool` into a short clean error. |
| **Calling MCP tools from code (no LLM)** | `tool = next(t for t in await toolset.get_tools() if t.name == "run_query")`, then `await tool.run_async(args=..., tool_context=stub_ctx)`. Use a small stub class, not `MagicMock`, in production code. Strip any envelope keys first. |
| **Internal CA** | Build a per-client SSL context (certifi + internal CA from Secret Manager). Never set `SSL_CERT_FILE` globally; it breaks calls to Google APIs. |

---

## 9. Prompts and instructions

### Where and how

- One Markdown prompt per agent, next to its code: `agents/<agent>/prompts/<agent>_prompt.md`.
- Load with an instruction provider that returns `Callable[[ReadonlyContext], str]`:

```python
import re
from functools import lru_cache

PLACEHOLDER = re.compile(r"\{([a-z][a-z0-9_]*)\}")   # leaves JSON like {"k": "v"} alone

def make_instruction_provider(path, extras_fn=None):
    def provider(ctx):
        try:
            text = _substitute_static(_read_file(path))          # lru_cached
        except OSError:
            return "Instruction could not be loaded."
        values = {"today_date": today_in_business_tz(), **(extras_fn(ctx) if extras_fn else {})}
        return PLACEHOLDER.sub(lambda m: str(values.get(m[1], m[0])), text)
    return provider
```

- A callable instruction **bypasses** ADK's built-in `{state_key}` templating; you own all substitution. Warn on unresolved placeholders.
- Static config values (company name, capabilities text, greeting) come from YAML through placeholders. No tenant content is hard-coded in prompts.

### Layout, top to bottom

1. **Identity and role**: one line.
2. **Core parameters**: fixed config via placeholders.
3. **Workflow**: numbered steps in execution order, with a tool-call-order table (`# | Tool | When | Next`).
4. **Rules**: separate from the workflow; global first, then scoped.
5. **Dynamic context last**: closest to generation (retrieved examples, prior query, today's date).

### Principles

- Define each rule once and scope it.
- Use one scenario format everywhere: **Trigger / Principle / Procedure / Rules**.
- Prefer terminal tools to parsing model text. No regex extraction from prose.
- Call discovery tools lazily, only when a step needs them.
- Structure clarification: when to ask, when not to, and the exact format.
- Use generic examples (`view.field_a`) so the model follows rules instead of copying examples.
- Plain ASCII, sentence-case headings, tables for reference data, no capitals or emoji for urgency.
- If you find yourself repeating a rule, nesting four levels deep, or writing "CRITICAL", restructure the prompt instead of adding emphasis.
- Default to "keep": when the user refines a previous result, change only what a quoted user phrase justifies.

### Changing prompts safely

- A one-word change can change behaviour. Keep edits minimal.
- Run the evaluation set before and after (section 22).
- Change a tool's name, arguments or docstring together with the prompt that references it.

---

## 10. Structured output

```python
from pydantic import BaseModel, Field

class Header(BaseModel):
    summary: str
    follow_up_questions: list[str] = Field(min_length=3, max_length=3)

summary_header = LlmAgent(
    name="summary_header", model=router_model(),
    instruction=make_instruction_provider("summary_header_prompt.md", extras_fn=inline_results),
    output_schema=Header, output_key="summary_header_raw",
    include_contents="none",          # everything needed is inlined by extras_fn
    after_agent_callback=split_header_output,
    on_model_error_callback=soft_fail,
)
```

- Use `output_schema` only on agents without tools.
- Re-validate in `after_agent_callback` with `model_validate`, split into plain state keys, and fall back to safe defaults on `ValidationError`.
- `include_contents="none"` cuts tokens and stops conversation history from distracting a single-purpose agent.

---

## 11. LLM resilience

Wrap every `LlmAgent`'s model in one shared failover router.

### Three layers

| Layer | Mechanism | Suggested settings |
|---|---|---|
| 1. In-place retry | `types.HttpRetryOptions` on the genai client | `attempts=3`, `initial_delay=1`, `exp_base=2`, `jitter=1.0`, codes `500, 503, 504`; request timeout 120 s |
| 2. Circuit breaker | `pybreaker` per `model@region` (only with 2+ candidates) | `fail_max=3`, `reset_timeout=60`, `success_threshold=2`, exclude `ValueError, TypeError, PermissionError` |
| 3. Failover | Ordered candidate list `model:thinking:region` | Fail over on `429, 500, 502, 503, 504` and network errors; raise immediately on `400, 401, 403` |

### Implementation sketch

```python
from functools import cached_property
from google.adk.models import Gemini
from google.genai import Client, types

class RegionalGemini(Gemini):
    project: str
    location: str

    @cached_property
    def api_client(self) -> Client:
        return Client(vertexai=True, project=self.project, location=self.location,
                      http_options=types.HttpOptions(
                          timeout=120_000,
                          retry_options=types.HttpRetryOptions(attempts=3, initial_delay=1, exp_base=2,
                                                               jitter=1.0, http_status_codes=[500, 503, 504])))
```

A `FallbackLlm(BaseLlm)` iterates candidates, skipping open breakers. Per candidate it:

- deep-copies `llm_request.config` but **shallow**-copies the request (its `tools_dict` holds MCP connections with locks);
- injects `thinking_config`, `safety_settings` and `seed=42`;
- stamps `custom_metadata = {"llm_routing_model", "llm_routing_region", "llm_routing_retries"}` on the response;
- raises a typed `LlmExhaustedError(last_exc, tried, retries)` when all candidates fail, which the app maps to a friendly message from `messages.py`.

### Rules learned the hard way

- **Do not retry 429 in place.** Quota is per model and region; the next candidate is fresh capacity.
- **Never fail over mid-stream.** Once any chunk is yielded, re-raise.
- **The first fallback must be a different region** from the primary. Log a warning otherwise.
- pybreaker only moves to half-open inside `call()`. If you read breaker state directly, replicate the reset-timeout check yourself.
- `thinking_level` and `thinking_budget` are mutually exclusive and model-generation dependent. Validate at startup. YAML parses `1024` as an int; coerce to string.
- Worst case per candidate is roughly 3 x timeout plus backoff (about 6 minutes at 120 s). Size client timeouts accordingly.
- Report `degraded: true` in the response when the answering call failed over or used a non-primary model.

---

## 12. The custom app on Agent Engine

Subclass `AdkApp` to own sessions, persistence, auth, cancellation, event translation and the response shape.

```python
from vertexai.agent_engines import AdkApp
from tenacity import retry, stop_after_attempt, wait_exponential, retry_if_exception_type

class CustomApp(AdkApp):
    def set_up(self):
        super().set_up()
        install_correlation_span_processor()             # after AdkApp sets up tracing
        self._session_service = self._tmpl_attrs.get("session_service")

    @retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=2, min=2, max=30),
           retry=retry_if_exception_type((ServiceUnavailable, DeadlineExceeded,
                                          ResourceExhausted, TimeoutError, ConnectionError)))
    def create_session_with_retry(self, user_id, state):
        return super().create_session(user_id=user_id, state=state)

    def stream_query(self, *, message, user_id, session_id=None, turn_no=None,
                     user_token=None, run_config=None, **kw):
        ...  # see flow below

    def query(self, **kw):                 # same path, no intermediate events
        ...

    def stop_query_execution(self, session_id): ...
    def evaluation_run(self, message, user_id, session_id=None, user_token=None, run_config=None):
        ...  # raw ADK events for the eval harness

    def register_operations(self):
        return {"": ["query", "stop_query_execution", "create_session", "get_session"],
                "stream": ["stream_query", "evaluation_run"]}

custom_app = CustomApp(agent=root_agent, plugins=[StopExecutionPlugin()])
```

### `stream_query` flow

1. Build `session_info`, `metadata` and `metrics` dicts.
2. Turn 1 (or no turn number): create the session with retry and start a conversation record. Turn 2+: require `session_id`.
3. Yield a handshake event with the session ids.
4. Initialise the cancellation flag, then check the user token if RBAC is on.
5. Persist the user message and **reserve** the answer message id (so the client knows it during the run).
6. Inject turn ids, the token and any replay task into state via system events.
7. Iterate `super().stream_query(message=..., user_id=..., session_id=..., run_config=resolve_run_config(run_config))`, collecting raw events and yielding translated ones.
8. Parse this run's `state_delta`s into the response; apply stop and empty-text checks; record LLM routing in metrics.
9. Persist the answer, register artifacts, and yield exactly **one** terminal event (`is_final: true`).
10. `finally:` clear the cancellation flag.

Every failure path still yields a terminal event with `intent: "error"`.

`resolve_run_config` uses `setdefault`, so a caller's `run_config` wins over defaults such as `max_llm_calls`.

### The evaluation endpoint

`evaluation_run` streams **raw** ADK events with no translation, no persistence and no conversation record. Production translation layers hide trajectory data the evaluator needs.

### Register what you expose

Any custom method must appear in the `register_operations` the **deploy script** passes. Methods missing from that list are not callable remotely, even if defined on the class.

---

## 13. Streaming protocol and response contract

### Wire format

NDJSON: one compact JSON object per line. Document clearly that clients must split on single newlines (it is not SSE).

### Event types (example)

| Type | Purpose |
|---|---|
| `app_session_info` | Handshake: session id, conversation id, message ids |
| `app_progress` | `{stage, status: started/completed/failed, title, detail}` |
| `app_thinking` | `{agent, title, text}` from model thought parts |
| `app_query` | The built query, once validated |
| `app_data` | Early preview of the first N rows before enrichment finishes |
| `app_artifact` | File or export links |
| `app_stop` | Cancellation acknowledged |
| `app_final_response` | Exactly once, last, `is_final: true` |

### Event translator

A stateful translator, one instance per turn:

- maps ADK events (author changes, `function_call`, `function_response`, text and thought parts, `state_delta`) to typed events;
- reads per-tool label config `TOOL_CONFIG[name] = {stage, started, completed, show_output}` and per-agent labels (`None` hides an agent);
- splits thoughts: a `**Bold title**` opening becomes the title, else a first line of 80 characters or fewer, else "Thinking";
- truncates (`detail` 4000 characters, thinking 2000) and de-duplicates;
- latches on cancellation and drops everything after it;
- in `finish()`, emits `failed` for any step that started but never completed;
- stamps every event with the answering model from routing metadata.

### Response shape

```json
{
  "type": "app_final_response",
  "is_final": true,
  "agent_response": {
    "intent": "data | chat | clarification | error | stopped",
    "text": "...",
    "data": {"built_query": {}, "table_data": {}, "provenance": {}, "follow_up_questions": []},
    "artifacts": {}
  },
  "session_info": {},
  "metadata": {"degraded_mode": false},
  "metrics": {"performance": {"total_time_sec": 0.0}, "status": {"llm_status": {"degraded": false}, "errors": [], "warnings": []}}
}
```

- Text precedence: `final_response`, then summary header, then last model text. Empty text becomes an error ("model unavailable").
- Stopped runs set `intent: "stopped"` and a top-level `stopped: true`.
- Degraded mode: if persistence fails, still answer, with `degraded_mode: true` and ids `null`. Diagnostics go in `metrics.status`, never in user text.
- **Additive only.** When you change a shape (for example single source to multi-source), keep the legacy root fields and add the new envelope beside them.

### Provenance trail

Return, with every data answer: the executed query, the generated SQL, applied filters (including global ones), column descriptions, row count, execution time, and an optional confidence score. Users trust answers they can audit.

---

## 14. Deployment

### Deploy script flow

1. `load_dotenv()` (local only; `.env` is never shipped).
2. Validate the environment with typed specs: `EnvVarSpec(required, default, validator, sensitive)` with URL, email, `gs://`, bool and int validators and a `min_instances <= max_instances` check. Mask sensitive values when logging.
3. Choose mode: `--create`, `--update --resource_id`, `--force_create`, or auto (update when a resource id is set).
4. `vertexai.init(project=..., location=..., staging_bucket=...)`.
5. Create or update the engine.
6. Upsert an agent-registry record (non-fatal).

```python
from vertexai import agent_engines

agent_engines.create(
    agent_engine=agent_engines.ModuleAgent(
        module_name="my_agent.custom_app", agent_name="custom_app",
        register_operations=REGISTER_OPS),
    requirements=requirements_from_lockfile(),   # uv export --frozen --no-dev --format requirements.txt --no-hashes
    extra_packages=["./my_agent", "./config"],
    display_name=f"{profile}_my-agent_{timestamp}",
    description="...",
    service_account=SERVICE_ACCOUNT,
    env_vars=get_agent_env_vars(config),         # explicit allowlist
    psc_interface_config=psc_config,             # if you need private networking
    min_instances=1, max_instances=10,
)
# agent_engines.update(resource_name=..., <same args>)
```

### Environment-variable scopes

| Scope | Meaning |
|---|---|
| Engine | Forwarded to the engine by `get_agent_env_vars` |
| Deploy | Used only by the deploy script |
| Code | Read at runtime but **not** forwarded, so the code default applies when deployed |
| Platform | Set by Agent Engine (for example `GOOGLE_CLOUD_AGENT_ENGINE_ID`) |

- A new runtime variable reaches the engine only if `get_agent_env_vars` forwards it. Add a unit test that asserts forwarding.
- Forward optional variables only when set, so YAML or code defaults stay in charge.
- Telemetry: `GOOGLE_CLOUD_AGENT_ENGINE_ENABLE_TELEMETRY=true`, `OTEL_SERVICE_NAME=...`, and `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=EVENT_ONLY` in production (`true` writes prompts and user data into traces; development only).

### Private networking (PSC interface)

If the agent must reach private services, configure a network attachment plus DNS peering for your internal domain **and** for regional Google API endpoints (`rep.googleapis.com.`). When DNS peering is wrong, session creation is the first thing to fail; always test turn 1 and turn 2 after network changes.

### Post-deploy smoke checklist

- Turn 1 and turn 2 on the same session
- A data answer end to end
- Streaming event order and exactly one terminal event
- Cancellation
- RBAC reject (no token) and accept
- Traces visible in Cloud Trace

### Environments

Separate GCP projects for dev, QA and prod. Engine resource ids change on every `--create`, so publish them in a registry (Firestore or config) rather than hard-coding them in clients.

---

## 15. Configuration

- `pydantic-settings` with a custom YAML settings source.
- One profile (tenant or business area) per deployment, selected by a **required** env var. Unset is a hard error.
- Profile YAML merges over `default` **per top-level section**: a section you define replaces the default section entirely (no deep merge). Document this.
- Typical sections: `profile {name, display_name, department}`, `data {models, sources}`, `llm {model, thinking, max_llm_calls}`.
- Decide precedence explicitly (for example YAML over env) and document it.
- Unknown keys are silently ignored by default; enable `extra="forbid"` or validate at startup. Placeholder values pass schema validation but fail at call time, so add a startup check.
- Every user-facing string lives in one `messages.py`.

---

## 16. Connected services

| Service | Purpose | Auth | Failure handling |
|---|---|---|---|
| **Gemini on Vertex AI** | Every LLM agent | ADC or the engine service account via `Client(vertexai=True)` | Failover router (section 11) |
| **MCP server** (semantic layer, data catalog, internal tools) | Schema discovery, query generation, execution, value lookup | Google ID token in a cached header provider (30 s TTL) | `isError` normalised; tool errors returned to the model; 30 s timeout |
| **Internal REST APIs on Cloud Run** (vector search over curated examples, semantic field search, metadata, artifact ids) | Retrieval and metadata | `AuthenticatedClient` with a per-service **audience** from a service registry | Sync `requests` in `asyncio.to_thread`; 10 s timeouts; correlation header; exceptions become error dicts |
| **Conversation persistence API** (backed by Firestore) | Store user message, reserve answer id, update after | ID token | Best effort: failure means degraded mode plus warnings; reserve falls back to a fresh insert; health check cached 60 s |
| **Firestore (direct)** | Agent registry lookups | ADC, `firestore.Client(project, database)` | Cached per process; skipped if unconfigured |
| **Valkey / Redis (Memorystore)** | Per-turn cancellation flag `stop:{session_id}`, TTL 3600 s | IAM access token as password, TLS; recreate client on token rotation | Swallow every error: an outage means "cannot stop", never "run failed" |
| **BigQuery** | User-scoped access probe (`get_table`, zero bytes) and dry run, run in parallel; multi-source joins; `EXPORT DATA` to GCS | User OAuth token (`google.oauth2.credentials.Credentials(token=...)`) for user-scoped checks; impersonated service account for system jobs | Classify errors (access_denied, not_found, bad_request); `sqlglot` read-only guard allowing only SELECT, UNION, WITH, subquery |
| **Cloud Storage** | Full-result exports (Parquet), profiles | Service account | No-op when the bucket is unset |
| **Secret Manager** | API credentials, CA bundles | `secretAccessor` on the service account; `lru_cache` | Log a hint about the missing role |
| **Cloud Logging / Trace** | Section 18 | Agent Engine | stdout fallback |

### ID-token audience rules

- Cloud Run IAM checks the token audience against **its own URL**. HTTP services behind a load balancer still need the **Cloud Run URL** as audience; a load-balancer audience returns 401/403.
- Mint tokens with `fetch_id_token` (ADC) or `iamcredentials.generateIdToken` (impersonation).
- One thread-safe `TokenManager` per audience. Refresh about 600 s before `exp` (decode the JWT without verifying, just to read `exp`). Serve the stale token if a refresh fails.

---

## 17. Security

- **RBAC**: when enabled, reject a request with no user token after the handshake. Strip `Bearer `. Never log the token.
- **Identity split**: queries may run under the service identity, so enforce user-level access with a pre-check using the user's token (metadata probe plus dry run).
- **Secrets** come from Secret Manager at runtime. Never from `.env` in the engine, never printed. Mask any config key containing `secret`, `key` or `token` in logs.
- **Forged-input guard**: features that let a chat message carry a machine payload (such as a replay task) are behind a development-only flag, off in production.
- **Least privilege**: per-agent tool allowlists; model allowlists checked in tools; tenant scope from settings, never from model arguments.
- **Read-only SQL**: parse and reject anything that is not a SELECT-family statement.
- **Prompt capture** in traces is `EVENT_ONLY` in production.
- **Plain ASCII** in code, scripts and logs if your team uses Windows shells.
- Ask a human before destructive or shared actions: deploying, deleting resources, changing IAM.

---

## 18. Observability

### Tracing

ADK emits invocation, agent_run, call_llm and execute_tool spans automatically. Add your own with a small context manager that records `duration_ms`, exceptions, ERROR status and the correlation id:

| Span | Covers |
|---|---|
| `llm.route` / `llm.attempt` | Router decision and each candidate call (model, region, error code) |
| `mcp.create_toolset`, `mcp.tools_list.cache_miss`, `mcp.token_acquire` | MCP setup cost |
| `execute_tool.<step>` | Code-agent pipeline steps |
| `agent.invocation_summary` | `total_duration_ms`, `tool_total_ms`, `overhead_ms`, `tool_call_count`, `error_count`, JSON timeline |

### Correlation

- A `contextvars.ContextVar` per request, a logging filter that prefixes `[corr:<id>]`, and a span processor that stamps it on every span.
- Install the span processor **after** `AdkApp.set_up()`.
- ContextVars propagate into asyncio tasks but **not** into `ThreadPoolExecutor` threads. Use `contextvars.copy_context().run(...)`.

### Logging on Agent Engine

```python
import google.cloud.logging
from google.cloud.logging.resource import Resource

google.cloud.logging.Client().setup_logging(resource=Resource(
    type="aiplatform.googleapis.com/ReasoningEngine",
    labels={"location": REGION, "resource_container": PROJECT_NUMBER, "reasoning_engine_id": ENGINE_ID}))
```

- Call once, and only when `GOOGLE_CLOUD_AGENT_ENGINE_ID` is set (not during deploy). Remove stream handlers to avoid duplicates.
- Quiet noisy loggers (`google`, `urllib3`, `httpcore` at WARNING; MCP at ERROR).
- Use greppable prefixes: `AGENT_START:`, `TOOL_START:`, `TOOL_END:`.

### Metrics in every response

`metrics.performance.*_time_sec` (session creation, agent processing, saves, total) and `metrics.status` (`session_created`, `query_saved`, `response_saved`, `degraded_mode`, `llm_status`, `errors[]`, `warnings[]`).

---

## 19. Performance and scaling

### Scaling levers

| Lever | Guidance |
|---|---|
| `min_instances` | At least 1 in production; process-level caches are cold on new instances |
| `max_instances` | Size from peak concurrent sessions and per-request latency; watch Gemini quota per region |
| Model quota | Spread failover candidates across regions; that is also your burst capacity |
| `max_llm_calls` | Cap per turn (50 is a sane default); per-profile override in YAML |
| Step budgets | For autonomous agents (section 4) |

### Process-level singletons

Create once per process and reuse: MCP toolsets, the LLM router, auth clients and token managers, secrets, registry lookups, metadata snapshots.

### Caching

- **Schema or metadata snapshot**: one complete snapshot per data model on local disk, TTL 24 h (file mtime). Atomic write (`NamedTemporaryFile` in the same directory, then `Path.replace`). Never cache a partial or failed fetch. Separate **loading** (I/O, owns integrity), **checking** (pure) and **formatting**.
- **Instruction files**: `lru_cache` on file reads and static substitution.
- **Headers and tokens**: short TTL caches.

### Latency tricks

- Prefetch retrieval in a no-LLM agent.
- Inline execution results into the summariser prompt (`extras_fn`) instead of a tool call.
- `ParallelAgent` for enrichment.
- `asyncio.gather` for access check plus dry run, per-source metadata fan-out (`return_exceptions=True`, then re-raise), and export plus cache warm.
- Stream an early data preview event 5 to 10 s before the final answer.
- HTTP/2 pooled clients for MCP.
- Send the model a small preview (for example 50 rows) while the export holds every row.
- Low thinking budgets for routing and summaries; higher only where reasoning pays off.

---

## 20. Deterministic replay and cancellation

### Replay (scheduled alerts, saved reports)

- The request carries `task = {"name": "replay_query", "v": 1, "payload": {"query": {...}}}`.
- The app injects it into state as a **plain** key. Root skip callbacks route to a code-only `SequentialAgent`: generate SQL, execute, build provenance, write a deterministic header, set `final_response`.
- No LLM calls. Fast, cheap and repeatable.
- An invalid payload fails fast and never falls back to the LLM path.
- `clear_task_after_run` prevents replay on the next turn.
- Code-only branches must set `final_response`, because empty text is treated as an error.

### Cancellation

- A `BasePlugin` checks a Valkey flag in all agent, model and tool hooks.
- When set, it sets `actions.escalate = True` and returns a sentinel: `Content` for agent hooks, `LlmResponse` for model hooks, `{"status": "stopped"}` for tool hooks.
- Cancellation is cooperative: an in-flight LLM call finishes first.
- Create the flag at turn start (TTL 1 h) and delete it in `finally`, so stops never leak into later turns. A stop request between turns returns `accepted: false`.
- The translator latches on the sentinel; the app re-checks the flag before building the terminal response. Persist the stopped answer too.

---

## 21. Testing

### Layout and markers

The test tree mirrors the source tree. Markers: `unit`, `integration`, `e2e`, `slow`, `smoke`, `multiturn`, `resilience`. Use `--strict-markers`. E2E tests can hit live services even without the marker, so ignore the folder for offline runs.

### Techniques

| Target | Technique |
|---|---|
| Callbacks | Fake context: `ctx = MagicMock(); ctx.state = {}; ctx.actions.escalate = False` |
| Validators | Patch to `MagicMock(is_valid=True, generated_sql="SELECT 1")` |
| Disk caches | Autouse fixture: `monkeypatch.setattr(module, "CACHE_DIR", tmp_path)` |
| Modules that read env at import | Set env in root `conftest.py` with `os.environ.setdefault` before imports; in tests use `patch.dict(os.environ, ...)` then `importlib.reload(mod)` and clear singletons |
| The app class | Set Vertex env defaults before import (the module instantiates the app); force a valid region (`us-central1`, not `us`); stub subclass with `__init__` bypassed |
| Fixtures | Use real captured API response shapes |
| Deploy | Assert every runtime env var is forwarded |
| E2E | One session-scoped real app (`enable_tracing=False`; init is slow); persistence disabled; scenario tables of `question` plus `expected_keywords`; parallelise with `pytest-xdist` |

### What to always test

- Event translation (ordering, truncation, de-duplication, stop latch, the single terminal event).
- Turn hygiene (turn 2 never shows turn 1's results).
- Router failover, breaker states, no mid-stream failover.
- Tool error paths return dicts.
- Contract keys present on every path, including error and stopped.

---

## 22. Evaluation

Evaluate every prompt, model, tool or code change against a fixed dataset before deploying. Treat evaluation as its own small product.

### 22.1 Architecture

```text
dataset (Excel/CSV/BigQuery)  -> validate against live schema
  -> run agent via evaluation_run (raw events)  -> strict stream parsing
  -> extract trajectory, tool args, state, timing, tokens (one frozen dataclass per row)
  -> deterministic metrics + narrow LLM judge
  -> weighted scores, slices, latency, tokens
  -> report (workbook) + experiment tracking + baseline comparison
```

### 22.2 Dataset design

**Single-turn row**

| Column | Required | Meaning |
|---|---|---|
| `eval_id` | yes | Stable id |
| `profile` | yes | Tenant or business area |
| `user_query` | yes | The question |
| `reference_example_id` | yes for retrieval metrics | The curated example it derives from |
| `expected_tool_args` | yes | JSON of the expected final tool call |
| `variation_type` | no | `original`, `language_modified`, `intent_modified`, `custom` |
| `difficulty` | no | `easy`, `medium`, `difficult` |
| `expected_answer`, `expected_sources` | no | For answer-level judging |
| `created_by/at`, `reviewed_by/at`, `need_review` | no | Curation lifecycle |

**Multi-turn row** adds `scenario_no` and `turn_seq` (contiguous 1..N).

**Variation tiers** (key = variation x difficulty):

- `golden`: the canonical phrasing of a curated example.
- `language_modified_{easy,medium,difficult}`: paraphrase, same intent.
- `intent_modified_{easy,medium,difficult}`: changed constraints or intent.
- `custom`: not derived from a curated example.

**Curation**

- `need_review=yes` excludes a row; report how many and what share were excluded.
- A writeback mode validates the dataset, marks bad rows `need_review` with `ERROR: ...` notes, and exits so a human fixes them.

**Validation before spending agent calls**

- Required sheets, columns and non-null fields.
- Reference JSON parses (`json.loads`, then `ast.literal_eval`), with diagnostics (unbalanced brackets, trailing commas, unquoted keys).
- Every field, filter key, sort field and source in the reference exists in the **live** schema (cache metadata 30 minutes).

### 22.3 Invoking the agent

```text
POST https://{region}-aiplatform.googleapis.com/v1/projects/{p}/locations/{r}/reasoningEngines/{id}:query
  {"class_method": "create_session", "input": {"user_id": U, "state": {...}}}
POST .../reasoningEngines/{id}:streamQuery
  {"class_method": "evaluation_run", "input": {"user_id": U, "message": Q, "session_id": S, "user_token": T}}
```

- Bearer token from ADC; refresh when stale.
- **Preflight**: config present; auth works; an empty POST to `:query` returns 404 (wrong engine id), 403 (IAM) or 400 (reachable, good).
- **Strict stream parsing**: accept NDJSON or SSE (strip `data:`, skip `:`, `event:`, `id:`, `retry:`, `[DONE]`). Invalid JSON, non-dict events or an empty stream raise. Malformed output must fail loudly, not be scored.
- **Sessions**: single-turn uses a fresh session per row; multi-turn uses one session per scenario with turns in order.
- **Concurrency**: use bounded concurrency (an asyncio semaphore plus a token bucket), request timeouts, exponential backoff with jitter, and per-row checkpoints. Retry only transport errors; never retry parse errors. A multi-turn retry discards the partial conversation and starts a new session.
- Save raw event JSON per row so you can re-score without re-running.

### 22.4 Extraction from ADK events

| Signal | Source |
|---|---|
| Trajectory | `function_call.name` across `event.content.parts` |
| Final tool args | `function_call.args` of the terminal tool |
| Tool results | `function_response.response` (unwrap MCP `structuredContent`) |
| Multi-agent state | `event.actions.state_delta`, keyed by `event.author`; later events win |
| Latency | last minus first event `timestamp`; per tool, call to response |
| Tokens | per-event `usage_metadata` (prompt, candidates, cached, total) |
| Clarification | Terminal clarification tool called, or intent `clarification` |

Put everything into one frozen dataclass per row so every mode shares one contract.

### 22.5 Metrics

**Gate (always counted)**

- Run error, pipeline error, refusal, clarification. Classify error-shaped responses explicitly; never silently drop them from the score.

**Trajectory**

- Required tools present, forbidden tools absent, ordered subsequence where order matters. Define expectations **per row**, not one global sequence. In multi-agent setups compare as a multiset when order is not meaningful.

**Retrieval**

- Retrieval tool used.
- Expected curated example in the candidates (recall).
- Chosen example id equals the expected one (case-insensitive).

**Structured output (component level)**

| Metric | Method |
|---|---|
| Structure | Args are a dict or valid JSON |
| Schema | Same top-level keys and value types |
| Fields | Set comparison; prefer F1 or Jaccard over all-or-nothing |
| Source | Exact match |
| Filter keys | Set comparison; normalise date-granularity suffixes |
| Filter values | Canonicalised comparison (sorted lists, trimmed case); dates go to the narrow judge |
| Sorts, limit | Set or exact comparison |

Report **missing** and **additional** items per row; they tell engineers what to fix.

**Execution accuracy**

- Run both the reference and the agent query and compare result sets. This credits equivalent queries that a structural match would fail.

**Answer quality (LLM judge)**

- Faithfulness to tool results, relevance, completeness.

**Run health**

- Clarification rate, pipeline-error rate, evaluation-error rate.
- Latency mean, median, P5/P25/P75/P95, min and max (with the prompts that caused them).
- Tokens mean, median, P25/P75.
- Per-tool timeline: mean position and mean duration.

### 22.6 Weighting and aggregation

```python
METRIC_WEIGHTS = {"schema": 2, "fields": 4, "source": 1, "filter_keys": 3, "filter_values": 4,
                  "sorts": 1, "structure": 1, "retrieval_used": 1, "retrieval_recall": 1, "example_match": 1}
QUERY_WEIGHTS = {"golden": 10, "language_modified_easy": 7, "language_modified_medium": 4,
                 "language_modified_difficult": 2, "intent_modified_easy": 5,
                 "intent_modified_medium": 3, "intent_modified_difficult": 1, "custom": 1}

row_norm = sum(score[m] * METRIC_WEIGHTS[m] for m in score) / sum(METRIC_WEIGHTS[m] for m in score)
final_pct = 100 * sum(QUERY_WEIGHTS[q] * row_norm_q for q in rows) / sum(QUERY_WEIGHTS[q] for q in rows)
```

- Weight canonical questions highest; the agent must nail the basics.
- Select metrics by an explicit list, not by name substring.
- Include failures (errors, clarifications) in the denominator by default. Excluding them flatters the score.
- Report per-slice scores (variation x difficulty, profile, tool path).

### 22.7 LLM as judge

- Use a judge only for what code cannot decide (relative-date equivalence, answer faithfulness).
- Pin the judge model, temperature 0, and disable thinking for throughput where acceptable.
- Inject the reference date for anything time-relative.
- Demand strict JSON, for example `{"is_match": bool, "reason": "ok|value_mismatch|relative_date_used", "details": [...]}`, with a schema. Strip code fences safely; on a parse failure return a typed judge error, never a silent pass.
- Give the judge the minimum context (query, tool args, tool results), not the whole system prompt.
- Calibrate periodically against human labels and track agreement.

### 22.8 Modes

| Mode | What it checks |
|---|---|
| Single-turn | Full metric set with query weights |
| Multi-turn | Per-turn scores **plus** conversation-level success and carryover (turn N reuses earlier constraints) |
| Consistency | Repeat selected questions N times (for example 10); per metric, share of repeats equal to the most common result; average by slice |
| Custom | Questions not derived from curated examples |
| Eval-only | Re-score saved outputs with new metrics or weights, no agent calls |
| Debug | First N rows for smoke runs |

### 22.9 Reporting and tracking

- Workbook per run: run config, final results, comparison vs baseline, score by query type, per-family metric sheets, latency analysis, slow-query sheet, tool timeline, token analysis, error log, raw data. Disable spreadsheet formula and URL interpretation when writing model text.
- Artifacts path: `<profile>/artifacts/<mode>/<date>/<timestamp>-<engine_id>/`.
- Log params, metrics and the artifact URI to Vertex AI Experiments (one experiment per profile, one run per evaluation).
- Compare against a **pinned** baseline (or the best run), not just the previous run. Report deltas with bootstrap confidence intervals.
- Record dataset hash, agent version, prompt version and judge version in every run.
- Keep one implementation of each metric and reuse it locally and in the Vertex AI Gen AI evaluation service. Two diverging copies will drift.

### 22.10 Running at scale

- Package the harness as a container (uv multi-stage, locked, non-root) and run it as a **Cloud Run job**.
- Trigger by dropping a config file in a GCS folder: Eventarc on object finalise, then a function calls `run_v2.JobsClient().run_job` with env overrides.
- A batch runner loops over **endpoints x datasets** to A/B models, prompts or versions.
- CI for the harness: lint, spell check, unit tests on extraction and metrics with synthetic ADK event fixtures.

### 22.11 Common evaluation mistakes

- Measuring only the structure of the query, not the answer or the result set.
- All-or-nothing field scoring with no partial credit.
- One global expected trajectory for every row.
- Errors silently counted as clarifications and excluded.
- A "benchmark" that is overwritten by every run.
- Sequential runs with no timeout that hang on Cloud Run.
- Hard-coded tool names, buckets and projects instead of a versioned config.
- A nondeterministic judge inside a metric presented as deterministic.

---

## 23. Gotchas

1. Session state persists across turns. Reset or always-write every turn-scoped key; parse only this run's `state_delta`.
2. `temp:` keys appended outside a run may be trimmed before persisting. Use plain keys and clear them yourself. **Verify.**
3. Callable instructions bypass ADK `{state}` templating.
4. ADK may skip MCP `header_provider` with no readonly context. Pass a sentinel. **Verify.**
5. A global `SSL_CERT_FILE` for an internal CA breaks Google API calls. Use per-client SSL contexts.
6. Cloud Run checks the ID-token audience against its own URL, even behind a load balancer.
7. Fail over on 429 instead of retrying in place; never fail over mid-stream; never put the first fallback in the primary region.
8. pybreaker only half-opens inside `call()`.
9. Deep-copy `LlmRequest.config`, shallow-copy the request.
10. `thinking_level` and `thinking_budget` are mutually exclusive; coerce YAML numbers to strings.
11. Empty final text becomes an error. Code-only branches must set `final_response`.
12. Custom methods not listed in the deploy script's `register_operations` are unreachable.
13. Runtime env vars not forwarded by the deploy script silently fall back to code defaults.
14. Wrong PSC DNS peering breaks session creation first; include `rep.googleapis.com.`.
15. NDJSON, not SSE. Clients split on single newlines.
16. A stream cut without a terminal event has an unknown outcome. The turn number is not an idempotency key.
17. Modules that read env at import need env set before import in tests, plus `importlib.reload`.
18. A shell `CLOUD_ML_REGION=us` crashes `aiplatform` init in tests.
19. `ruff format` also reformats Python blocks inside Markdown prompts. Scope it to touched files.
20. Unknown YAML keys and placeholder model names pass silently. Add startup validation.
21. Full prompt capture in traces leaks user data. Use `EVENT_ONLY` in production.
22. ContextVars do not cross into thread pools without `copy_context()`.
23. Comments citing old ADK versions go stale. Re-verify behaviours on every ADK upgrade.

---

## 24. Checklists

### New agent

- [ ] Is this step deterministic? Then it is a `BaseAgent`.
- [ ] Prompt in `prompts/<agent>_prompt.md`, loaded via instruction provider.
- [ ] Tool allowlist is minimal.
- [ ] Every tool returns `{status, message}` and never raises.
- [ ] State keys documented with a single writer.
- [ ] Turn-scoped keys reset in `init_state`.
- [ ] Non-critical LLM has `on_model_error_callback` soft fail.
- [ ] Unit tests for callbacks and tools; evaluation rows added.

### Before deploy

- [ ] Offline tests and lint pass.
- [ ] Evaluation run against the pinned baseline; no slice regressed beyond tolerance.
- [ ] New env vars forwarded and documented; forwarding test updated.
- [ ] New custom methods in `register_operations`.
- [ ] Contracts changed additively only; owner doc page updated.
- [ ] Prompt capture is `EVENT_ONLY` for production.

### After deploy

- [ ] Turn 1 and turn 2 on one session.
- [ ] Data answer end to end with provenance.
- [ ] Event order and a single terminal event.
- [ ] Cancellation works.
- [ ] RBAC reject and accept.
- [ ] Traces and logs visible, correlated by id.
- [ ] Engine id published in the registry.

### Docs discipline

- [ ] The code is the source of truth; fix docs that disagree.
- [ ] One owner page per topic; link, don't repeat.
- [ ] Update the owner page in the same change as the code.
