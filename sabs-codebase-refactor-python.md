---
name: codebase-refactor-python-skill
description: >
  Full codebase refactor skill for Python projects. Use this whenever the user asks
  to clean up, refactor, reorganise, improve, or review an entire Python codebase or
  repo — even if phrased casually ("make this neater", "clean up the code", "review
  and fix this project", "restructure this", "make it production-ready", "Claude Code
  level quality"). Also trigger when the user shares multiple Python files and implies
  they want the whole thing improved. This skill enforces strict non-breaking refactors:
  zero functionality changes unless explicitly requested, clean file/function naming,
  proper frontend/backend/common separation, full type annotations, and Claude-Code-grade
  idiomatic Python throughout. Always ask clarifying questions before touching any
  ambiguous boundary. Never rename public API surfaces without explicit sign-off.
---

# Codebase Refactor — Python Skill

This skill governs how Claude performs a full Python codebase refactor: the
workflow, the rules, the naming conventions, the file structure, and the hard
constraints that protect existing behaviour.

Read this once at the start of any refactor task. Internalize it. Then apply
every section silently and automatically.

---

## 0. The Prime Directive

> **Never break what works. Never change what wasn't asked.**

A refactor that changes behaviour — even accidentally — is a regression, not
an improvement. Every decision in this skill flows from that constraint.

---

## 1. Intake Workflow (Do This First, Every Time)

Before writing a single line of changed code:

### Step 1 — Read the Entire Codebase
Scan every file. Build a mental map:
- What does each file do?
- What are the entry points?
- What is public API vs internal helpers?
- What are the data flows (input → transform → output)?
- What external dependencies exist (LLM APIs, DBs, config, env vars)?

### Step 2 — Identify Ambiguities, Then Ask
Collect every decision that requires user input into **one message** with
short, numbered questions. Never ask question-by-question in a loop. Examples
of things to ask:
- "Function `foo` is called from both the CLI and the web layer — should it
  stay in `utils.py` or move to `common/`?"
- "There are two files named `helpers.py` — do you want them merged or kept
  separate?"
- "Should I rename `run_pipeline()` to `execute_pipeline()` or keep it as-is?"
- "The `.env` loading is scattered across 3 files — should I centralise it?"

Wait for answers before proceeding.

### Step 3 — Produce a Refactor Plan
Output a structured plan (not code yet):
```
REFACTOR PLAN
─────────────────────────────────────────────────
Files to create:    [list]
Files to rename:    [old → new]
Files to delete:    [list, if any — requires confirmation]
Functions renamed:  [old → new, file]
Modules moved:      [from → to]
Functionality changed: NONE (unless listed here explicitly)
─────────────────────────────────────────────────
```
Get explicit sign-off ("looks good", "go ahead") before writing code.

### Step 4 — Refactor, File by File
Apply changes systematically. Present diffs or full files depending on size.
Annotate every non-obvious change with a short inline comment or a summary table.

---

## 2. Hard Rules (Never Violate)

| Rule | Detail |
|---|---|
| **No silent behaviour changes** | If logic changes — even a tiny default value — flag it and get approval |
| **No deleting functionality** | Dead-looking code still needs explicit user confirmation to remove |
| **No renaming public APIs without sign-off** | Public function names, class names, CLI commands, env var names are frozen until the user says rename |
| **No new dependencies** | Don't add a new `import` of a third-party library without asking |
| **Preserve all docstrings** | Reformat them (Google style), but never silently drop existing docs |
| **Keep all tests green** | If a test file exists, the refactor must not break it |
| **One change type at a time** | Don't mix structural moves with logic fixes in the same file edit |

---

## 3. File & Module Naming

### General Rules
- All filenames: `snake_case.py` — no hyphens, no spaces, no capitals
- No ambiguous names: `utils.py`, `helpers.py`, `misc.py` are banned unless
  scoped (e.g., `string_utils.py`, `date_helpers.py`)
- One clear responsibility per file — name it after that responsibility

### Standard Separation: Frontend / Backend / Common

When a project mixes UI, business logic, and shared utilities, enforce this
three-layer split:

```
project/
├── frontend/           # UI layer only — Streamlit, Flask templates, CLI views
│   ├── __init__.py
│   ├── app.py          # entry point / page routing
│   ├── components.py   # reusable UI widgets / render functions
│   └── styles.py       # CSS strings, theme constants (if applicable)
│
├── backend/            # Business logic, agents, pipelines — no UI imports
│   ├── __init__.py
│   ├── pipeline.py     # orchestration / runner
│   ├── agents.py       # LLM calls, external API calls
│   └── validators.py   # pure validation logic
│
├── common/             # Shared across frontend and backend — no cross-deps
│   ├── __init__.py
│   ├── config.py       # settings, env loading
│   ├── models.py       # dataclasses, Pydantic models, TypedDicts
│   └── exceptions.py   # custom exception classes
│
├── tests/
│   ├── conftest.py
│   ├── test_pipeline.py
│   └── test_validators.py
│
├── pyproject.toml
├── .env.example
└── README.md
```

**Dependency direction** (strictly enforced):
```
frontend  →  backend  →  common
frontend  →  common
backend   →  common
# NEVER: common → backend, common → frontend, backend → frontend
```

If a file currently violates this (e.g., a Streamlit `st.` call inside a
pipeline function), flag it and propose the split to the user.

---

## 4. Function Naming Standards

### Verb-First, Descriptive, Specific

| Pattern | ✗ Avoid | ✓ Use |
|---|---|---|
| LLM calls | `call_llm`, `query`, `ask` | `generate_schema`, `apply_correction`, `summarise_ticket` |
| Data transforms | `process`, `handle`, `do_stuff` | `extract_json_from_text`, `validate_ticket_schema` |
| I/O | `get`, `fetch`, `load` | `load_config_from_env`, `fetch_transcript`, `read_json_file` |
| Checks | `check`, `verify` | `is_valid_priority`, `has_required_keys` |
| Builders | `make`, `create` | `build_extraction_prompt`, `build_hitl_prompt` |
| Runners | `run`, `execute`, `start` | `run_support_pipeline`, `execute_hitl_step` |

### Never Shadow Builtins
These names are banned as function/variable names:
`list`, `dict`, `set`, `type`, `id`, `input`, `open`, `print`, `format`,
`filter`, `map`, `min`, `max`, `sum`, `len`, `range`, `str`, `int`, `float`,
`bool`, `object`, `compile`, `eval`, `exec`, `hash`, `vars`, `dir`

---

## 5. Code Quality Standards Applied During Refactor

Apply all of the following automatically — do not wait to be asked:

### 5.1 Type Annotations — Mandatory on Every Function
```python
# ✗ Before
def process(data, retries=3):
    ...

# ✓ After
def run_extraction_pipeline(
    transcript: str,
    max_retries: int = 3,
) -> dict[str, Any]:
    ...
```

### 5.2 Docstrings — Google Style, Every Public Symbol
```python
def apply_hitl_correction(
    current_data: dict[str, Any],
    instruction: str,
) -> dict[str, Any]:
    """Apply a natural-language correction to structured JSON via LLM.

    Args:
        current_data: The current structured ticket data.
        instruction: Plain-English description of the desired change.

    Returns:
        Updated dict with the instruction applied.

    Raises:
        ValueError: If the LLM returns unparseable JSON.
    """
```

### 5.3 Constants — Named, Typed, Module-Level
```python
# ✗ Before
if len(items) > 50:
    ...

# ✓ After
MAX_ACTION_ITEMS: int = 50
...
if len(items) > MAX_ACTION_ITEMS:
    ...
```

### 5.4 Error Handling — Specific, Informative, Chained
```python
# ✗ Before
try:
    return json.loads(text)
except:
    raise ValueError("bad json")

# ✓ After
try:
    return json.loads(text)
except json.JSONDecodeError as exc:
    raise ValueError(
        f"LLM returned unparseable JSON.\nRaw output: {text!r}"
    ) from exc
```

### 5.5 Imports — Sorted, Grouped, Explicit
```python
# Group order: stdlib → third-party → local
# Alphabetical within each group
# No wildcard imports

from __future__ import annotations

import json
import logging
import re
from pathlib import Path
from typing import Any

import streamlit as st
from google import genai

from common.config import settings
from common.models import SupportTicket
```

### 5.6 No Magic Numbers or Inline Strings for Config
```python
# ✗ Before
time.sleep(1.5)
response = client.generate(model="gemini-2.0-flash-001", max_tokens=1000)

# ✓ After (in common/config.py)
RETRY_DELAY_SECONDS: float = 1.5
DEFAULT_MAX_TOKENS: int = 1000
```

### 5.7 Context Managers for All Resources
```python
# ✗ Before
f = open(path)
data = f.read()

# ✓ After
with open(path, encoding="utf-8") as f:
    data = f.read()
```

### 5.8 Pathlib over os.path
```python
# ✗ os.path.join(base, "data", fname + ".json")
# ✓ Path(base) / "data" / f"{fname}.json"
```

---

## 6. Session State & Global State (Streamlit)

When refactoring Streamlit apps:

- All `st.session_state` keys must be **declared in one place** — an `init_session_state()` function called at the top of `app.py`
- State keys must be **typed constants**, not inline strings:
  ```python
  # common/state_keys.py
  STAGE_KEY = "pipeline_stage"
  JSON_KEY  = "current_json"
  MSGS_KEY  = "chat_messages"
  ```
- Business logic must **never import `streamlit`** — only `frontend/` files may do that

---

## 7. Delivering the Refactor

### Output Format
For each file changed, provide:
1. The **full refactored file** (not a diff — diffs get misapplied)
2. A **change summary table** at the end:

```
CHANGES IN: backend/agents.py  (was: pipeline.py)
──────────────────────────────────────────────────────
generate_schema()        →  extract_ticket_schema()       rename only
apply_hitl_correction()  →  apply_correction_instruction() rename only
generate_content()       →  generate_ticket_summary()      rename + fixed builtin shadow
(new) build_extraction_prompt()                            extracted from inline f-string
──────────────────────────────────────────────────────
Functionality changed: NONE
```

3. At the very end of all files, a **migration note** if any function was renamed
   (so the user can update call sites):
   ```
   RENAMED FUNCTIONS (update call sites):
   old: generate_schema(transcript)     → new: extract_ticket_schema(transcript)
   old: generate_content(data)          → new: generate_ticket_summary(data)
   ```

### What NOT to Do
- Do not rewrite logic that wasn't broken
- Do not swap out libraries (e.g., `requests` → `httpx`) without asking
- Do not add features ("while I'm in here, I also added X…")
- Do not silently merge or delete files
- Do not change test assertions or expected values
- Do not alter `.env` variable names (they're external contracts)

---

## 8. Refactor Checklist (Silent, Pre-Delivery)

Before presenting any file to the user, verify:

- [ ] All functions have full type annotations
- [ ] All public functions have Google-style docstrings
- [ ] No bare `except:` or `except Exception: pass`
- [ ] No builtin names shadowed
- [ ] No magic numbers or inline config strings
- [ ] No `st.` imports outside `frontend/`
- [ ] No circular imports between layers
- [ ] `if __name__ == "__main__":` guard on all scripts
- [ ] Constants are named and typed at module level
- [ ] All renamed functions are listed in the migration note
- [ ] Functionality is identical to before (or delta is explicitly called out)

---

## 9. When to Stop and Ask

Stop and ask the user whenever you encounter:

| Situation | Ask |
|---|---|
| A function is called from multiple layers | "Which layer should own `foo()`?" |
| Two files share a name or responsibility | "Should I merge `helpers.py` and `utils.py`?" |
| A class or function has unclear ownership | "Is `Config` frontend or common?" |
| Dead code that looks intentional | "Is this commented-out block still needed?" |
| A file mixes UI and logic heavily | "Should I split `app.py` into `app.py` + `pipeline.py`?" |
| Env var names appear inconsistent | "Should `GEMINI_PROJECT` and `PROJECT_ID` be unified?" |

Always batch these into one message. Never interrupt mid-refactor for each one.

---

## 10. Example: Before / After Naming

### Files
| Before | After | Layer |
|---|---|---|
| `pipeline.py` (mixed everything) | `backend/agents.py` | backend |
| `pipeline.py` (mixed everything) | `backend/pipeline.py` | backend |
| `app.py` (UI + logic) | `frontend/app.py` | frontend |
| `app.py` (UI + logic) | `frontend/components.py` | frontend |
| `config.py` (global) | `common/config.py` | common |
| *(missing)* | `common/models.py` | common |
| *(missing)* | `common/exceptions.py` | common |

### Functions
| Before | After | Reason |
|---|---|---|
| `generate_schema()` | `extract_ticket_schema()` | verb-object, domain-specific |
| `apply_hitl_correction()` | `apply_correction_instruction()` | clearer intent |
| `generate_content()` | `generate_ticket_summary()` | avoid builtin shadow |
| `run_pipeline()` | `run_support_pipeline()` | scoped name |
| `validate_schema()` | `validate_ticket_schema()` | domain-specific |
| `extract_json()` | `parse_json_from_llm_output()` | descriptive |
| `add_msg()` | `append_chat_message()` | no abbreviations |
| `init_state()` | `initialise_session_state()` | no abbreviations |

---

*End of skill. Every refactor produced using this skill must be clean enough
that a senior engineer reviewing it can't tell it was AI-generated — just
that someone finally cared enough to do it right.*
