---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Audit commands

* [getAuditAgentReports](#getauditagentreports)
* [getAuditManagementLogs](#getauditmanagementlogs)

### getAuditAgentReports

***

Gets agent event reports. Supports filtering by multiple fields, which are combined using an AND condition (OR is not supported). When no endpoint ID, endpoint name, type, sub-type, result, or timestamp filter is provided, the command returns the most recent agent audit reports for the tenant (up to the limit, default 30).

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security
* Cloud Posture Security

<details>

<summary>Arguments</summary>

| Argument Name   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Required |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| endpoint\_ids   | A comma-separated list of endpoint IDs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Optional |
| endpoint\_names | A comma-separated list of endpoint names.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Optional |
| types           | The report type. Possible values are: Installation, Policy, Action, Agent Service, Agent Modules, Agent Status.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Optional |
| sub\_types      | The report subtype. Possible values are: Install, Uninstall, Upgrade, Local Configuration, Content Update, Policy Update, Process Exception, Hash Exception, Scan, File Retrieval, File Scan, Terminate Process, Isolate, Cancel Isolation, Payload Execution, Quarantine, Restore, Stop, Start, Module Initialization, Local Analysis Model, Local Analysis Feature Extraction, Fully Protected, OS Incompatible, Software Incompatible, Kernel Driver Initialization, Kernel Extension Initialization, Proxy Communication, Quota Exceeded, Minimal Content, Reboot Required, Missing Disc Access. | Optional |
| results         | The result type. Possible values are: Success, Fail.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Optional |
| timestamp\_gte  | Returns agent reports whose timestamp is greater than or equal to this value. Supports milliseconds (e.g. 1579039377301), relative time (e.g. "3 days"), or ISO date (e.g. "2019-10-21T23:45:00").                                                                                                                                                                                                                                                                                                                                                                                                   | Optional |
| timestamp\_lte  | Returns agent reports whose timestamp is less than or equal to this value. Supports milliseconds (e.g. 1579039377301), relative time (e.g. "3 days"), or ISO date (e.g. "2019-10-21T23:45:00").                                                                                                                                                                                                                                                                                                                                                                                                      | Optional |
| page            | Page number (for pagination). The default is 0 (the first page). Default is 0.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Optional |
| limit           | The maximum number of reports to return. Default is 30.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Optional |
| sort\_by        | The field by which to sort results. Defaults to "timestamp" on the server side if not provided. Possible values are: type, category, trapsversion, timestamp, domain.                                                                                                                                                                                                                                                                                                                                                                                                                                | Optional |
| sort\_order     | The sort order. Defaults to "desc" on the server side if not provided. Possible values are: asc, desc.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.AuditAgentReports.ENDPOINTID** _string_

Endpoint ID.

**Core.AuditAgentReports.ENDPOINTNAME** _string_

Endpoint name.

**Core.AuditAgentReports.DOMAIN** _string_

Agent domain.

**Core.AuditAgentReports.TRAPSVERSION** _string_

Traps version.

**Core.AuditAgentReports.RECEIVEDTIME** _number_

Received time in Epoch time.

**Core.AuditAgentReports.TIMESTAMP** _number_

Timestamp in Epoch time.

**Core.AuditAgentReports.CATEGORY** _string_

Report category (e.g., Audit).

**Core.AuditAgentReports.TYPE** _string_

Report type (e.g., Action, Policy).

**Core.AuditAgentReports.SUBTYPE** _string_

Report subtype (e.g., Fully Protected, Policy Update, Cancel Isolation).

**Core.AuditAgentReports.RESULT** _string_

Report result.

**Core.AuditAgentReports.REASON** _string_

Report reason.

**Core.AuditAgentReports.DESCRIPTION** _string_

Agent report description.

**Endpoint.ID** _string_

The endpoint ID.

**Endpoint.Hostname** _string_

The hostname of the endpoint.

**Endpoint.Domain** _string_

The domain of the endpoint.

</details>

### getAuditManagementLogs

***

Gets audit management logs. Multiple field filters are combined with AND (OR is not supported). With no filters, returns the most recent entries (default 30), sorted by timestamp descending.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security
* Cloud Posture Security

<details>

<summary>Arguments</summary>

| Argument Name  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Required |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| emails         | A comma-separated list of user email addresses.                                                                                                                                                                                                                                                                                                                                                                                                                    | Optional |
| types          | A comma-separated list of audit log types. Possible values are: REMOTE\_TERMINAL, RULES, AUTH, RESPONSE, INCIDENT\_MANAGEMENT, ENDPOINT\_MANAGEMENT, ALERT\_WHITELIST, PUBLIC\_API, DISTRIBUTIONS, STARRED\_INCIDENTS, POLICY\_PROFILES, DEVICE\_CONTROL\_PROFILE, HOST\_FIREWALL\_PROFILE, POLICY\_RULES, PROTECTION\_POLICY, DEVICE\_CONTROL\_TEMP\_EXCEPTIONS, DEVICE\_CONTROL\_GLOBAL\_EXCEPTIONS, GLOBAL\_EXCEPTIONS, MSSP, REPORTING, DASHBOARD, BROKER\_VM. | Optional |
| sub\_types     | A comma-separated list of audit log subtypes.                                                                                                                                                                                                                                                                                                                                                                                                                      | Optional |
| results        | A comma-separated list of result types. Possible values are: SUCCESS, FAIL, PARTIAL.                                                                                                                                                                                                                                                                                                                                                                               | Optional |
| timestamp\_gte | Returns logs whose timestamp is greater than or equal to this value. Supports milliseconds (e.g. 1579039377301), relative time (e.g. "3 days"), or ISO date (e.g. "2019-10-21T23:45:00").                                                                                                                                                                                                                                                                          | Optional |
| timestamp\_lte | Returns logs whose timestamp is less than or equal to this value. Supports milliseconds (e.g. 1579039377301), relative time (e.g. "3 days"), or ISO date (e.g. "2019-10-21T23:45:00").                                                                                                                                                                                                                                                                             | Optional |
| page           | Page number (for pagination). Default is 0.                                                                                                                                                                                                                                                                                                                                                                                                                        | Optional |
| limit          | Maximum number of audit logs to return per page. Default is 30.                                                                                                                                                                                                                                                                                                                                                                                                    | Optional |
| sort\_by       | Specifies the field by which to sort the results. Can be "type", "sub\_type", "result", or "timestamp". Defaults to "timestamp" on the server side if not provided. The server's secondary sort field is "audit\_id". Possible values are: type, sub\_type, result, timestamp.                                                                                                                                                                                     | Optional |
| sort\_order    | The sort order. Can be "asc" (ascending) or "desc" (descending). Defaults to "desc" on the server side if not provided. Possible values are: asc, desc.                                                                                                                                                                                                                                                                                                            | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.AuditManagementLogs.AUDIT\_ID** _number_

The unique identifier of the audit log entry.

**Core.AuditManagementLogs.AUDIT\_OWNER\_NAME** _string_

The name of the audit log owner.

**Core.AuditManagementLogs.AUDIT\_OWNER\_EMAIL** _string_

The email address of the audit log owner.

**Core.AuditManagementLogs.AUDIT\_ASSET\_JSON** _string_

The asset JSON data associated with the audit log.

**Core.AuditManagementLogs.AUDIT\_ASSET\_NAMES** _string_

The asset names associated with the audit log.

**Core.AuditManagementLogs.AUDIT\_HOSTNAME** _string_

The hostname associated with the audit log.

**Core.AuditManagementLogs.AUDIT\_RESULT** _string_

The result of the audit action.

**Core.AuditManagementLogs.AUDIT\_REASON** _string_

The reason for the audit action.

**Core.AuditManagementLogs.AUDIT\_DESCRIPTION** _string_

The description of the audit action.

**Core.AuditManagementLogs.AUDIT\_ENTITY** _string_

The entity type of the audit log.

**Core.AuditManagementLogs.AUDIT\_ENTITY\_SUBTYPE** _string_

The entity subtype of the audit log.

**Core.AuditManagementLogs.AUDIT\_CASE\_ID** _number_

The case ID associated with the audit log.

**Core.AuditManagementLogs.AUDIT\_INSERT\_TIME** _number_

The timestamp when the audit log was inserted.

</details>
