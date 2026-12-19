# Stateless Agentic AI Integration & Governance Middleware

**Reference Architecture Specification (v1.0)** — *Kozhanov LLC*

A standardized, stateless, model-agnostic middleware architecture for connecting non-deterministic Large Language Models (LLMs) to authoritative enterprise Systems of Record (ERP, CRM, SQL warehouses, document stores) with deterministic execution, upstream PII isolation, and verifiable federal-grade governance.

---

## The Problem: The Enterprise "Scaling Cliff"

Deploying raw LLM wrappers or unconstrained autonomous agent loops directly against production enterprise databases introduces four systemic failure modes:

1. **Data Sovereignty & Exfiltration Exposure** — Raw prompts containing PII, proprietary pricing, or regulated records leak into external model telemetry or multi-tenant caches.
2. **Non-Deterministic Execution Drift** — Open-ended agent loops invoke tools unpredictably, breaking root-cause debugging, rollback, and compliance auditing.
3. **Hallucination Liability** — Unverified probabilistic outputs commit malformed payloads or fabricated claims into downstream Systems of Record.
4. **Foundation Model Lock-In** — Hard-coding business logic to a single LLM vendor forces repeated re-engineering as frontier models evolve on 3–6 month cycles.

---

## Reference Architecture Topology (Modular Agentic Mesh)

The middleware deploys inside the organization's isolated Virtual Private Cloud (VPC). **No System of Record communicates directly with an external LLM endpoint**; every request traverses a stateless mediation and verification boundary composed of four decoupled microservice planes.

```mermaid
flowchart TB
    subgraph VPC["Client Enterprise Environment (Isolated VPC)"]
        APPS["Enterprise Applications & UIs<br/>(Web / Internal Portals / Collaboration Tools)"]
        SOR[("Systems of Record<br/>(ERP / CRM / PostgreSQL / BigQuery / Object Storage)")]
        APPS <--> SOR

        subgraph MW["Stateless Agentic AI Governance Middleware"]
            SIG["1. Stateless Integration Gateway (SIG)<br/>• AuthZ / IAM & Rate Limits<br/>• Upstream DLP / NER PII Redaction<br/>• Ephemeral Token Vault (In-Memory RAM, TTL < 120s)"]
            DAG["2. Declarative DAG Orchestrator<br/>• Git-Versioned YAML State Graph<br/>• Deterministic vs. Probabilistic Partitioning<br/>• Bounded Retries & Replay Snapshots"]
            ADP["3. Model-Agnostic Adapter Plane<br/>• Unified Schema Contract<br/>• Provider Routing & Instant Failover"]
            VER["4. Verification & Guardrail Layer<br/>• Tier 1: Strict Schema & Boundary Checks<br/>• Tier 2: Independent LLM-as-a-Judge<br/>• Tier 3: Confidence Router"]
            HITL["Human-in-the-Loop (HITL) Review Queue<br/>• Medium Confidence (0.65–0.91)<br/>• Override Capture → Golden Dataset"]
            AUDIT[("Immutable Audit & Telemetry Store<br/>• trace_id, input/output hashes<br/>• model_version & Drift Metrics")]

            SIG --> DAG
            DAG <--> ADP
            DAG --> VER
            VER -- "High (≥ 0.92) & Schema Valid" --> SIG
            VER -- "Medium (0.65–0.91) / Policy Flag" --> HITL
            HITL -- "Approved / Overridden" --> SIG
            VER -. "Audit & Telemetry" .-> AUDIT
        end

        APPS --> SIG
        SIG -. "Rehydrated Auditable Response" .-> APPS
    end

    subgraph LLMS["Interchangeable Foundation Model Providers (Zero-Retention)"]
        M1["Vertex AI / Gemini"]
        M2["Azure OpenAI / GPT"]
        M3["Anthropic / Bedrock / Self-Hosted Open-Weight"]
    end

    ADP --> M1
    ADP --> M2
    ADP --> M3
```

### Core Architectural Invariants

- **Zero Core Data Persistence** — Unredacted business records are never persisted outside the client VPC, and zero-data-retention headers are enforced on all external model invocations.
- **Deterministic vs. Probabilistic Partitioning** — Arithmetic, exact-match lookups, and read-only SQL queries execute in deterministic microservices (Python/Go functions or SQL views), reserving LLMs strictly for unstructured synthesis, entity resolution, and semantic reasoning.

---

## The Four Microservice Planes

### 1. Stateless Integration Gateway (SIG) & Ephemeral PII Redaction
Mediates all inbound and outbound traffic through an in-memory tokenization lifecycle:
- **Intercept & Classify**: Deterministic regex rules and NER classifiers detect PII, PCI tokens, and sensitive commercial identifiers.
- **Ephemeral Tokenization**: Sensitive values are swapped for cryptographically random, session-scoped tokens (e.g., `[TOKEN_ENTITY_A19]`) stored strictly in encrypted volatile RAM (`TTL < 120s`, default `90s`).
- **Zero-Retention Invocation**: Only sanitized, tokenized payloads cross the VPC boundary.
- **Deterministic Rehydration**: After verification passes, authorized tokens are rehydrated in memory and the ephemeral token map is purged immediately.

### 2. Declarative DAG Execution State Machine
Replaces open-ended ReAct agent loops with a Git-versioned Directed Acyclic Graph defined in YAML (see [`workflow_v1.yaml`](./workflow_v1.yaml)):
- **Bounded Execution**: Every node declares strict input/output JSON schemas, permitted tools, timeouts, retry ceilings (`max_retries`), and `temperature: 0.0` for structured extraction.
- **Deterministic Replayability**: Every transition logs an immutable state snapshot (`trace_id`, `node_id`, `input_hash`, `output_hash`, `model_version`) for step-by-step audit replay.

### 3. Model-Agnostic Adapter Plane
Decouples workflow definitions from vendor SDKs through logical adapter pools (e.g., `primary_reasoning_pool`, `independent_evaluator_pool`). Switching or failing over between Vertex AI, Azure OpenAI, AWS Bedrock, or self-hosted VPC models requires configuration changes rather than application rewrites.

### 4. Independent Verification & HITL Guardrail Layer
A three-tier verification pipeline prevents self-verification bias before any output commits downstream:
- **Tier 1 — Deterministic Structural Validation**: Strict JSON schema enforcement, data-type/range checks, and exact-match citation cross-checks against retrieved source records.
- **Tier 2 — Independent LLM-as-a-Judge**: A decoupled evaluator model isolated from the generator's context scores **Faithfulness**, **Policy Adherence**, and **Logical Completeness** on a `0.00–1.00` composite confidence scale.
- **Tier 3 — Confidence-Gated Routing & Calibration Flywheel**:
  - **High (`≥ 0.92`)**: Eligible for automated downstream commit (or batch confirmation in regulated environments).
  - **Medium (`0.65–0.91`)**: Escalated to a side-by-side HITL review queue (source excerpt, extracted fields, judge reasoning).
  - **Low (`< 0.65`)**: Hard-blocked with a structured exception logged for engineering review.
  - **Continuous Calibration**: Human overrides are anonymized into a golden evaluation dataset for drift monitoring and regression testing.

---

## Architectural Comparison

| Criterion | Raw Agent Libraries | Basic RAG Wrappers | Monolithic Tier-1 Suites | Stateless Governance Middleware |
| --- | --- | --- | --- | --- |
| **Execution Determinism** | Low (unbounded loops) | Medium (single-turn Q&A) | High (proprietary lock-in) | **High** (Git-versioned declarative DAG) |
| **Upstream PII Isolation** | None built-in | Partial / post-ingestion | High (high license cost) | **Native** (in-memory ephemeral tokenization) |
| **Model Portability** | Moderate | Low | Low (vendor lock-in) | **High** (Model-Agnostic Adapter Plane) |
| **Output Verification** | Ad-hoc / optional | None / manual | Opaque built-in | **Mandatory** (3-tier schema + Judge + HITL) |
| **Audit Replayability** | Minimal logging | Query logs only | Enterprise-grade | **Full** (immutable node-level trace hashes) |
| **Mid-Market Accessibility** | Low license / high eng risk | Moderate | Prohibitive ($250K–$1M+/yr) | **Accessible** (modular VPC microservices) |

---

## Repository Contents

| Artifact | Purpose |
| --- | --- |
| [`README.md`](./README.md) | Concise summary of the v1.0 Reference Architecture and four microservice planes |
| [`workflow_v1.yaml`](./workflow_v1.yaml) | Sanitized, declarative DAG workflow specification demonstrating SIG controls, deterministic/probabilistic partitioning, model-agnostic routing, and 3-tier verification thresholds |
| [`NIST_AI_RMF_1.0_CHECKLIST.md`](./NIST_AI_RMF_1.0_CHECKLIST.md) | Engineering-verifiable compliance mapping checklist aligned to NIST AI RMF 1.0 (`GOVERN`, `MAP`, `MEASURE`, `MANAGE`) |
| [`LICENSE`](./LICENSE) | Apache License 2.0 governing open-standard use and redistribution |

---

## Provenance & Contact

This repository publishes the open-standard architectural artifacts (Reference Architecture summary, declarative DAG YAML schema, and NIST AI RMF 1.0 mapping checklist) from **Kozhanov LLC — Technical Specification & Reference Architecture Whitepaper (v1.0)**.

- **Organization**: Kozhanov LLC ([www.kozhanov.com](https://www.kozhanov.com))
- **Contact**: `principal@kozhanov.com`
- **License**: Copyright © 2025–2026 Kozhanov LLC — Licensed under the [Apache License, Version 2.0](./LICENSE)
