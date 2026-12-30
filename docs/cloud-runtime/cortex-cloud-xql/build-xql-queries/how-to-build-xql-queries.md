# How to build XQL queries

Path: Cortex Cloud Runtime Security > Cortex Cloud XQL > Build XQL queries > How to build XQL queries
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-xql/build-xql-queries/how-to-build-xql-queries
Products: cortex-cloud-runtime, cortex-cloud
Summary: Learn more about how to build XQL queries in the Query Builder.
The Cortex Query Language (XQL) enables you to query data ingested into Cortex Cloud for rigorous endpoint and network event analysis returning up to 1M results. To help you create an eﬀective XQL query with the proper syntax, the query ﬁeld in the user interface provides suggestions and deﬁnitions as you type.

XQL forms queries in stages. Each stage performs a specific query operation and is separated by a pipe character (|). Queries require a dataset, or data source, to run against. Unless otherwise specified, the query runs against the **`xdr_data`** dataset, which contains all log information that Cortex Cloud collects from all Cortex product agents, including EDR data, and PAN NGFW data. In XDM queries, you must specify the dataset mapped to the XDM that you want to run your query against.

> **Note:** ### Important
>
> **Note:** Forensic datasets are not inlcuded by default in XQL query results, unless the dataset query is explicitly defined to use a forensic dataset.

<details>

<summary>Dataset query syntax</summary>

In a dataset query, unless otherwise specified, the query runs against the `xdr_data` dataset, which contains all log information that Cortex Cloud collects from all Cortex product agents, including EDR data, and PAN NGFW data. In a dataset query, if you are running your query against a dataset that has been set as default, there is no need to specify a dataset. Otherwise, specify a dataset in your query. The Dataset Queries lists the available datasets, depending on system configuration.

> **Note:** ### Note
>
> **Note:** * Users with different dataset permissions can receive different results for the same XQL query.
> * An administrator or a user with a predefined user role can create and view queries built with an unknown dataset that currently does not exist in Cortex Cloud. All other users can only create and view queries built with an existing dataset.
> **Note:** * When you have more than one dataset or lookup, you can change your default dataset by navigating to **Settings** → **Configurations** → **Data Management** → **Dataset Management**, right-click on the appropriate dataset, and select **Set as default**. For more information about setting default datasets, see [Dataset management](../../data-management/dataset-management.md).

The basic syntax structure for querying datasets that are not mapped to the XDM is:

```programlisting
dataset = <dataset name> 
    | <stage1> ...
    | <stage2> ... 
    | <stage3> ...
```

or

```programlisting
dataset in (<dataset name>)
    | <stage1> ...
    | <stage2> ...
    | <stage3> ...
```

You can specify a dataset using one of the following formats, which is based on the data retention offerings available in Cortex Cloud.

*   Hot Storage queries use the format `dataset = <dataset name>`. This is the default option.

    Example

    ```programlisting
    dataset = xdr_data
    ```
*   Cold Storage queries use the format `cold_dataset = <dataset name>`.

    Example

    ```programlisting
    cold_dataset = xdr_data
    ```

    > **Note:**
> NoteYou can build a query that investigates data in both a cold dataset and a hot dataset in the same query. In addition, as the hot storage dataset format is the default option and represents the fully searchable storage, this format is used throughout this guide for investigation and threat hunting. For more information on hot and cold storage, see [Dataset management](../../data-management/dataset-management.md).

When using the hot storage default format, this returns every `xdr_data` record contained in your Cortex Cloud instance over the time range that you provide to the XQL Search user interface. This can be a large amount of data, which may take a long time to retrieve. You can use a `limit` stage to specify how many records you want to retrieve.

There is no practical limit to the number of stages that you can specify. See Stages for information on all the supported stages.

In the `xdr_data` dataset, every user ﬁeld included in the raw data for network, authentication, and login events has an equivalent normalized user ﬁeld associated with it that displays the user information in the following standardized format:

`<company domain>\<username>`

For example, the `login_data` ﬁeld has the `login_data_dst_normalized_user` ﬁeld to display the content in the standardized format. To ensure the most accurate results, we recommend that you use these `normalized_user` ﬁelds when building your queries.

</details>

**Additional components**

XQL queries can contain different components, such as functions and stages, depending on the type of query you want to build. For a complete list of the syntax options available with example queries, see Stages and Functions.

**Get started with XQL queries**

Before you begin running XQL queries, consider the following information:

*   Use the interface to help you build queries

    Cortex Cloud offers features in the XQL search interface to help you build queries. For more information, see [Useful XQL user interface features](../../cases-and-issues/investigation-and-response/build-xql-queries.md).
*   Understand query defaults and limitations

    Before you run a query, review this list to better understand query behavior and results. For more information, see [Expected results when querying fields](../../cases-and-issues/investigation-and-response/build-xql-queries.md).
*   Translate Splunk queries to XQL

    If you have existing Splunk queries, you can translate them to XQL. For more information, see [Translate to XQL](../../cases-and-issues/investigation-and-response/build-xql-queries.md).

**Useful XQL user interface features**

The user interface contains several useful features for querying data, and for viewing results:

*   **XQL query**: The XQL query field is where you define the parameters of your query. To help you create an effective XQL query, the search field provides suggestions and definitions as you type.

    > **Note:**
> NoteSchema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type in real time the XQL query and can appear with a slight delay.

    > **Note:**
> TipWhen creating XQL queries, you can:
> - Use the up and down arrow keys to navigate through the auto-suggestion command suggestions and definitions.
> - Select an auto-suggestion command by pressing either the **Enter** or **Tab** key.
> - Press **Shift**+**Enter** to add a new line, and easily ignore the auto-suggestion output.
> - Close the auto-suggestion output by pressing the **Esc** key.

* **Translate to XQL**: Converts your existing Splunk queries to the XQL syntax. When you enable Translate to XQL , both an **SPL query** field and an **XQL query** field are displayed. You can easily add a Splunk query, which is converted automatically into XQL in the **XQL query** ﬁeld. This option is disabled by default.
* **Query Results**: After you create and run an XQL query, you can view, filter, and visualize your **Query Results**.
* **XQL Helper**: Describes common stage commands and provides examples that you can use to build a query.
* **Query Library**: Contains common, predefined queries that you can use or modify to your liking. In addition, there is a personal query library for saving and managing your own queries so that you can share with others, and queries can be shared with you. For more information, see [Manage the Graph Search Query Library](../../graph-search/manage-the-graph-search-query-library.md).
* **Schema**: Contains schema information for every field found in the result set. This information includes the field name, data type, descriptive text (if available), and the dataset that contains the field. Contains the list of all the fields of all the datasets that were involved in the query.

**XQL Query best practices**

Cortex Cloud includes built-in mechanisms for mitigating long-running queries, such as default limits for the maximum number of allowed issues. The following suggestions can help you to streamline your queries:

*   Add a smaller limit to queries by using a `limit` stage.

    The default results for any query is a maximum of 1,000,000 results, when no limit is explicitly stated in the query. Queries based on XQL query entities are limited to 10,000 results. Adding a smaller limit can greatly reduce the response time.

    Example

    ```programlisting
    dataset = microsoft_windows_raw 
    | fields *host* 
    | limit 100
    ```
* Use a small time frame for queries by specifying the specific date and time in the **Timeframe**, such as selecting **Relative time** and defining **Last 30 Minutes**, instead of picking the nearest larger option available or defining an extended time period.
* Use filters that exclude data, along with other possible filters.
* Select the specific fields that you would like to see in the query results.

**Expected results when querying fields**

The following are returned when querying fields:

* If specific fields are stated in the fields stage, those exact fields will be returned.
* The `_time` system field will not be added to queries that contain the `comp` stage.
* All current system fields will be returned, even if they are not stated in the query.
* Each new column in the result set created by the alter stage will be added as the last column. You can specify a different column order by modifying the field order in the fields stage of the query.
* Each new column in the result set created by the comp stage will be added as the last column. Other fields that are not in the `group by / calculated` column will be removed from the result set, including the core fields and `_time` system field.
* When no limit is explicitly stated in a `datamodel` query, a maximum of 1,000,000 results are returned (default). When this limit is applied to results using the limit stage, it will be indicated in the user interface.

**Create XQL query**

Review the following topics:

* [How to build XQL queries](../../cases-and-issues/investigation-and-response/build-xql-queries.md)

> **Warning:** #### Prerequisite
>
> **Warning:** * **Query Center** (under **Investigation & Response** → **Search**) requires **View/Edit** permissions to access **XQL Search** and run manual queries.
> * **Scheduled Queries** (under **Investigation & Response** → **Search**) requires **View/Edit** permissions to automate queries. The **Schedule** button is only visible in **XQL Search** if you have **View/Edit** permissions for both **Query Center** and **Scheduled Queries**.

Build Cortex Query Language (XQL) queries to analyze raw log data stored in Cortex Cloud. You can query datasets using specific syntax.

<details>

<summary>How to create a dataset query</summary>

1. From Cortex Cloud, select **Investigation & Response** → **Search** → **XQL Search**.
2. Click **XQL**.
3.  _(Optional)_ Change the default time period against which to run your query from the time picker at the top right of the window. You can select the required **Timeframe** from any of the following options available:

    * Preset time ranges easily available to select from, such as **24 hours** and **30 days**.
    * Recently used selections from your previous queries.
    * **Relative time**: Define the time frame as the last \<number> minutes, days, or hours by setting the number.
    * **Calendar**: Create a customized time period by selecting the date range from the calendar and the specific **Start Time** and **End Time**.

    > **Note:**
> Note- Whenever the time period is changed in the query window, the `config timeframe` is automatically set to the time period defined for the entire query, including queries that are part of the `join` stage. Yet, this won't be visible as part of the query. Only if you manually type in the `config timeframe` will this be seen in the query.
> - These time picker options are available in XQL queries when using XQL Search, XQL Widgets, and when defining XQL Widgets in Reports and Dashboards.

4. _(Optional)_ To translate Splunk queries to XQL queries, enable **Translate to XQL**. If you choose to use this feature, enter your Splunk query in the **Splunk** field, click the arrow icon ([image: translate-to-spl-arrow.png]) to convert to XQL, and then go to Step 6.
5.  Create your query by typing in the query field. Relevant commands, their definitions, and operators are suggested as you type.

    > **Note:**
> TipWhen creating XQL queries, you can:
> - Use the up and down arrow keys to navigate through the auto-suggestion command suggestions and definitions.
> - Select an auto-suggestion command by pressing either the **Enter** or **Tab** key.
> - Press **Shift**+**Enter** to add a new line, and easily ignore the auto-suggestion output.
> - Close the auto-suggestion output by pressing the **Esc** key.

    1.  (Optional) Specify a dataset.

        You only need to specify a dataset if you are running your query against a dataset that you have not set as default. Otherwise, the query runs against the **`xdr_data`** dataset. For more information, see [How to build XQL queries](../../cases-and-issues/investigation-and-response/build-xql-queries.md).

        Example

        ```programlisting
        dataset = xdr_data
        ```
    2. Press **Enter**, and then type the pipe character (**`|`**). Select a command, and complete the command using the suggested options.
    3.  Continue adding stages until your query is complete.

        Example

        ```programlisting
        dataset = xdr_data 
        | filter agent_os_type = ENUM.AGENT_OS_MAC
        | limit 250  
        ```
6. Choose when to run your query:
   * **Run**: Execute the query immediately.
   * **Schedule**: Automate the execution of the query by specific date, time, or recurring frequency by clicking **Schedule**.
7. _(Optional)_ The Save As options save your query for future use:
   * **BIOC Rule**: When compatible, saves the query as a BIOC rule. The XQL query must contain a filter for the **event_type** field.
   * **Correlation Rule**: When compatible, saves the query as a Correlation Rule. For more information, see [What's a correlation rule?](../../threat-management/detection-rules/what-are-detection-rules/whats-a-correlation-rule.md).
   * **Query to Library**: Saves the query to your personal query library. For more information, see [Manage the Graph Search Query Library](../../graph-search/manage-the-graph-search-query-library.md).
   * **Widget to Library**: For more information, see [Create XQL widgets](../../dashboards-and-reports/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-xql-widgets.md).

> **Note:** ### Tip
>
> **Note:** While the query is running, you can navigate away from the page. A notification is sent when the query has finished. You can also **Cancel** the query or run a new query, where you have the option to **Run only new query (cancel previous)** or **Run both queries**.

</details>

**Review XQL query results**

Review the following topics:

* [How to build XQL queries](../../cases-and-issues/investigation-and-response/build-xql-queries.md)
* [Create XQL query](../../cases-and-issues/investigation-and-response/build-xql-queries.md)

The results of a Cortex Query Language (XQL) query are displayed in the **Query Results** tab.

> **Note:** ### Note
>
> **Note:** It's also possible to graph the results displayed. For more information, see [Graph query results](../../cases-and-issues/investigation-and-response/build-xql-queries.md).

**Real-time query results**

Cortex Cloud displays partial results for queries run in XQL Search as they are received, subject to the limitations below. In a long-running query, viewing the initial findings enables you to refine, validate, or stop the query.

The partial results are displayed only in the **Table** tab. The results are added to the table as they are received in real time. The incremental query results aren't ordered, so they may not be in sequence.

> **Note:** ### Limitations
>
> **Note:** * Real time query results are available only in XQL Search and in free text query.
> * Real time results are displayed only for queries run on hot datasets.
> **Note:** * The Sort option is available only after all the data is retrieved.
> * When you formulate complex queries, the results will be displayed when the query has finished running completely, and not in real time. Some of the clauses that are included in this restriction are:
> **Note:** * JOIN - incremental results are supported only when the secondary dataset is smaller in size
> * SORT
> **Note:** * COMP
> * WINDOWCOMP
> **Note:** * TOP

> **Note:** ### Note
>
> **Note:** Results are received incrementally for the first 100K records, or up to 100MB worth of records, whichever comes first. After that, the next update is when the query has finished running completely.

**Understanding the options available to investigate results**

Use the following options in the **Query Results** tab to investigate your query results:


## Parts

- [Part 2](how-to-build-xql-queries--02-part-2.md)
- [Part 3](how-to-build-xql-queries--03-part-3.md)
