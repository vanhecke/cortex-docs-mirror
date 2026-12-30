# System datasets

Path: Cortex XDR Documentation > Reference and developer docs > Cortex XDR XQL > Get started with XQL > Datasets and presets > System datasets
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/cortex-xdr-xql/get-started-with-xql/datasets-and-presets/system-datasets
Products: cortex-xdr
Summary: Datasets that Cortex XDR generates about its own cases, issues, playbooks, rules, metrics, and health.
Cortex XDR generates these datasets about its own cases, issues, playbooks, rules, metrics, and health. They are available in every tenant.

| Dataset | Contains | Notes |
| --- | --- | --- |
| `asset_groups` | Asset group metadata | Use this dataset to retrieve the human-readable group name for use in queries, reports, and dashboards. |
| `cases` | Cases table in Cortex XDR |  |
| `collection_auditing` | Collector status change audit for collection integrations, custom collectors, and marketplace collectors |  |
| `correlations_auditing` | Correlation rule executions |  |
| `data_ingestion_health` | Data ingestion health metrics | **Deprecated:** This dataset will not be updated after June 2024. Use the `health_alerts` dataset instead. |
| `event_forwarding_errors` | Errors related to event forwarding |  |
| `host_firewall_events` | Cortex XDR Host Firewall enforcement events |  |
| `host_inventory` | Host Inventory and Vulnerability Assessment | Also available as presets. See [System presets](../../get-started-with-xql.md). |
| `issues` | Issues table in Cortex XDR | `INFO` issues are not included. The issue fields included in this dataset are limited to certain fields available in the API. |
| `metrics_source` | Data ingestion health metrics |  |
| `parsing_rules_errors` | Errors related to Parsing Rules and Data Model Rules |  |
| `playbook_runs` | Playbook runs |  |
| `playbook_tasks` | Playbook tasks |  |
| `scripts_and_commands_metrics` | Scripts and commands metrics |  |
| `uvm_findings` | Unified Vulnerability Management findings | Primary dataset for analyzing and investigating vulnerabilities in Cortex Vulnerability Management. It provides a unified, queryable view of every vulnerability finding across the organization's attack surface. Each finding combines vulnerability intelligence, asset context, linked issues, and compensating controls. |
| `va_cves` | Host Inventory and Vulnerability Assessment |  |
| `va_endpoints` | Host Inventory and Vulnerability Assessment |  |
