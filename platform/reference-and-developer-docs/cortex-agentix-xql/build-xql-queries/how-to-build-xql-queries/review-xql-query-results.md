# Review XQL query results
> Review and analyze XQL query results in Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT AGENTIX
Other versions: XDR `../../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/how-to-build-xql-queries/review-xql-query-results.md`; XDR `../../../cortex-xdr-xql/build-xql-queries/how-to-build-xql-queries/review-xql-query-results.md`; XSIAM `../../../../detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/how-to-build-xql-queries/review-xql-query-results.md`
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/how-to-build-xql-queries/review-xql-query-results, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/review-xql-query-results, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/review-xql-query-results, cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/how-to-build-xql-queries/review-xql-query-results

Review the following topics:

[only XSIAM CLOUD-PM AGENTIX]

* How to build XQL queries
* [Create XQL query](create-xql-query.md)

[/only]

[only CLOUD-RT]

* [How to build XQL queries](../../../../cortex-cloud-xql/build-xql-queries/how-to-build-xql-queries.md)
* [Create XQL query](../../../../cortex-cloud-xql/build-xql-queries/how-to-build-xql-queries.md)

[/only]

The results of a Cortex Query Language (XQL) query are displayed in the **Query Results** tab. The results of queries are retained for 72 hours and then purged. To see the results, right click the query and select **Show results.**

[only XSIAM CLOUD-PM CLOUD-RT]

**Note:**
It's also possible to graph the results displayed. For more information, see [Graph query results](graph-query-results.md).

[/only]

[only AGENTIX]

**Note:**
You can graph the results displayed. For more information, see Graph query results.

[/only]

## Real-time query results

Cortex displays partial results for queries run in XQL Search as they are received, subject to the limitations below. In a long-running query, viewing the initial findings enables you to refine, validate, or stop the query.

The partial results are displayed only in the **Table** tab. The results are added to the table as they are received in real time. The incremental query results aren't ordered, so they may not be in sequence.

[only XSIAM]

**Note:**
### Query result Limitations

[/only]

[only AGENTIX]

**Warning:**
### Limitations

[/only]

[only XSIAM AGENTIX]

* Real-time query results are available only in XQL Search and in free text query.
* Real-time results are displayed only for queries run on hot datasets.
* The Sort option is available only after all the data is retrieved.
* When you formulate complex queries, the results will be displayed when the query has finished running completely, and not in real time. Some of the clauses that are included in this restriction are:
  * JOIN - incremental results are supported only when the secondary dataset is smaller in size
  * SORT
  * COMP
  * WINDOWCOMP
  * TOP

[/only]

[only CLOUD-PM CLOUD-RT]

**Note:**
* Real time query results are available only in XQL Search and in free text query.
* Real time results are displayed only for queries run on hot datasets.
* The Sort option is available only after all the data is retrieved.
* When you formulate complex queries, the results will be displayed when the query has finished running completely, and not in real time. Some of the clauses that are included in this restriction are:
  * JOIN - incremental results are supported only when the secondary dataset is smaller in size
  * SORT
  * COMP
  * WINDOWCOMP
  * TOP

[/only]

**Note:**
Results are received incrementally for the first 100K records, or up to 100MB worth of records, whichever comes first. After that, the next update is when the query has finished running completely.

**Understanding the options available to investigate results**

Use the following options in the **Query Results** tab to investigate your query results:

| Option | Use |
|---|---|
| Table tab | Displays results in rows and columns according to the entity ﬁelds. Columns can be filtered, using their filter icons.
More options ([icon: table settings]) displays table layout options, which are divided into different sections:

- In the **Appearance** section, you can **Show line breaks** for any text field in the **Query Results**. By default, the text in these fields are wrapped unless the **Show line breaks** option is selected. In addition, you can change the way rows and columns are displayed.

- In the **Log Format** section, you can change the way that logs are displayed:

- **RAW**: Raw format of the entity in the database.

- **JSON**: Condensed JSON format with key value distinctions. NULL values are not displayed.

- **TREE**: Dynamic view of the JSON hierarchy with the option to collapse and expand the different hierarchies.

- In the **Search column** section, you can find a specific column; enable or disable display of columns using the checkboxes.

Show and hide rows according to a specific field in a specific event: select a cell, right-click it, and then select either **Show rows with …** or **Hide rows with …**
|
| Graph tab | Use the **Chart Editor** to visualize the query results. |
| Advanced tab | Displays results in a table format which aggregates the entity ﬁelds into one column. You can change the layout, decide whether to **Show line breaks** for any text field in the results table, and change the log format from the [icon: table settings] menu.
Select **Show more** to pivot an **Expanded View** of the event results that include NULL values. You can toggle between the **JSON** and **Tree** views, search, and **Copy to clipboard**.
|
| Export to File | Exports the results to a TSV (tab-separated values) ﬁle.

- More options ([icon: table settings]) works in a similar way to how it works on the **Table** tab.

- **Show more** in the bottom left corner of each row opens the **Expanded View** of the event results that also include NULL values. Here, you can toggle between the **JSON** and **Tree** views, search, and **Copy to clipboard**.

- **Log format** options change the way that logs are displayed:

- **RAW**: Raw format of the entity in the database.

- **JSON**: Condensed JSON format with key value distinctions. NULL values are not displayed.

- **TREE**: Dynamic view of the JSON hierarchy with the option to collapse and expand the diﬀerent hierarchies.

|
| Refresh | Refreshes the query results. |
| Free text search | Searches the query results for text that you specify in the free text search. Click the **Free text search** icon to reveal or hide the free text search field. |
| Filter | Enables you to ﬁlter a particular ﬁeld in the interface that is displayed to specify your ﬁlter criteria.
For integer, boolean, and timestamp (such as `_time`) ﬁelds, we recommend that you use the **Filter** instead of the **Free text** search, in order to retrieve the most accurate query results.
|
| Fields menu | Filters query results. To quickly set a ﬁlter, Cortex displays the top ten results from which you can choose to build your ﬁlter. This option is only available in the **Table** and **Advanced** tabs,
From within the Fields menu, click on any ﬁeld (excluding JSON and array ﬁelds) to see a histogram of all the values found in the result set for that ﬁeld. This histogram includes:

- A count of the total number of times a value was found in the result set.

- The value's frequency as a percentage of the total number of values found for the ﬁeld.

- A bar chart showing the value's frequency.

[only XSIAM CLOUD-PM CLOUD-RT]

**Note**
In order for Cortex to provide a histogram for a ﬁeld, the ﬁeld must not contain an array or a JSON object.
|

[/only]

[only AGENTIX]

For Cortex AgentiX to provide a histogram for a ﬁeld, the ﬁeld must not contain an array or a JSON object.
|

[/only]

**Available options for saving results**

The Save As options save your query for future use:

[only XSIAM AGENTIX]

* **Correlation Rule**: When compatible, saves the query as a Correlation Rule. For more information, see [What's a correlation rule?](../../../../detect-investigate-and-respond-to-threats/threat-management/detection-rules/what-are-detection-rules/whats-a-correlation-rule.md).
* **Query to Library**: Saves the query to your personal query library. For more information, see [personal query library](../manage-your-personal-query-library.md).
* **Widget to Library**

[/only]

[only CLOUD-PM CLOUD-RT]

* **BIOC Rule:** When compatible, saves the query as a BIOC rule. The XQL query must contain a filter for the **event\_type** field.
* **Correlation Rule**: When compatible, saves the query as a Correlation Rule. For more information, see [What's a correlation rule?](../../../../detect-investigate-and-respond-to-threats/threat-management/detection-rules/what-are-detection-rules/whats-a-correlation-rule.md).
* **Query to Library**: Saves the query to your personal query library. For more information, see [personal query library](../../../../cases-and-issues/investigation-and-response/build-xql-queries/manage-your-personal-query-library.md).
* **Widget to Library**

[/only]

**Investigating results in the Causality View or Timeline View**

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

[only XSIAM]

For network stories, you can pivot to the Causality View only. For cloud Cortex XSIAM events and Cloud Audit Logs, you can only pivot to the Cloud Causality View, while for SaaS related issues for audit stories, such as Office 365 audit logs and normalized logs, you can only pivot to the SaaS Causality View.

[/only]

[only CLOUD-PM CLOUD-RT AGENTIX]

For network stories, you can pivot to the Causality View only. For cloud Cortex events and Cloud Audit Logs, you can only pivot to the Cloud Causality View, while software-as-a-service (SaaS) related issues for audit stories, such as Office 365 audit logs and normalized logs, you can only pivot to the SaaS Causality View.

[/only]

**Add file path to Malware Profile allowed list**

[only XSIAM]

Add a file path to your existing Malware Profile allowed list by right-clicking a \<path> field, such as \<target\_process\_path>, and selecting \<Add \<path type>> to malware profile allow list\*\*.

[/only]

[only CLOUD-PM CLOUD-RT AGENTIX]

Add a file path to your existing Malware Profile allowed list by right-clicking a \<path> field, such as **target\_process\_path**, and select **Add \<path type> to malware profile allow list**.

[/only]
