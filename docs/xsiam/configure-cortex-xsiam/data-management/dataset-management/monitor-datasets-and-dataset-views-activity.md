# Monitor datasets and dataset views activity

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Data management > Dataset management > Monitor datasets and dataset views activity
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/data-management/dataset-management/monitor-datasets-and-dataset-views-activity
Products: cortex-xsiam, data-retention
Summary: Monitor dataset and dataset view activity in Cortex XSIAM.
> **Warning:** ### Prerequisite
>
> **Warning:** Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).
>
> **Warning:** * Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.
> * Users must have the **Edit Public Datasets** capability to modify datasets marked as **Public** that they do not own.

Cortex XSIAM logs entries for events related to datasets and dataset views monitored activities. Cortex XSIAM stores the logs for 365 days. To view the datasets and dataset views audit logs, select **Settings** → **Management Audit Logs**.

You can customize your view of the logs by adding or removing filters to the **Management Audit Logs** table. You can also filter the page result to narrow down your search. The following table describes the default and optional fields that you can view in the Cortex XSIAM **Management Audit Logs** table:

> **Note:** ### Note
>
> **Note:** Certain fields are exposed and hidden by default. An asterisk (\*) is beside every field that is exposed by default.

| Field | Description |
| --- | --- |
| Description\* | Log message that describes the action. |
| Email | Email of the user who performed the action. |
| Host Name\* | This field is not applicable for datasets and dataset views logs. |
| ID | Unique ID of the action. |
| Reason | This field is not applicable for datasets and dataset views logs. |
| Result\* | The result of the action (`Success`, `Fail`, or `N/A`) |
| Severity\* | Severity associated with the log: `Critical`, `High`, `Medium`, `Low`, or `Informational`. |
| Timestamp\* | Date and time when the action occurred. |
| Type\* and Sub-Type\* | Additional classifications of dataset and dataset view logs. |
**Datasets**: Create dataset, Delete dataset, Update dataset, Enable acceleration, Disable acceleration, and Default acceleration mode.
**Dataset Views**: Create Dataset View, Delete Dataset View and Update Dataset View.
**Permissions** (for both datasets and dataset views): Dataset Management Access Added, Dataset Management Access Changed, Dataset Management Edit Public, and Dataset Management Changed Owner.
 |
| User Name\*           | Name of the user who performed the action.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
