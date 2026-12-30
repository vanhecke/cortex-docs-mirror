# System datasets

Path: Cortex XSIAM Documentation > Reference and developer docs > Cortex XSIAM XQL > Get started with XQL > Datasets and presets > System datasets
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/datasets-and-presets/system-datasets
Products: cortex-xsiam
Summary: Datasets that Cortex XSIAM generates about its own cases, issues, playbooks, rules, metrics, and health.
Cortex XSIAM generates these datasets about its own cases, issues, playbooks, rules, metrics, and health. They are available in every tenant.

| Dataset | Contains | Notes |
| --- | --- | --- |
| `asset_groups` | Asset group metadata | Use this dataset to retrieve the human-readable group name for use in queries, reports, and dashboards. |
| `cases` | Cases table in Cortex XSIAM |  |
| `collection_auditing` | Collector status change audit for collection integrations, custom collectors, and marketplace collectors |  |
| `correlations_auditing` | Correlation rule executions |  |
| `data_ingestion_health` | Data ingestion health metrics | **Deprecated:** Use the `health_alerts` dataset instead. |
| `event_forwarding_errors` | Errors related to event forwarding |  |
| `host_firewall_events` | Cortex XSIAM Host Firewall enforcement events |  |
| `host_inventory` | Host Inventory and Vulnerability Assessment | Also available as presets. See [System presets](../../get-started-with-xql.md). |
| `indicators` | Indicators |  |
| `issues` | Issues table in Cortex XSIAM | Includes issues from the Security and Health domains. `INFO` issues are not included. For more information, see [Overview of the Issues page](../../../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/overview-of-the-issues-page.md). |
| `it_metrics` | IT performance metrics |  |
| `metrics_source` | Data ingestion health metrics |  |
| `parsing_rules_errors` | Errors related to Parsing Rules and Data Model Rules |  |
| `playbook_runs` | Playbook runs |  |
| `playbook_tasks` | Playbook tasks |  |
| `scripts_and_commands_metrics` | Scripts and commands metrics |  |
| `uvm_findings` | Unified Vulnerability Management findings | Primary dataset for analyzing and investigating vulnerabilities in Cortex Vulnerability Management. It provides a unified, queryable view of every vulnerability finding across the organization's attack surface. Each finding combines vulnerability intelligence, asset context, linked issues, and compensating controls. |
| `va_cves` | Host Inventory and Vulnerability Assessment |  |
| `va_endpoints` | Host Inventory and Vulnerability Assessment |  |
