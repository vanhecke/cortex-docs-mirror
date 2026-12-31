# Monitor datasets and dataset views activity
> Monitor activity for datasets and dataset views.
Applies to: XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
Other versions: XSIAM `../../../configure-cortex-xsiam/data-management/dataset-management/monitor-datasets-and-dataset-views-activity.md`
src: cortex-xdr/configure-cortex-xdr/data-management/dataset-management/monitor-datasets-and-dataset-views-activity, cortex-cloud-posture-management/data-management/dataset-management/monitor-datasets-and-dataset-views-activity, cortex-cloud-runtime-security/data-management/dataset-management/monitor-datasets-and-dataset-views-activity, data-security-documentation/data-management/dataset-management/monitor-datasets-and-dataset-views-activity, cortex-agentix/configure-cortex-agentix/data-management/dataset-management/monitor-datasets-and-dataset-views-activity

[only XDR]

**Monitor datasets and dataset views activity**

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

**Warning:**
### Prerequisite

Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).

[/only]

[only AGENTIX]

**Warning:**
Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).

[/only]

* Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.
* Users must have the **Edit Public Datasets** capability to modify datasets marked as **Public** that they do not own.

Cortex logs entries for events related to datasets and dataset views monitored activities. Cortex stores the logs for 365 days. To view the datasets and dataset views audit logs, select **Settings** → **Management Audit Logs**.

You can customize your view of the logs by adding or removing filters to the **Management Audit Logs** table. You can also filter the page result to narrow down your search. The following table describes the default and optional fields that you can view in the Cortex **Management Audit Logs** table:

[only XDR CLOUD-PM CLOUD-RT DSPM]

**Note:**
Certain fields are exposed and hidden by default. An asterisk (\*) is beside every field that is exposed by default.

| Field | Description |
|---|---|
| Description\* | Log message that describes the action. |
| Email | Email of the user who performed the action. |
| Host Name\* | This field is not applicable for datasets and dataset views logs. |
| ID | Unique ID of the action. |
| Reason | This field is not applicable for datasets and dataset views logs. |
| Result\* | The result of the action ( `Success`, `Fail`, or `N/A`) |
| Severity\* | Severity associated with the log:

[/only]

[only AGENTIX]

| Field | Description |
|---|---|
| Description | Log message that describes the action. |
| Email | Email of the user who acted. By default, this field is hidden. |
| Host Name | This field is not applicable for datasets and dataset views logs. |
| ID | Unique ID of the action. By default, this field is hidden. |
| Reason | This field is not applicable to datasets and dataset views logs. By default, this field is hidden. |
| Result | The result of the action ( `Success`, `Fail`, or `N/A`) |
| Severity | Severity associated with the log:

[/only]

- `Critical`

- `High`

- `Medium`

- `Low`

- `Informational`

[only XDR CLOUD-PM CLOUD-RT DSPM]

|
| Timestamp\* | Date and time when the action occurred. |
| Type\* and Sub-Type\* | Additional classifications of dataset and dataset view logs (Type and Sub-Type):

[/only]

[only AGENTIX]

|
| Timestamp | Date and time when the action occurred. |
| Type and Sub-Type | Additional classifications of dataset and dataset view logs (Type and Sub-Type):

[/only]

- **Datasets**: Create dataset, Delete dataset, and Update dataset.

- **Dataset Views**: Create Dataset View, Delete Dataset View and Update Dataset View.

- **Permissions** (for both datasets and dataset views): Dataset Management Access Added, Dataset Management Access Changed, Dataset Management Edit Public, and Dataset Management Changed Owner.

[only XDR CLOUD-PM CLOUD-RT DSPM]

|
| User Name\* | Name of the user who performed the action. |

[/only]

[only AGENTIX]

|
| User Name | Name of the user who performed the action. |

[/only]
