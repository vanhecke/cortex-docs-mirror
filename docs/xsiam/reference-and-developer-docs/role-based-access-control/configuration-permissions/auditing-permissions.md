# Auditing permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Configuration permissions > Auditing permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/configuration-permissions/auditing-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/configuration-permissions/auditing-permissions
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Manage access to Cortex XSIAM audit logs and administrative activity records.

Provides access to view audit logs that track all administrative and operational activities within Cortex XSIAM:

* Management Audit Logs: Track user actions, role modifications, and administrative operations. Go to **Settings** → **Management Audit Logs**.
* Agent Audit Logs: Track endpoint agent activities and related activities. Go to **Settings** → **Agent Audit Logs**.
* XDR Collector Audit Logs: Track XDR collector activities and data collection events. Go to **Settings** → **XDR Collector Audit Logs**.

> **Warning:** ### Caution
>
> **Warning:** The Auditing module is intentionally restricted to View-only access. Audit logs are immutable records designed to maintain compliance and forensic integrity. They cannot be modified or deleted by any user.

- None: No access to any audit logs. — SOC Tier-1 Analyst: No Need for visibility into system activities, unless context is required.
- View: SOC Tier-2 and 3 Analysts, and Threat Hunters: Required for case investigation and understanding event timelines.
- View: Security Engineer: Required for troubleshooting and validating configuration changes.

### Required and recommended permissions

Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Cases & Issues | View | Provides context for audit events related to cases. Strongly recommended. |
| Query Center | View | Enables XQL queries against audit datasets. Strongly recommended. |
| Dashboards | Enabled | View audit-related dashboards for operational visibility. Recommended. |
| Agent Administrations | View | Understand agent-related audit events in the context of endpoint management. Recommended. |
| Host Insights | View | Correlate audit events with host-level context and asset information. Recommended. |
