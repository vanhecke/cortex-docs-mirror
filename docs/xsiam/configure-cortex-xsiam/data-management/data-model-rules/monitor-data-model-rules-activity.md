# Monitor Data Model Rules activity

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Data management > Data Model Rules > Monitor Data Model Rules activity
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/data-management/data-model-rules/monitor-data-model-rules-activity
Products: cortex-xsiam, parsing-and-mapping
Summary: Monitor Data Model Rules activity in Cortex XSIAM.
> **Warning:** ### Prerequisite
>
> **Warning:** Data Model Rules requires **View/Edit** RBAC permissions for **Data Management** (under **Configurations** → **Data Management**), which are the same permissions required for Dataset Management, Parsing Rules, and Event Forwarding.

Cortex XSIAM logs entries for events related to the Data Model Rules monitored activities. Cortex XSIAM stores the logs for 365 days. To view the Data Model Rules audit logs, select **Settings** → **Management Audit Logs**.

To ensure you and your colleagues stay informed about Data Model Rules activity, you can [Configure notification forwarding](../../../onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/configure-notification-forwarding.md) to forward your Data Model Rules audit logs to an email distribution list or Syslog server.

You can customize your view of the logs by adding or removing filters to the **Management Audit Logs** table. You can also filter the page result to narrow down your search. The following table describes the default and optional fields that you can view in the Cortex XSIAM **Management Audit Logs** table:

> **Note:** ### Note
>
> **Note:** Certain fields are exposed and hidden by default. An asterisk (\*) is beside every field that is exposed by default.

- Description\*: Log message that describes the action.
- Email: Email of the user who performed the action.
- Host Name\*: This field is not applicable for Data Model Rules logs.
- ID: Unique ID of the action.
- Reason: This field is not applicable for Data Model Rules logs.
- Result\*: The result of the action ( `Success`, `Fail`, or `Partial`)
- Severity\*: `Critical`
- Severity\*: `High`
- Severity\*: `Medium`
- Severity\*: `Low`
- Severity\*: `Informational`
- Timestamp\*: Date and time when the action occurred.
- Type\* and Sub-Type\*: **XDM Config**:
- **Saving XDM mappings file**: Indicates whenever a Data Model Rule is saved in the editor, the specific changes made to the Cortex Data Model (XDM) mappings. In addition, indicates whenever the changes weren't able to be saved.
- **Disabled**: Indicates the Data Model Rule and associated dataset that are now disabled. This invalid rule is excluded from the query until the changes are made to fix the problem.
- **Enabled**: Indicates the Data Model Rule and associated dataset that have been updated and are now enabled.
- Type\* and Sub-Type\*: **Saving XDM mappings file**: Indicates whenever a Data Model Rule is saved in the editor, the specific changes made to the Cortex Data Model (XDM) mappings. In addition, indicates whenever the changes weren't able to be saved.
- Type\* and Sub-Type\*: **Disabled**: Indicates the Data Model Rule and associated dataset that are now disabled. This invalid rule is excluded from the query until the changes are made to fix the problem.
- Type\* and Sub-Type\*: **Enabled**: Indicates the Data Model Rule and associated dataset that have been updated and are now enabled.
- User Name\*: Name of the user who performed the action.
