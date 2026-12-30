# Monitor datasets and dataset views activity

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Data management > Dataset management > Monitor datasets and dataset views activity
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/data-management/dataset-management/monitor-datasets-and-dataset-views-activity
Products: cortex-agentix
Summary: Monitor dataset and dataset view activity in Cortex AgentiX.
> **Warning:** Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).
>
> **Warning:** * Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.
> * Users must have the **Edit Public Datasets** capability to modify datasets marked as **Public** that they do not own.

Cortex AgentiX logs entries for events related to datasets and dataset views monitored activities. Cortex AgentiX stores the logs for 365 days. To view the datasets and dataset views audit logs, select **Settings** → **Management Audit Logs**.

You can customize your view of the logs by adding or removing filters to the **Management Audit Logs** table. You can also filter the page results to narrow down your search. The following table describes the default and optional fields that you can view in the Cortex AgentiX **Management Audit Logs** table:

- Description: Log message that describes the action.
- Email: Email of the user who acted. By default, this field is hidden.
- Host Name: This field is not applicable for datasets and dataset views logs.
- ID: Unique ID of the action. By default, this field is hidden.
- Reason: This field is not applicable to datasets and dataset views logs. By default, this field is hidden.
- Result: The result of the action ( `Success`, `Fail`, or `N/A`)
- Severity: `Critical`
- Severity: `High`
- Severity: `Medium`
- Severity: `Low`
- Severity: `Informational`
- Timestamp: Date and time when the action occurred.
- Type and Sub-Type: **Datasets**: Create dataset, Delete dataset, and Update dataset.
- Type and Sub-Type: **Dataset Views**: Create Dataset View, Delete Dataset View and Update Dataset View.
- Type and Sub-Type: **Permissions** (for both datasets and dataset views): Dataset Management Access Added, Dataset Management Access Changed, Dataset Management Edit Public, and Dataset Management Changed Owner.
- User Name: Name of the user who performed the action.
