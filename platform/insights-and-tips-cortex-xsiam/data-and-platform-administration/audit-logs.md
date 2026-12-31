# Audit logs
> Learn how Cortex audit logs track administrative and investigative activity, retain records, and forward notifications to external services.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
src: cortex-xsiam/insights-and-tips-cortex-xsiam/data-and-platform-administration/audit-logs, cortex-xdr/insights-and-tips-cortex-xdr/data-and-platform-administration/audit-logs, cortex-cloud-posture-management/insights-and-tips-cortex-cloud/data-and-platform-administration/audit-logs, cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/data-and-platform-administration/audit-logs

The management audit log records administrative and investigative activity in your tenant: who performed each action, when, the action type and result, and the affected object.

Logged activity includes:

[only XSIAM]

* Configuration and policy changes, including detection rules, exceptions, and playbooks
* Authentication and API key changes
* Endpoint administration and response actions, including Live Terminal commands
* Case management and remediation
* AI agent actions, including which agent ran each action and which user invoked the agent.

Audit logs are retained for **365 days**. You can forward audit notifications to external destinations, such as syslog or email. See [Monitor administrative activity](../../onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/monitor-administrative-activity.md).

[/only]

[only XDR CLOUD-PM CLOUD-RT]

* Configuration and policy changes, including detection rules, exceptions, and playbooks
* Authentication and API key changes
* Endpoint administration and response actions, including Live Terminal commands
* Case management and remediation

[/only]

[only XDR]

Audit logs are retained for **365 days**. You can forward audit notifications to external destinations, such as syslog or email. See Monitor administrative activity.

[/only]

[only CLOUD-PM CLOUD-RT]

Audit logs are retained for **365 days**. You can forward audit notifications to external destinations, such as syslog or email. See [Monitor administrative activity](../../onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/monitor-administrative-activity.md).

[/only]
