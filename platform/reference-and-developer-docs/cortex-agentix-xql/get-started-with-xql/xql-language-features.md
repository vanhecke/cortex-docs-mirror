# XQL language features
> Learn about XQL language features for querying network and endpoint data in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/xql-language-features, cortex-xdr/reference-and-developer-docs/cortex-xdr-xql/get-started-with-xql/xql-language-features, cortex-cloud-posture-management/cortex-cloud-xql/get-started-with-xql/xql-language-features, cortex-cloud-runtime-security/cortex-cloud-xql/get-started-with-xql/xql-language-features, cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/xql-language-features

[only XSIAM]

The Cortex Query Language (XQL) enables you to query for information contained in a wide variety of data sources in Cortex XSIAM for rigorous endpoint and network event analysis. Queries require a dataset, or data source, to run against. In a dataset query, unless otherwise specified, the query runs against the `xdr_data` dataset, which contains all raw log information that Cortex XSIAM collects from all Cortex product agents, including EDR data, and PAN NGFW data. In XDM queries, you must specify the dataset mapped to the XDM that you want to run your query against. For both types of queries, you can also import data from third parties and then query against those datasets as well.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

The Cortex Query Language (XQL) enables you to query for information contained in a wide variety of data sources in Cortex for rigorous endpoint and network event analysis. Queries require a dataset, or data source, to run against. Unless otherwise specified, the query runs against the `xdr_data` dataset, which contains all raw log information that Cortex collects from all Cortex product agents, including EDR data, and PAN NGFW data. You can also import data from third parties and then query against those datasets as well.

[/only]

[only AGENTIX]

The Cortex Query Language (XQL) enables you to query for information contained in a wide variety of data sources in Cortex AgentiX to investigate and analyze security data. Queries require a dataset, or data source, to run against. In a dataset query, unless otherwise specified, the query runs against the default dataset, `xdr_data`. You can change the default dataset on the **Dataset Management** page. For more information, see [What are datasets?](../../../configure-cortex-xsiam/data-management/dataset-management/what-are-datasets.md). In XDM queries, you must specify the dataset mapped to the XDM that you want to run your query against. For both types of queries, you can also query datasets that contain data collected from third-party sources through integrations.

[/only]

You submit XQL queries to Cortex using the **Investigation & Response** → **Search** → **XQL Search** user interface.

[only XSIAM XDR AGENTIX]

XQL is similar to other query languages, and it uses some of the same functions as can be found in many SQL implementations, but it is not SQL. XQL forms queries in stages. Each stage performs a specific query operation and is separated by a pipe (`|`) character. To help you create an eﬀective XQL query with the proper syntax, the query ﬁeld in the user interface provides suggestions and deﬁnitions as you type. For example, the following dataset query uses three stages to identify the dataset to query, identify the field to be retrieved from the dataset, and then set a filter that identifies which records should be retrieved as part of the query:

[/only]

[only XSIAM AGENTIX]

```sql
dataset = xdr_data 
| fields os_actor_process_file_size as osapfs 
| filter to_string(osapfs) = "12345"
```

[/only]

[only CLOUD-PM CLOUD-RT]

XQL is similar to other query languages, and it uses some of the same functions as can be found in many SQL implementations, but it is not SQL. XQL forms queries in stages. Each stage performs a specific query operation and is separated by a pipe (`|`) character. To help you create an eﬀective XQL query with the proper syntax, the query ﬁeld in the user interface provides suggestions and deﬁnitions as you type. For example, the following query uses three stages to identify the dataset to query, identify the field to be retrieved from the dataset, and then set a filter that identifies which records should be retrieved as part of the query:

[/only]

[only XDR CLOUD-PM CLOUD-RT]

```programlisting
dataset = xdr_data 
| fields os_actor_process_file_size as osapfs 
| filter to_string(osapfs) = "12345"
```

[/only]

**Note:**
### Tip

When creating XQL queries, you can:

* Use the up and down arrow keys to navigate through the auto-suggestion commands and definitions.
* Select an auto-suggestion command by pressing either the **Enter** or **Tab** key.
* Press **Shift**+**Enter** to add a new line, and easily ignore the auto-suggestion output.
* Close the auto-suggestion output by pressing the **Esc** key.

XQL supports:

[only XSIAM]

* Simple queries.
* Filters that identify a subset of records to return in the result set.
* Joins and Unions.
* Aggregations.
* Queries against standard datasets.
* Queries against presets, which are collections of information that are specific to a given type of network or endpoint activity, such as authentication or file transfers.
* Queries against custom imported datasets.
* Queries against the XDM.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

* Simple queries.
* Filters that identify a subset of records to return in the result set.
* Joins and Unions.
* Aggregations.
* Queries against standard datasets.
* Queries against presets, which are collections of information that are specific to a given type of network or endpoint activity, such as authentication or file transfers.
* Queries against custom imported datasets.

[/only]

[only AGENTIX]

* Simple queries.
* Filters that identify a subset of records to return in the result set.
* Joins and Unions.
* Aggregations.
* Queries against standard datasets.
* Queries against presets, which are collections of information that are specific to a given type of network or host activity, such as authentication or file transfers.
* Queries against custom imported datasets.
* Queries against the XDM.

[/only]
