# AI Security permissions

Path: Cortex XDR Documentation > Reference and developer docs > Role-Based Access Control > Cloud Security and Posture Management permissions > AI Security permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/cloud-security-and-posture-management-permissions/ai-security-permissions
Products: cortex-xdr
Summary: Configure permissions for AI Security.
Cloud AI Security provides a comprehensive overview of the AI assets within an organization. It is designed to ensure AI security by offering tools to review and prioritize AI risks effectively. Users access these features by going to Modules → AI Security). This module covers the following:

* AI Security Dashboard: An overview of AI security posture with asset summaries, risk breakdowns, and vulnerability widgets.
* AI Inventory: A comprehensive inventory of all AI assets, such as Models, Model Endpoints, and Software Packages.
* AI Security Issues: Security findings and posture violations related to AI assets.
* AI Security Detection Rules: Rules that detect security issues in AI deployments.

For more information, see Cortex Cloud AI Security.

Requires Cloud Posture Security or Cloud Runtime Security license.

- None: No access to AI Security; AI Security functions are hidden. — 
- View: SOC Tier-1 Analyst: Needs visibility into AI Security issues and threats for initial triage. Can view the AI Security dashboard and inventory to understand the AI asset landscape and identify potential security incidents. Should not modify configurations or detection rules.
- View: SOC Tier-2 Analyst: Requires deeper investigation capabilities for AI security incidents. Can review AI asset details, ecosystem relationships, and posture findings. May need to correlate AI security issues with broader incident context. Should not modify configurations.
- View: Threat Hunter: Needs read-only access to AI Security inventory and issues for proactive threat hunting across AI assets. Can investigate AI ecosystem relationships, review model endpoints, and analyze AI-specific threats like model poisoning and prompt injection. Does not need edit access.
- View/Edit: SOC Tier-3 Analyst: Advanced analysts who may need to tune AI detection rules, manage AI security posture configurations, and take response actions on complex AI security incidents. Requires edit access for rule tuning and case response.
- View/Edit: Security Engineer: Responsible for configuring and maintaining AI Security detection rules, posture policies, and integration with cloud environments. Needs full edit access to manage the AI security infrastructure.

Required and recommended permissions

To effectively secure AI workloads and investigate complex AI-specific threats, analysts and engineers require deep visibility into the underlying cloud configurations, assets, and standard investigation tools:

- Cases & Issues/Action Center: View access: Strongly recommended to view the AI threats that feed into the issues queue and the response actions taken on them.
- Cases & Issues/Action Center: View/Edit: Recommended to actively triage these issues and initiate response actions
- Dashboards & Reports: Enabled: Required to view the AI Security dashboard and widgets.
- Dashboards & Reports: Enabled with checkboxes selected: Recommended to customize the AI Security dashboard and to generate and customize AI security reports.
- Asset Inventory/Groups: View: Strongly recommended to view assets associated with the AI inventory and how they are organized into asset groups.
- Asset Inventory/Groups: View/Edit: Recommended to manage AI-related assets.
- Cloud Security & Compute Policies: View: Strongly recommended. Provides critical context regarding the broader cloud security posture, compliance status, and cloud workload protection policies applied to the infrastructure hosting the AI assets
- Cloud Security & Compute Policies: View/Edit: Recommended to modify AI Security rules, polices, and dashboards.
- Query Center/Query Library: View/Enabled: Strongly recommended for the Query Center to run XQL queries on AI security data for investigation. Recommended for Personal Query to save queries for AI security investigation
- Query Center/Query Library: View/Edit/Enabled with checkboxes selected: Recommended. Create, run, and edit custom XQL queries for AI security analysis.
- Playbooks & Scripts: Enabled — Required to view and understand the automated scripts and playbooks used in AI security response workflows
- Credentials: View — Recommended to view credentials used for AI data source connections.
