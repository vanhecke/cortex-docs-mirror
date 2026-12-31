# What are datasets?
> Learn how Cortex datasets store and organize your data.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
Topics: data-retention
src: cortex-xsiam/configure-cortex-xsiam/data-management/dataset-management/what-are-datasets, cortex-xdr/configure-cortex-xdr/data-management/dataset-management/what-are-datasets, cortex-cloud-posture-management/data-management/dataset-management/what-are-datasets, cortex-cloud-runtime-security/data-management/dataset-management/what-are-datasets, data-security-documentation/data-management/dataset-management/what-are-datasets, cortex-agentix/configure-cortex-agentix/data-management/dataset-management/what-are-datasets

**Warning:**
### Prerequisite

Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).

* Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.
* Users must have the **Edit Public Datasets** capability to modify datasets marked as **Public** that they do not own.

[only XSIAM]

Cortex XSIAM runs every Cortex Query Language (XQL) query against a dataset. A dataset is a collection of column:value sets. If you do not specify a dataset in your query, Cortex XSIAM runs the query against the default datasets configured, which is by default `xdr_data` for a dataset query. The `xdr_data` dataset contains all of the endpoint and network data that Cortex XSIAM collects. For a Cortex Data Model (XDM) query, unless specific datasets are specified, a query will run against all mapped datasets. You can always change the default datasets using the set to default option. You can also upload datasets as a CSV, TSV, or JSON file that contains the data you are interested in querying. These uploaded datasets are called lookup datasets.

It's also possible to create dataset views, which provide a virtual representation of data from one or more datasets, based on the Cortex Query Language (XQL) query defined. Dataset views enhance data efficiency and security. For example, by segregating data for specific user needs or access privileges through the Role-based access control (RBAC) settings. For more information, see [Dataset views](../../data-management.md).

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

Cortex runs every Cortex Query Language (XQL) query against a dataset. A dataset is a collection of column:value sets. If you do not specify a dataset in your query, Cortex runs the query against the default datasets configured, which is by default `xdr_data`. The `xdr_data` dataset contains all of the endpoint and network data that Cortex collects. You can always change the default datasets using the set to default option. You can also upload datasets as a CSV, TSV, or JSON file that contains the data you are interested in querying. These uploaded datasets are called lookup datasets.

[/only]

[only XDR]

IIt's also possible to create dataset views, which provide a virtual representation of data from one or more datasets, based on the Cortex Query Language (XQL) query defined. Dataset views enhance data efficiency and security. For example, by segregating data for specific user needs or access privileges through the Role-based access control (RBAC) settings. For more information, see [Dataset views](../../data-management.md).

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

It's also possible to create dataset views, which provide a virtual representation of data from one or more datasets, based on the Cortex Query Language (XQL) query defined. Dataset views enhance data efficiency and security. For example, by segregating data for specific user needs or access privileges through the Role-based access control (RBAC) settings. For more information, see Dataset views.

[/only]

[only AGENTIX]

Cortex AgentiX runs every Cortex Query Language (XQL) query against a dataset. A dataset is a collection of column:value sets. If you do not specify a dataset in your query, Cortex AgentiX runs the query against the default datasets configured, which is by default `xdr_data` for a dataset query. For a Cortex Data Model (XDM) query, unless specific datasets are specified, a query will run against all mapped datasets. You can always change the default datasets using the set to default option. You can also upload datasets as a CSV, TSV, or JSON file that contains the data you are interested in querying. These uploaded datasets are called lookup datasets.

It's also possible to create dataset views, which provide a virtual representation of data from one or more datasets, based on the Cortex Query Language (XQL) query defined. Dataset views enhance data efficiency and security. For example, by segregating data for specific user needs or access privileges through the Role-based access control (RBAC) settings. For more information, see Dataset management.

[/only]

To query other datasets, you have the following options:

* Set a dataset as default, which enables you to query the datasets without specifying them in the query.
* Name a specific dataset at the beginning of your query with the `dataset` stage command.

**Dataset types**

The type of dataset is based on the method used to upload the data. The possible types include:

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

* **Correlation**: A dataset containing data saved from a correlation rule.
* **Lookup**: A dataset containing key-value pairs that can be used as a reference to correlate to events. For example, a user list with corresponding access privileges. You can import or create a lookup dataset, and then reference the values for a certain key, run queries and take action. For more information, see [Lookup datasets](lookup-datasets.md).
* **Raw**: Every dataset where PANW data is ingested out-of-the-box or third-party data is ingested using a configured dedicated collector. The schema for the raw dataset is automatically generated based on the log data collected by Cortex and the data format sent, such as JSON, CEF, and LEEF.
* **Snapshot**: A dataset that contains only the last successful snapshot of the data, such as Workday or ServiceNow CMDB tables. Snapshot datasets support multi-instance partitioning, which allows multiple collector instances to save data to a single dataset concurrently.
* **System**: Cortex datasets that are created out-of-the-box.
* **User**: If saved by a query using the **`target`** command, the **Type** can be either **User** or **Lookup**.

**Dataset parsers**

To ensure accurate visibility and threat detection within Cortex, the platform utilizes a variety of specialized dataset parsers. The selection and effectiveness of these parsers are directly dependent on the specific data sources ingested, encompassing both the source data (the original log format generated by the device) and the integration configuration. By identifying whether logs arrive as structured JSON, standardized security formats like CEF and LEEF, or unstructured raw text, Cortex can properly parse the information for analysis.

**Supported parser types**

* CEF (Common Event Format): A parser for logs formatted in the ArcSight CEF standard. CEF logs contain a pipe-delimited header with vendor, product, version, event class, name, and severity fields, followed by key-value pair extensions. Commonly used by vendors like Check Point, Fortinet, and Zscaler.
* Cisco ASA: A parser for specific Cisco Adaptive Security Appliance (ASA) syslog messages. Supports logs like connection-related messages (Built/Teardown) and AnyConnect VPN events. Only a subset of Cisco ASA message types is supported.
* Corelight: A parser for network traffic logs generated by Corelight sensors (based on Zeek/Bro). Processes structured JSON logs containing network connection metadata such as connection records, DNS queries, and HTTP transactions.
* Filebeat: A parser for logs collected and forwarded using Elastic Filebeat agents. Extracts the log payload from the Filebeat JSON envelope, handling metadata fields such as timestamps, agent information, and host details.
* JSON: A general-purpose parser for logs sent in standard JSON format. This is the most common format for third-party data sources that send structured data, including cloud services, SaaS applications, and API-based integrations.
*   LEEF (Log Event Extended Format): A parser for the IBM QRadar LEEF standard. LEEF logs contain a tab-delimited or custom-delimited header with version, vendor, product, product version, and event ID fields, followed by key-value pair attributes. Typically used by IBM security products and QRadar-integrated vendors.

### Note
CEF and LEEF logs are often wrapped in a Syslog envelope (RFC 3164/5424). Cortex automatically detects and strips the Syslog header to extract the reporting device IP and hostname before parsing the inner CEEF or LEEF payload.

* Raw Text: A parser for unstructured, plain-text log data that does not conform to any specific structured format. The raw text is ingested as-is and can be processed using parsing rules. This is also the default parser used when the log format cannot be identified or is not explicitly defined.
* WEC (Windows Event Collection): A parser for Windows Event logs collected via Windows Event Forwarding (WEF/WEC). Parses XML-formatted Windows Event logs and converts them into a structured format. Supports Windows Security, System, and Application event logs.
* Windows DNS Debug: A parser for Microsoft Windows DNS Server debug log files. Extracts DNS query and response details including query type, remote IP, protocol, response code, and question name from the Windows DNS debug log format.
* Winlogbeat: A parser for Windows Event logs collected using Elastic Winlogbeat agents. Similar to the WEC parser but handles the Winlogbeat-specific JSON envelope format, extracting Windows Event data along with associated metadata.

[/only]

[only AGENTIX]

* **Correlation**: A dataset containing data saved from a correlation rule.
* **Lookup**: A dataset containing key-value pairs that can be used as a reference to correlate to events. For example, a user list with corresponding access privileges. You can import or create a lookup dataset, and then reference the values for a certain key, run queries and take action. For more information, see [Lookup datasets](lookup-datasets.md).
* **System**: Cortex AgentiX datasets that are created out-of-the-box.
* **User**: If saved by a query using the **`target`** command, the **Type** can be either **User** or **Lookup**.

[/only]

**Datasets in XQL**

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

**Note:**
### Important

By default, forensic datasets are not included in XQL query results, unless the dataset query is explicitly defined to use a forensic dataset.

[/only]

Cortex Query Language (XQL) supports using different languages for dataset and field names. In addition, when setting up your XQL query, it is important to keep in mind the following:

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

* **Enforcement**: XQL Search suggestions and execution respect object-level permissions. You will only see and be able to query datasets that you own, that have been shared with you, or that are marked as **Public**. Additionally, executing the target stage command requires **Editor** or **Owner** permissions on the target dataset. If you have only **Viewer** access, the query will not be allowed to execute and will return a permission error.
* The dataset formats supported are dependent on the data retention offerings available in Cortex according to whether you want to query hot storage or cold storage.
  *   Hot Storage queries are performed on a dataset using the format **`dataset = <dataset name>`**. This is the default option.

      ```programlisting
      dataset = xdr_data
      ```
  *   Cold Storage queries are performed using the format **`cold_dataset = <dataset name>`**.

[/only]

[only XSIAM XDR CLOUD-RT]

      ```programlisting
      cold_dataset = xdr_data
      ```
* Dataset refresh times: While most out-of-the-box system datasets are ingested in near real-time, the following datasets have specific refresh schedules.
  * `endpoints`: Refreshed every hour.
  * `pan_dss_raw`: Refreshed daily.
  * Forensics datasets: Data collection behavior depends on your **Agent Settings** profile.
    * Default: Data is collected as a one-time snapshot and does not update.
    * Scheduled: If you specify a collection interval, the value represents the number of hours between updates, such as an interval of 24 equals once per day.
    * Minimum: The shortest allowable interval is 12 hours.
* Query against a dataset by selecting it with the `dataset` command when you create an XQL query. For more information, see [Create XQL query](../../../detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/how-to-build-xql-queries/create-xql-query.md).
* After your query runs, you can always save your query results as a dataset using the target stage command. The system dynamically creates the dataset, assigns you as the **Owner**, and applies the initial access state defined in your tenant-level settings (**Restricted** by default). For more information on the `target` stage syntax, see [target](../../../../reference/xql/readme/stages/target.md).
* Schema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type in real time the XQL query and can appear with a slight delay.

[/only]

[only XSIAM XDR]

**Dataset field limits**

Cortex enforces a **2,000-field limit** for every dataset. This limit ensures optimal performance and efficiency when processing and querying logs.

If a dataset reaches this limit, Cortex stops parsing and falls back to saving the raw log. To resume automatic parsing when datasets grow unexpectedly, you can add a parsing rule with a `fields` stage in the `INGEST` section. This allows you to explicitly select the specific fields you need for ingestion, even if the total number of potential fields exceeds the 2,000-limit. For more information, see [fields](../parsing-rules/parsing-rules-file-structure-and-syntax/ingest/fields.md).

[/only]

[only CLOUD-PM DSPM]

      ```programlisting
      cold_dataset = xdr_data
      ```
* Dataset refresh times: While most out-of-the-box system datasets are ingested in near real-time, the following datasets have specific refresh schedules.
  * `endpoints`: Refreshed every hour.
  * `pan_dss_raw`: Refreshed daily.
  * Forensics datasets: Data collection behavior depends on your **Agent Settings** profile.
    * Default: Data is collected as a one-time snapshot and does not update.
    * Scheduled: If you specify a collection interval, the value represents the number of hours between updates, such as an interval of 24 equals once per day.
    * Minimum: The shortest allowable interval is 12 hours.
* Query against a dataset by selecting it with the `dataset` command when you create an XQL query. For more information, see Create XQL query.
* After your query runs, you can always save your query results as a dataset using the target stage command. The system dynamically creates the dataset, assigns you as the **Owner**, and applies the initial access state defined in your tenant-level settings (**Restricted** by default). For more information on the `target` stage syntax, see [target](../../../../reference/xql/readme/stages/target.md).
* Schema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type in real time the XQL query and can appear with a slight delay.

[/only]

[only AGENTIX]

* **Enforcement**: XQL Search suggestions and execution respect object-level permissions. You will only see and be able to query datasets that you own, that have been shared with you, or that are marked as **Public**. Additionally, executing the target stage command requires **Editor** or **Owner** permissions on the target dataset. If you have only **Viewer** access, the query will not be allowed to execute and will return a permission error.
* Query against a dataset by selecting it with the `dataset` command when you create an XQL query. For more information, see [Create XQL query](../../../reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/how-to-build-xql-queries.md).
* After your query runs, you can always save your query results as a dataset using the target stage command. The system dynamically creates the dataset, assigns you as the **Owner**, and applies the initial access state defined in your tenant-level settings (**Restricted** by default). For more information on the `target` stage syntax, see [target](../../../../reference/xql/readme/stages/target.md).
* Schema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type in real time the XQL query and can appear with a slight delay.

[/only]

**Managing datasets and dataset views**

You can manage your datasets and dataset views in Cortex from the **Settings** → **Configurations** → **Data Management** → **Dataset Management** page.

Below are some of the main tasks available for all dataset types by right-clicking a particular dataset or dataset view listed in either the **Datasets** or **Dataset Views** table. Only tasks that need further explanation are explained below. Datasets and dataset views can only be deleted if there are no other dependencies. For example, if a Correlation Rule is based on a dataset or dataset view or dataset view, you wouldn't be able to delete the dataset or dataset view until you removed the dataset view from the XQL query of the Correlation Rule.

**Note:**
For more information on tasks specific to lookup datasets, see [Lookup datasets](lookup-datasets.md).

**Share**

Select **Share** to grant specific users or user groups **Viewer** or **Editor** access to the dataset. You can also toggle the **General access** between **Restricted** and **Public**. This option is only available if permitted by your role and tenant-level settings.

**Change Owner**

Administrators can select **Change Owner** to reassign the dataset or dataset view to another user. This is an administrative-only action.

**View Schema**

Select **View Schema** to view the schema information for every field found in the dataset or dataset view result set in the **Schema** tab after running the query in XQL. Each system field in the schema is written with an underscore (`_`) before the name of the field in the **FIELD NAME** column in the table.

**Note:**
Schema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type in real time the XQL query and can appear with a slight delay.

**Set as default**

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

Select **Set as default** to query the dataset without having to specify it in your queries in XQL by typing `dataset = <name of dataset>`. Once configured, the **DEFAULT QUERY TARGET** column entry for this dataset is set to **Yes** in the **Datasets** table. By default, this option is not available when right-clicking the `xdr_data` dataset as this dataset is the only dataset configured as the **DEFAULT QUERY TARGET** as it contains all of the endpoint and network data that Cortex collects. Once you **Set as default** another dataset, you can always remove it by right-clicking the dataset and selecting **Remove from defaults**. When setting multiple default datasets, your query does not need to mention any of the dataset names, and Cortex queries the default datasets using a `join`. This option is only relevant for datasets.

[/only]

[only AGENTIX]

Select Set as default to query the dataset without having to specify it in your queries in XQL by typing `dataset = <name of dataset>`. Once configured, the DEFAULT QUERY TARGET column entry for this dataset is set to Yes in the Datasets table. By default, `xdr_data` is the only dataset configured as the DEFAULT QUERY TARGET. Once you Set as default another dataset, you can always remove it by right-clicking the dataset and selecting Remove from defaults. When setting multiple default datasets, your query does not need to mention any of the dataset names, and Cortex AgentiX queries the default datasets using a `join`. This option is only relevant for datasets.

[/only]

**Copy text to clipboard**

Select **Copy text to clipboard** to copy the name of the dataset or dataset view to your clipboard.
