# Audit logs

Path: Cortex XSIAM Documentation > Insights & Tips - Cortex XSIAM > Data and platform administration > Audit logs
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/insights-and-tips-cortex-xsiam/data-and-platform-administration/audit-logs
Products: cortex-xsiam
Summary: Learn how Cortex XSIAM audit logs track administrative and investigative activity, retain records, and forward notifications to external services.
The management audit log records administrative and investigative activity in your tenant: who performed each action, when, the action type and result, and the affected object.

Logged activity includes:

* Configuration and policy changes, including detection rules, exceptions, and playbooks
* Authentication and API key changes
* Endpoint administration and response actions, including Live Terminal commands
* Case management and remediation
* AI agent actions, including which agent ran each action and which user invoked the agent.

Audit logs are retained for **365 days**. You can forward audit notifications to external destinations, such as syslog or email. See [Monitor administrative activity](../../onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/monitor-administrative-activity.md).
