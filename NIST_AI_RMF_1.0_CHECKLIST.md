# NIST AI RMF 1.0 Engineering Governance Checklist

**Reference Mapping for Stateless Agentic AI Integration & Governance Middleware (v1.0)**

This checklist maps the four core functions of the **NIST Artificial Intelligence Risk Management Framework (AI RMF 1.0)**—**GOVERN**, **MAP**, **MEASURE**, and **MANAGE**—to verifiable engineering controls in this reference architecture and its declarative workflow specification ([`workflow_v1.yaml`](./workflow_v1.yaml)).

---

## Executive Alignment Summary

| NIST AI RMF 1.0 Function | Core Governance Requirement | Middleware Technical Implementation |
| --- | --- | --- |
| **GOVERN** | Establish accountability, legal/IP boundaries, and human oversight policies | Git-versioned declarative YAML governance profiles; RBAC/IAM enforcement at the SIG; mandatory HITL escalation thresholds; clean-room IP & zero-training contractual clauses |
| **MAP** | Contextualize system risks, data provenance, and operational boundaries | Explicit deterministic-vs-probabilistic task partitioning; upstream DLP/NER data classification; documented Out-of-Scope and regulated data (PII/PHI/PCI) guardrails |
| **MEASURE** | Quantify reliability, accuracy, hallucination rates, and model drift | Independent LLM-as-a-Judge rubrics; composite confidence-band telemetry (`0.00–1.00`); anonymized golden-dataset regression testing on human overrides |
| **MANAGE** | Mitigate runtime incidents, contain failures, and maintain audit trails | Bounded DAG retry/timeout limits; automatic hard-block below confidence floor (`< 0.65`); immutable `trace_id` hash audit logs; instant model-provider failover via Adapter Plane |

---

## 1. GOVERN — Accountability, Policy & Oversight

*Objective: Cultivate a culture of risk management with clear ownership, change control, access boundaries, and human oversight.*

- [ ] **GV-1 — Declarative Governance Profile Binding** (`GOVERN 1.1, 1.3`)
  - Workflow manifest declares an explicit `governance_profile` (e.g., `nist-ai-rmf-tier2`) and `schema_version` in Git-versioned [`workflow_v1.yaml`](./workflow_v1.yaml).
  - Pull-request review and approval gates are enforced for any change to workflow topology, prompts, schemas, or confidence thresholds.
- [ ] **GV-2 — Access Control & Least Privilege** (`GOVERN 1.2, 2.1`)
  - Stateless Integration Gateway (SIG) enforces AuthZ/IAM and per-caller rate limits before any DAG execution starts.
  - Deterministic retrieval connectors (`node_01_deterministic_retrieval`) operate with strictly `read_only: true` credentials against Systems of Record.
- [ ] **GV-3 — Human-in-the-Loop (HITL) Escalation Policy** (`GOVERN 1.4, 3.2`)
  - Mandatory HITL review band (`hitl_escalation_band: [0.65, 0.91]`) is configured and staffed with designated human reviewers authorized to accept, override, or reject outputs.
  - High-risk or regulated deployments require explicit batch confirmation even for outputs scoring `≥ 0.92`.
- [ ] **GV-4 — Third-Party Model & Zero-Training Contractual Controls** (`GOVERN 6.1, 6.2`)
  - External foundation model providers are bound by zero-data-retention / zero-training agreements and enforced technically via `stateless_gateway.zero_data_retention_header: true` and `adapter_pools.*.enforce_zero_retention: true`.
  - Clean-room IP boundaries and vendor exit/portability requirements are verified against the Model-Agnostic Adapter Plane.

---

## 2. MAP — Context, Data Provenance & Operational Boundaries

*Objective: Establish system context, classify sensitive data flows, and separate deterministic operations from probabilistic reasoning.*

- [ ] **MP-1 — Deterministic vs. Probabilistic Task Partitioning** (`MAP 1.1, 2.1`)
  - Arithmetic calculations, exact-match catalog/database lookups, and rule checks are isolated in `type: "deterministic_tool"` nodes rather than delegated to LLMs.
  - LLM nodes (`type: "llm_invocation"`) are restricted to unstructured synthesis, entity resolution, and semantic reasoning over retrieved context.
- [ ] **MP-2 — Upstream Sensitive Data Classification & Redaction** (`MAP 2.3, 3.4`)
  - `stateless_gateway.pii_redaction_enabled: true` is enforced on every inbound request prior to orchestration or external model invocation.
  - Deterministic regex and NER classifiers cover all in-scope categories (`PII`, `PCI`, `COMMERCIAL_CONFIDENTIAL`, and `PHI` where applicable).
- [ ] **MP-3 — Zero Core Data Persistence & Ephemeral Tokenization** (`MAP 3.5, 4.1`)
  - Sensitive fields are replaced with cryptographically random, session-scoped placeholders stored solely in encrypted volatile RAM (`token_vault.storage: "encrypted_volatile_ram"`).
  - Token TTL is strictly bounded (`token_ttl_seconds < 120`, default `90`) with `purge_on_completion: true`, and no unredacted records are persisted outside the client VPC.
- [ ] **MP-4 — Documented Out-of-Scope & Regulated Data Guardrails** (`MAP 1.5, 5.1`)
  - Prohibited data classes, unsupported decision domains, and downstream write permissions are explicitly documented and blocked at the SIG ingestion boundary.
  - Output rehydration occurs strictly after verification passes (`rehydrate_only_after_verification: true`).

---

## 3. MEASURE — Reliability, Verification & Drift Telemetry

*Objective: Continuously assess output faithfulness, structural validity, hallucination rates, and model drift using independent evaluation.*

- [ ] **MS-1 — Tier 1 Deterministic Structural & Grounding Validation** (`MEASURE 2.5, 2.6`)
  - LLM generation enforces structured JSON output (`response_mime_type: "application/json"`, `temperature: 0.0`) validated against `output_schema_ref` (`json_schema_strict`).
  - Boundary rules (dates, currencies, IDs) and exact-match citation cross-checks (`source_grounding_citation_match`) execute deterministically before semantic scoring.
- [ ] **MS-2 — Tier 2 Independent LLM-as-a-Judge Evaluation** (`MEASURE 2.1, 2.7`)
  - Verification invokes a decoupled `judge_adapter_profile` (`independent_evaluator_pool`) isolated from the generating model's conversational history to prevent self-verification bias.
  - Judge rubric scores three explicit dimensions—**Faithfulness to Grounded Context**, **Policy/Compliance Adherence**, and **Logical Completeness**—producing a calibrated `0.00–1.00` composite confidence score.
- [ ] **MS-3 — Confidence-Band Telemetry & Monitoring** (`MEASURE 2.4, 4.1`)
  - Operational dashboards track distribution across High (`≥ 0.92`), Medium (`0.65–0.91`), and Low (`< 0.65`) confidence bands, retry rates, schema validation failures, and HITL override rates.
- [ ] **MS-4 — Closed-Loop Golden Dataset Regression Testing** (`MEASURE 2.6, 3.3`)
  - Human overrides in the HITL queue are captured (`capture_hitl_overrides_to_golden_dataset: true`) and anonymized (`anonymize_golden_dataset: true`) into a golden evaluation suite.
  - Regression benchmarks run automatically before promoting prompt updates, schema changes, or new foundation model versions.

---

## 4. MANAGE — Runtime Containment, Failover & Auditability

*Objective: Prioritize and mitigate runtime failures, contain low-confidence outputs, maintain replayable audit trails, and preserve service continuity.*

- [ ] **MG-1 — Bounded Execution & Retry Ceilings** (`MANAGE 2.2, 2.4`)
  - Every DAG node enforces explicit `timeout_ms` and `max_retries` ceilings (`max_retries: 2` for LLM nodes; no unbounded agent loops).
  - Exhausted retries and malformed inputs terminate deterministically via `on_retry_exhausted: "reject_and_log"` / `on_error: "reject_and_log"`.
- [ ] **MG-2 — Hard-Block Floor & Incident Alerting** (`MANAGE 1.3, 4.1`)
  - Outputs scoring below the confidence floor (`hard_reject_below: 0.65`) are automatically hard-blocked from downstream System of Record commitment (`on_hard_reject: "hard_block_and_log_exception"`).
  - Hard blocks trigger structured exception logs and engineering incident alerts for root-cause investigation.
- [ ] **MG-3 — Immutable Audit Trail & Deterministic Replay** (`MANAGE 2.3, 4.2`)
  - Every node transition emits an immutable audit snapshot (`emit_node_snapshots: true`) containing `trace_id`, `node_id`, `input_hash`, `output_hash`, `model_version`, `confidence_score`, and `routing_decision`.
  - Raw PII is excluded from audit logs (`store_raw_pii_in_logs: false`), enabling compliance replay without creating secondary data-leakage surfaces.
- [ ] **MG-4 — Model-Provider Failover & Portability Drills** (`MANAGE 3.1, 3.2`)
  - `adapter_pools.*.failover_order` defines tested secondary providers (e.g., `vertex-gemini` → `azure-gpt` → `bedrock-claude`) to mitigate provider outages, deprecation, or sudden quality degradation without workflow code changes.
  - Periodic failover and rollback drills verify output schema parity and confidence calibration across alternate model pools.

---

## Pre-Production Sign-Off Record (Template)

| Field | Value |
| --- | --- |
| **Workflow ID** | `kllc-midmarket-doc-synthesis-v1` (replace with target workflow ID) |
| **Governance Profile** | `nist-ai-rmf-tier2` |
| **Git Commit / Tag** | `<commit-sha-or-release-tag>` |
| **Security & Privacy Review** | `<Pending / Approved — Date>` |
| **AI Governance / HITL Owner** | `<Pending / Approved — Date>` |
| **Next Scheduled Calibration Review** | `<YYYY-MM-DD>` |
