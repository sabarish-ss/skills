---
name: create-flowchart
description: Generates clean, publication-grade ChatGPT-style Unicode flowcharts and decision trees for any architecture, logic, or workflow, automatically saving to the user-specified directory or defaulting to docs/flowchart/<name>.md.
---

# Universal Unicode Flowchart & Decision Tree Generator

## Overview

A specialized documentation and systems visualization skill that transforms user requests, complex logic, software architectures, algorithms, and business processes into publication-grade, ChatGPT-style Unicode flowcharts.

It eliminates messy, unaligned ASCII art and fragile external image dependencies by utilizing crisp, monospaced Unicode box-drawing characters with balanced spacing and branching logic.

---

## When to Activate

- When the user asks to "make a flowchart", "create a flowchart", "draw decision tree", "visualize this process", or "diagram this workflow".
- When designing or documenting multi-stage pipelines, state transitions, API lifecycles, authentication flows, or error recovery logic.
- Trigger phrases: `create-flowchart`, `make a flowchart`, `draw flowchart`, `unicode flowchart`, `diagram this workflow`, `visualize decision tree`.

---

## File Persistence Contract

Every generated flowchart **must** be persisted to disk:

1. **User-Defined Destination**: If the user provides a custom path or folder (e.g. `architecture/auth-flow.md`), save directly to that location.
2. **Default Destination**: If no destination is specified, save automatically to:
   ```text
   docs/flowchart/<kebab-case-topic-name>.md
   ```
   *(Parent directories must be created automatically if they do not exist).*
3. **Dual Delivery**: Always present the rendered Unicode diagram directly in the chat response inside a fenced code block (` ```text ... ``` `), followed by a clickable markdown link to the saved file (`[filename.md](file:///path/to/file.md)`).

---

## ChatGPT-Style Unicode Design Standards

All flowcharts must strictly adhere to the following visual rules:

### 1. The Monospace Box-Drawing Palette

Use standard Unicode box-drawing and directional glyphs:
- **Horizontal & Vertical Lines**: `─`, `│`
- **Box Corners**: `┌`, `┐`, `└`, `┘`
- **Tees & Junctions**: `┬` (top tee), `┴` (bottom tee), `├` (left tee), `┤` (right tee), `┼` (cross)
- **Directional Arrows**: `▼`, `▲`, `►`, `◄`, `──►`, `◄──►`
- **Status Markers**: `✔` (success/pass), `✖` (fail/halt), `●` (entry/terminal point)

### 2. Strict Monospace Alignment & Centering
- Every box, line, and connector must align on exact vertical columns.
- Text within boxes must have symmetric horizontal padding (`│  Label Content  │`).
- Vertical arrows (`│\n▼`) must originate directly from the center bottom of parent boxes (`└──────┬──────┘\n       │\n       ▼`).

### 3. Explicit Branching & "What-If" Defense
Never draw single, naive happy-path lines. Real systems branch. Every decision point must display:
- The question or condition (e.g. `Valid?`, `Matches?`, `Cached?`, `Quarantine?`).
- The positive branch (`Yes / Pass ──►`).
- The negative / error / fallback branch (`No / Error ──►`).

---

## Canonical Flowchart Archetypes

### Archetype A: Linear Pipeline with Branching Validation

```text
                       ● Ingestion Request Received
                                    │
                                    ▼
                     ┌──────────────────────────────┐
                     │  Step 1: Magic Byte Check    │
                     │  • Validate MIME & Header    │
                     └──────────────┬───────────────┘
                                    │
                     Valid File? ───┴─── Corrupt / Unknown?
                          │                         │
                          ▼                         ▼
             ┌─────────────────────────┐   ┌─────────────────────────┐
             │ Step 2: Content Parsing │   │ ✖ Return HTTP 422       │
             │ • Extract text & layout │   │ • Log invalid payload   │
             └────────────┬────────────┘   └─────────────────────────┘
                          │
             Parsed OK? ──┴── Parsing Exception?
                 │                   │
                 ▼                   ▼
      ┌─────────────────────┐   ┌─────────────────────────────┐
      │ Step 3: Persistence │   │ ✖ Quarantine & Alert        │
      │ • Write to Storage  │   │ • Route to dead-letter DLQ  │
      └──────────┬──────────┘   └─────────────────────────────┘
                 │
                 ▼
          ● Pipeline Complete
```

### Archetype B: Multi-Branch Fork & Join

```text
                                ● Batch Task Initiator
                                           │
                                           ▼
                     ┌───────────────────────────────────────────┐
                     │ Check In-Memory Deduplication Cache       │
                     └─────────────────────┬─────────────────────┘
                                           │
                        Cache Hit? ────────┴──────── Cache Miss?
                            │                              │
                            ▼                              ▼
                 ┌────────────────────┐    ┌───────────────────────────────┐
                 │ Return Cached Data │    │ Fan-Out Parallel Task Runners │
                 └────────────────────┘    └───────────────┬───────────────┘
                                                           │
                                ┌──────────────────────────┼──────────────────────────┐
                                ▼                          ▼                          ▼
                     ┌────────────────────┐     ┌────────────────────┐     ┌────────────────────┐
                     │ Worker 1: Extractor│     │ Worker 2: Metadata │     │ Worker 3: Vector   │
                     └─────────┬──────────┘     └─────────┬──────────┘     └─────────┬──────────┘
                               │                          │                          │
                               └──────────────────────────┼──────────────────────────┘
                                                           ▼
                                            ┌─────────────────────────────┐
                                            │ Aggregate & Persist Results │
                                            └──────────────┬──────────────┘
                                                           │
                                                           ▼
                                                    ● Execution Done
```

### Archetype C: Error Backoff, Retry & Circuit Breaker

```text
                     ┌──────────────────────────────┐
                     │   External API Call Attempt  │
                     └──────────────┬───────────────┘
                                    │
                     Status Code? ──┴── 429 Quota / 503 Outage?
                          │                         │
                          ▼                         ▼
             ┌─────────────────────────┐   ┌─────────────────────────┐
             │ ✔ 200 OK: Process Body  │   │ Check Remaining Retries │
             └─────────────────────────┘   └────────────┬────────────┘
                                                        │
                                    Retries Left? ──────┴────── Max Attempts Exceeded?
                                         │                              │
                                         ▼                              ▼
                              ┌────────────────────┐        ┌───────────────────────┐
                              │ Exponential Jitter │        │ ✖ Circuit Breaker     │
                              │ Backoff (sleep)    │        │ • Trip circuit open   │
                              └──────────┬─────────┘        │ • Fallback response   │
                                         │                  └───────────────────────┘
                                         └─────── Loop Back ───────► (Retry)
```

---

## Saved Document Template Specification

When writing the output to `docs/flowchart/<name>.md`, structure the document as follows:

```markdown
# [System / Workflow Title] Flowchart

> **Generated:** [YYYY-MM-DD]  
> **Status:** Active Reference  
> **Scope:** [Core System / Feature Name]

---

## 1. Executive Overview

[2–3 sentence summary explaining what this flow represents, its triggers, and expected terminal states].

---

## 2. Visual Decision Tree

\`\`\`text
[The Complete, Centered Unicode Flowchart]
\`\`\`

---

## 3. Node Specifications & Contracts

| Node Name | Input State | Output State | Failure Behavior |
| :--- | :--- | :--- | :--- |
| **Step 1: ...** | `...` | `...` | `...` |
| **Step 2: ...** | `...` | `...` | `...` |

---

## 4. Edge Cases & Invariant Rules

1. **State Invariant 1**: [Explicit rule governing state preservation].
2. **Rollback Contract**: [What happens if a node fails midway].
```
