---
iso_doc_type: "Description"
iso_viewpoint: "ArchitectureDescription"
type: "architecture"
title: "Master Wiki Index — ISO Architecture Description"
description: "Master index of the Dark Gravity CA/CD Autonomous Factory documentation under ISO/IEC/IEEE 42010 and 15289 standards."
tags: ["iso42010", "iso15289", "index", "architecture_description"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "false"
# 2026-11-10 DG-RVP-018 A2: auto-generated "true" withdrawn; pending human review
last_verified_commit: "fbdc5848"
---

# Master Documentation Index — Dark Gravity CA/CD Autonomous Factory

> **Standards Compliance**: [ISO/IEC/IEEE 42010:2022](https://www.iso.org/standard/74428.html) (Architecture Descriptions) & [ISO/IEC/IEEE 15289:2019](https://www.iso.org/standard/72242.html) (Life Cycle Information Items).

---

## Navigation & Entry Points

- [Home](Home) · [Glossary](GLOSSARY) · [Sidebar](_Sidebar) · [🎬 Screencast Demonstration Walkthrough](../docs/screencast_walkthrough.md)

---

## 1. Architecture Viewpoints (ISO 42010)

| Viewpoint | Document | Description |
|:---|:---|:---|
| **ContextView** | [Business Context](business_context) | Problem statement, ROI, KPIs, autonomous paradigm |
| **ContextView** | [Strategic Design](strategic_design) | C4 Level 1-2, Onion Architecture, Bounded Contexts |
| **ComponentView** | [Tactical Design](tactical_design) | C4 Level 3, Hatchet DAG mapping, tool registry |
| **ComponentView** | [Agent Specifications](agent_specifications) | Specification of all 6 agents, shared trait, tool matrix |
| **SequenceView** | [Runtime Sequences](runtime_sequences) | 5 durable Hatchet steps after Kafka ingestion (6 stages end to end) execution, agent thought streaming |
| **ComponentView** | [Infrastructure Adapters](infrastructure_adapters) | Kafka, R2R GraphRAG, OpenZiti, Vault, Sentry, S3, Semantica |
| **ComponentView** | [Mission Data Model](mission_data_model) | Event schemas, protobufs, JSON data contracts |

---

## 2. Security & Governance (ISO 42010 SecurityView & Policy)

| Topic | Document | Description |
|:---|:---|:---|
| **SecurityView** | [Security Architecture](security_architecture) | Zero Trust, NHI Ed25519, gVisor isolation, STRIDE threat model |
| **Policy** | [HITL Governance](hitl_governance) | 4-Vertex Human-in-the-Loop governance mesh & enforcement |
| **Policy** | [Verification Triad](verification_triad) | Logical, Architectural, and Security quality gates |
| **Report** | [Auditability & Traceability Roadmap](compliance_audit) | Audit trail packaging & long-term regulatory objective (no certification claimed) |

---

## 3. Operations & Deployment (ISO 42010 DeploymentView & Procedures)

| Topic | Document | Description |
|:---|:---|:---|
| **Procedure** | [User Manual](user_manual) | Step-by-step guides for mission creation, PR directives, CLI |
| **DeploymentView** | [Production Operations](production_operations) | FluxCD GitOps, K8s namespace topology, LiteLLM proxy, runbook |
| **Report** | [Experiment Logs](experiment_logs) | Telemetry schema, Kafka event topics, Prometheus metrics |
| **Lab Notebook** | [EXP-2026-006 Recovery](lab_notebook_exp_2026_006) | Interrupted mission recovery & side-effect idempotency validation |
| **Lab Notebook** | [EXP-2026-007 Security](lab_notebook_exp_2026_007) | Adversarial security & gVisor sandbox isolation validation |
| **Lab Notebook** | [EXP-2026-009 AST Graph](lab_notebook_exp_2026_009) | AST context efficiency benchmark (Graphify/R2R vs Grep) |
| **Lab Notebook** | [EXP-2026-010 Memory Bounding](lab_notebook_exp_2026_010) | Resource governance & gVisor memory bounding (512Mi) validation |

---

## 4. Software Quality & Testing (ISO 25010 & ISO 29119)

| Topic | Document | Description |
|:---|:---|:---|
| **QualityView** | [Test Plan & Report](test_plan_report) | Test pyramid, 18 integration suites, Criterion benchmarks |

---

## 5. Module Architecture & Codebase Mirror (ISO 42010 ComponentView)

### factory-core (Domain Layer)
- [lib.md](core_lib) — Core domain entities, mission & task models
- [config.md](core_config) — Model configuration & LiteLLM resolution
- [error.md](core_error) — `FactoryError` enum variants
- [executor.md](core_executor) — `CodeSurgeryExecutor` trait
- [security.md](core_security) — Security primitives & sandbox constraints
- [security_nhi.md](core_security_nhi) — Ed25519 Non-Human Identity credentials

### factory-application (Application Layer)
- [lib.md](application_lib) — Application crate overview & `Agent` trait
- [gitlab_verifier.md](application_gitlab_verifier) — GitLab connectivity & token verifier
- [poller_service.md](application_poller_service) — Outbound GitHub/GitLab poller daemon
- [telemetry_export.md](application_telemetry_export) — Metrics & telemetry exporter
- **Agents** (`modules/application/agents/`):
  - [mod.md](application_agents_mod) — Agent dispatch registry
  - [rustant.md](application_agents_rustant) — Product Owner & Planner agent
  - [zeroclaw.md](application_agents_zeroclaw) — Developer & Code Surgery agent
  - [auditor.md](application_agents_auditor) — Security Auditor agent
  - [finops.md](application_agents_finops) — Budget & Token Cost agent
  - [qa_observer.md](application_agents_qa_observer) — Quality Gate & Coverage agent
  - [doc_agent.md](application_agents_doc_agent) — Documentation & OSR agent
- **Workflows** (`modules/application/workflows/`):
  - [mod.md](application_workflows_mod) — Workflow registry
  - [autonomous_mission.md](application_workflows_autonomous_mission) — 5 durable Hatchet steps after Kafka ingestion (6 stages end to end)
  - [circuit_breaker.md](application_workflows_circuit_breaker) — Aethelgard loop breaker
  - [comment_control.md](application_workflows_comment_control) — PR/MR directive handler
  - [deep_research.md](application_workflows_deep_research) — Multi-step research DAG
  - [develop_task.md](application_workflows_develop_task) — ZeroClaw TDD execution
  - [pipeline_remediation.md](application_workflows_pipeline_remediation) — CI failure healer
- **Bridge** (`modules/application/bridge/`):
  - [mod.md](application_bridge_mod) — Bridge abstractions
  - [adk_driver.md](application_bridge_adk_driver) — Agent Development Kit bridge
  - [kafka_bridge.md](application_bridge_kafka_bridge) — Kafka bidirectional bridge
  - [semantica_bridge.md](application_bridge_semantica_bridge) — Semantica decision recorder
  - [state.md](application_bridge_state) — Checkpoint state tracking
- **Utils** (`modules/application/utils/`):
  - [mod.md](application_utils_mod) — Application utilities
  - [osr.md](application_utils_osr) — Out-of-Sync Rate calculator

### factory-infrastructure (Infrastructure Layer)
- [lib.md](infrastructure_lib) — Adapter registry & traits
- [github.md](infrastructure_github) — GitHub REST API adapter
- [gitlab.md](infrastructure_gitlab) — GitLab API adapter
- [jira.md](infrastructure_jira) — Atlassian Jira Cloud adapter
- [kafka.md](infrastructure_kafka) — KRaft Kafka producer/consumer
- [ziti.md](infrastructure_ziti) — OpenZiti zero-trust overlay
- [vault.md](infrastructure_vault) — HashiCorp Vault secrets adapter
- [r2r.md](infrastructure_r2r) — R2R GraphRAG vector client
- [semantica.md](infrastructure_semantica) — Semantica decision & conflict client
- [aethalgard.md](infrastructure_aethalgard) — Circuit breaker adapter
- [mcp_client.md](infrastructure_mcp_client) — Model Context Protocol client
- [pipeline_classifier.md](infrastructure_pipeline_classifier) — CI/CD error taxonomy
- [s3.md](infrastructure_s3) — MinIO / S3 artifact storage
- [sentry.md](infrastructure_sentry) — Error tracking & diagnostics
- [security_validator.md](infrastructure_security_validator) — Ed25519 signature validator
- [cursor_store.md](infrastructure_cursor_store) — Event cursor store (In-memory & Postgres)
- [git_poller.md](infrastructure_git_poller) — Change detection daemon

### factory-mcp-server (Interface Layer)
- [lib.md](mcp_server_lib) — Axum MCP server core
- [main.md](mcp_server_main) — Server entry point & CLI flags
- [protocol.md](mcp_server_protocol) — JSON-RPC 2.0 framing & SSE
- [sandbox.md](mcp_server_sandbox) — gVisor K8s Job sandbox lifecycle
- [scratch.md](mcp_server_scratch) — Scratchpad filesystem manager
- [feedback_route.md](mcp_server_feedback_route) — External webhook ingress
- [github_webhook.md](mcp_server_github_webhook) — HMAC-SHA256 GitHub event listener
- **Skills** (`modules/mcp_server/skills/`):
  - [mod.md](mcp_server_skills_mod) — Skill registry
  - [context.md](mcp_server_skills_context) — Spec-Kit execution context
  - [spec_kit_tool.md](mcp_server_skills_spec_kit_tool) — SDD Spec-Kit bridge
- **Tools** (`modules/mcp_server/tools/`):
  - [mod.md](mcp_server_tools_mod) — Tool registry (17 tools)
  - [bridge.md](mcp_server_tools_bridge) — Bridge communication tool
  - [deep_research_tool.md](mcp_server_tools_deep_research_tool) — Deep research tool
  - [execute_code.md](mcp_server_tools_execute_code) — Code surgery tool
  - [get_factory_status.md](mcp_server_tools_get_factory_status) — Factory status tool
  - [index_code.md](mcp_server_tools_index_code) — Code indexing tool
  - [inspect_kafka_topic.md](mcp_server_tools_inspect_kafka_topic) — Kafka inspector tool
  - [launch_sandbox_pod.md](mcp_server_tools_launch_sandbox_pod) — Sandbox launcher tool
  - [list_minio_buckets.md](mcp_server_tools_list_minio_buckets) — Bucket discovery tool
  - [list_minio_objects.md](mcp_server_tools_list_minio_objects) — Object listing tool
  - [plan_mission.md](mcp_server_tools_plan_mission) — Mission planner tool
  - [retrieve_context.md](mcp_server_tools_retrieve_context) — R2R context retrieval tool
  - [run_tests.md](mcp_server_tools_run_tests) — Test runner tool
  - [search_jira.md](mcp_server_tools_search_jira) — Jira query tool
  - [security_review.md](mcp_server_tools_security_review) — SAST security gate tool
  - [spec_kit_tasks_to_issues.md](mcp_server_tools_spec_kit_tasks_to_issues) — Task-to-issue tool
  - [spec_kit_tool.md](mcp_server_tools_spec_kit_tool) — Spec Kit CLI tool
  - [update_mission_status.md](mcp_server_tools_update_mission_status) — Mission status updater

### factory-cli (Interface Layer)
- [main.md](cli_main) — CLI entry point & subcommands (`worker`, `poller`, `gitlab-verify`, `verify-osr`)
- [trigger_mission.md](cli_trigger_mission) — Manual mission trigger binary
- [run_functional_suite.md](cli_run_functional_suite) — Functional E2E test runner binary
- [trigger_deep_search.md](cli_trigger_deep_search) — Deep research trigger binary
* [[crates_factory-cli_src_operator_metrics]]
* [[crates_factory-cli_src_operator_mod]]
* [[crates_factory-application_src_lib]]
* [[crates_factory-application_src_workflows_mod]]
* [[crates_factory-application_src_workflows_resilience]]
* [[crates_factory-application_src_workspaces_checkpoints]]
* [[crates_factory-application_src_workspaces_mod]]
* [[crates_factory-cli_src_lib]]
* [[crates_factory-cli_src_main]]
* [[crates_factory-cli_src_operator_admission_test]]
* [[crates_factory-cli_src_operator_controller]]
* [[crates_factory-cli_src_operator_crd]]
* [[crates_factory-cli_src_operator_finalizer]]
* [[crates_factory-cli_src_operator_git_resolver]]
* [[crates_factory-cli_src_operator_hatchet_sync]]
* [[crates_factory-cli_src_operator_orphan_sweeper]]
* [[crates_factory-core_src_security]]
* [[crates_factory-infrastructure_src_lib]]
* [[crates_factory-infrastructure_src_vault_test_fixtures]]
* [[crates_factory-application_src_workflows_autonomous_mission]]
* [[crates_factory-infrastructure_src_vault]]
* [[crates_factory-application_src_workflows_circuit_breaker]]
* [[crates_factory-core_src_security_nhi]]
* [[crates_factory-mcp-server_src_tools_launch_sandbox_pod]]
* [[crates_factory-infrastructure_src_mcp_client]]
* [[crates_factory-mcp-server_src_tools_update_mission_status]]
* [[crates_factory-core_src_error]]
* [[crates_factory-infrastructure_src_finops_stop_store]]
* [[crates_factory-mcp-server_src_lib]]
* [[crates_factory-mcp-server_src_sandbox]]
* [[crates_factory-mcp-server_src_tools_execute_code]]
* [[crates_factory-mcp-server_src_tools_run_tests]]
* [[crates_factory-mcp-server_src_github_webhook]]
