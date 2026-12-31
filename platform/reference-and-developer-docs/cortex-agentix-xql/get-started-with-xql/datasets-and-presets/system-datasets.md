# System datasets
> Datasets that Cortex generates about its own cases, issues, playbooks, rules, metrics, and health.
Applies to: XSIAM XDR AGENTIX
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/datasets-and-presets/system-datasets, cortex-xdr/reference-and-developer-docs/cortex-xdr-xql/get-started-with-xql/datasets-and-presets/system-datasets, cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/datasets-and-presets/system-datasets

Cortex generates these datasets about its own cases, issues, playbooks, rules, metrics, and health. They are available in every tenant.

[only XSIAM]

| Dataset | Contains | Notes |
|---|---|---|
| `asset_groups` | Asset group metadata | Use this dataset to retrieve the human-readable group name for use in queries, reports, and dashboards. |
| `cases` | Cases table in Cortex XSIAM | |
| `collection_auditing` | Collector status change audit for collection integrations, custom collectors, and marketplace collectors | |
| `correlations_auditing` | Correlation rule executions | |
| `data_ingestion_health` | Data ingestion health metrics | **Deprecated:** Use the `health_alerts` dataset instead. |
| `event_forwarding_errors` | Errors related to event forwarding | |
| `host_firewall_events` | Cortex XSIAM Host Firewall enforcement events | |
| `host_inventory` | Host Inventory and Vulnerability Assessment | Also available as presets. See [System presets](../../get-started-with-xql.md). |
| `indicators` | Indicators | |
| `issues` | Issues table in Cortex XSIAM | Includes issues from the Security and Health domains. `INFO` issues are not included. For more information, see [Overview of the Issues page](../../../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/overview-of-the-issues-page.md). |
| `it_metrics` | IT performance metrics | |
| `metrics_source` | Data ingestion health metrics | |
| `parsing_rules_errors` | Errors related to Parsing Rules and Data Model Rules | |
| `playbook_runs` | Playbook runs | |
| `playbook_tasks` | Playbook tasks | |
| `scripts_and_commands_metrics` | Scripts and commands metrics | |
| `uvm_findings` | Unified Vulnerability Management findings | Primary dataset for analyzing and investigating vulnerabilities in Cortex Vulnerability Management. It provides a unified, queryable view of every vulnerability finding across the organization's attack surface. Each finding combines vulnerability intelligence, asset context, linked issues, and compensating controls. |
| `va_cves` | Host Inventory and Vulnerability Assessment | |
| `va_endpoints` | Host Inventory and Vulnerability Assessment | |

[/only]

[only XDR]

| Dataset | Contains | Notes |
|---|---|---|
| `asset_groups` | Asset group metadata | Use this dataset to retrieve the human-readable group name for use in queries, reports, and dashboards. |
| `cases` | Cases table in Cortex XDR | |
| `collection_auditing` | Collector status change audit for collection integrations, custom collectors, and marketplace collectors | |
| `correlations_auditing` | Correlation rule executions | |
| `data_ingestion_health` | Data ingestion health metrics | **Deprecated:** This dataset will not be updated after June 2024. Use the `health_alerts` dataset instead. |
| `event_forwarding_errors` | Errors related to event forwarding | |
| `host_firewall_events` | Cortex XDR Host Firewall enforcement events | |
| `host_inventory` | Host Inventory and Vulnerability Assessment | Also available as presets. See [System presets](../../../cortex-xdr-xql/get-started-with-xql.md). |
| `issues` | Issues table in Cortex XDR | `INFO` issues are not included. The issue fields included in this dataset are limited to certain fields available in the API. |
| `metrics_source` | Data ingestion health metrics | |
| `parsing_rules_errors` | Errors related to Parsing Rules and Data Model Rules | |
| `playbook_runs` | Playbook runs | |
| `playbook_tasks` | Playbook tasks | |
| `scripts_and_commands_metrics` | Scripts and commands metrics | |
| `uvm_findings` | Unified Vulnerability Management findings | Primary dataset for analyzing and investigating vulnerabilities in Cortex Vulnerability Management. It provides a unified, queryable view of every vulnerability finding across the organization's attack surface. Each finding combines vulnerability intelligence, asset context, linked issues, and compensating controls. |
| `va_cves` | Host Inventory and Vulnerability Assessment | |
| `va_endpoints` | Host Inventory and Vulnerability Assessment | |

[/only]

[only AGENTIX]

| Dataset | Contains | Notes |
|---|---|---|
| `agentix_agents_actions` | Actions run by Cortex AgentiX AI agents, including the agent, the action, and the user | Available only when AI agents are supported in your tenant. |
| `case_to_issue` | Mapping between cases and the issues grouped into them | |
| `cases` | Cases table in Cortex AgentiX | |
| `collection_auditing` | Collector status change audit for collection integrations, custom collectors, and marketplace collectors | |
| `correlations_auditing` | Correlation rule executions | |
| `indicator_relationship` | Relationships between indicators | |
| `indicators` | Indicators | |
| `issues` | Issues table in Cortex AgentiX | `INFO` issues are not included. Includes issues from the Security and Health domains. For more information, see [Overview of the Issues page](../../../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/overview-of-the-issues-page.md). |
| `metrics_source` | Data ingestion health metrics | |
| `parsing_rules_errors` | Errors related to Parsing Rules and Data Model Rules | |
| `playbook_runs` | Playbook runs | |
| `playbook_tasks` | Playbook tasks | |
| `prompt_logs` | Prompt logs from AI applications | |
| `scripts_and_commands_metrics` | Scripts and commands metrics | |
| `xql_query_center_history` | History of XQL queries run in your tenant | |

[/only]
