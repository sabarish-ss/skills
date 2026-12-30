---
name: helix-coder-sabs
description: >-
  Helix Coder: Enterprise Python + FastAPI architectural and engineering standard for the App engine.
  Enforces YAGNI, Sabs-Style decision ladder, data model triad (Pydantic in data_models.py vs TypedDict in pipeline.py),
  LLM defensive validation and client pooling, GCS + Firestore dual-storage integration with rollbacks,
  thin FastAPI routers with asyncio.to_thread offloading, bounded logging, and in-memory test fakes.
---


# Helix Coder Skill :: Python + FastAPI Architectural & Engineering Standard

An actionable, deterministic standard for writing, modifying, refactoring, reviewing, and cleaning Python and FastAPI code, derived directly from the architecture, code patterns, and engineering decisions of the `my-service` codebase, fused with Kiro-YAGNI, Sabs-Style, and Production AI Engineering invariants.

---

## 1. Core Philosophy: YAGNI, Sabs-Style & Lean Engineering

Every line of code is a liability. Strive for the smallest correct diff, minimal abstraction layers, and maximum readability.

> **"Ponytail decides what to build. The House Pattern decides how it looks."**
> Lazy senior developer minimalism + App junior-coder readability. Code must be understood within **5 seconds** by any reader—human or AI.

### The Decision Ladder (What to Build)
Stop at the first rung that solves the problem:
1. **Does it need to exist at all?** (Speculative need = reject it. YAGNI).
2. **Already exists in this codebase?** (Grep first. Re-implementing existing helpers is the most common slop).
3. **Can Python standard library solve it?** (Use `math`, `re`, `json`, `dataclasses`, `pathlib`, `collections`).
4. **Does native platform/framework cover it?** (FastAPI dependency injection, Pydantic coercion, HTTP status codes).
5. **Does an already-installed dependency solve it?** (Check `pyproject.toml` before adding packages).
6. **Can it be one line?** (Write one line).
7. **Only then:** Write the minimum code required in the official house pattern.

### Sabs-Style Intensity Levels
- **`lite`**: Build what was requested; name the lazier/simpler alternative in one line.
- **`full` (default)**: Enforce the ladder strictly. Standard library first, shortest diff, thin routers, house pattern applied.
- **`ultra`**: YAGNI extremist. Deletion before addition. Ship the one-liner and challenge unnecessary requirements.

### Non-Negotiable Boundaries (YAGNI Never Compromises These)
- Validation at trust boundaries (FastAPI / Pydantic).
- Security controls, data sanitization, and secret protection.
- Granular, bounded error handling and failure recovery.
- Data-loss protection (e.g., transactional rollbacks, preserving storage before record writes).
- Explicit customer/business requirements.
- Structured observability (contextual logging).
- Automated verification and test coverage.

### 1.1 Mandatory Python Standards (Ground Truth Invariants)

All code written, reviewed, or refactored under Helix Coder is strictly governed by `[[00 - Knowledge Map|python-for-ai-engineer]]` and `AGENTS.md`:

1. **Containers & Performance**:
   - Use `set` for all dedup and membership checks ($O(1)$ vs $O(n)$) and resumable pipelines (`incoming - already_processed`).
   - Use `.get(key, default)` when keys may be absent; `[]` only when absence is an intentional bug.
   - Use tuples as dict keys for embedding caches (e.g., `(text, model)`).
   - Maximum 1 level of comprehension nesting; beyond that, use explicit loops.
   - Use `collections.Counter` and `collections.defaultdict(list)` instead of manual `.setdefault(..., []).append(...)` boilerplate.

2. **Functions & Defaults**:
   - **Never** use mutable default arguments (`def f(x=[])`). Always use `def f(x: list | None = None): ...`.
   - Pass through arguments using `*args` (tuple) and `**kwargs` (dict).
   - Decorate custom wrappers with `@functools.wraps(fn)`. Use `@functools.lru_cache` for deterministic functions.

3. **Iterators & Streaming**:
   - Favor generators (`yield` and generator expressions `(...)`) for data streams and chunking.
   - Use `itertools.batched` (Python 3.12+) or `itertools.islice` for chunking streams without loading everything into memory.
   - Avoid loading large datasets into list comprehensions `[...]`.

4. **Typing & Validation**:
   - Always use modern Python 3.10+ typing syntax (`str | None`, `list[str]`, `dict[str, Any]`, `Literal`).
   - Use `@dataclass(frozen=True)` for internal scopes, contexts, and immutable data structures.
   - Use Pydantic `BaseModel` for external boundaries, FastAPI payloads, and LLM structured outputs.
   - In Pydantic models, write `Field(description="...")` as prompt instructions for the LLM.
   - Use `model_validate_json()` instead of `json.loads` + `model_validate()`.

5. **Async & Concurrency**:
   - AI workloads are I/O-bound: use `async def` and `await`.
   - **Never** run blocking synchronous code inside async loops (`requests.get`, `time.sleep`). Use `httpx.AsyncClient` and `asyncio.sleep`, or `asyncio.to_thread()`.
   - **Always bound concurrency**: never run unbounded `asyncio.gather(*tasks)` over large batches; use `asyncio.Semaphore(max_concurrency)`.
   - Use `asyncio.TaskGroup` when failure of one task should cancel siblings.
   - For CPU-bound tasks (tokenization, local math), use `ProcessPoolExecutor`.

6. **Resilience & Retries**:
   - Retry only transient errors (HTTP 429, 502, 503, 504, connection drops). Never retry 400 or 401.
   - Always apply exponential backoff with full jitter (`random.uniform(0, min(max_delay, base_delay * 2^attempt))`). Respect `Retry-After` headers.
   - Never use bare `except:` or `except Exception:` in retry loops. Catch explicit `RETRYABLE_EXCEPTIONS`.

7. **Production & Packaging**:
   - Use modern `src/` layout (`src/package_name/`).
   - Use `uv` for package management (`pyproject.toml`, `uv.lock`).
   - Use `pydantic-settings` (`BaseSettings`) and `SecretStr` for API keys and environment variables. Fail fast on startup.
   - Testing: Never call real LLM APIs in unit tests. Use `FakeLLM` test doubles or in-memory fakes.

8. **AI Architecture & Safety**:
   - LLM APIs are stateless HTTP endpoints.
   - Keep static system prompts cached; never put dynamic timestamps in cacheable prefixes.
   - Check `finish_reason` / `stop_reason == "max_tokens"` to prevent silent truncation.
   - Tool Use: LLM emits intent; application executes locally via dispatch table. Always enforce `max_iterations`.
   - Prompting: Use the Persona pattern (Role, Norms, Scope, Output Contract). In RAG prompts, always include: *"If the context does not contain the answer, reply exactly: 'I don't know based on the provided information.'"*
   - Evals: Model evals $\neq$ Product evals. Maintain golden test sets, check property assertions, and track metrics per category to prevent category collapse.

---

## 2. Repository & Folder Architecture (`my-service`)

The repository follows a clean, decoupled layer architecture:

```
my-service/
├── pyproject.toml              # Python >=3.13, dependencies, ruff & pytest configs
├── tests/                      # Pytest suite with in-memory fakes (conftest.py)
│   ├── conftest.py             # FakeFirestoreClient, FakeBlob, TEST_SCOPE
│   ├── test_async_boundaries.py# Verifies asyncio.to_thread offloading
│   ├── test_prompt_registry.py # Prompt registry validation, cache & fallback tests
│   └── test_curation_concurrency.py # Atomic Firestore batch updates
└── src/
    └── App/
        ├── main.py             # ASGI entrypoint, lifespan, CORS, global exception handlers
        ├── config.py           # Environment variables, credentials, LLM model rates, system prompt defaults
        ├── logger_factory.py   # Colored console/file logger with timezone support (IST/UTC)
        ├── exceptions.py       # Domain exception hierarchy (BaseDomainError -> NotFound, ServiceError, etc.)
        ├── data_models.py      # Layer 1: Pydantic request/response models for HTTP boundaries
        ├── types/              # Layer 2: Canonical TypedDict schemas for internal pipelines
        │   └── pipeline.py     # CanonicalSignal, WindowBlock, SimilarityPair, BRDSection
        ├── prompts/            # System prompt loader and caching registry
        │   └── registry.py     # load_prompt(category, version) with @lru_cache and fallback resolution
        ├── system-prompt-registry/ # Decoupled versioned system prompt catalog (.txt)
        │   ├── signal-extraction/  # meetings/ (v1..v10.txt), documents/ (v1.txt)
        │   ├── signal-review/      # Conflict & similarity prompts (v1.txt, v2.txt)
        │   ├── signal-mapping/     # BRD schema tree mapping (brd-mapping/v1.txt)
        │   └── doc-generation/     # BRD section generation (brd/v1..v4.txt)
        ├── routers/            # Thin HTTP presentation layer
        │   ├── dependencies.py # Path params (OrganisationId, Scope), dependency injection
        │   ├── projects.py     # Project lifecycle, signal exports, BRD endpoints
        │   ├── documents.py    # Document upload, markdown retrieval, storage sync
        │   ├── meetings.py     # Audio upload, diarisation polling, transcript retrieval
        │   ├── extraction.py   # S1 signal extraction triggers and bundle reads
        │   ├── signal_review.py# S2 similarity clustering, review resolution
        │   ├── templates.py    # Template schemas and signal mapping endpoints
        │   └── organisations.py# Organisation CRUD and GCS bucket orchestration
        ├── services/           # Core business logic and cloud integrations
        │   ├── firestore/      # Firestore clients, transactions, state, and collections
        │   ├── gcs/            # GCS client, blob upload/download/deletion helpers
        │   ├── llm/            # LLMClient (Gemini, Vertex, Bedrock), price & token calculators
        │   ├── embeddings/     # Text embedder factory, sentence transformers, vector math
        │   ├── projects.py     # Project creation/deletion transactional orchestration
        │   └── signals.py      # CSV export builders, bundle loaders, filter helpers
        ├── extractor/          # Stage-based signal extraction pipeline
        │   ├── contract/       # Allowed signal types, areas, and schema contracts
        │   ├── documents/      # S01 register -> S02 windows -> S03 LLM signals -> S04 validate (prompt.py)
        │   ├── meetings/       # S01 register -> S02 diarisation -> S03 LLM signals -> S04 validate (prompt.py)
        │   ├── store.py        # Artifact storage, run manifests, signal ID builders
        │   └── runner.py       # Multi-stage extraction orchestrator
        ├── ingestor/           # Document parsing (MarkItDown) and meeting audio diarisation
        ├── curation/           # Signal curation status updates, review batches, approvals
        ├── signal_review/      # S2 similarity scoring, review resolution, LLM conflict evaluator (prompt.py)
        └── doc_generation/     # Document generation engines
            └── brd/            # BRD generation builder, HTML/Markdown renderer, prompt.py & template_signal_mapping
```

---

## 3. The Data Structure Triad: Pydantic vs. TypedDict vs. Dataclass

In high-throughput data and AI pipelines, data structures are strictly partitioned into three specialized layers:

```
┌────────────────────────────────────────────────────────────────────────┐
│ Layer 1: Boundary Request & Response Models (data_models.py)          │
│ • Technology: Pydantic v2 BaseModel                                    │
│ • Purpose: Validate untrusted external HTTP payloads & OpenAPI docs    │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ Validate & Coerce
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│ Layer 2: Pipeline Internal Data Structures (types/pipeline.py)         │
│ • Technology: typing.TypedDict(total=False)                            │
│ • Purpose: High-speed, zero-overhead dictionary serialization          │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ Read Scope / Options
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│ Layer 3: Immutable Context, Scopes & Configs                           │
│ • Technology: @dataclass(frozen=True)                                  │
│ • Purpose: Immutable multi-tenant paths, identities, options           │
└────────────────────────────────────────────────────────────────────────┘
```

### Why NEVER Use Pydantic Inside Pipelines:
1. **Validation & Coercion Overhead**: Instantiating thousands of nested Pydantic models per extraction run causes significant CPU bottlenecks.
2. **Serialization Friction**: Forces repetitive `.model_dump()` conversions for GCS storage and complicates partial Firestore path updates (`"stages.s03_raw.status"`).
3. **Fragility with LLM Outputs**: Rigid validation throws exceptions on harmless optional variations.

### The 3 Rules of the Triad

#### Rule 1: Use `pydantic.BaseModel` in `src/App/data_models.py` for ALL API Requests & Responses
- **100% of all API request and response models live in `src/App/data_models.py`**.
- **DO NOT define Pydantic models locally inside router or ingestor files.** Routers and services must import their request/response schemas directly from `src.App.data_models`.
- This ensures a single authoritative source of truth for the entire API contract across all endpoints (Organisations, Projects, Documents, Meetings, Templates, Signal Review, and Curation).

```python
from pydantic import BaseModel, Field

# Centralized in src/App/data_models.py:
class ProjectCreate(BaseModel):
    name: str
    model_config = {"json_schema_extra": {"examples": [{"name": "TPC"}]}}

class TemplateUpdateRequest(BaseModel):
    name: str | None = None
    category: str | None = None
    description: str | None = None
    schema_tree: list[dict[str, Any]] | None = None

class GroupResolutionRequest(BaseModel):
    status: str = Field("resolved", description="'resolved' or 'unresolved'")
    action: str | None = Field(None, description="Resolution action (e.g. 'merged')")

class CurationUpdateItem(BaseModel):
    signal_id: str = Field(..., description="ID of the signal")
    status: str = Field(..., description="approved / rejected / deleted / needs_review")
    reason: str | None = Field(None, description="Reason for decision")
    updated_by: str | None = Field(None, description="User performing curation")
```

#### Rule 2: Use `TypedDict(total=False)` for Pipeline Artifacts (`types/pipeline.py`)
- Native CPython dictionary performance in memory.
- Directly serializable with `json.dumps(...)` and Firestore clients with zero conversion.
- Native dictionary indexing (`d["key"]` or `d.get("key")`) requires no attribute adapters.
- Provides full static type checking, autocomplete, and IDE support.

```python
from typing import Any, Literal, TypedDict

SignalType = Literal["requirement", "business_rule", "decision", "risk"]

class CanonicalSignal(TypedDict, total=False):
    signal_id: str
    native_id: str
    type: SignalType | str
    area: str | None
    text: str
    source_type: Literal["document", "meeting"] | str
    source_id: str
    confidence: float
    curation_status: str

class UnifiedSignalsBundle(TypedDict, total=False):
    project_id: str
    stage: str
    run_id: str
    signals_total: int
    signals: list[CanonicalSignal]

class SignalCurationUpdate(TypedDict, total=False):
    signal_id: str
    status: Literal["needs_review", "approved", "rejected", "deleted"] | str
    reason: str
    updated_by: str
    updated_at: str
```

#### Rule 3: Use `@dataclass(frozen=True)` for Scopes and Options
```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Scope:
    """Which organisation + project we are working on, and its GCS bucket."""
    organisation: str
    project: str
    bucket: str

@dataclass(frozen=True)
class OrgScope:
    organisation: str
    bucket: str
```

---

## 4. LLM Instantiation & Calling Standard

How to configure, instantiate, call, retry, and account for LLM invocations.

### 1. Configuration & Model Selection (`config.py`)
```python
# Provider and model are defined as a canonical tuple in config.py
LLM: tuple[str, str] = ("gemini", "gemini-3.6-flash")

# Model pricing rates: {model_name: (input_rate_per_1M, output_rate_per_1M)}
MODEL_RATES: dict[str, tuple[float, float]] = {
    "gemini-3.6-flash": (0.10, 0.40),
    "gemini-2.5-pro": (1.25, 5.00),
    "gpt-4o": (2.50, 10.00),
}
```

### 1.1 System Prompt Registry & Versioning Architecture
System prompts are decoupled from Python logic as raw `.txt` files under `src/App/system-prompt-registry/`:
- **Directory Layout**:
  - `system-prompt-registry/signal-extraction/meetings/v1.txt` ... `v10.txt`
  - `system-prompt-registry/signal-extraction/documents/v1.txt`
  - `system-prompt-registry/signal-review/v1.txt`, `v2.txt`
  - `system-prompt-registry/signal-mapping/brd-mapping/v1.txt`
  - `system-prompt-registry/doc-generation/brd/v1.txt` ... `v4.txt`
- **Naming Rule**: Clean version tags (`v1.txt`, `v2.txt`, ..., `v10.txt`) without redundant `SYS_PROMPT_` prefixes.
- **Central Default Toggles (`config.py`)**:
  ```python
  # SYSTEM PROMPT CONFIGURATION (toggle active version here)
  PROMPT_MEETING_EXTRACTION: str = "v10"
  PROMPT_DOC_EXTRACTION: str = "v1"
  PROMPT_SIGNAL_REVIEW: str = "v2"
  PROMPT_BRD_MAPPING: str = "v1"
  PROMPT_DOC_GENERATION_BRD: str = "v4"
  ```
- **Loading via Registry (`src/App/prompts/registry.py`)**:
  ```python
  from src.App.prompts.registry import load_prompt
  from src.App.config import PROMPT_MEETING_EXTRACTION

  SYS_PROMPT: str = load_prompt("signal-extraction/meetings", PROMPT_MEETING_EXTRACTION)
  ```
  `load_prompt` employs `@lru_cache` for zero-overhead in-memory reuse and normalizes aliases (`v10`, `v1`, `v01`, `SYS_PROMPT_V1`).

### 2. Client Instantiation & Execution Pattern
Instantiate `LLMClient` and pass prompts with explicit token and reasoning parameters:

```python
from concurrent.futures import ThreadPoolExecutor
from src.App.config import LLM
from src.App.services.llm.llm_client import LLMClient
from src.App.extractor.documents.prompt import SYS_PROMPT, USER_PROMPT_TEMPLATE

PROVIDER, MODEL = LLM
WORKERS = 4
OPTIONS = {"max_tokens": 40_000, "reasoning_effort": "low"}

def extract_window_signals(window: dict[str, Any], client: LLMClient) -> dict[str, Any]:
    """Execute LLM call for a single window block with failure isolation."""
    prompt = USER_PROMPT_TEMPLATE.format(
        document_version=window["document_id"],
        document_text=window["text"],
    )
    try:
        reply = client.call_llm(
            provider=PROVIDER,
            model=MODEL,
            system_prompt=SYS_PROMPT,
            user_prompt=prompt,
            json_output=True,
            **OPTIONS,
        )

        # Inspect finish_reason for silent truncation
        finish_reason = str(reply.get("finish_reason") or "").lower()
        if any(term in finish_reason for term in ("length", "max_tokens")):
            logger.warning("%s truncated by token limit (finish_reason=%s)", window["window_id"], finish_reason)

        signals = extract_signals_from_response(reply["content"])
        return {
            "window_id": window["window_id"],
            "signals": signals,
            "metadata": reply["metadata"],  # Contains usage and price
        }
    except Exception as exc:
        logger.error("%s failed: %s: %s", window["window_id"], type(exc).__name__, str(exc)[:300])
        return {"window_id": window["window_id"], "error": str(exc)}
```

### 3. Client Caching & Connection Reuse
Under the hood, `LLMClient` maintains module-level client dictionaries (`GEMINI_CLIENTS`, `OPENAI_CLIENTS`) keyed by `(project, location)` or `region` to avoid TCP socket churn and repeated credential authorization.

### 4. Resilient Retries with Full Jitter
Retries must catch explicit `RETRYABLE_EXCEPTIONS`, apply exponential backoff with **full jitter**, respect `Retry-After` headers, and **never** retry permanent client errors (HTTP 400 or 401):

```python
RETRYABLE_EXCEPTIONS = (
    TimeoutError,
    ConnectionError,
    genai_errors.APIError,
    RateLimitError,
    APIConnectionError,
    APITimeoutError,
    InternalServerError,
    APIStatusError,
)

def retry_provider_call(self, func, **kwargs):
    """Retry with exponential backoff and full jitter for transient network/API errors."""
    for attempt in range(6):
        try:
            return func(**kwargs)
        except RETRYABLE_EXCEPTIONS as exc:
            if not self.is_retryable_error(exc) or attempt == 5:
                logger.error("%s failed on attempt %d: %s", func.__name__, attempt + 1, str(exc)[:300])
                raise

            retry_after: float | None = None
            response = getattr(exc, "response", None)
            if response is not None and hasattr(response, "headers"):
                raw_header = response.headers.get("retry-after") or response.headers.get("Retry-After")
                if raw_header:
                    try:
                        retry_after = float(raw_header)
                    except (ValueError, TypeError):
                        pass

            if retry_after is not None:
                delay = retry_after
            else:
                # Exponential backoff with full jitter: uniform(0, min(max_delay, base_delay * 2^attempt))
                delay = random.uniform(0, min(60.0, 1.0 * (2**attempt)))

            logger.warning(
                "%s attempt %d failed (%s); retrying in %.1fs",
                func.__name__,
                attempt + 1,
                str(exc)[:300],
                delay,
            )
            time.sleep(delay)

def is_retryable_error(self, exc: Exception) -> bool:
    """Never retry permanent 400 or 401 client errors."""
    if isinstance(exc, (TimeoutError, ConnectionError)):
        return True
    if isinstance(exc, genai_errors.APIError):
        if exc.code in {400, 401}:
            return False
        return exc.code == 429 or (isinstance(exc.code, int) and exc.code >= 500)
    if isinstance(exc, (RateLimitError, APIConnectionError, APITimeoutError, InternalServerError)):
        return True
    if isinstance(exc, APIStatusError):
        if exc.status_code in {400, 401}:
            return False
        return exc.status_code in {429, 500, 502, 503, 504}
    return False
```

### 5. Cost & Token Accounting
Every LLM call returns calculated usage and pricing metadata:
```python
# Track input, output, thought tokens, and USD cost
usage = reply["metadata"]["usage"]  # {"input_tokens": 1200, "output_tokens": 400, "thought_tokens": 150}
cost = reply["metadata"]["cost"]    # {"usd": 0.00028, "input_usd": 0.00012, "output_usd": 0.00016}
```

---

## 5. Cloud Storage & State Integration: GCS + Firestore Dual-Storage Standard

In `my-service`, persistence is split cleanly between **GCS (Blob Payloads)** and **Firestore (Transactional State & Metadata)**.

```
       Client Request
             │
             ▼
  ┌────────────────────────────────────────────────────────┐
  │ Application Service Layer                              │
  └──────────┬─────────────────────────────────┬───────────┘
             │                                 │
             ▼                                 ▼
┌─────────────────────────┐       ┌─────────────────────────┐
│ Google Cloud Storage    │       │ Cloud Firestore         │
│ • Blobs / Large Payloads│       │ • Metadata & Status     │
│ • Transcripts, Audio    │       │ • Multi-tenant hierarchy│
│ • Markdown, JSON bundles│       │ • Stage progress tracking│
│ • BRD Rendered HTML/JSON│       │ • Signal curation atomic│
└─────────────────────────┘       └─────────────────────────┘
```

### 5.1 Dual-Client Architecture: Async vs. Sync
Firestore and GCS provide specific client lifecycles:

```python
# src/App/services/firestore/client.py
from functools import lru_cache
from google.cloud import firestore

@lru_cache(maxsize=1)
def get_firestore_client() -> firestore.AsyncClient:
    """Return shared async Firestore client for FastAPI route event loops."""
    return firestore.AsyncClient(project=GOOGLE_CLOUD_PROJECT, database=FIRESTORE_DB_NAME)

@lru_cache(maxsize=1)
def get_sync_client() -> firestore.Client:
    """Return shared sync Firestore client for worker threads & extraction stages."""
    return firestore.Client(project=GOOGLE_CLOUD_PROJECT, database=FIRESTORE_DB_NAME)
```

- **In Routes**: Use `get_firestore_client()` with `await doc_ref.get()`, `await doc_ref.set()`, or `async for doc in query.stream():`.
- **In Pipeline Workers / Threads**: Use `get_sync_client()` without an event loop.
- **In GCS Client**: Use singleton `get_gcs_client()`. Always acquire object references without immediate download: `target = get_object_reference(bucket, name)`.

### 5.2 Storage Function Naming Standards

Follow strict `verb_noun` naming reflecting the target technology:

| Target | Standard Function Name | Responsibility |
|---|---|
| **GCS** | `upload_bytes(bucket, name, data, content_type, metadata)` | Upload in-memory bytes with metadata tags. |
| **GCS** | `upload_file(bucket, name, path, content_type, metadata)` | Upload local Cloud Run disk file. |
| **GCS** | `delete_objects(bucket, names: list[str]) -> int` | Delete explicit list of object paths — catch `NotFound`, never `blob.exists()` pre-check. |
| **GCS** | `delete_prefix(bucket, prefix: str) -> int` | Delete entire directory hierarchy under prefix. |
| **GCS** | `create_bucket(bucket_name, location)` | Provision organisation bucket. |
| **GCS** | `delete_bucket(bucket_name)` | Teardown organisation bucket. |
| **Firestore** | `get_organisation_project(org_id, project_id)` | Read project record and count artifacts. |
| **Firestore** | `create_project_record(org_id, project_name)` | Write initial active project document. |
| **Firestore** | `update_organisation_project(org_id, project_id, body)` | Partial patch without document recreation. |
| **Firestore** | `delete_project_record(org_id, project_id)` | Delete subcollections and project document. |
| **Firestore** | `check_project_exists(org_id, project_id) -> bool` | Check existence before creating resources. |
| **Firestore** | `update_signal_curation_transactional(...)` | Atomic batch write of curation states. |

> **GCS Deletion Rule:** Always call `blob.delete()` and catch `NotFound` — a two-step `exists()` + `delete()` doubles round-trips for no gain:
> ```python
> try:
>     get_object_reference(bucket, name).delete()
>     removed += 1
> except exceptions.NotFound:
>     pass  # already absent — not an error
> ```

### 5.3 Write, Save, and Update Patterns

#### A. GCS Blob Writes with Run Isolation & Latest Aliases
Always persist runs under unique immutable timestamp prefixes, updating a top-level "latest" alias for UI compatibility:
```python
# Versioned run artifact + latest alias
run_id = datetime.now(timezone.utc).strftime("%Y%m%dT%H%M%SZ")
gcs_run_path = f"{project}/brd/{template_id}/runs/{run_id}/brd.json"
gcs_latest_path = f"{project}/brd/{template_id}/brd.json"

metadata = {"template_id": template_id, "project": project, "artifact": "brd", "run_id": run_id}
upload_bytes(bucket, gcs_run_path, brd_bytes, "application/json", metadata=metadata)
upload_bytes(bucket, gcs_latest_path, brd_bytes, "application/json", metadata=metadata)
```

#### B. Firestore Creation: Atomic Timestamps & Fields
```python
now_dt = datetime.now(timezone.utc)
project_data = {
    "project_name": project_name,
    "project_id": project_name,
    "created_by": created_by,
    "created_at": now_dt,
    "last_updated_at": now_dt,
    "status": "active",
}
await doc_ref.set(project_data)
```

#### C. Firestore Partial Updates: Never Re-create
Never wipe out existing document fields by overwriting with a blank model:
```python
fields_to_update: dict[str, Any] = {}
if body.name is not None and body.name.strip():
    fields_to_update["project_name"] = body.name.strip()
if body.status is not None and body.status.strip():
    fields_to_update["status"] = body.status.strip()

if fields_to_update:
    fields_to_update["last_updated_at"] = datetime.now(timezone.utc)
    await doc_ref.update(fields_to_update)
```

#### D. Firestore Batch Updates & Merging (`BATCH_LIMIT = 400`)
Firestore enforces a hard ceiling of 500 operations per batch. Always chunk updates at `400` and use `merge=True`.

For homogeneous lists of document updates, use standard library `itertools.batched` (Python 3.12+):
```python
import itertools

BATCH_LIMIT = 400

for chunk in itertools.batched(updates, BATCH_LIMIT):
    batch = client().batch()
    for item in chunk:
        batch.set(build_signal_doc_ref(scope, item["signal_id"]), item, merge=True)
    batch.commit()
```

For heterogeneous nested operations (e.g., group write + variable number of member signal writes), count individual operations and flush before `BATCH_LIMIT`:
```python
BATCH_LIMIT = 400
ops = 0
batch = client().batch()
for grp, signals in groups_with_signals:
    batch.set(grp_ref, grp_data, merge=True)
    ops += 1
    if ops >= BATCH_LIMIT:
        batch.commit()
        batch = client().batch()
        ops = 0
    for sig in signals:
        batch.set(sig_ref, sig_data, merge=True)
        ops += 1
        if ops >= BATCH_LIMIT:
            batch.commit()
            batch = client().batch()
            ops = 0

if ops:
    batch.commit()
```

> **CRITICAL:** Never build one batch for all items across nested loops without flushing. Count every `batch.set()` call individually.

### 5.4 Deletion Invariants: GCS Objects First, Firestore Second

```
                       DELETE SEQUENCE
                              │
                              ▼
           ┌─────────────────────────────────────┐
           │ 1. Delete GCS Objects / Folders     │
           └──────────────────┬──────────────────┘
                              │
                              ▼
           ┌─────────────────────────────────────┐
           │ 2. Purge Firestore Subcollections   │
           └──────────────────┬──────────────────┘
                              │
                              ▼
           ┌─────────────────────────────────────┐
           │ 3. Delete Firestore Parent Document │
           └─────────────────────────────────────┘
```

> **The Storage Deletion Invariant:**
> *"Objects first, record second: a record naming objects that are gone is visible and fixable, while objects with no record are invisible and billed forever."*

#### Deleting Subcollections in Firestore
Deleting a Firestore parent document **does NOT** delete nested subcollections. You must explicitly list and delete subcollections before deleting the parent:
```python
async def delete_project_record(organisation_id: str, project_id: str) -> None:
    """Delete a project's Firestore document and all artifacts under it."""
    project_doc_ref = get_project_doc_ref(organisation_id, project_id)

    # 1. Purge subcollections first
    for subcollection in ("documents", "meetings", "signal_curation", "group_curation"):
        async for doc in project_doc_ref.collection(subcollection).list_documents():
            await doc.delete()

    # 2. Delete parent project document
    await project_doc_ref.delete()
    logger.info("Deleted Firestore document for project '%s' in org '%s'", project_id, organisation_id)
```

### 5.5 Rollback & Compensating Transactions

Because GCS and Firestore are separate cloud systems without distributed 2-phase commit, application code must implement **compensating rollbacks**.

#### 1. Creation Rollback (Folder First, Compensate on Record Failure)
```python
async def create_project(organisation_id: str, bucket_name: str, project_id: str) -> None:
    """Create a project's GCS folder and Firestore record with compensating rollback."""
    if await check_project_exists(organisation_id, project_id):
        raise ProjectAlreadyExistsError(project_id)

    # Step 1: Create GCS folder placeholder
    create_new_project_folder(bucket_name=bucket_name, project_id=project_id)

    # Step 2: Attempt Firestore record creation
    try:
        await create_project_record(organisation_id=organisation_id, project_name=project_id)
    except Exception:
        # Compensating rollback: Clean up GCS folder so no orphan storage remains
        delete_project_folder_safe(bucket_name, project_id)
        raise

    logger.info("Created project '%s' for org '%s'", project_id, organisation_id)
```

#### 2. Alias Overwrite Rollback (Backup Previous Latest Version)
When updating an active pointer/alias in GCS (like `brd.json`), snapshot previous bytes. If alias write fails, restore old bytes; if run write fails, clean up newly written paths quietly:
```python
written_paths: list[str] = []
try:
    await write_object(scope.bucket, run_path, brd_bytes)
    written_paths.append(run_path)

    # Snapshot current latest before overwriting
    previous_latest = {
        latest_path: await read_gcs_object_bytes(scope.bucket, latest_path)
    }
    try:
        await write_object(scope.bucket, latest_path, brd_bytes)
    except Exception:
        # Restore previous latest alias on failure
        await restore_gcs_objects(scope.bucket, previous_latest, "Restore latest alias")
        raise
except Exception:
    # Delete newly generated run files quietly
    await delete_gcs_objects_quietly(scope.bucket, written_paths, f"BRD run {run_id}")
    raise
```

#### 3. In-Process Bundle Mutation Rollback
When a service mutates an existing GCS bundle in-place (download → filter → re-upload), snapshot the old bytes **before** the upload. If the re-upload fails, restore from the snapshot:
```python
def overwrite_bundle(scope: Scope, path: str, new_bundle: dict, old_bytes: bytes) -> None:
    """Upload new_bundle to path; restore old_bytes on write failure."""
    new_bytes = json.dumps(new_bundle, indent=2, ensure_ascii=False).encode("utf-8")
    try:
        upload_bytes(scope.bucket, path, new_bytes, JSON_CONTENT_TYPE)
    except Exception:
        # Restore previous bytes so the project is never left with a half-written bundle.
        try:
            upload_bytes(scope.bucket, path, old_bytes, JSON_CONTENT_TYPE)
        except Exception as restore_exc:
            logger.error("%s: failed to restore bundle at %s: %s", scope.project, path, str(restore_exc)[:300])
        raise
```
> **Rule:** Always snapshot before overwriting. Never filter+upload without a restore path.

### 5.6 Storage Observability & Exception Mapping Tables

Map low-level Google Cloud SDK exceptions into actionable domain errors. **Never allow raw Google API stack traces to escape.** Always re-raise as a domain exception:

```python
UPLOAD_ERRORS: dict[type[Exception], str] = {
    google_exceptions.NotFound: "The targeted storage bucket does not exist.",
    google_exceptions.Forbidden: "Write permission denied. Check IAM roles.",
    google_exceptions.PreconditionFailed: "Race condition prevented! File already changed.",
    google_exceptions.RetryError: "Network or Google backend failure.",
    google_exceptions.ServiceUnavailable: "Network or Google backend failure.",
}

def upload_blob_data(target: Any, name: str, send) -> None:
    try:
        send()
    except tuple(UPLOAD_ERRORS) as exc:
        msg = UPLOAD_ERRORS[type(exc)]
        logger.error("%s upload to GCS failed: %s", name, msg)
        raise DocumentStorageError(msg) from exc   # ← ALWAYS wrap; never bare raise
    except Exception as exc:
        logger.error("%s upload to GCS failed: unexpected error: %s", name, str(exc)[:300])
        raise DocumentStorageError("Unexpected upload failure") from exc

    logger.info("%s uploaded to GCS", name)
```

> **Service Layer Rule:** Service modules (`services/firestore/`, `services/gcs/`) MUST NEVER import or raise `fastapi.HTTPException`. All domain errors must use the hierarchy in `exceptions.py` (`NotFoundError`, `ServiceError`, `ConflictError`, `ValidationError`). The global exception handlers in `main.py` map these to the correct HTTP status codes automatically.

---

## 6. Root-Cause Bug Fixing

Fix bugs at their origin, not at individual symptoms.

### The 6-Step Process
1. **Identify Root Cause**: Trace where invalid data or corrupt state originates.
2. **Trace All Callers**: Use `grep_search` across the repository.
3. **Apply One Shared Fix**: Fix the shared provider or add an authoritative guard at the source.
4. **Avoid Multiple Caller Patches**: Do NOT patch 5 callers when fixing 1 provider solves all.
5. **Keep the Diff Minimal**: Change only lines required to eliminate defect and prevent regression.
6. **Verify End-to-End**: Run automated tests or add a reproduction test.

---

## 7. Function Naming Conventions & Taxonomy

Function names in App must communicate exact intent using standard **`verb + noun`** semantics that align with the system layer and operational boundary.

### 7.1 Layer-by-Layer Verb Taxonomy

| Layer | Canonical Verbs | Responsibility & Guarantees | Real Codebase Examples |
|---|---|---|---|
| **In-Memory Construction** | `build_` | Constructs data structures, schemas, CSV/HTML representations, or path strings entirely in memory. **Never performs network, disk, or database I/O.** | `build_brd()`, `build_signals_csv()`, `build_all_document_paths()`, `build_canonical_signal()`, `build_speaker_map()`, `build_windows()` |
| **Data Retrieval** | `get_`, `list_` | `get_` retrieves a single entity, snapshot, or reference. `list_` queries a collection. **Read-only; never mutates state.** | `get_organisation()`, `get_project()`, `get_artifact()`, `get_object_reference()`, `list_projects()`, `list_documents()`, `list_meetings()` |
| **Validation & Guards** | `validate_` | Inspects untrusted payloads, extensions, or model outputs against schemas/contracts. Raises domain exceptions or returns validation error messages. | `validate_signals()`, `validate_signal()`, `validate_file_signature()`, `validate_media_extension()`, `validate_document_extension()` |
| **Data Normalization** | `normalize_` | Canonicalizes formatting (lowercasing, trimming, regex sanitization, or $L_2$ vector normalization) without altering underlying semantics. | `normalize_organisation_id()`, `normalize_cosine()`, `normalize_curation_status()`, `normalize_user_mapping()` |
| **Calculations & Math** | `calculate_` | Executes mathematical, scoring, or pricing algorithms. Pure functions. | `calculate_cosine_similarity()`, `calculate_jaccard_similarity()`, `calculate_llm_price()` |
| **State Inspection** | `check_`, `is_` | Evaluates a condition and returns a boolean (`True`/`False`). Zero side effects. | `check_project_exists()`, `check_stage_completed()`, `check_gcs_object_exists()`, `is_mostly_bold()` |
| **Information Extraction** | `extract_` | Parses structured signals, headings, or trees from unstructured documents, transcripts, or LLM responses. | `extract_signals()`, `extract_window_signals()`, `extract_template_schema()`, `extract_docx_schema()`, `extract_utterances()` |
| **Format Conversion** | `convert_`, `transcribe_` | Transforms data from one file format or encoding to another. | `convert_to_markdown()`, `convert_to_wav()`, `transcribe_audio()` |
| **Pipeline Orchestration** | `run_`, `register_`, `sync_` | Coordinates multi-stage execution pipelines, initializes tracking manifests, or synchronizes state across stages. | `run_extraction()`, `run_single_document_extraction()`, `run_single_meeting_extraction()`, `register_documents()`, `sync_source_signals()` |
| **GCS Cloud Storage** | `upload_`, `delete_` | Writes memory bytes or local disk files to Google Cloud Storage blobs, or purges cloud objects. | `upload_bytes()`, `upload_file()`, `delete_objects()`, `delete_prefix()`, `create_bucket()`, `delete_bucket()` |
| **Firestore Persistence** | `create_..._record`, `update_..._record`, `delete_..._record` | Mutates documents and collections in Cloud Firestore. Use `_record` suffix for record operations to distinguish from business services. | `create_project_record()`, `delete_project_record()`, `create_document_record()`, `update_document_stage()` |
| **Job Queueing** | `queue_` | Enqueues background tasks into async worker pools. | `queue_pending_meetings()`, `queue_uploaded_meeting()` |

### 7.2 Disallowed Naming Anti-Patterns (The "Do Not Mangle" Rules)

1. **NO Stuttering / Double-Verb Prefixes**:
   - ❌ `validate_validate_media_extension` ──► ✅ `validate_media_extension`
   - ❌ `process_process_register_meetings` ──► ✅ `register_meetings`
   - ❌ `validate_and_validate_and_normalize_status` ──► ✅ `validate_and_normalize_curation_status`
   - ❌ `_upget_curation_data` ──► ✅ `_upload_curation_data`

2. **NO Verb-Chaining / Hybrid Frankennames**:
   - ❌ `delete_build_all_meeting_paths` ──► ✅ `delete_meeting_objects`

3. **NO Vague Single Words**:
   - ❌ `do()`, `data()`, `helper()`, `handle()`, `manage()` ──► Use specific `verb_noun` pairs.

4. **NO Artificial `_endpoint` or `_route` Suffixes**:
   - ❌ `create_project_endpoint`, `delete_organisation_endpoint`
   - Router functions should use idiomatic REST action names (`create_project`, `delete_organisation`, `list_projects`). Use qualified namespace imports (see Section 10.1) to avoid shadowing.

---

## 8. Function Design & Complexity Limits

- Target **5-second comprehension**.
- Functions should ideally be **20 to 50 lines**. If exceeding 50 lines, extract descriptive supporting functions.
- Use early guard clauses to flatten nesting.
- No chained dictionary gets (`data.get("a", {}).get("b", {}).get("c")`). Unpack into clear intermediate variables.

---

## 9. Docstrings & Comments

- **Docstring Rule**: Every public function requires a concise imperative docstring: `"""Extract validated signals from a transcript."""`.
- **Comment Rule**: Comments explain **WHY**, never **WHAT**.
  - BAD: `# Filter signals where status is approved`
  - GOOD: `# Preserve original ordering because downstream BRD template matching depends on it.`
- Delete commented-out dead code immediately.

---

## 10. FastAPI Architecture & Thin Routers

Routers orchestrate; they never contain business workflows or raw cloud SDK calls.

### 10.1 Avoiding Name Collisions: The Qualified Namespace Import Rule

When an HTTP route handler has the same natural name as a service or store function (e.g., route `delete_project` calls `services.projects.delete_project`):

- **DO NOT** mangle the router function with `_endpoint` or `_route` suffixes.
- **DO NOT** invent forced synonyms like `purge_...` or `remove_...` solely to avoid shadowing.
- **DO** import the service module with a qualified namespace alias:

```python
# Preferred & idiomatic:
from src.App.services import projects as project_service
from src.App.services.firestore import organisations as org_store

@router.post("/projects", status_code=201, tags=["Projects"])
async def create_project(org: KnownOrganisation, body: ProjectCreate) -> dict[str, Any]:
    """Create a new project under the specified organisation."""
    await project_service.create_project(org.organisation, org.bucket, project_id)
    ...

@router.delete("/projects/{project_id}", tags=["Projects"])
async def delete_project(scope: KnownOrganisationProject) -> dict[str, Any]:
    """Permanently delete a project and its GCS objects."""
    await project_service.delete_project(scope.organisation, scope.bucket, scope.project)
    ...
```

### 10.2 Endpoint Execution Flow:
1. Receive validated Pydantic model and annotated path params (`KnownOrganisationProject`).
2. Wrap synchronous or blocking operations in `await asyncio.to_thread(service_func, ...)`.
3. Catch domain exceptions and map to HTTP status codes.
4. Return response dictionary or Pydantic model.

```python
@router.get("/projects/{project_id}/signals", tags=["Projects"])
async def get_project_signals(
    scope: KnownOrganisationProject,
    limit: int = 100,
    offset: int = 0,
) -> dict[str, Any]:
    """Retrieve filtered and paginated signals for a project."""
    bundle = await asyncio.to_thread(get_project_signals_bundle, scope)
    return get_filtered_signals(bundle, limit=limit, offset=offset)
```

---

## 11. FastAPI Error Handling & Exception Hierarchy

Follow the 4-tier hierarchy rooted in `BaseDomainError`:

```python
# src/App/exceptions.py
class BaseDomainError(Exception):
    def __init__(self, *args: Any, operation: str | None = None) -> None:
        super().__init__(*args)
        self.message: str = str(args[0]) if args else ""
        self.operation: str | None = operation

class NotFoundError(BaseDomainError): ...     # Mapped to 404
class ServiceError(BaseDomainError): ...      # Mapped to 503
class ConflictError(BaseDomainError): ...     # Mapped to 409
class ValidationError(BaseDomainError): ...   # Mapped to 400 / 422
```

### Route-Level Error Catching Order:
```python
context = f"Create project '{body.name}'"
try:
    return await create_project_service(scope, body)
except HTTPException:
    raise  # Preserve existing HTTP exceptions
except NotFoundError as exc:
    logger.warning("%s failed: %s", context, str(exc)[:300])
    raise HTTPException(status_code=404, detail="Not found") from exc
except ServiceError as exc:
    logger.error("%s failed: %s: %s", context, type(exc).__name__, str(exc)[:300])
    raise HTTPException(status_code=503, detail="Service currently unavailable") from exc
except Exception as exc:
    logger.exception("Unexpected error in %s: %s", context, str(exc)[:300])
    raise HTTPException(status_code=500, detail="Internal server error") from exc
```

---

## 12. Logging Standards

- Standard instantiation: `logger = get_logger(__name__, level="INFO")`.
- Always define an operation `context` string: `context = f"Generate BRD for {scope.project}"`.
- **Bounded Error Rule**: Always truncate error representations: `str(exc)[:300]`.
- **Never Log Secrets**: Omit API keys, tokens, signing certificates, and client passwords.

---

## 13. File & Module Layout Template (The House Pattern)

Every module adheres to this structure:

```python
"""
src/App/routers/projects.py :: Project lifecycle management API endpoints.

request ──► scope dependency ──► service layer ──► GCS + Firestore

Public:
    router
"""

from __future__ import annotations

# ── Standard library ──────────────────────────────────────────────
import asyncio
import json
from typing import Any

# ── Third-party imports ───────────────────────────────────────────
from fastapi import APIRouter, HTTPException

# ── Internal imports ──────────────────────────────────────────────
from src.App.exceptions import NotFoundError, ServiceError
from src.App.logger_factory import get_logger
from src.App.routers.dependencies import KnownOrganisationProject
from src.App.types import CanonicalSignal

# ── Module-level constants ─────────────────────────────────────────
logger = get_logger(__name__, level="INFO")
router = APIRouter()

# =============================================================================
# MAIN
# =============================================================================

@router.get("/projects/{project_id}", tags=["Projects"])
async def get_project(scope: KnownOrganisationProject) -> dict[str, Any]:
    """Retrieve basic information of a project."""
    return await get_organisation_project(scope.organisation, scope.project)

# =============================================================================
# SUPPORTING FUNCTIONS
# =============================================================================

def format_summary(signals: list[CanonicalSignal]) -> dict[str, Any]:
    """Build summary totals."""
    return {"count": len(signals)}

# ── Backward compatibility aliases ──────────────────────────────────
# (Preserve legacy function names when refactoring)
```

---

## 14. AI & LLM Engineering: The 8 Production Invariants

1. **The Model Emits Intent; Your Application Executes & Validates**: The LLM never writes directly to databases or executes external mutations unvetted.
2. **Bound Every Loop, Call, and Concurrency Channel**: `max_iterations`, timeouts (`httpx.Timeout(30.0)`), and worker bounds (`max_workers=4`).
3. **Pydantic at Boundaries; TypedDict Inside Pipelines**: Never pass heavy Pydantic models between internal stages.
4. **Cache the Stable Prefix**: Keep system prompts, schema instructions, and few-shot examples at the very start of the prompt to maximize KV cache reuse.
5. **Normalize at Index Time**: Pre-normalize embedding vectors ($L_2$ norm = 1.0) so cosine similarity reduces to a fast dot product.
6. **Always Inspect `finish_reason`**: Detect mid-sentence truncation (`"max_tokens"` / `"length"`).
7. **Errors are Data for LLMs; Handled Tables for Callers**: Return tool execution errors as text to the model for self-correction; sanitize client-facing API responses.
8. **Evals Over Vibes; In-Memory Fakes in Tests**: Never make live LLM or cloud calls in unit tests.

---

## 15. LLM JSON Parsing & Defensive Extraction

Never assume valid JSON shape:

```python
def extract_signals_from_response(response_content: object) -> list[dict[str, Any]]:
    """Extract signals from LLM response, stripping markdown fences and verifying shape."""
    if isinstance(response_content, dict):
        return response_content.get("signals", [])

    raw_text = str(response_content or "").strip()
    if raw_text.startswith("```"):
        raw_text = raw_text.removeprefix("```json").removeprefix("```").removesuffix("```").strip()

    try:
        parsed = json.loads(raw_text)
    except Exception as exc:
        logger.error("Failed to decode JSON from signal response: %s", str(exc)[:200])
        return []

    if isinstance(parsed, dict):
        signals = parsed.get("signals")
        return signals if isinstance(signals, list) else []
    if isinstance(parsed, list):
        return parsed
    return []
```

---

## 16. Embeddings & Vector Search Patterns

In `src/App/signal_review/similarity.py` and `src/App/services/embeddings/embedder.py`:

```python
import math

def calculate_cosine_similarity(left: list[float], right: list[float]) -> float:
    """Compute cosine similarity between two float vectors."""
    dot = sum(u * v for u, v in zip(left, right))
    norm = math.sqrt(sum(u * u for u in left) * sum(v * v for v in right))
    return max(-1.0, min(1.0, dot / norm)) if norm else 0.0

def normalize_cosine(cosine: float) -> float:
    """Normalize cosine similarity from [-1, 1] to [0, 1] for fair composite combination."""
    return max(0.0, min(1.0, (cosine + 1.0) / 2.0))
```

### Invariants for Vector Search:
1. **Tuple-Keyed Embedding Cache (`_EMBEDDING_CACHE`)**:
   Cache generated vectors with `(text, model)` tuple keys in `TextEmbedder` for instant $O(1)$ lookups, bypassing redundant model inference across identical signal texts or prompt chunks.
2. **Normalize at Index Time**:
   Pre-normalize embedding vectors ($L_2$ norm = 1.0) upon ingestion (`math.hypot`). Cosine similarity then simplifies to a fast BLAS dot product: `u @ v`.
3. **Partition First**:
   Group candidates by type/area before pairwise combinations to avoid wasteful $O(N^2)$ cross-type comparisons.
4. **Top-K with `np.argpartition`**:
   Use `np.argpartition` ($O(n)$) for large vector collections rather than fully sorting entire corpora ($O(n \log n)$).
5. **Hybrid Similarity Formula**:
   Combine token set Jaccard overlap with embedding cosine similarity:
   `composite = (JACCARD_WEIGHT * jaccard) + (EMBEDDING_WEIGHT * norm_cosine)`

---

## 17. Code Cleanup Priority Classification

| Priority | Scope | Actions |
|---|---|---|
| **T1 — Safe Deletes** | Dead code | Delete unused functions, remove unused imports, prune abandoned scripts. |
| **T2 — Quick Fixes** | Bug & lint repairs | Correct missing error guards, fix type annotations, sanitize unbounded logs (`[:300]`). |
| **T3 — Focused Refactors** | Complexity reduction | Break down functions >50 lines, eliminate duplicate filtering, convert dictionaries to `TypedDict`. |
| **T4 — Architectural Changes** | System restructuring | Schema changes, routing overhauls. (Requires user confirmation). |

---

## 18. Testing Standards

- **In-Memory Fakes**: Test against `fake_firestore` and `fake_gcs` fixtures defined in `tests/conftest.py`.
- **Async Boundary Verification**: Test that blocking calls in async routes delegate to `asyncio.to_thread` (`tests/test_async_boundaries.py`).
- **No Live API Calls**: Always patch or mock `LLMClient` and cloud endpoints in automated test runs using `FakeLLM` or test doubles.

---

## 19. Pre-Flight Quality Checklist

Before declaring any Python/FastAPI task complete:

- [ ] **YAGNI & Sabs-Style**: Applied the ladder. No speculative code, zero unneeded dependencies.
- [ ] **Containers & Performance**:
  - [ ] `set` for all dedup and membership checks ($O(1)$ vs $O(n)$) and resumable pipelines (`incoming - already_processed`).
  - [ ] `.get(key, default)` when keys may be absent; `[]` only when absence is an intentional bug.
  - [ ] `(text, model)` tuple keys used for embedding caches.
  - [ ] Maximum 1 level of comprehension nesting; beyond that, explicit loops.
  - [ ] `collections.defaultdict(list)` and `collections.Counter` instead of `.setdefault(k, []).append()` boilerplate.
- [ ] **Functions & Defaults**:
  - [ ] **Never** mutable default arguments (`def f(x=None)`).
  - [ ] Passed args through with `*args, **kwargs`. Decorated wrappers with `@functools.wraps`.
  - [ ] Used `@functools.lru_cache` for deterministic functions.
- [ ] **Iterators & Streaming**:
  - [ ] `itertools.batched` used for all stream chunking and batch sizes.
  - [ ] Generators (`yield`, `(...)`) favored for large data streams without loading full corpora into memory.
- [ ] **Data Structure Triad & Validation**:
  - [ ] Pydantic v2 `BaseModel` at boundaries (`data_models.py`), `TypedDict(total=False)` for pipeline data, frozen `@dataclass` for scopes.
  - [ ] `Field(description="...")` written as clear instructions for LLM extraction schemas.
  - [ ] `model_validate_json()` used instead of `json.loads` + `model_validate()`.
- [ ] **Async & Concurrency**:
  - [ ] Concurrency strictly bounded with `asyncio.Semaphore(max_concurrency)`.
  - [ ] **Never** blocking calls (`time.sleep`, `requests.get`) inside async loops; used `httpx.AsyncClient` or `asyncio.to_thread`.
  - [ ] `asyncio.TaskGroup` used when sibling failure requires cancellation.
- [ ] **Resilience & Retries**:
  - [ ] Caught explicit `RETRYABLE_EXCEPTIONS` only (never bare `except:` or `except Exception:` in retry loops).
  - [ ] **Never** retried HTTP 400 or 401 client errors.
  - [ ] Exponential backoff with **full jitter** (`random.uniform(0, min(max_delay, base_delay * 2^attempt))`).
  - [ ] Upstream `Retry-After` header inspected and respected.
- [ ] **GCS + Firestore Invariants**:
  - [ ] Deletion order: GCS objects deleted FIRST, Firestore record deleted SECOND.
  - [ ] Firestore subcollections explicitly purged before parent document deletion.
  - [ ] Creation rollback: GCS folder deleted if Firestore record creation fails.
  - [ ] Firestore batch writes chunked at `400` with `merge=True` (`itertools.batched`).
  - [ ] Dual clients: `AsyncClient` in routes, `Client` (sync) in background workers.
- [ ] **LLM Instantiation & Caching**:
  - [ ] Used `LLMClient` with `(PROVIDER, MODEL)` tuple from `config.py`. Tracked tokens and USD pricing.
  - [ ] Static system prompt prefix cached; dynamic variables never placed in cacheable headers.
- [ ] **LLM Defensive Parsing & Truncation**:
  - [ ] Markdown fences stripped, JSON decoding wrapped with fallback.
  - [ ] Inspected `finish_reason` / `stop_reason == "max_tokens"` to prevent silent truncation.
- [ ] **Naming**: Strict `verb_noun` naming. No vague function names (`process()`, `handle()`).
- [ ] **Function Design**: Functions are 20-50 lines, linear, and understandable in 5 seconds.
- [ ] **Docstrings & Comments**: Concise imperative docstrings for public functions. Comments explain WHY, not WHAT.
- [ ] **Thin Routers**: Routers only handle input validation, dependency resolution, and response mapping.
- [ ] **Async Event Loop Protection**: Blocking sync calls wrapped in `await asyncio.to_thread(...)`.
- [ ] **Error Hierarchy**: Handled `NotFoundError` (404), `ServiceError` (503), `ConflictError` (409). `HTTPException` re-raised.
- [ ] **Observability**: Logs include operation `context` and bounded error text (`str(exc)[:300]`). No secrets logged.
- [ ] **Module Structure**: Follows house layout with ASCII dataflow header and comment banners.
- [ ] **Verification**: Verified with automated tests or runnable reproduction. In-memory fakes (`fake_firestore`, `fake_gcs`), no live LLM/cloud calls in tests.

---

## 20. The Golden Rule

> **Write the least amount of code that correctly solves the problem.**
>
> Boring, explicit, predictable code is vastly superior to clever, abstract code.
> Keep routers thin, types strict, exceptions centralized, logs contextual, dual-storage operations atomic with rollbacks, and AI interactions strictly bounded.


