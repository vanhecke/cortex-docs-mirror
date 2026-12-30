# XQL language features

Path: Cortex AgentiX Documentation > Reference and Developer Docs > Cortex AgentiX XQL > Get started with XQL > XQL language features
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/xql-language-features
Products: cortex-agentix
Summary: Explore Cortex Query Language features for security data in Cortex AgentiX.
The Cortex Query Language (XQL) enables you to query for information contained in a wide variety of data sources in Cortex AgentiX to investigate and analyze security data. Queries require a dataset, or data source, to run against. In a dataset query, unless otherwise specified, the query runs against the default dataset, `xdr_data`. You can change the default dataset on the **Dataset Management** page. For more information, see [What are datasets?](../../../configure-cortex-agentix/data-management/dataset-management/what-are-datasets.md). In XDM queries, you must specify the dataset mapped to the XDM that you want to run your query against. For both types of queries, you can also query datasets that contain data collected from third-party sources through integrations.

You submit XQL queries to Cortex AgentiX using the **Investigation & Response** → **Search** → **XQL Search** user interface.

XQL is similar to other query languages, and it uses some of the same functions as can be found in many SQL implementations, but it is not SQL. XQL forms queries in stages. Each stage performs a specific query operation and is separated by a pipe (`|`) character. To help you create an eﬀective XQL query with the proper syntax, the query ﬁeld in the user interface provides suggestions and deﬁnitions as you type. For example, the following dataset query uses three stages to identify the dataset to query, identify the field to be retrieved from the dataset, and then set a filter that identifies which records should be retrieved as part of the query:

```sql
dataset = xdr_data 
| fields os_actor_process_file_size as osapfs 
| filter to_string(osapfs) = "12345"
```

> **Note:** ### Tip
>
> **Note:** When creating XQL queries, you can:
>
> **Note:** * Use the up and down arrow keys to navigate through the auto-suggestion commands and definitions.
> * Select an auto-suggestion command by pressing either the **Enter** or **Tab** key.
> **Note:** * Press **Shift**+**Enter** to add a new line, and easily ignore the auto-suggestion output.
> * Close the auto-suggestion output by pressing the **Esc** key.

XQL supports:

* Simple queries.
* Filters that identify a subset of records to return in the result set.
* Joins and Unions.
* Aggregations.
* Queries against standard datasets.
* Queries against presets, which are collections of information that are specific to a given type of network or host activity, such as authentication or file transfers.
* Queries against custom imported datasets.
* Queries against the XDM.
