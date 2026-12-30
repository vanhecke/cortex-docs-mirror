# How to build XQL queries

Path: Cortex Cloud Runtime Security > Cortex Cloud XQL > Build XQL queries > How to build XQL queries
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-xql/build-xql-queries/how-to-build-xql-queries
Products: cortex-cloud-runtime, cortex-cloud
Summary: Learn more about how to build XQL queries in the Query Builder.
Part: 3 of 3
**`split`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: where mac != null \

**`stats`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: stats count(event_type) by _time`

**`stats dc`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: stats dc(_product) BY _time`

**`strcat`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: strcat story_id "/" http_req_before_method comboIP`

**`sum`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: where action_file_size != null \

**`table`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: table _time, agent_hostname, agent_ip_addresses, _product`

**`tonumber`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: eval tonumber_test = tonumber("90210")`

**`top` (`limit`)**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: where action_app_id_risk &gt; 0 \

**`top` (`countfield`)**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: top countfield=count_agent_hostname agent_hostname by _time`

**`top` (`showcount`)**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: where action_app_id_risk &gt; 0 \

**`top` (`showperc`)**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: where action_app_id_risk &gt; 0 \

**`top` (`percentfield`)**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: top percentfield=agent_hostname_percentage agent_hostname by _time`

**`upper`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: eval field = upper("test")`

**`var`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: stats var (event_type) by _time`

</src_ip></trim_chars></str>

**How to translate a Splunk query to XQL syntax**

1. Select **Investigation &amp; Response** → **Search** → **XQL Search**.
2. Toggle to **Translate to XQL**, where both a **SPL query** field and **XQL query** field are displayed.
3. Add your Splunk query to the **SPL query** field.
4.  Click the arrow ([image: translate-to-spl-arrow.png]).

    The **XQL query** field displays the equivalent Splunk query using the XQL syntax.

    You can now decide what to do with this query based on the instructions explained in [Create XQL query](../../cases-and-issues/investigation-and-response/build-xql-queries.md).

**Graph query results**

> **Note:** ### Notice
>
> **Note:** Building Cortex Query Language (XQL) queries in XQL Search requires a Data Collection add-on.

To help you better understand your Cortex Query Language (XQL) query results and share your insights with others, Cortex Cloud enables you to generate graphs and outputs of your query data directly from query results page.

> **Note:** ### Tip
>
> **Note:** Alternatively, you can use the Cortex Agentic Assistant to generate custom graphs and charts using natural language prompts. By simply prompting the agent, it will build and execute the query, returning the visual representation. For more information, see [Use natural language to query and visualize your data](../../agentic-assistant-chat/agentic-assistant-chat/use-natural-language-to-query-and-visualize-your-data.md).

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

**Use Chart Editor**

Navigate to **Query Results** → **Chart Editor (**[image: visualizing-query-results-chart-editor.png]**)** to manually build and view the graph using the selected graph parameters:

* **Main**
  *   **Graph Type**: Type of graphs and output options available: **Area**, **Bubble**, **Column**, **Funnel**, **Gauge**, **Line**, **Map**, **Pie**, **Scatter**, **Single Value**, or **Word Cloud**.

      &gt; **Note:**
&gt; NoteTo display the result as a time duration, choose the graph type **Single Value** and enable **Show as Time**. You can then select the **Time Unit** (millisecond, second, minute, or hour) and the **Display format**.

  * **Subtype** and **Layout**: Depending on the selected type of graph, choose from the available display options.
  * **Header**: Title your graph.
  * **Show Callouts**: Display numeric values on the graph.
* **Data**
  * **X-axis**: Select a field with a string value.
  * **Y-axis**: Select a field with a numeric value.
  * (Optional) **Series**: For an area, bubble, column, line, map, or scatter chart, you can specify a field (column) to group chart results based on y-axis values. This option is only displayed when one of the supported graph types are selected, and a single y-axis value is selected.
* Depending on the selected type of graph, customize the **Color**, **Font**, and **Legend**.
