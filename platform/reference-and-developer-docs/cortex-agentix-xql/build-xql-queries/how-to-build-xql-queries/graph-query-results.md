# Graph query results
> Visualize XQL query results as graphs in Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT AGENTIX
Other versions: XDR `../../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/how-to-build-xql-queries/graph-query-results.md`; XDR `../../../cortex-xdr-xql/build-xql-queries/how-to-build-xql-queries/graph-query-results.md`; XSIAM `../../../../detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/how-to-build-xql-queries/graph-query-results.md`
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/how-to-build-xql-queries/graph-query-results, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/graph-query-results, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/graph-query-results, cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/how-to-build-xql-queries/graph-query-results

[only CLOUD-PM CLOUD-RT]

**Warning:**
**License type:** Building Cortex Query Language (XQL) queries in XQL Search requires a Data Collection add-on.

[/only]

To help you better understand your Cortex Query Language (XQL) query results and share your insights with others, Cortex enables you to generate graphs and outputs of your query data directly from query results page.

[only XSIAM]

**Note:**
You can use the Cortex Agentic Assistant to generate custom graphs and charts using natural language prompts. By simply prompting the agent, it will build and execute the query, returning the visual representation. For more information, see [Use natural language to query and visualize your data](../../../../detect-investigate-and-respond-to-threats/agentic-assistant-chat/use-natural-language-to-query-and-visualize-your-data.md).

[/only]

[only CLOUD-PM CLOUD-RT AGENTIX]

**Note:**
### Tip

Alternatively, you can use the Cortex Agentic Assistant to generate custom graphs and charts using natural language prompts. By simply prompting the agent, it will build and execute the query, returning the visual representation. For more information, see [Use natural language to query and visualize your data](../../../../detect-investigate-and-respond-to-threats/agentic-assistant-chat/use-natural-language-to-query-and-visualize-your-data.md).

[/only]

1. Select **Investigation & Response** → **Search** → **XQL Search**.
2.  Run an XQL query.

[only CLOUD-PM CLOUD-RT]

    **Example**

[/only]

    Enter the following query:

[only XSIAM AGENTIX]

    ```sql
    dataset = xdr_data 
    | fields action_total_upload, _time 
    | limit 10
    ```

[/only]

[only CLOUD-PM CLOUD-RT]

    ```programlisting
    dataset = xdr_data 
    | fields action_total_upload, _time 
    | limit 10
    ```

[/only]

[only XSIAM CLOUD-PM CLOUD-RT]

    The query returns the `action_total_upload`, a number field, and `_time`, a string field, for up to 10 results.
3. In the **Query Results** section, to graph the results either:

[/only]

[only AGENTIX]

    The query returns the `action_total_upload`, a number field, and `_time`, a string field, for up to 10 results.
3. In the **Query Results** section, to graph the results, either:

[/only]

**Use Chart Editor**

[only XSIAM AGENTIX]

Navigate to **Query Results** → **Chart Editor ()** to manually build and view the graph using the selected graph parameters:

[/only]

[only CLOUD-PM CLOUD-RT]

Navigate to **Query Results** → **Chart Editor** to manually build and view the graph using the selected graph parameters:

[/only]

* **Main**
  *   **Graph Type**: Type of graphs and output options available: **Area**, **Bubble**, **Column**, **Funnel**, **Gauge**, **Line**, **Map**, **Pie**, **Scatter**, **Single Value**, or **Word Cloud**.

      To display the result as a time duration, choose the graph type **Single Value** and enable **Show as Time**. You can then select the **Time Unit** (millisecond, second, minute, or hour) and the **Display format**.

  * **Subtype** and **Layout**: Depending on the selected type of graph, choose from the available display options.
  * **Header**: Title your graph.
  * **Show Callouts**: Display numeric values on the graph.
* **Data**
  * **X-axis**: Select a field with a string value.
  * **Y-axis**: Select a field with a numeric value.
  * (Optional) **Series**: For an area, bubble, column, line, map, or scatter chart, you can specify a field (column) to group chart results based on y-axis values. This option is only displayed when one of the supported graph types are selected, and a single y-axis value is selected.
* Depending on the selected type of graph, customize the **Color**, **Font**, and **Legend**.

**Use XQL query**

Enter the visualization parameters in the XQL query section.

You can express any chart preferences in XQL. This is helpful when you want to save your chart preferences in a query and generate a chart every time that you run it. To define the parameters, either:

*   Define the following query:\
    Example

[only XSIAM]

    ```sql
    dataset = xdr_data 
    | view graph type = column header = "Test 1" xaxis = _time yaxis = action_total_upload series = _vendor
    ```
* Select ADD TO QUERY to insert your chart preferences into the query itself.

[/only]

[only CLOUD-PM CLOUD-RT]

    ```
    dataset = xdr_data 
    | view graph type = column header = "Test 1" xaxis = _time yaxis = action_total_upload series = _vendor
    ```
* Select **ADD TO QUERY** to insert your chart preferences into the query itself.

[/only]

[only AGENTIX]

    <pre class="language-sql" data-overflow="wrap">`dataset = xdr_data
| view graph type = column header = "Test 1" xaxis = _time yaxis = action_total_upload series = _vendor
    `</pre>
* Select ADD TO QUERY to insert your chart preferences into the query itself.

[/only]

4.  (Optional) Create a custom widget.

    To easily track your query results, you can create custom widgets based on the query results. The custom widgets you create can be used in your custom dashboards and reports. For more information, see [Create custom widgets](../../../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets.md).

    Select **Save to Widget Library** to pivot to the Widget Library and generate a custom widget based on the query results.
