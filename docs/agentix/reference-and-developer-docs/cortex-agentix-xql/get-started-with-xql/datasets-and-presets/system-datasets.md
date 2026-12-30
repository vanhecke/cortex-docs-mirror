# System datasets

Path: Cortex AgentiX Documentation > Reference and Developer Docs > Cortex AgentiX XQL > Get started with XQL > Datasets > System datasets
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/datasets-and-presets/system-datasets
Products: cortex-agentix
Summary: Datasets that Cortex AgentiX generates about its own cases, issues, playbooks, rules, metrics, and health.
Cortex AgentiX generates these datasets about its own cases, issues, playbooks, rules, metrics, and health. They are available in every tenant.

| Dataset | Contains | Notes |
| --- | --- | --- |
| `agentix_agents_actions` | Actions run by Cortex AgentiX AI agents, including the agent, the action, and the user | Available only when AI agents are supported in your tenant. |
| `case_to_issue` | Mapping between cases and the issues grouped into them |  |
| `cases` | Cases table in Cortex AgentiX |  |
| `collection_auditing` | Collector status change audit for collection integrations, custom collectors, and marketplace collectors |  |
| `correlations_auditing` | Correlation rule executions |  |
| `indicator_relationship` | Relationships between indicators |  |
| `indicators` | Indicators |  |
| `issues` | Issues table in Cortex AgentiX | `INFO` issues are not included. Includes issues from the Security and Health domains. For more information, see [Overview of the Issues page](../../../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/overview-of-the-issues-page.md). |
| `metrics_source` | Data ingestion health metrics |  |
| `parsing_rules_errors` | Errors related to Parsing Rules and Data Model Rules |  |
| `playbook_runs` | Playbook runs |  |
| `playbook_tasks` | Playbook tasks |  |
| `prompt_logs` | Prompt logs from AI applications |  |
| `scripts_and_commands_metrics` | Scripts and commands metrics |  |
| `xql_query_center_history` | History of XQL queries run in your tenant |  |
