---
description: Learn more about how to build XQL queries in the Query Builder.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# How to build XQL queries

The Cortex Query Language (XQL) enables you to query data ingested into Cortex Cloud for rigorous endpoint and network event analysis returning up to 1M results. To help you create an eﬀective XQL query with the proper syntax, the query ﬁeld in the user interface provides suggestions and deﬁnitions as you type.

XQL forms queries in stages. Each stage performs a specific query operation and is separated by a pipe character (|). Queries require a dataset, or data source, to run against. Unless otherwise specified, the query runs against the **`xdr_data`** dataset, which contains all log information that Cortex Cloud collects from all Cortex product agents, including EDR data, and PAN NGFW data. In XDM queries, you must specify the dataset mapped to the XDM that you want to run your query against.

{% hint style="info" %}
### Important

Forensic datasets are not inlcuded by default in XQL query results, unless the dataset query is explicitly defined to use a forensic dataset.
{% endhint %}

<details>

<summary>Dataset query syntax</summary>

In a dataset query, unless otherwise specified, the query runs against the `xdr_data` dataset, which contains all log information that Cortex Cloud collects from all Cortex product agents, including EDR data, and PAN NGFW data. In a dataset query, if you are running your query against a dataset that has been set as default, there is no need to specify a dataset. Otherwise, specify a dataset in your query. The Dataset Queries lists the available datasets, depending on system configuration.

{% hint style="info" %}
### Note

* Users with different dataset permissions can receive different results for the same XQL query.
* An administrator or a user with a predefined user role can create and view queries built with an unknown dataset that currently does not exist in Cortex Cloud. All other users can only create and view queries built with an existing dataset.
* When you have more than one dataset or lookup, you can change your default dataset by navigating to **Settings** → **Configurations** → **Data Management** → **Dataset Management**, right-click on the appropriate dataset, and select **Set as default**. For more information about setting default datasets, see [Dataset management](../../data-management/dataset-management).
{% endhint %}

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

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>You can build a query that investigates data in both a cold dataset and a hot dataset in the same query. In addition, as the hot storage dataset format is the default option and represents the fully searchable storage, this format is used throughout this guide for investigation and threat hunting. For more information on hot and cold storage, see <a href="../../data-management/dataset-management">Dataset management</a>.</p></div>

When using the hot storage default format, this returns every `xdr_data` record contained in your Cortex Cloud instance over the time range that you provide to the XQL Search user interface. This can be a large amount of data, which may take a long time to retrieve. You can use a `limit` stage to specify how many records you want to retrieve.

There is no practical limit to the number of stages that you can specify. See [Stages](https://app.gitbook.com/s/fUtoMSNyY2P8jbK3cQsM/readme/stages) for information on all the supported stages.

In the `xdr_data` dataset, every user ﬁeld included in the raw data for network, authentication, and login events has an equivalent normalized user ﬁeld associated with it that displays the user information in the following standardized format:

`<company domain>\<username>`

For example, the `login_data` ﬁeld has the `login_data_dst_normalized_user` ﬁeld to display the content in the standardized format. To ensure the most accurate results, we recommend that you use these `normalized_user` ﬁelds when building your queries.

</details>

<details>

<summary>Additional components</summary>

XQL queries can contain different components, such as functions and stages, depending on the type of query you want to build. For a complete list of the syntax options available with example queries, see [Stages](https://app.gitbook.com/s/fUtoMSNyY2P8jbK3cQsM/readme/stages) and [Functions](https://app.gitbook.com/s/fUtoMSNyY2P8jbK3cQsM/readme/functions/index).

</details>

**Get started with XQL queries**

Before you begin running XQL queries, consider the following information:

*   Use the interface to help you build queries

    Cortex Cloud offers features in the XQL search interface to help you build queries. For more information, see [Useful XQL user interface features](../../cases-and-issues/investigation-and-response/build-xql-queries).
*   Understand query defaults and limitations

    Before you run a query, review this list to better understand query behavior and results. For more information, see [Expected results when querying fields](../../cases-and-issues/investigation-and-response/build-xql-queries).
*   Translate Splunk queries to XQL

    If you have existing Splunk queries, you can translate them to XQL. For more information, see [Translate to XQL](../../cases-and-issues/investigation-and-response/build-xql-queries).

**Useful XQL user interface features**

The user interface contains several useful features for querying data, and for viewing results:

*   **XQL query**: The XQL query field is where you define the parameters of your query. To help you create an effective XQL query, the search field provides suggestions and definitions as you type.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>Schema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type in real time the XQL query and can appear with a slight delay.</p></div>

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Tip</h3><p>When creating XQL queries, you can:</p><ul><li>Use the up and down arrow keys to navigate through the auto-suggestion command suggestions and definitions.</li><li>Select an auto-suggestion command by pressing either the <strong>Enter</strong> or <strong>Tab</strong> key.</li><li>Press <strong>Shift</strong>+<strong>Enter</strong> to add a new line, and easily ignore the auto-suggestion output.</li><li>Close the auto-suggestion output by pressing the <strong>Esc</strong> key.</li></ul></div>
* **Translate to XQL**: Converts your existing Splunk queries to the XQL syntax. When you enable Translate to XQL , both an **SPL query** field and an **XQL query** field are displayed. You can easily add a Splunk query, which is converted automatically into XQL in the **XQL query** ﬁeld. This option is disabled by default.
* **Query Results**: After you create and run an XQL query, you can view, filter, and visualize your **Query Results**.
* **XQL Helper**: Describes common stage commands and provides examples that you can use to build a query.
* **Query Library**: Contains common, predefined queries that you can use or modify to your liking. In addition, there is a personal query library for saving and managing your own queries so that you can share with others, and queries can be shared with you. For more information, see [Manage the Graph Search Query Library](../../graph-search/manage-the-graph-search-query-library).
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

* If specific fields are stated in the [fields](https://app.gitbook.com/s/FOhYBYLdbwpnbJgr6uaX/cortex-xdr-3.x-documentation/cortex-xdr-xql/stages/fields) stage, those exact fields will be returned.
* The `_time` system field will not be added to queries that contain the `comp` stage.
* All current system fields will be returned, even if they are not stated in the query.
* Each new column in the result set created by the [alter](https://app.gitbook.com/s/fUtoMSNyY2P8jbK3cQsM/readme/stages/alter) stage will be added as the last column. You can specify a different column order by modifying the field order in the [fields](https://app.gitbook.com/s/FOhYBYLdbwpnbJgr6uaX/cortex-xdr-3.x-documentation/cortex-xdr-xql/stages/fields) stage of the query.
* Each new column in the result set created by the [comp](https://app.gitbook.com/s/FOhYBYLdbwpnbJgr6uaX/cortex-xdr-3.x-documentation/cortex-xdr-xql/stages/comp) stage will be added as the last column. Other fields that are not in the `group by / calculated` column will be removed from the result set, including the core fields and `_time` system field.
* When no limit is explicitly stated in a `datamodel` query, a maximum of 1,000,000 results are returned (default). When this limit is applied to results using the [limit](https://app.gitbook.com/s/fUtoMSNyY2P8jbK3cQsM/readme/stages/limit) stage, it will be indicated in the user interface.

**Create XQL query**

Review the following topics:

* [How to build XQL queries](../../cases-and-issues/investigation-and-response/build-xql-queries)

{% hint style="warning" %}
#### Prerequisite

* **Query Center** (under **Investigation & Response** → **Search**) requires **View/Edit** permissions to access **XQL Search** and run manual queries.
* **Scheduled Queries** (under **Investigation & Response** → **Search**) requires **View/Edit** permissions to automate queries. The **Schedule** button is only visible in **XQL Search** if you have **View/Edit** permissions for both **Query Center** and **Scheduled Queries**.
{% endhint %}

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

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><ul><li>Whenever the time period is changed in the query window, the <code>config timeframe</code> is automatically set to the time period defined for the entire query, including queries that are part of the <code>join</code> stage. Yet, this won't be visible as part of the query. Only if you manually type in the <code>config timeframe</code> will this be seen in the query.</li><li>These time picker options are available in XQL queries when using XQL Search, XQL Widgets, and when defining XQL Widgets in Reports and Dashboards.</li></ul></div>
4. _(Optional)_ To translate Splunk queries to XQL queries, enable **Translate to XQL**. If you choose to use this feature, enter your Splunk query in the **Splunk** field, click the arrow icon (![translate-to-spl-arrow.png](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-71323bbde54be11af6b419e0c345f2d01f50d2f5%2F49c8fc73157209b7a766a070aef61257efb9b7d6ddc22957f2c8ae2c8e9084a2.png?alt=media\&token=c99493ea-818b-4201-a07e-d729f548dc2c)) to convert to XQL, and then go to Step 6.
5.  Create your query by typing in the query field. Relevant commands, their definitions, and operators are suggested as you type.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Tip</h3><p>When creating XQL queries, you can:</p><ul><li>Use the up and down arrow keys to navigate through the auto-suggestion command suggestions and definitions.</li><li>Select an auto-suggestion command by pressing either the <strong>Enter</strong> or <strong>Tab</strong> key.</li><li>Press <strong>Shift</strong>+<strong>Enter</strong> to add a new line, and easily ignore the auto-suggestion output.</li><li>Close the auto-suggestion output by pressing the <strong>Esc</strong> key.</li></ul></div>

    1.  (Optional) Specify a dataset.

        You only need to specify a dataset if you are running your query against a dataset that you have not set as default. Otherwise, the query runs against the **`xdr_data`** dataset. For more information, see [How to build XQL queries](../../cases-and-issues/investigation-and-response/build-xql-queries).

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
   * **BIOC Rule**: When compatible, saves the query as a BIOC rule. The XQL query must contain a filter for the **event\_type** field.
   * **Correlation Rule**: When compatible, saves the query as a Correlation Rule. For more information, see [What's a correlation rule?](../../threat-management/detection-rules/what-are-detection-rules/whats-a-correlation-rule).
   * **Query to Library**: Saves the query to your personal query library. For more information, see [Manage the Graph Search Query Library](../../graph-search/manage-the-graph-search-query-library).
   * **Widget to Library**: For more information, see [Create XQL widgets](../../dashboards-and-reports/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-xql-widgets).

{% hint style="info" %}
### Tip

While the query is running, you can navigate away from the page. A notification is sent when the query has finished. You can also **Cancel** the query or run a new query, where you have the option to **Run only new query (cancel previous)** or **Run both queries**.
{% endhint %}

</details>

**Review XQL query results**

Review the following topics:

* [How to build XQL queries](../../cases-and-issues/investigation-and-response/build-xql-queries)
* [Create XQL query](../../cases-and-issues/investigation-and-response/build-xql-queries)

The results of a Cortex Query Language (XQL) query are displayed in the **Query Results** tab.

{% hint style="info" %}
### Note

It's also possible to graph the results displayed. For more information, see [Graph query results](../../cases-and-issues/investigation-and-response/build-xql-queries).
{% endhint %}

**Real-time query results**

Cortex Cloud displays partial results for queries run in XQL Search as they are received, subject to the limitations below. In a long-running query, viewing the initial findings enables you to refine, validate, or stop the query.

The partial results are displayed only in the **Table** tab. The results are added to the table as they are received in real time. The incremental query results aren't ordered, so they may not be in sequence.

{% hint style="info" %}
### Limitations

* Real time query results are available only in XQL Search and in free text query.
* Real time results are displayed only for queries run on hot datasets.
* The Sort option is available only after all the data is retrieved.
* When you formulate complex queries, the results will be displayed when the query has finished running completely, and not in real time. Some of the clauses that are included in this restriction are:
  * JOIN - incremental results are supported only when the secondary dataset is smaller in size
  * SORT
  * COMP
  * WINDOWCOMP
  * TOP
{% endhint %}

{% hint style="info" %}
### Note

Results are received incrementally for the first 100K records, or up to 100MB worth of records, whichever comes first. After that, the next update is when the query has finished running completely.
{% endhint %}

<details>

<summary>Understanding the options available to investigate results</summary>

Use the following options in the **Query Results** tab to investigate your query results:

| Option           | Use                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Table tab        | <p>Displays results in rows and columns according to the entity ﬁelds. Columns can be filtered, using their filter icons.</p><p>More options (<img src="https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-5b092e4be32f608365073e2e4f47b91db519604b%2F8484899d72d2d609a169b230702a5e84e371d8c81725def9443d0ac9bc0c1d26.png?alt=media" alt="table-settings.png">) displays table layout options, which are divided into different sections:</p><ul><li>In the <strong>Appearance</strong> section, you can <strong>Show line breaks</strong> for any text field in the <strong>Query Results</strong>. By default, the text in these fields are wrapped unless the <strong>Show line breaks</strong> option is selected. In addition, you can change the way rows and columns are displayed.</li><li><p>In the <strong>Log Format</strong> section, you can change the way that logs are displayed:</p><ul><li><strong>RAW</strong>: Raw format of the entity in the database.</li><li><strong>JSON</strong>: Condensed JSON format with key value distinctions. NULL values are not displayed.</li><li><strong>TREE</strong>: Dynamic view of the JSON hierarchy with the option to collapse and expand the different hierarchies.</li></ul></li><li>In the <strong>Search column</strong> section, you can find a specific column; enable or disable display of columns using the checkboxes.</li></ul><p>Show and hide rows according to a specific field in a specific event: select a cell, right-click it, and then select either <strong>Show rows with …</strong> or <strong>Hide rows with …</strong></p> |
| Graph tab        | Use the **Chart Editor** to visualize the query results.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Advanced tab     | <p>Displays results in a table format which aggregates the entity ﬁelds into one column. You can change the layout, decide whether to <strong>Show line breaks</strong> for any text field in the results table, and change the log format from the <img src="https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-5b092e4be32f608365073e2e4f47b91db519604b%2F8484899d72d2d609a169b230702a5e84e371d8c81725def9443d0ac9bc0c1d26.png?alt=media" alt="table-settings.png"> menu.</p><p>Select <strong>Show more</strong> to pivot an <strong>Expanded View</strong> of the event results that include NULL values. You can toggle between the <strong>JSON</strong> and <strong>Tree</strong> views, search, and <strong>Copy to clipboard</strong>.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Export to File   | <p>Exports the results to a TSV (tab-separated values) ﬁle.</p><ul><li>More options (<img src="https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-5b092e4be32f608365073e2e4f47b91db519604b%2F8484899d72d2d609a169b230702a5e84e371d8c81725def9443d0ac9bc0c1d26.png?alt=media" alt="table-settings.png">) works in a similar way to how it works on the <strong>Table</strong> tab.</li><li><strong>Show more</strong> in the bottom left corner of each row opens the <strong>Expanded View</strong> of the event results that also include NULL values. Here, you can toggle between the <strong>JSON</strong> and <strong>Tree</strong> views, search, and <strong>Copy to clipboard</strong>.</li><li><p><strong>Log format</strong> options change the way that logs are displayed:</p><ul><li><strong>RAW</strong>: Raw format of the entity in the database.</li><li><strong>JSON</strong>: Condensed JSON format with key value distinctions. NULL values are not displayed.</li><li><strong>TREE</strong>: Dynamic view of the JSON hierarchy with the option to collapse and expand the diﬀerent hierarchies.</li></ul></li></ul>                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Refresh          | Refreshes the query results.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Free text search | Searches the query results for text that you specify in the free text search. Click the **Free text search** icon to reveal or hide the free text search field.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Filter           | <p>Enables you to ﬁlter a particular ﬁeld in the interface that is displayed to specify your ﬁlter criteria.</p><p>For integer, boolean, and timestamp (such as <code>_time</code>) ﬁelds, we recommend that you use the <strong>Filter</strong> instead of the <strong>Free text</strong> search, in order to retrieve the most accurate query results.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Fields menu      | <p>Filters query results. To quickly set a ﬁlter, Cortex Cloud displays the top ten results from which you can choose to build your ﬁlter. This option is only available in the <strong>Table</strong> and <strong>Advanced</strong> tabs,</p><p>From within the Fields menu, click on any ﬁeld (excluding JSON and array ﬁelds) to see a histogram of all the values found in the result set for that ﬁeld. This histogram includes:</p><ul><li>A count of the total number of times a value was found in the result set.</li><li>The value's frequency as a percentage of the total number of values found for the ﬁeld.</li><li>A bar chart showing the value's frequency.</li></ul><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>In order for Cortex Cloud to provide a histogram for a ﬁeld, the ﬁeld must not contain an array or a JSON object.</p></div>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

</details>

<details>

<summary>Available options for saving results</summary>

The Save As options save your query for future use:

* **BIOC Rule**: When compatible, saves the query as a BIOC rule. The XQL query must contain a filter for the **event\_type** field.
* **Correlation Rule**: When compatible, saves the query as a Correlation Rule. For more information, see [What's a correlation rule?](../../threat-management/detection-rules/what-are-detection-rules/whats-a-correlation-rule).
* **Query to Library**: Saves the query to your personal query library. For more information, see [Manage the Graph Search Query Library](../../graph-search/manage-the-graph-search-query-library).
* **Widget to Library**: For more information, see Create XQL widgets.

</details>

<details>

<summary>Investigating results in the Causality View or Timeline View</summary>

You can continue investigating the query results in the Causality View or Timeline by right-clicking the event and selecting the desired view. This option is available for the following types of events:

* Process (except for those with an event sub-type of termination)
* Network
* File
* Registry
* Injection
* Load image
* System calls
* Event logs for Windows
* System authentication logs for Linux

For network stories, you can pivot to the Causality View only. For cloud Cortex Cloud events and Cloud Audit Logs, you can only pivot to the Cloud Causality View, while software-as-a-service (SaaS) related issues for audit stories, such as Office 365 audit logs and normalized logs, you can only pivot to the SaaS Causality View.

</details>

<details>

<summary>Add file path to Malware Profile allowed list</summary>

Add a file path to your existing Malware Profile allowed list by right-clicking a \<path> field, such as **target\_process\_path**, and select **Add \<path type> to malware profile allow list**.

</details>

**Translate to XQL**

To help you easily convert your existing Splunk queries to the Cortex Query Language (XQL) syntax, Cortex Cloud includes a toggle called **Translate to XQL** in the query ﬁeld in the user interface. When building your XQL query and this option is selected, both a **SPL query** field and **XQL query** field are displayed, so you can easily add a Splunk query, which is converted to XQL in the XQL query field. This option is disabled by default, so only the **XQL query** field is displayed.

{% hint style="info" %}
### Important

This feature is still in a Beta state and you will find that not all Splunk queries can be converted to XQL. This feature will be improved upon in the upcoming releases to support greater Splunk query translations to XQL.
{% endhint %}

<details>

<summary>Supported functions in Splunk</summary>

The following table details the supported functions in Splunk that can be converted to XQL in Cortex Cloud with an example of a Splunk query and the resulting XQL query. In each of these examples, the `xdr_data` dataset is used.

| Splunk Function/Stage          | Splunk Query Example                                                                                                                                          | Resulting XQL Query Example                                                                                                                                                                                                               |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `avg`                          | `index=xdr_data \| stats avg(dst_association_strength)`                                                                                                       | `dataset in (xdr_data) \| comp avg(dst_association_strength)`                                                                                                                                                                             |
| `bin`                          | `index = xdr_data \| bin _time span=5m`                                                                                                                       | `dataset in (xdr_data) \| bin _time span=5m`                                                                                                                                                                                              |
| `coalesce`                     | `index= xdr_data \| eval product_or_vendor_not_null=coalesce(_product, _vendor )`                                                                             | `dataset in (xdr_data) \| alter product_or_vendor_not_null = coalesce(_product, _vendor)`                                                                                                                                                 |
| `count`                        | `index=xdr_data \| stats count(_product) BY _time`                                                                                                            | `dataset in (xdr_data) \| comp count(_product) by _time`                                                                                                                                                                                  |
| `ctime`                        | `index=xdr_data \| convert ctime(field) as field`                                                                                                             | `dataset in (xdr_data) \| alter field = format_timestamp("%m/%d/%Y %H:%M:%S", to_timestamp(field))`                                                                                                                                       |
| `earliest`                     | `index = xdr_data earliest=24d`                                                                                                                               | `dataset in (xdr_data) \| filter _time >= to_timestamp(add(to_epoch(current_time()),2073600000))`                                                                                                                                         |
| `eval`                         | `index=xdr_data \| eval field = "test"`                                                                                                                       | `dataset in (xdr_data) \| alter field = "test"`                                                                                                                                                                                           |
| `fillnull`                     | `index=xdr_data \| fillnull value = "missing ipv6" agent_ip_addresses_v6`                                                                                     | `dataset in (xdr_data) \| replacenull agent_ip_addresses_v6 = "missing ipv6"`                                                                                                                                                             |
| `floor`                        | `index=xdr_data \| eval floor_test = floor(1.9)`                                                                                                              | `dataset in (xdr_data) \| alter floor_test = floor(1.9)`                                                                                                                                                                                  |
| `iplocation`                   | `index=xdr_data \| inputlookup append=true my_lookup.csv`                                                                                                     | `dataset in (xdr_data) \| union (dataset=my_lookup \| limit 100000000)`                                                                                                                                                                   |
| `iplocation`                   | `index = xdr_data \| inputlookup agent_ip_addresses`                                                                                                          | `dataset in (xdr_data) \| iploc agent_ip_addresses loc_continent AS Continent, loc_country AS Country, loc_region AS Region, loc_city AS City, loc_latlon AS lon`                                                                         |
| `isnotnull`                    | `index=xdr_data \| eval x = isnotnull(agent_hostname)`                                                                                                        | `dataset in (xdr_data) \| alter x = if(agent_hostname != null, true, false)`                                                                                                                                                              |
| `isnull`                       | `index=xdr_data \| eval x = isnull(agent_hostname)`                                                                                                           | `dataset in (xdr_data) \| alter x = if(agent_hostname = null, true, false)`                                                                                                                                                               |
| `json_extract`                 | `index= xdr_data \| eval London=json_extract(dfe_labels,"dfe_labels{0}")`                                                                                     | `dataset in (xdr_data) \| alter London = dfe_labels -> dfe_labels[0]{}`                                                                                                                                                                   |
| `join`                         | `join agent_hostname [index = xdr_data]`                                                                                                                      | `join type=left conflict_strategy=right (dataset in (xdr_data)) as inner agent_hostname = inner.agent_hostname`                                                                                                                           |
| `latest`                       | `index = xdr_data latest=-24d`                                                                                                                                | `dataset in (xdr_data) \| filter _time <= to_timestamp(add(to_epoch(date_floor(current_time(),"d")),-2073600000))`                                                                                                                        |
| `len`                          | `index = xdr_data \| where uri != null \| eval length = len(agent_ip_address)`                                                                                | `dataset in (xdr_data) \| filter agent_ip_addresses != null \| alter agent_ip_address_length = len(agent_ip_addresses)`                                                                                                                   |
| `ltrim(<str>,<trim_chars>)`    | `index=xdr_data \| eval trimed_agent=ltrim("agent_hostname", "agent_")`                                                                                       | `dataset in (xdr_data) \| alter trimed_agent = ltrim("agent_hostname", "agent_")`                                                                                                                                                         |
| `lower`                        | `index = xdr_data \| eval field = lower("TEST")`                                                                                                              | `dataset in (xdr_data) \| alter field = lowercase("TEST")`                                                                                                                                                                                |
| `max`                          | `index =xdr_data \| stats max(action_file_size) by _product`                                                                                                  | `dataset in (xdr_data) \| comp max(action_file_size) by _product`                                                                                                                                                                         |
| `md5`                          | `index=xdr_data \| eval md5_test = md5("test")`                                                                                                               | `dataset in (xdr_data) \| alter md5_test = md5("test")`                                                                                                                                                                                   |
| `median`                       | `index = xdr_data \| stats median(actor_process_file_size) by _time`                                                                                          | `dataset in (xdr_data) \| comp median(actor_process_file_size) by _time`                                                                                                                                                                  |
| `min`                          | `index =xdr_data \| stats min(action_file_size) by _product`                                                                                                  | `dataset in (xdr_data) \| comp min(action_file_size) by _product`                                                                                                                                                                         |
| `mvcount`                      | `index = xdr_data \| where http_data != null \| eval http_data_array_length = mvcount(http_data)`                                                             | `dataset in (xdr_data) \| filter http_data != null \| alter http_data_array_length = array_length(http_data)`                                                                                                                             |
| `mvdedup`                      | `index = xdr_data \| eval s=mvdedup(action_app_id_transitions)`                                                                                               | `dataset in (xdr_data) \| alter s = arraydistinct(action_app_id_transitions)`                                                                                                                                                             |
| `mvexpand`                     | `index = xdr_data \| mvexpand dfe_labels limit = 100`                                                                                                         | `dataset in (xdr_data) \| arrayexpand dfe_labels limit 100`                                                                                                                                                                               |
| `mvfilter`                     | `index = xdr_data \| eval x = mvfilter(isnull(dfe_labels))`                                                                                                   | `dataset in (xdr_data) \| alter x = arrayfilter(dfe_labels, if("@element" = null, true, false) = true)`                                                                                                                                   |
| `mvindex`                      | `index=xdr_data \| eval field = mvindex(action_app_id_transitions, 0)`                                                                                        | `dataset in (xdr_data) \| alter field = arrayindex(action_app_id_transitions, 0)`                                                                                                                                                         |
| `mvjoin`                       | `index=xdr_data \| eval n=mvjoin(action_app_id_transitions, ";")`                                                                                             | `dataset in (xdr_data) \| alter n = arraystring(action_app_id_transitions, ";")`                                                                                                                                                          |
| `pow`                          | `index=xdr_data \| eval pow_test = pow(2, 3)`                                                                                                                 | `dataset in (xdr_data) \| alter pow_test = pow(2, 3)`                                                                                                                                                                                     |
| `relative_time(X,Y)` (`-7d@d`) | `index="xdr_data" \| where _time > relative_time(now(),"-7d@d")`                                                                                              | `dataset in (xdr_data) \| filter _time > to_timestamp(add(to_epoch(date_floor(current_time(),"d")),-604800000))`                                                                                                                          |
| `relative_time(X,Y)` (`+7d@d`) | `index="xdr_data" \| where _time > relative_time(now(),"+7d@d")`                                                                                              | `dataset in (xdr_data) \| filter _time > to_timestamp(add(to_epoch(date_floor(current_time(),"d")),604800000))`                                                                                                                           |
| `replace`                      | `index= xdr_data \| eval description = replace(agent_hostname,"\(","NEW")`                                                                                    | `dataset in (xdr_data) \| alter description = replace(agent_hostname, concat("\\(", "NEW"))`                                                                                                                                              |
| `rex`                          | `index=xdr_data action_local_ip!="0.0.0.0" \| rex field=action_local_ip "(?<src_ip>\d+\.\d+\.\d+\.48)" \| where src_ip != "" \| table action_local_ip src_ip` | `dataset in (xdr_data) \| filter (action_local_ip != "0.0.0.0" AND action_local_ip != null) \| alter src_ip = arrayindex(regextract(action_local_ip, "(\d+\.\d+\.\d+\.48)"), 0) \| filter src_ip != "" \| fields action_local_ip, src_ip` |
| `round`                        | `index=xdr_data \| eval round_num = round(3.5)`                                                                                                               | `dataset in (xdr_data) \| alter round_num = round(3.5)`                                                                                                                                                                                   |
| `rtrim`                        | `index=xdr_data \| eval trimed_hostname=rtrim("agent_hostname", "hostname")`                                                                                  | `dataset in (xdr_data) \| alter trimed_hostname = rtrim("agent_hostname", "hostname")`                                                                                                                                                    |
| `search`                       | `index = xdr_data \| eval ip="192.0.2.56" \| search ip="192.0.2.0/24"`                                                                                        | `dataset in (xdr_data) \| alter ip = "192.0.2.56" \| filter incidr(ip,"192.0.2.0/24") = true`                                                                                                                                             |
| `sha256`                       | `index = xdr_data \| eval sha256_test = sha256("test")`                                                                                                       | `dataset in (xdr_data) \| alter sha256_test = sha256("test")`                                                                                                                                                                             |
| `sort (ascending order)`       | `index = xdr_data \| sort action_file_size`                                                                                                                   | `dataset in (xdr_data) \| sort asc action_file_size \| limit 10000`                                                                                                                                                                       |
| `sort (descending order)`      | `index = xdr_data \| sort -action_file_size`                                                                                                                  | `dataset in (xdr_data) \| sort desc action_file_size \| limit 10000`                                                                                                                                                                      |
| `spath`                        | `index = xdr_data \| spath output=myfield input=action_network_http path=headers.User-Agent`                                                                  | `dataset in (xdr_data) \| alter myfield = json_extract(action_network_http,"$.headers.User-Agent")`                                                                                                                                       |
| `split`                        | `index = xdr_data \| where mac != null \| eval split_mac_address = split(mac,":")`                                                                            | `dataset in (xdr_data) \| filter mac != null \| alter split_mac_address = split(mac, ":")`                                                                                                                                                |
| `stats`                        | `index=xdr_data \| stats count(event_type) by _time`                                                                                                          | `dataset in (xdr_data) \| comp count(event_type) by _time`                                                                                                                                                                                |
| `stats dc`                     | `index = xdr_data \| stats dc(_product) BY _time`                                                                                                             | `dataset in (xdr_data) \| comp count_distinct(_product) by _time`                                                                                                                                                                         |
| `strcat`                       | `index=xdr_data \| strcat story_id "/" http_req_before_method comboIP`                                                                                        | `dataset in (xdr_data) \| alter comboIP=concat(if(story_id!=null,story_id,""),"/",if(http_req_before_method!=null,http_req_before_method,""))`                                                                                            |
| `sum`                          | `index=xdr_data \| where action_file_size != null \| stats sum(action_file_size) by _time`                                                                    | `dataset in (xdr_data) \| filter action_file_size != null \| comp sum(action_file_size) by _time`                                                                                                                                         |
| `table`                        | `index = xdr_data \| table _time, agent_hostname, agent_ip_addresses, _product`                                                                               | `dataset in (xdr_data) \| fields _time, agent_hostname, agent_ip_addresses, _product`                                                                                                                                                     |
| `tonumber`                     | `index=xdr_data \| eval tonumber_test = tonumber("90210")`                                                                                                    | `dataset in (xdr_data) \| alter tonumber_test = to_number("90210")`                                                                                                                                                                       |
| `top` (`limit`)                | `index = xdr_data \| where action_app_id_risk > 0 \| top limit=20 action_app_id_risk`                                                                         | `dataset in (xdr_data) \| filter action_app_id_risk > 0 \| top 20 action_app_id_risk top_count as count, top_percent as percent`                                                                                                          |
| `top` (`countfield`)           | `index = xdr_data \| top countfield=count_agent_hostname agent_hostname by _time`                                                                             | `dataset in (xdr_data) \| top 10 agent_hostname by _time top_count as count_agent_hostname, top_percent as percent`                                                                                                                       |
| `top` (`showcount`)            | `index = xdr_data \| where action_app_id_risk > 0 \| top 3 showcount=t action_app_id_risk`                                                                    | `dataset in (xdr_data) \| filter action_app_id_risk > 0 \| top 3 action_app_id_risk top_count as count, top_percent as percent`                                                                                                           |
| `top` (`showperc`)             | `index = xdr_data \| where action_app_id_risk > 0 \| top 3 showperc=t action_app_id_risk`                                                                     | `dataset in (xdr_data) \| filter action_app_id_risk > 0 \| top 3 action_app_id_risk top_count as count, top_percent as percent`                                                                                                           |
| `top` (`percentfield`)         | `index = xdr_data \| top percentfield=agent_hostname_percentage agent_hostname by _time`                                                                      | `dataset in (xdr_data) \| top 10 agent_hostname by _time top_count as count, top_percent as agent_hostname_percentage`                                                                                                                    |
| `upper`                        | `index=xdr_data \| eval field = upper("test")`                                                                                                                | `dataset in (xdr_data) \| alter field = uppercase("test")`                                                                                                                                                                                |
| `var`                          | `index=xdr_data \| stats var (event_type) by _time`                                                                                                           | `dataset in (xdr_data) \| comp var(event_type) by _time`                                                                                                                                                                                  |

</details>

<details>

<summary>How to translate a Splunk query to XQL syntax</summary>

1. Select **Investigation & Response** → **Search** → **XQL Search**.
2. Toggle to **Translate to XQL**, where both a **SPL query** field and **XQL query** field are displayed.
3. Add your Splunk query to the **SPL query** field.
4.  Click the arrow (![translate-to-spl-arrow.png](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-71323bbde54be11af6b419e0c345f2d01f50d2f5%2F49c8fc73157209b7a766a070aef61257efb9b7d6ddc22957f2c8ae2c8e9084a2.png?alt=media\&token=c99493ea-818b-4201-a07e-d729f548dc2c)).

    The **XQL query** field displays the equivalent Splunk query using the XQL syntax.

    You can now decide what to do with this query based on the instructions explained in [Create XQL query](../../cases-and-issues/investigation-and-response/build-xql-queries).

</details>

**Graph query results**

{% hint style="info" %}
### Notice

Building Cortex Query Language (XQL) queries in XQL Search requires a Data Collection add-on.
{% endhint %}

To help you better understand your Cortex Query Language (XQL) query results and share your insights with others, Cortex Cloud enables you to generate graphs and outputs of your query data directly from query results page.

{% hint style="info" %}
### Tip

Alternatively, you can use the Cortex Agentic Assistant to generate custom graphs and charts using natural language prompts. By simply prompting the agent, it will build and execute the query, returning the visual representation. For more information, see [Use natural language to query and visualize your data](../../agentic-assistant-chat/agentic-assistant-chat/use-natural-language-to-query-and-visualize-your-data).
{% endhint %}

1. Select **Investigation & Response** → **Search** → **XQL Search**.
2.  Run an XQL query.

    Example

    Enter the following query:

    ```programlisting
    dataset = xdr_data 
    | fields action_total_upload, _time 
    | limit 10
    ```

    The query returns the `action_total_upload`, a number field, and `_time`, a string field, for up to 10 results.
3. In the **Query Results** section, to graph the results either:

<details>

<summary>Use Chart Editor</summary>

Navigate to **Query Results** → **Chart Editor (**![visualizing-query-results-chart-editor.png](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-fac6c37b8c72c3987f9c202ea9a0e82bae2a5566%2F27342aa800f89679573a273736772a2a4e9b13a24187089cd1ba82c02e9597c3.png?alt=media)**)** to manually build and view the graph using the selected graph parameters:

* **Main**
  *   **Graph Type**: Type of graphs and output options available: **Area**, **Bubble**, **Column**, **Funnel**, **Gauge**, **Line**, **Map**, **Pie**, **Scatter**, **Single Value**, or **Word Cloud**.

      <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>To display the result as a time duration, choose the graph type <strong>Single Value</strong> and enable <strong>Show as Time</strong>. You can then select the <strong>Time Unit</strong> (millisecond, second, minute, or hour) and the <strong>Display format</strong>.</p></div>
  * **Subtype** and **Layout**: Depending on the selected type of graph, choose from the available display options.
  * **Header**: Title your graph.
  * **Show Callouts**: Display numeric values on the graph.
* **Data**
  * **X-axis**: Select a field with a string value.
  * **Y-axis**: Select a field with a numeric value.
  * (Optional) **Series**: For an area, bubble, column, line, map, or scatter chart, you can specify a field (column) to group chart results based on y-axis values. This option is only displayed when one of the supported graph types are selected, and a single y-axis value is selected.
* Depending on the selected type of graph, customize the **Color**, **Font**, and **Legend**.

</details>
