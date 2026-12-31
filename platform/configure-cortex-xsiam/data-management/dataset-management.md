# Dataset management
> Manage Cortex datasets, storage, and period-based retention.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
Topics: data-retention, licensing
src: cortex-xsiam/configure-cortex-xsiam/data-management/dataset-management, cortex-xdr/configure-cortex-xdr/data-management/dataset-management, cortex-cloud-posture-management/data-management/dataset-management, cortex-cloud-runtime-security/data-management/dataset-management, data-security-documentation/data-management/dataset-management, cortex-agentix/configure-cortex-agentix/data-management/dataset-management

**Warning:**
### Prerequisite

Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).

* Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.
* Users must have the **Edit Public Datasets** capability to modify datasets marked as **Public** that they do not own.

[only XSIAM]

The **Dataset Management** page enables you to manage your datasets and understand your overall data storage duration for different retention periods and datasets based on your hot and cold storage licenses, and retention add-ons that extend your storage. You can view details about your Cortex XSIAM licenses and retention add-ons by selecting **Settings** → **Cortex XSIAM License**. For more information on license retention and the defaults provided per license, see [Data retention](../../learn-about-cortex-xsiam/cortex-xsiam-product-licenses/data-retention.md).

**Warning:**
Cortex XSIAM enforces retention on all log-type datasets excluding Host Inventory, Vulnerability Assessment, Metrics, and Users.

[/only]

[only XDR]

The **Dataset Management** page enables you to manage your datasets and understand your overall data storage duration for different retention periods and datasets based on your hot and cold storage licenses, and retention add-ons that extend your storage. You can view details about your Cortex XDR licenses and retention add-ons by selecting **Settings** → **Cortex XDR License**. For more information on license retention and the defaults provided per license, see [Data retention in Cortex XDR](../../learn-about-cortex-xdr/cortex-xdr-license-plan/data-retention-in-cortex-xdr.md).

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

The **Dataset Management** page enables you to manage your datasets and understand your overall data storage duration for different retention periods and datasets based on your hot and cold storage licenses, and retention add-ons that extend your storage. You can view details about your Cortex licenses and retention add-ons by selecting **Settings** → **Cortex License**.

[/only]

[only AGENTIX]

The **Dataset Management** page enables you to manage your datasets and understand your overall data storage duration for different retention periods and datasets based on your hot storage license, and retention add-ons that extend your storage. You can view details about your Cortex AgentiX licenses and retention add-ons by selecting **Settings** → **Cortex AgentiX License**. For more information on license retention and the defaults provided per license, see [Data retention policy](../../learn-about-cortex-agentix/data-retention-policy.md).

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM AGENTIX]

**Note:**
### Important

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

Cortex enforces retention on all log-type datasets excluding Host Inventory, Vulnerability Assessment, Metrics, and Users.

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

**Hot and cold storage**

Your current hot and cold storage licenses, including the default license retention and any additional retention add-ons to extend storage, are listed within the **Hot Storage License** and **Cold Storage License** sections of the **Dataset Management** page. Whenever you extend your license retention, depending on your requirements and license add-ons for both hot storage and cold storage, the add-ons are listed.

**Note:**
Cold storage, in addition to a cold storage license, requires compute units (CU) to run cold storage queries. For more information on CU, see [Manage compute units](manage-compute-units.md).

[/only]

[only XSIAM]

For information on the CU add-on license, see [Cortex XSIAM product licenses](../../learn-about-cortex-xsiam/cortex-xsiam-product-licenses.md).

[/only]

[only XDR]

For information on the CU add-on license, see [Cortex XDR license plan](../../learn-about-cortex-xdr/cortex-xdr-license-plan.md).

[/only]

[only AGENTIX]

Cortex AgentiX enforces retention on all log-type datasets, excluding metrics and users.

**Hot storage**

Your current hot storage license, including the default license retention and any additional retention add-ons to extend storage, are listed within the **Hot Storage License** section of the **Dataset Management** page. Whenever you extend your license retention, depending on your requirements and license add-ons for hot storage, the add-ons are listed.

[/only]

**Additional hot storage**

You can expand your license retention to include flexible Hot Storage based retention to help accommodate varying storage requirements for different retention periods and datasets. This add-on license is available to purchase based on your storage requirements for a minimum of 1,000 GB. If this license is purchased, an **Additional Storage** subheading in the **Hot Storage License** section is displayed on the **Dataset Management** page with a bar indicating how much of the storage is used.

**Note:**
Only datasets that are already handled as part of the GB license are supported for this license. In addition, the retention configuration is only available in Cortex, as opposed to the public APIs.

[only XSIAM]

**Acceleration setting**

Modeling acceleration (XDM on-write) allows you to execute your Data Model rules at ingestion time instead of query time, delivering query speeds comparable to raw datasets. You can configure the default behavior for all future datasets or manage acceleration settings for individual datasets.

#### How to configure acceleration settings

1. Select **Settings** → **Configurations** → **Data Management** → **Dataset Management**.
2. Click **Acceleration Setting**.
3. Select the default setting for newly created datasets:
   * **Disabled** (regular modeling mode): New datasets are ingested normally without write-time modeling. This is the default setting.
   * **Enabled** (accelerated modeling mode): New datasets automatically enable modeling acceleration upon creation.
4. Click **Confirm**.

#### How to manage acceleration for existing datasets

1. Select **Settings** → **Configurations** → **Data Management** → **Dataset Management**.
2. In the **Datasets** table, you can manage acceleration for one or more datasets:
   * **Single dataset**: Right-click the dataset and select **Enable Modeling Acceleration** or **Disable Modeling Acceleration**.
   * **Bulk action**: Multi-select datasets using the checkboxes and click **Enable Modeling Acceleration** or **Disable Modeling Acceleration** in the action bar.

**Note:**
**Enable** is available if at least one selected dataset is eligible and not yet accelerated. **Disable** is available if at least one is currently accelerated. Non-applicable datasets are automatically skipped.

3. Review the confirmation dialog, which details the changes and the expected effect on your **Analytics GB** license consumption.
4. Depending on the action you are taking, click **Enable** or **Disable**.

[/only]

**Edit the retention plan**

On any dataset configured to use Additional Hot Storage, you can edit the retention period. This enables you to view the current retention details and configure the retention. This includes setting the amount of flexible hot storage-based retention designated for a dataset and the priority for the dataset's hot storage.

[only XSIAM AGENTIX]

**How to edit the retention plan**

1. Select Settings → Configurations → Data Management → Dataset Management.
2. In the Datasets table, right-click any dataset designated with flexible hot storage, and select Edit Retention Plan.
3. Set the following parameters:
   * Additional hot storage: Set the amount of flexible hot storage-based retention designated for this dataset in months, where a month is calculated as 31 days.
   * Hot Storage Priority: Select the priority designated for this dataset's hot storage as either Low, Medium, or High.
4. Click Save.

[/only]

**Datasets table**

For each dataset listed in the table, the following information is available:

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

**Note:**
* Certain fields are exposed and hidden by default. An asterisk (\*) is beside every field that is exposed by default.
* **RBAC and SBAC enforcement**: Datasets include dataset permission enforcements in the Cortex Query Language(XQL), Query Center, and XQL Widgets. For example, to view or access any of the **`endpoints`** and **`host_inventory`** datasets, you need role-based access control (RBAC) permissions to the **Endpoint Administration** and **Host Inventory** views. Managed Security Services Providers (MSSP) administration permissions are not enforced on child tenants, but only on the MSSP tenant. While per-object access controls visibility of the dataset itself, underlying data remains governed by Scope-Based Access Control (SBAC).
* **Access control**: User-managed datasets (User, Lookup, Dataset Views, and Correlation) enforce object-level permissions. You only see datasets that you own, that are shared with you, or that are marked as **Public**. Actions such as **Share** and **Change Owner** are only available for these user-managed types.
* **Target command enforcement**: To prevent unauthorized or accidental modifications to data collections, the XQL `target` command is strictly enforced based on object-level permissions. Users must hold an **Editor** or **Owner** role for a specific dataset to append or overwrite its data; users with **Viewer** access are restricted from these actions.

[/only]

[only XSIAM]

| Field | Description |
|---|---|
| \*TYPE | Displays the type of dataset based on the method used to upload the data. The possible values include: Correlation, Lookup, Raw, Snapshot, System, and User. For more information on each dataset type, see [What are datasets?](dataset-management/what-are-datasets.md). |
| \*LOG UPDATE TYPE | Event logs are updated either continuously (**Logs**) or the current state is updated periodically (**State**) as detailed in the **Last Updated** column. |
| \*CREATED BY | Indicates the user who created the dataset. For system-provided datasets, this displays **Palo Alto Networks**. |
| \*LAST UPDATED | Last time the data in the dataset logs were updated.
**Important**
This column is updated once a day. Therefore, if the dataset was created or updated by the target or lookup flows, it's possible that the **Last Updated** value is a day behind when the queries or reports were run as it was before this column was updated.
|
| \*SOURCE | Displays the source principal or process that created or last updated the dataset entries. For system-provided datasets, this displays **Palo Alto Networks**. |
| \*ACCESS | Details the access level of the dataset. For user-managed datasets, this is either **Restricted** or **Public**. For system-managed datasets, this displays **System Default**. |
| \*ADDITIONAL STORAGE | Amount of flexible hot storage-based retention designated for this dataset in months, where a month is calculated as 31 days. |
| \*TOTAL DAYS STORED | Actual number of days that the data is stored in the Cortex XSIAM tenant, which is comprised of the **HOT RANGE** + the **COLD RANGE**. |
| \*HOT RANGE | Details the exact period of the Hot Storage from the start date to the end date. |
| \*COLD RANGE | Details the exact period of the Cold Storage from the start date to the end date. |
| \*TOTAL SIZE STORED | Actual size of the data that is stored in the Cortex XSIAM tenant. If modeling acceleration is enabled, the resulting modeled data (XDM GB) also counts toward your **Analytics GB** license. For the **`xdr_data`** dataset, where the first 31 days of storage are included with your license, the first 31 days are not included in the **TOTAL SIZE STORED** number. |
| \*ADDITIONAL SIZE STORED | Actual size of the additional flexible hot storage data that is stored in the Cortex XSIAM tenant in GB. This number is dependent on the events stored in the hot storage. |
| \*MODELING ACCELERATION | Indicates the acceleration status for the dataset: **Enabled**, **Disabled**, or **N/A** (for unsupported types). For the `xdr_data` dataset, an information icon provides context on selective field acceleration. For more information, see xdr\_data supported fields for acceleration. |
| \*ACCELERATION ENABLED ON | Displays the timestamp when modeling acceleration was last enabled for the dataset. Accelerated queries are only available for data ingested from this timestamp forward. |
| \*AVERAGE DAILY SIZE | Average daily amount stored in the Cortex XSIAM tenant. This number is dependent on the events stored in the hot storage. |
| \*HOT STORAGE PRIORITY | Indicates the priority set for the dataset's hot storage as either **Low**, **Medium**, or **High**. |
| \*TOTAL EVENTS | Number of total events/logs that are stored in the Cortex XSIAM tenant. This number is dependent on the events stored in the hot storage. |
| \*AVERAGE EVENT SIZE | Average size of a single event in the dataset (**TOTAL SIZE STORED** divided by the **TOTAL EVENTS**). This number is dependent on the events stored in the hot storage. |
| \*TTL | For lookup datasets, displays the value of the time to live (TTL) configured for when lookup entries expire and are removed automatically from the dataset. The possible values are:

[/only]

[only XDR CLOUD-PM CLOUD-RT]

| Field | Description |
|---|---|
| \*TYPE | Displays the type of dataset based on the method used to upload the data. The possible values include: Correlation, Lookup, Raw, Snapshot, System, and User. For more information on each dataset type, see What are datasets?. |
| \*LOG UPDATE TYPE | Event logs are updated either continuously (**Logs**) or the current state is updated periodically (**State**) as detailed in the **Last Updated** column. |
| \*CREATED BY | Indicates the user who created the dataset. For system-provided datasets, this displays **Palo Alto Networks**. |
| \*LAST UPDATED | Last time the data in the dataset logs were updated.
**Important**
This column is updated once a day. Therefore, if the dataset was created or updated by the target or lookup flows, it's possible that the **Last Updated** value is a day behind when the queries or reports were run as it was before this column was updated.
|
| \*SOURCE | Displays the source principal or process that created or last updated the dataset entries. For system-provided datasets, this displays **Palo Alto Networks**. |
| \*ACCESS | Details the access level of the dataset. For user-managed datasets, this is either **Restricted** or **Public**. For system-managed datasets, this displays **System Default**. |
| \*ADDITIONAL STORAGE | Amount of flexible hot storage-based retention designated for this dataset in months, where a month is calculated as 31 days. |
| \*TOTAL DAYS STORED | Actual number of days that the data is stored in the Cortex tenant, which is comprised of the **HOT RANGE** + the **COLD RANGE**. |
| \*HOT RANGE | Details the exact period of the Hot Storage from the start date to the end date. |
| \*COLD RANGE | Details the exact period of the Cold Storage from the start date to the end date. |
| \*TOTAL SIZE STORED | Actual size of the data that is stored in the Cortex tenant. This number is dependent on the events stored in the hot storage. For the **`xdr_data`** dataset, where the first 31 days of storage are included with your license, the first 31 days are not included in the **TOTAL SIZE STORED** number. |
| \*ADDITIONAL SIZE STORED | Actual size of the additional flexible hot storage data that is stored in the Cortex tenant in GB. This number is dependent on the events stored in the hot storage. |
| \*AVERAGE DAILY SIZE | Average daily amount stored in the Cortex tenant. This number is dependent on the events stored in the hot storage. |
| \*HOT STORAGE PRIORITY | Indicates the priority set for the dataset's hot storage as either **Low**, **Medium**, or **High**. |
| \*TOTAL EVENTS | Number of total events/logs that are stored in the Cortex tenant. This number is dependent on the events stored in the hot storage. |
| \*AVERAGE EVENT SIZE | Average size of a single event in the dataset (**TOTAL SIZE STORED** divided by the **TOTAL EVENTS**). This number is dependent on the events stored in the hot storage. |
| \*TTL | For lookup datasets, displays the value of the time to live (TTL) configured for when lookup entries expire and are removed automatically from the dataset. The possible values are:

[/only]

[only DSPM]

| Field | Description |
|---|---|
| \*TYPE | Displays the type of dataset based on the method used to upload the data. The possible values include: Correlation, Lookup, Raw, Snapshot, System, and User. For more information on each dataset type, see [What are datasets?](dataset-management/what-are-datasets.md). |
| \*LOG UPDATE TYPE | Event logs are updated either continuously (**Logs**) or the current state is updated periodically (**State**) as detailed in the **Last Updated** column. |
| \*CREATED BY | Indicates the user who created the dataset. For system-provided datasets, this displays **Palo Alto Networks**. |
| \*LAST UPDATED | Last time the data in the dataset logs were updated.
**Important**
This column is updated once a day. Therefore, if the dataset was created or updated by the target or lookup flows, it's possible that the **Last Updated** value is a day behind when the queries or reports were run as it was before this column was updated.
|
| \*SOURCE | Displays the source principal or process that created or last updated the dataset entries. For system-provided datasets, this displays **Palo Alto Networks**. |
| \*ACCESS | Details the access level of the dataset. For user-managed datasets, this is either **Restricted** or **Public**. For system-managed datasets, this displays **System Default**. |
| \*ADDITIONAL STORAGE | Amount of flexible hot storage-based retention designated for this dataset in months, where a month is calculated as 31 days. |
| \*TOTAL DAYS STORED | Actual number of days that the data is stored in the Cortex Data Security tenant, which is comprised of the **HOT RANGE** + the **COLD RANGE**. |
| \*HOT RANGE | Details the exact period of the Hot Storage from the start date to the end date. |
| \*COLD RANGE | Details the exact period of the Cold Storage from the start date to the end date. |
| \*TOTAL SIZE STORED | Actual size of the data that is stored in the Cortex Data Security tenant. This number is dependent on the events stored in the hot storage. For the **`xdr_data`** dataset, where the first 31 days of storage are included with your license, the first 31 days are not included in the **TOTAL SIZE STORED** number. |
| \*ADDITIONAL SIZE STORED | Actual size of the additional flexible hot storage data that is stored in the Cortex Data Security tenant in GB. This number is dependent on the events stored in the hot storage. |
| \*AVERAGE DAILY SIZE | Average daily amount stored in the Cortex Data Security tenant. This number is dependent on the events stored in the hot storage. |
| \*HOT STORAGE PRIORITY | Indicates the priority set for the dataset's hot storage as either **Low**, **Medium**, or **High**. |
| \*TOTAL EVENTS | Number of total events/logs that are stored in the Cortex Data Security tenant. This number is dependent on the events stored in the hot storage. |
| \*AVERAGE EVENT SIZE | Average size of a single event in the dataset (**TOTAL SIZE STORED** divided by the **TOTAL EVENTS**). This number is dependent on the events stored in the hot storage. |
| \*TTL | For lookup datasets, displays the value of the time to live (TTL) configured for when lookup entries expire and are removed automatically from the dataset. The possible values are:

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

- **Forever**: Lookup entries never expire (default).

- **Custom**: Lookup entries expire according to a set number of days, hours, and minutes. The maximum number of days is 99999.

[/only]

[only XSIAM XDR DSPM]

For more information, see [Set time to live for lookup datasets](dataset-management/lookup-datasets/set-time-to-live-for-lookup-datasets.md).
|
| DEFAULT QUERY TARGET | Details whether the dataset is configured to use as your default query target in XQL Search, so when you write your queries you do not need to define a dataset. By default, only the **`xdr_data`** dataset is configured as the **DEFAULT QUERY TARGET** and this field is set to **Yes**. All other datasets have this field set to **No**. When setting multiple default datasets, your query does not need to mention any of the dataset names, and Cortex queries the default datasets using a **`join`**. |
| TOTAL HOT RETENTION | Total hot storage retention configured for the dataset in months, where a month is calculated as 31 days. |
| TOTAL COLD RETENTION | Total cold storage retention configured for the dataset in months, where a month is calculated as 31 days. |

[/only]

[only CLOUD-PM CLOUD-RT]

For more information, see Set time to live for lookup datasets.
|
| DEFAULT QUERY TARGET | Details whether the dataset is configured to use as your default query target in XQL Search, so when you write your queries you do not need to define a dataset. By default, only the **`xdr_data`** dataset is configured as the **DEFAULT QUERY TARGET** and this field is set to **Yes**. All other datasets have this field set to **No**. When setting multiple default datasets, your query does not need to mention any of the dataset names, and Cortex queries the default datasets using a **`join`**. |
| TOTAL HOT RETENTION | Total hot storage retention configured for the dataset in months, where a month is calculated as 31 days. |
| TOTAL COLD RETENTION | Total cold storage retention configured for the dataset in months, where a month is calculated as 31 days. |

[/only]

[only AGENTIX]

**Note:**
* Certain fields are exposed and hidden by default. An asterisk (\*) is beside every field that is exposed by default.
* **RBAC and SBAC enforcement**: Datasets include dataset permission enforcements in the Cortex Query Language(XQL), Query Center, and XQL Widgets. While per-object access controls visibility of the dataset itself, underlying data remains governed by Scope-Based Access Control (SBAC).
* **Access control**: User-managed datasets (User, Lookup, Dataset Views, and Correlation) enforce object-level permissions. You only see datasets that you own, that are shared with you, or that are marked as **Public**. Actions such as **Share** and **Change Owner** are only available for these user-managed types.
* **Target command enforcement**: To prevent unauthorized or accidental modifications to data collections, the XQL `target` command is strictly enforced based on object-level permissions. Users must hold an **Editor** or **Owner** role for a specific dataset to append or overwrite its data; users with **Viewer** access are restricted from these actions.

| Field | Description |
|---|---|
| \*TYPE | Displays the type of dataset based on the method used to upload the data. The possible values include: Correlation, Lookup, Raw, Snapshot, System, and User. For more information on each dataset type, see [What are datasets?](dataset-management/what-are-datasets.md). |
| \*LOG UPDATE TYPE | Event logs are updated either continuously (**Logs**) or the current state is updated periodically (**State**) as detailed in the **Last Updated** column. |
| \*CREATED BY | Indicates the user who created the dataset. For system-provided datasets, this displays **Palo Alto Networks**. |
| \*LAST UPDATED | Last time the data in the dataset logs were updated.
**Important**
This column is updated once a day. Therefore, if the dataset was created or updated by the target or lookup flows, it's possible that the **Last Updated** value is a day behind when the queries or reports were run as it was before this column was updated.
|
| \*SOURCE | Displays the source principal or process that created or last updated the dataset entries. For system-provided datasets, this displays **Palo Alto Networks**. |
| \*ACCESS | Details the access level of the dataset. For user-managed datasets, this is either **Restricted** or **Public**. For system-managed datasets, this displays **System Default**. |
| \*ADDITIONAL STORAGE | Amount of flexible hot storage-based retention designated for this dataset in months, where a month is calculated as 31 days. |
| \*TOTAL DAYS STORED | Actual number of days that the data is stored in the Cortex AgentiX tenant, which is comprised of the **HOT RANGE**. |
| \*HOT RANGE | Details the exact period of the Hot Storage from the start date to the end date. |
| \*TOTAL SIZE STORED | Actual size of the data that is stored in the Cortex AgentiX tenant. This number is dependent on the events stored in the hot storage. For the **`xdr_data`** dataset, where the first 31 days of storage are included with your license, the first 31 days are not included in the **TOTAL SIZE STORED** number. |
| \*ADDITIONAL SIZE STORED | Actual size of the additional flexible hot storage data that is stored in the Cortex AgentiX tenant in GB. This number is dependent on the events stored in the hot storage. |
| \*AVERAGE DAILY SIZE | Average daily amount stored in the Cortex AgentiX tenant. This number is dependent on the events stored in the hot storage. |
| \*HOT STORAGE PRIORITY | Indicates the priority set for the dataset's hot storage as either **Low**, **Medium**, or **High**. |
| \*TOTAL EVENTS | Number of total events/logs that are stored in the Cortex AgentiX tenant. This number is dependent on the events stored in the hot storage. |
| \*AVERAGE EVENT SIZE | Average size of a single event in the dataset (**TOTAL SIZE STORED** divided by the **TOTAL EVENTS**). This number is dependent on the events stored in the hot storage. |
| \*TTL | For lookup datasets, displays the configured time to live (TTL) before entries expire and are removed automatically. **Forever** means entries never expire. **Custom** uses a set number of days, hours, and minutes. The maximum is 99999 days. For more information, see [Set time to live for lookup datasets](dataset-management/lookup-datasets/set-time-to-live-for-lookup-datasets.md). |
| DEFAULT QUERY TARGET | Details whether the dataset is configured to use as your default query target in XQL Search, so when you write your queries you do not need to define a dataset. By default, only the **`xdr_data`** dataset is configured as the **DEFAULT QUERY TARGET** and this field is set to **Yes**. All other datasets have this field set to **No**. When setting multiple default datasets, your query does not need to mention any of the dataset names, and Cortex AgentiX queries the default datasets using a **`join`**. |
| TOTAL HOT RETENTION | Total hot storage retention configured for the dataset in months, where a month is calculated as 31 days. |

[/only]

**Dataset views**

Cortex supports creating dataset views in the `Dataset Management` page to enhance data efficiency and security. Dataset views provide a virtual representation of data from one or more datasets, based on the Cortex Query Language (XQL) query defined, and provide multiple benefits, such as joining datasets into logical subsets through defined queries, manipulating data without altering underlying datasets, and segregating data for specific user needs or access privileges through the per-object access settings.

Once a dataset view is created, you can edit or delete the dataset view by right-clicking the dataset view in the **Dataset Views** table. A dataset view can only be deleted if there are no other dependencies. For example, if a Correlation Rule is based on a dataset view, you wouldn't be able to delete the dataset view until you removed the dataset view from the XQL query of the Correlation Rule.

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

Cortex logs entries for events related to creating, editing, and deleting datasets or dataset views. These monitored activities are available to view in the datasets and dataset views audit logs in the Management Audit Logs. For more information, see [Monitor datasets and dataset views activity](dataset-management/monitor-datasets-and-dataset-views-activity.md).

[/only]

[only AGENTIX]

Cortex AgentiX logs entries for events related to creating, editing, and deleting datasets or dataset views. These monitored activities are available to view in the datasets and dataset views audit logs in the Management Audit Logs. For more information, see Monitor datasets and dataset views activity.

[/only]

**Building XQL dataset view queries**

When building an XQL query to define a dataset view, the query is built in the same way as creating a query through XQL Search. Yet, it's important to be aware of the following points that are specific for dataset view queries:

[only XSIAM]

* The following features are unsupported in dataset view queries:
  * RT Correlation Rules
  * Cortex Data Model (XDM)
  * Query Library
  * Presets
  * Cold storage queries (`cold_dataset = <dataset name>`)
* Only the following XQL stages are supported when building a dataset view query:
  * `alter`
  * `dedup`
  * `fields`
  * `filter`
  * `join`
  * `replacenull`
  * `union`
* Once the dataset view is created, it is listed as an available `dataset` when building your XQL queries as long as you are the owner or have been granted access.

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

* The following features are unsupported in dataset view queries:
  * RT Correlation Rules
  * Query Library
  * Presets
  * Cold storage queries (`cold_dataset = <dataset name>`)
* Only the following XQL stages are supported when building a dataset view query:
  * `alter`
  * `dedup`
  * `fields`
  * `filter`
  * `join`
  * `replacenull`
  * `union`
* Once the dataset view is created, it is listed as an available `dataset` when building your XQL queries as long as you are the owner or have been granted access.

[/only]

[only AGENTIX]

* The following features are unsupported in dataset view queries:
  * RT Correlation Rules
  * Cortex Data Model (XDM)
  * Query Library
  * Presets
* Only the following XQL stages are supported when building a dataset view query:
  * alter
  * dedup
  * fields
  * filter
  * join
  * replacenull
  * union
* Once the dataset view is created, it is listed as an available `dataset` when building your XQL queries as long as you are the owner or have been granted access.

[/only]

**How to create a dataset view**

1. Select Settings → Configurations → Data Management → Dataset Management → Dataset Views.
2. Click New Datset View.
3. Enter a Name and Description (optional) for the dataset view.
4. Create your XQL query for the dataset view by typing in the query box.
5.  (Optional) Click Run to view the query results.

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

    The query must contain no errors, including using only supported commands, to run; otherwise, the Run button remain disabled.
6.  Click Save.

    You'll only be able to save the dataset view if the query contains no errors; otherwise, the Save button is disabled. By default, newly created dataset views are **Restricted**.\
    Once the dataset view is created, you can now control user access permissions through the **Share** action.

[/only]

[only AGENTIX]

    The query must contain no errors, including using only supported commands, to run; otherwise, the Run button remain disabled.
6.  Click Save. By default, newly created dataset views are **Restricted**.

### Note
You'll only be able to save the dataset view if the query contains no errors; otherwise, the Save button is disabled.

Once the dataset view is created, you can now control user access permissions through the **Share** action.

[/only]

**Dataset views access permissions**

Access for dataset views is managed through the same per-object access framework as other datasets and custom objects. By using object-level access, you can ensure that specific dataset views are only accessible to authorized users and user groups. Once the dataset view is shared with the designated principals, they can access it according to their assigned **Viewer** or **Editor** role. For more information, see [Manage access to datasets](../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-datasets.md).

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

**Note:**
Only Account Admins and Instance Administrators have the authority to change the owner of a dataset view.

[/only]

[only AGENTIX]

**Note:**
License Type: Managing Roles requires an Account Admin or Instance Administrator role.

Access permissions for dataset views are configured in the same way that you set dataset access permissions for any dataset through user roles in Cortex AgentiX Access Management. Cortex AgentiX uses role-based access control (RBAC) to manage roles with specific permissions for controlling user access. RBAC helps manage access to Cortex AgentiX components and datasets, so that users, based on their roles, are granted minimal access required to accomplish their tasks. Once the user role is configured to access these dataset views, you can now assign the user role to the designated users or user groups, who you want to access these dataset views.

[/only]

How to set access permissions for dataset views

1. Select **Settings** → **Configurations** → **Access Management**.
2. Under **Dataset Views**, right-click the dataset view and select **Share**.
   * (If sharing is enabled) Search for the **User** or **User Group**.
3. Assign the access level: **Viewer** (read/query) or **Editor** (modify/append).
4. Set the **General access** state:
   * **Restricted**: Private to the Owner and explicitly added principals.
   * **Public**: Visible to all users with the **Dataset Management** RBAC permission enabled.
5. Click **Save**.

For more information on user roles, see [Manage access to datasets](../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-datasets.md).

**Dataset Views table**

For each dataset view listed in the table, information is available. Here are descriptions on the columns that may require further explanation:

| Field | Description |
|---|---|
| \*CREATED BY | The username of the creator or **Palo Alto Networks**. |
| \*SOURCE | Displays the source principal or process for the dataset view. |
| \*ACCESS | The access level, either **Restricted**, **Public**, or **System Default**. |
| SOURCE QUERY | Displays the query used to create the dataset view. |
| IS VALID | Details whether the query for the dataset view is still valid or not. |
| RELATED TABLES | Details the other datasets that are related to this dataset view. |

**Change owner of a dataset or dataset view**

To ensure continuity when personnel changes occur or to hand off management of a resource, administrators can change the ownership of a user-managed dataset (User, Lookup, Dataset Views, or Correlation) or dataset view.

**Note:**
Only Account Admins and Instance Administrators have the authority to change the owner of an object.

1. Select **Settings** → **Configurations** → **Data Management** → **Dataset Management**.
2. In the **Datasets** or **Dataset Views** table, right-click the user-managed item and select **Change Owner**.
3. Select the new owner from the list of users, and click **Change**.
