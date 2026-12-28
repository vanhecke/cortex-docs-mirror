---
description: >-
  Learn more about the monitored Cortex Data Security datasets and dataset views
  activities.
tags:
  - cortex-data-security
---

# Monitor datasets and dataset views activity

{% hint style="warning" %}
### Prerequisite

Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).

* Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.
* Users must have the **Edit Public Datasets** capability to modify datasets marked as **Public** that they do not own.
{% endhint %}

Cortex Data Security logs entries for events related to datasets and dataset views monitored activities. Cortex Data Security stores the logs for 365 days. To view the datasets and dataset views audit logs, select **Settings** → **Management Audit Logs**.

You can customize your view of the logs by adding or removing filters to the **Management Audit Logs** table. You can also filter the page result to narrow down your search. The following table describes the default and optional fields that you can view in the Cortex Data Security **Management Audit Logs** table:

{% hint style="info" %}
### Note

Certain fields are exposed and hidden by default. An asterisk (\*) is beside every field that is exposed by default.
{% endhint %}

| Field                 | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description\*         | Log message that describes the action.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Email                 | Email of the user who performed the action.                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Host Name\*           | This field is not applicable for datasets and dataset views logs.                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ID                    | Unique ID of the action.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Reason                | This field is not applicable for datasets and dataset views logs.                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Result\*              | The result of the action ( `Success`, `Fail`, or `N/A`)                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Severity\*            | <p>Severity associated with the log:</p><ul><li><code>Critical</code></li><li><code>High</code></li><li><code>Medium</code></li><li><code>Low</code></li><li><code>Informational</code></li></ul>                                                                                                                                                                                                                                                                                                                       |
| Timestamp\*           | Date and time when the action occurred.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Type\* and Sub-Type\* | <p>Additional classifications of dataset and dataset view logs (Type and Sub-Type):</p><ul><li><strong>Datasets</strong>: Create dataset, Delete dataset, and Update dataset.</li><li><strong>Dataset Views</strong>: Create Dataset View, Delete Dataset View and Update Dataset View.</li><li><strong>Permissions</strong> (for both datasets and dataset views): Dataset Management Access Added, Dataset Management Access Changed, Dataset Management Edit Public, and Dataset Management Changed Owner.</li></ul> |
| User Name\*           | Name of the user who performed the action.                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
