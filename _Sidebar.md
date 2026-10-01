## 🏠 Navigation

- [Home](Home)
- [Master Index](index)
- [Glossary](GLOSSARY)

## 📊 Architecture (ISO 42010)

- [Business Context](business_context)
- [Strategic Design](strategic_design)
- [Tactical Design](tactical_design)
- [Agent Specifications](agent_specifications)
- [Runtime Sequences](runtime_sequences)
- [Infrastructure Adapters](infrastructure_adapters)
- [Mission Data Model](mission_data_model)

## 🔒 Security & Governance

- [Security Architecture](security_architecture)
- [HITL Governance](hitl_governance)
- [Verification Triad](verification_triad)
- [Compliance & Audit](compliance_audit)

## 📖 Operations & Quality

- [User Manual](user_manual)
- [Production Operations](production_operations)
- [Experiment Logs](experiment_logs)
- [Test Plan & Report](test_plan_report)

## 📦 Crate Modules (1:1 Mirror)

### factory-core (Domain)
- [lib.md](core_lib)
- [config.md](core_config)
- [error.md](core_error)
- [executor.md](core_executor)
- [security.md](core_security)
- [security_nhi.md](core_security_nhi)

### factory-application
- [lib.md](application_lib)
- [gitlab_verifier.md](application_gitlab_verifier)
- [poller_service.md](application_poller_service)
- [telemetry_export.md](application_telemetry_export)
- **Agents**
  - [mod.md](application_agents_mod)
  - [rustant.md](application_agents_rustant)
  - [zeroclaw.md](application_agents_zeroclaw)
  - [auditor.md](application_agents_auditor)
  - [finops.md](application_agents_finops)
  - [qa_observer.md](application_agents_qa_observer)
  - [doc_agent.md](application_agents_doc_agent)
- **Workflows**
  - [mod.md](application_workflows_mod)
  - [autonomous_mission.md](application_workflows_autonomous_mission)
  - [circuit_breaker.md](application_workflows_circuit_breaker)
  - [comment_control.md](application_workflows_comment_control)
  - [deep_research.md](application_workflows_deep_research)
  - [develop_task.md](application_workflows_develop_task)
  - [pipeline_remediation.md](application_workflows_pipeline_remediation)
- **Bridge**
  - [mod.md](application_bridge_mod)
  - [adk_driver.md](application_bridge_adk_driver)
  - [kafka_bridge.md](application_bridge_kafka_bridge)
  - [semantica_bridge.md](application_bridge_semantica_bridge)
  - [state.md](application_bridge_state)
- **Utils**
  - [mod.md](application_utils_mod)
  - [osr.md](application_utils_osr)

### factory-infrastructure
- [lib.md](infrastructure_lib)
- [github.md](infrastructure_github)
- [gitlab.md](infrastructure_gitlab)
- [jira.md](infrastructure_jira)
- [kafka.md](infrastructure_kafka)
- [ziti.md](infrastructure_ziti)
- [vault.md](infrastructure_vault)
- [r2r.md](infrastructure_r2r)
- [semantica.md](infrastructure_semantica)
- [aethalgard.md](infrastructure_aethalgard)
- [mcp_client.md](infrastructure_mcp_client)
- [pipeline_classifier.md](infrastructure_pipeline_classifier)
- [s3.md](infrastructure_s3)
- [sentry.md](infrastructure_sentry)
- [security_validator.md](infrastructure_security_validator)
- [cursor_store.md](infrastructure_cursor_store)
- [git_poller.md](infrastructure_git_poller)

### factory-mcp-server
- [lib.md](mcp_server_lib)
- [main.md](mcp_server_main)
- [protocol.md](mcp_server_protocol)
- [sandbox.md](mcp_server_sandbox)
- [scratch.md](mcp_server_scratch)
- [feedback_route.md](mcp_server_feedback_route)
- [github_webhook.md](mcp_server_github_webhook)
- **Skills**
  - [mod.md](mcp_server_skills_mod)
  - [context.md](mcp_server_skills_context)
  - [spec_kit_tool.md](mcp_server_skills_spec_kit_tool)
- **Tools**
  - [mod.md](mcp_server_tools_mod)
  - [bridge.md](mcp_server_tools_bridge)
  - [deep_research_tool.md](mcp_server_tools_deep_research_tool)
  - [execute_code.md](mcp_server_tools_execute_code)
  - [get_factory_status.md](mcp_server_tools_get_factory_status)
  - [index_code.md](mcp_server_tools_index_code)
  - [inspect_kafka_topic.md](mcp_server_tools_inspect_kafka_topic)
  - [launch_sandbox_pod.md](mcp_server_tools_launch_sandbox_pod)
  - [list_minio_buckets.md](mcp_server_tools_list_minio_buckets)
  - [list_minio_objects.md](mcp_server_tools_list_minio_objects)
  - [plan_mission.md](mcp_server_tools_plan_mission)
  - [retrieve_context.md](mcp_server_tools_retrieve_context)
  - [run_tests.md](mcp_server_tools_run_tests)
  - [search_jira.md](mcp_server_tools_search_jira)
  - [security_review.md](mcp_server_tools_security_review)
  - [spec_kit_tasks_to_issues.md](mcp_server_tools_spec_kit_tasks_to_issues)
  - [spec_kit_tool.md](mcp_server_tools_spec_kit_tool)
  - [update_mission_status.md](mcp_server_tools_update_mission_status)

### factory-cli
- [main.md](cli_main)
- [trigger_mission.md](cli_trigger_mission)
- [run_functional_suite.md](cli_run_functional_suite)
- [trigger_deep_search.md](cli_trigger_deep_search)