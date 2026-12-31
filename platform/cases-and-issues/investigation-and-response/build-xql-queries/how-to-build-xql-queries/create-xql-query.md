# Create XQL query
> Create an XQL query in the Query Builder.
Applies to: CLOUD-PM CLOUD-RT
Other versions: XDR `../../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/how-to-build-xql-queries/create-xql-query.md`; XDR `../../../../reference-and-developer-docs/cortex-xdr-xql/build-xql-queries/how-to-build-xql-queries/create-xql-query.md`; XSIAM AGENTIX `../../../../reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/how-to-build-xql-queries/create-xql-query.md`; XSIAM `../../../../detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/how-to-build-xql-queries/create-xql-query.md`
src: cortex-cloud-posture-management/cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/create-xql-query, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/create-xql-query

Review the following topics:

[only CLOUD-PM]

* How to build XQL queries

[/only]

[only CLOUD-RT]

* [How to build XQL queries](../../../../cortex-cloud-xql/build-xql-queries/how-to-build-xql-queries.md)

[/only]

Build Cortex Query Language (XQL) queries to analyze raw log data stored in Cortex. You can query datasets using specific syntax.

## Create a dataset query

1. From Cortex, select **Investigation & Response** → **Search** → **XQL Search**.
2.  _(Optional)_ Change the default time period against which to run your query from the time picker at the top right of the window. You can select the required **Timeframe** from any of the following options available:

    * Preset time ranges easily available to select from, such as **24 hours** and **30 days**.
    * Recently used selections from your previous queries.
    * **Relative time**: Define the time frame as the last \<number> minutes, days, or hours by setting the number.
    * **Calendar**: Create a customized time period by selecting the date range from the calendar and the specific **Start Time** and **End Time**.

- Whenever the time period is changed in the query window, the `config timeframe` is automatically set to the time period defined for the entire query, including queries that are part of the `join` stage. Yet, this won't be visible as part of the query. Only if you manually type in the `config timeframe` will this be seen in the query.

- These time picker options are available in XQL queries when using XQL Search, XQL Widgets, and when defining XQL Widgets in Reports and Dashboards.

3. _(Optional)_ To translate Splunk queries to XQL queries, enable **Translate to XQL**. If you choose to use this feature, enter your Splunk query in the **Splunk** field, click the arrow icon ([icon: translate to spl arrow]) to convert to XQL, and then go to step 5.
4.  Create your query by typing in the query field. Relevant commands, their definitions, and operators are suggested as you type.

    When creating XQL queries, you can:

[shared B0018 B0015 B0016 B0017]

    1.  (Optional) Specify a dataset.

[only CLOUD-PM]

        You only need to specify a dataset if you are running your query against a dataset that you have not set as default. Otherwise, the query runs against the **`xdr_data`** dataset. For more information, see How to build XQL queries.

[/only]

[only CLOUD-RT]

        You only need to specify a dataset if you are running your query against a dataset that you have not set as default. Otherwise, the query runs against the **`xdr_data`** dataset. For more information, see [How to build XQL queries](../../../../cortex-cloud-xql/build-xql-queries/how-to-build-xql-queries.md).

[/only]

        Example

        ```sql
        dataset = xdr_data
        ```
    2. Press **Enter**, and then type the pipe character (**`|`**). Select a command, and complete the command using the suggested options.
    3.  Continue adding stages until your query is complete.

        Example

[only CLOUD-PM]

        ```sql
        dataset = xdr_data 
        | filter agent_os_type = ENUM.AGENT_OS_MAC
        | limit 250  
        ```
5. Choose when to run your query:
   * Run the query immediately.
   * Run the query by the specified date and time, or on a specific date, by selecting the calendar icon ([icon: query calendar icon]).
6. _(Optional)_ The Save As options save your query for future use:
   * **BIOC Rule**: When compatible, saves the query as a BIOC rule. The XQL query must contain a filter for the **event\_type** field.
   * **Correlation Rule**: When compatible, saves the query as a Correlation Rule. For more information, see [What's a correlation rule?](../../../../detect-investigate-and-respond-to-threats/threat-management/detection-rules/what-are-detection-rules/whats-a-correlation-rule.md).
   * **Query to Library**: Saves the query to your personal query library. For more information, see [Manage your personal query library](../manage-your-personal-query-library.md).
   * **Widget to Library**: For more information, see [Create custom XQL widgets](../../../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-xql-widgets.md).

[/only]

[only CLOUD-RT]

        ```sql
        dataset = xdr_data 
        | filter agent_os_type = ENUM.AGENT_OS_MAC
        | limit 250  
        ```
5. Choose when to run your query:
   * Run the query immediately.
   * Run the query by the specified date and time, or on a specific date, by selecting the calendar icon ([icon: query calendar icon]).
6. _(Optional)_ The Save As options save your query for future use:
   * **BIOC Rule**: When compatible, saves the query as a BIOC rule. The XQL query must contain a filter for the **event\_type** field.
   * **Correlation Rule**: When compatible, saves the query as a Correlation Rule. For more information, see [What's a correlation rule?](../../../../detect-investigate-and-respond-to-threats/threat-management/detection-rules/what-are-detection-rules/whats-a-correlation-rule.md).
   * **Query to Library**: Saves the query to your personal query library. For more information, see [Manage your personal query library](../manage-your-personal-query-library.md).
   * **Widget to Library**: For more information, see [Create XQL widgets](../../../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-xql-widgets.md).

[/only]

**Note:**
### Tip

While the query is running, you can navigate away from the page. A notification is sent when the query has finished. You can also **Cancel** the query or run a new query, where you have the option to **Run only new query (cancel previous)** or **Run both queries**.
