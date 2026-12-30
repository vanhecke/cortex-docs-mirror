# Review XQL query results

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Build XQL queries > How to build XQL queries > Review XQL query results
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/how-to-build-xql-queries/review-xql-query-results
Products: cortex-xsiam
Summary: Review and analyze XQL query results in the Cortex XSIAM Query Builder.
Review the following topics:

* [How to build XQL queries]()
* [Create XQL query](create-xql-query.md)

The results of a Cortex Query Language (XQL) query are displayed in the **Query Results** tab.

> **Note:** ### Note
>
> **Note:** It's also possible to graph the results displayed. For more information, see [Graph query results](graph-query-results.md).

### **Real-time query results**

Cortex XSIAM displays partial results for queries run in XQL Search as they are received, subject to the limitations below. In a long-running query, viewing the initial findings enables you to refine, validate, or stop the query.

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

- Table tab: In the **Appearance** section, you can **Show line breaks** for any text field in the **Query Results**. By default, the text in these fields are wrapped unless the **Show line breaks** option is selected. In addition, you can change the way rows and columns are displayed.
- Table tab: In the **Log Format** section, you can change the way that logs are displayed: - **RAW**: Raw format of the entity in the database. - **JSON**: Condensed JSON format with key value distinctions. NULL values are not displayed. - **TREE**: Dynamic view of the JSON hierarchy with the option to collapse and expand the different hierarchies.
- Table tab: **RAW**: Raw format of the entity in the database.
- Table tab: **JSON**: Condensed JSON format with key value distinctions. NULL values are not displayed.
- Table tab: **TREE**: Dynamic view of the JSON hierarchy with the option to collapse and expand the different hierarchies.
- Table tab: In the **Search column** section, you can find a specific column; enable or disable display of columns using the checkboxes.
- Graph tab: Use the **Chart Editor** to visualize the query results.
- Advanced tab: Displays results in a table format which aggregates the entity ﬁelds into one column. You can change the layout, decide whether to **Show line breaks** for any text field in the results table, and change the log format from the  menu. Select **Show more** to pivot an **Expanded View** of the event results that include NULL values. You can toggle between the **JSON** and **Tree** views, search, and **Copy to clipboard**.
- Export to File: More options ([image: table-settings.png]) works in a similar way to how it works on the **Table** tab.
- Export to File: **Show more** in the bottom left corner of each row opens the **Expanded View** of the event results that also include NULL values. Here, you can toggle between the **JSON** and **Tree** views, search, and **Copy to clipboard**.
- Export to File: **Log format** options change the way that logs are displayed: - **RAW**: Raw format of the entity in the database. - **JSON**: Condensed JSON format with key value distinctions. NULL values are not displayed. - **TREE**: Dynamic view of the JSON hierarchy with the option to collapse and expand the diﬀerent hierarchies.
- Export to File: **RAW**: Raw format of the entity in the database.
- Export to File: **JSON**: Condensed JSON format with key value distinctions. NULL values are not displayed.
- Export to File: **TREE**: Dynamic view of the JSON hierarchy with the option to collapse and expand the diﬀerent hierarchies.
- Refresh: Refreshes the query results.
- Free text search: Searches the query results for text that you specify in the free text search. Click the **Free text search** icon to reveal or hide the free text search field.
- Filter: Enables you to ﬁlter a particular ﬁeld in the interface that is displayed to specify your ﬁlter criteria. For integer, boolean, and timestamp (such as `_time`) ﬁelds, we recommend that you use the **Filter** instead of the **Free text** search, in order to retrieve the most accurate query results.
- Fields menu: A count of the total number of times a value was found in the result set.
- Fields menu: The value's frequency as a percentage of the total number of values found for the ﬁeld.
- Fields menu: A bar chart showing the value's frequency.

**Available options for saving results**

The Save As options save your query for future use:

* **Correlation Rule**: When compatible, saves the query as a Correlation Rule. For more information, see [What's a correlation rule?](../../../threat-management/detection-rules/what-are-detection-rules/whats-a-correlation-rule.md).
* **Query to Library**: Saves the query to your personal query library. For more information, see [personal query library](../manage-your-personal-query-library.md).
* **Widget to Library**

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

For network stories, you can pivot to the Causality View only. For cloud Cortex XSIAM events and Cloud Audit Logs, you can only pivot to the Cloud Causality View, while for software-as-a-service (SaaS) related issues for audit stories, such as Office 365 audit logs and normalized logs, you can only pivot to the SaaS Causality View.

**Add file path to Malware Profile allowed list**

Add a file path to your existing Malware Profile allowed list by right-clicking a \<path> field, such as **target_process_path**, and selecting **Add \<path type=""> to malware profile allow list**.

</path></path>
