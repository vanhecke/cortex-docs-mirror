# Create XQL query

Path: Cortex XSIAM Documentation > Reference and developer docs > Cortex XSIAM XQL > Build XQL queries > How to build XQL queries > Create XQL query
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/how-to-build-xql-queries/create-xql-query
Products: cortex-xsiam
Summary: Create and run XQL queries with Query Builder in Cortex XSIAM.
Review the following topics:

* [How to build XQL queries]()

> **Warning:** #### Prerequisite
>
> **Warning:** * **Query Center** (under **Investigation & Response** → **Search**) requires **View/Edit** permissions to access **XQL Search** and run manual queries.
> * **Scheduled Queries** (under **Investigation & Response** → **Search**) requires **View/Edit** permissions to automate queries. The **Schedule** button is only visible in **XQL Search** if you have **View/Edit** permissions for both **Query Center** and **Scheduled Queries**. For more information, see [Scheduled Queries permissions](../../../role-based-access-control/investigation-and-response-permissions/search-permissions/scheduled-queries-permissions.md).

Build Cortex Query Language (XQL) queries to analyze raw log data stored in Cortex XSIAM. You can query the Cortex Data Model (XDM) or datasets using specific syntax.

## Create an XDM query

1. Select **Investigation & Response** → **Search** → **XQL Search**.
2.  _(Optional)_ Change the default time period against which to run your query from the time picker at the top right of the window. You can select the required time period from any of the following options available:

    * Preset time ranges easily available to select from, such as **24 hours** and **30 days**.
    * Recently used selections from your previous queries.
    * **Relative time**: Define the time frame as the last \<number> minutes, days, or hours by setting the number.
    * **Calendar**: Create a customized time period by selecting the date range from the calendar and the specific **Start Time** and **End Time**.

    > **Note:**
> - Whenever the time period is changed in the query window, the `config timeframe` is automatically set to the time period defined for the entire query, including queries that are part of the `join` stage. Yet, this won't be visible as part of the query. Only if you manually type in the `config timeframe` will this be seen in the query.
> - These time picker options are available in XQL queries when using XQL Search, XQL Widgets, and when defining XQL Widgets in Reports and Dashboards.

3. _(Optional)_ To translate Splunk queries to XQL queries, enable **Translate to XQL**. If you choose to use this feature, enter your Splunk query in the **Splunk** field, click the arrow icon to convert to XQL, and then go to step 5.
4.  Create your query by typing in the query field. Relevant commands, their definitions, and operators are suggested as you type.

    > **Note:**
> When creating XQL queries, you can:
> - Use the up and down arrow keys to navigate through the auto-suggestion command suggestions and definitions.
> - Select an auto-suggestion command by pressing either the **Enter** or **Tab** key.
> - Press **Shift**+**Enter** to add a new line, and easily ignore the auto-suggestion output.
> - Close the auto-suggestion output by pressing the **Esc** key.

    1.  Specify the datasets to run your query against by typing either `datamodel dataset = <dataset name>...` or `datamodel dataset in (<dataset name>,...)...`. For example:

        ```sql
        datamodel dataset in (amazon_aws_raw)
        ```

        While `datamodel dataset=*` is supported in the query, we recommend that you specify specific datasets for quicker and more efficient results.
    2. Press Enter, and then type the pipe character (**`|`**). Select a stage, and complete the stage syntax using the suggested options.
    3.  Continue adding stages until your query is complete. For example:

        ```sql
        datamodel dataset in (amazon_aws_raw)
            | filter xdm.source.ipv4 = "10.9.165.1"
            | fields xdm.source.ipv4, xdm.source.port
            | limit 100  
        ```
5. Choose when to run your query:
   * **Run**: Execute the query immediately.
   * **Schedule**: Automate the execution of the query by specific date, time, or recurring frequency by clicking **Schedule**.
6. _(Optional)_ The Save As options save your query for future use:
   * **Correlation Rule**: When compatible, saves the query as a Correlation Rule. For more information, see [What's a correlation rule?](../../../../detect-investigate-and-respond-to-threats/threat-management/detection-rules/what-are-detection-rules/whats-a-correlation-rule.md).
   * **Query to Library**: Saves the query to your personal query library. For more information, see [Manage your personal query library](../manage-your-personal-query-library.md).
   * **Widget to Library**: For more information, see [Create custom XQL widgets](../../../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-xql-widgets.md).

> **Note:** While the query is running, you can navigate away from the page. A notification is sent when the query has finished. You can also **Cancel** the query or run a new query, where you have the option to **Run only new query (cancel previous)** or **Run both queries**.

## Create a dataset query

1. Select **Investigation & Response** → **Search** → **XQL Search**.
2.  _(Optional)_ Change the default time period against which to run your query from the time picker at the top right of the window. You can select the required **Timeframe** from any of the following options available:

    * Preset time ranges easily available to select from, such as **24 hours** and **30 days**.
    * Recently used selections from your previous queries.
    * **Relative time**: Define the time frame as the last \<number> minutes, days, or hours by setting the number.
    * **Calendar**: Create a customized time period by selecting the date range from the calendar and the specific **Start Time** and **End Time**.

    > **Note:**
> - Whenever the time period is changed in the query window, the `config timeframe` is automatically set to the time period defined for the entire query, including queries that are part of the `join` stage. Yet, this won't be visible as part of the query. Only if you manually type in the `config timeframe` will this be seen in the query.
> - These time picker options are available in XQL queries when using XQL Search, XQL Widgets, and when defining XQL Widgets in Reports and Dashboards.

3. _(Optional)_ To translate Splunk queries to XQL queries, enable **Translate to XQL**. If you choose to use this feature, enter your Splunk query in the **Splunk** field, click the arrow icon ([image: translate-to-spl-arrow.png]) to convert to XQL, and then go to step 5.
4.  Create your query by typing in the query field. Relevant commands, their definitions, and operators are suggested as you type.

    > **Note:**
> When creating XQL queries, you can:
> - Use the up and down arrow keys to navigate through the auto-suggestion command suggestions and definitions.
> - Select an auto-suggestion command by pressing either the **Enter** or **Tab** key.
> - Press **Shift**+**Enter** to add a new line, and easily ignore the auto-suggestion output.
> - Close the auto-suggestion output by pressing the **Esc** key.

    1.  (Optional) Specify a dataset.

        You only need to specify a dataset if you are running your query against a dataset that you have not set as default. Otherwise, the query runs against the **`xdr_data`** dataset. For more information, see [How to build XQL queries]().

        ```sql
        dataset = xdr_data
        ```
    2. Press **Enter**, and then type the pipe character (**`|`**). Select a command, and complete the command using the suggested options.
    3.  Continue adding stages until your query is complete.

        ```sql
        dataset = xdr_data 
        | filter agent_os_type = ENUM.AGENT_OS_MAC
        | limit 250  
        ```
5. Choose when to run your query:
   * **Run**: Execute the query immediately.
   * **Schedule**: Automate the execution of the query by specific date, time, or recurring frequency by clicking **Schedule**.
6. _(Optional)_ The Save As options save your query for future use:
   * **BIOC Rule**: When compatible, saves the query as a BIOC rule. The XQL query must contain a filter for the **event_type** field.
   * **Correlation Rule**: When compatible, saves the query as a Correlation Rule. For more information, see [What's a correlation rule?](../../../../detect-investigate-and-respond-to-threats/threat-management/detection-rules/what-are-detection-rules/whats-a-correlation-rule.md).
   * **Query to Library**: Saves the query to your personal query library. For more information, see [Manage your personal query library](../manage-your-personal-query-library.md).
   * **Widget to Library**: For more information, see [Create custom XQL widgets](../../../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-xql-widgets.md).

> **Note:** While the query is running, you can navigate away from the page. A notification is sent when the query has finished. You can also **Cancel** the query or run a new query, where you have the option to **Run only new query (cancel previous)** or **Run both queries**.
