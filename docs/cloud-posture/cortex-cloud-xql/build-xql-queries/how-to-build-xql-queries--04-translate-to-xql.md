# How to build XQL queries

Path: Cortex Cloud Posture Management > Cortex Cloud XQL > Build XQL queries > How to build XQL queries
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-xql/build-xql-queries/how-to-build-xql-queries
Products: cortex-cloud-posture, cortex-cloud
Summary: Learn more about how to build XQL queries in the Query Builder.
Part: 4 of 4
### Translate to XQL

To help you easily convert your existing Splunk queries to the Cortex Query Language (XQL) syntax, Cortex Cloud includes a toggle called **Translate to XQL** in the query ﬁeld in the user interface. When building your XQL query and this option is selected, both a **SPL query** field and **XQL query** field are displayed, so you can easily add a Splunk query, which is converted to XQL in the XQL query field. This option is disabled by default, so only the **XQL query** field is displayed.

> **Note:** ### Important
>
> **Note:** This feature is still in a Beta state and you will find that not all Splunk queries can be converted to XQL. This feature will be improved upon in the upcoming releases to support greater Splunk query translations to XQL.

**Supported functions in Splunk**

The following table details the supported functions in Splunk that can be converted to XQL in Cortex Cloud with an example of a Splunk query and the resulting XQL query. In each of these examples, the `xdr_data` dataset is used.

**`avg`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: stats avg(dst_association_strength)`

**`bin`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: bin _time span=5m`

**`coalesce`**
- Splunk Query Example: `index= xdr_data \
- Resulting XQL Query Example: eval product_or_vendor_not_null=coalesce(_product, _vendor )`

**`count`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: stats count(_product) BY _time`

**`ctime`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: convert ctime(field) as field`

**`earliest`**
- Splunk Query Example: `index = xdr_data earliest=24d`
- Resulting XQL Query Example: `dataset in (xdr_data) \

**`eval`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: eval field = "test"`

**`fillnull`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: fillnull value = "missing ipv6" agent_ip_addresses_v6`

**`floor`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: eval floor_test = floor(1.9)`

**`iplocation`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: inputlookup append=true my_lookup.csv`

**`iplocation`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: inputlookup agent_ip_addresses`

**`isnotnull`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: eval x = isnotnull(agent_hostname)`

**`isnull`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: eval x = isnull(agent_hostname)`

**`json_extract`**
- Splunk Query Example: `index= xdr_data \
- Resulting XQL Query Example: eval London=json_extract(dfe_labels,"dfe_labels{0}")`

**`join`**
- Splunk Query Example: `join agent_hostname [index = xdr_data]`
- Resulting XQL Query Example: `join type=left conflict_strategy=right (dataset in (xdr_data)) as inner agent_hostname = inner.agent_hostname`

**`latest`**
- Splunk Query Example: `index = xdr_data latest=-24d`
- Resulting XQL Query Example: `dataset in (xdr_data) \

**`len`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: where uri != null \

**`ltrim(<str>,<trim_chars>)`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: eval trimed_agent=ltrim("agent_hostname", "agent_")`

**`lower`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: eval field = lower("TEST")`

**`max`**
- Splunk Query Example: `index =xdr_data \
- Resulting XQL Query Example: stats max(action_file_size) by _product`

**`md5`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: eval md5_test = md5("test")`

**`median`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: stats median(actor_process_file_size) by _time`

**`min`**
- Splunk Query Example: `index =xdr_data \
- Resulting XQL Query Example: stats min(action_file_size) by _product`

**`mvcount`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: where http_data != null \

**`mvdedup`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: eval s=mvdedup(action_app_id_transitions)`

**`mvexpand`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: mvexpand dfe_labels limit = 100`

**`mvfilter`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: eval x = mvfilter(isnull(dfe_labels))`

**`mvindex`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: eval field = mvindex(action_app_id_transitions, 0)`

**`mvjoin`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: eval n=mvjoin(action_app_id_transitions, ";")`

**`pow`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: eval pow_test = pow(2, 3)`

**`relative_time(X,Y)` (`-7d@d`)**
- Splunk Query Example: `index="xdr_data" \
- Resulting XQL Query Example: where _time &gt; relative_time(now(),"-7d@d")`

**`relative_time(X,Y)` (`+7d@d`)**
- Splunk Query Example: `index="xdr_data" \
- Resulting XQL Query Example: where _time &gt; relative_time(now(),"+7d@d")`

**`replace`**
- Splunk Query Example: `index= xdr_data \
- Resulting XQL Query Example: eval description = replace(agent_hostname,"\(","NEW")`

**`rex`**
- Splunk Query Example: `index=xdr_data action_local_ip!="0.0.0.0" \
- Resulting XQL Query Example: rex field=action_local_ip "(?<src_ip>\d+\.\d+\.\d+\.48)" \

**`round`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: eval round_num = round(3.5)`

**`rtrim`**
- Splunk Query Example: `index=xdr_data \
- Resulting XQL Query Example: eval trimed_hostname=rtrim("agent_hostname", "hostname")`

**`search`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: eval ip="192.0.2.56" \

**`sha256`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: eval sha256_test = sha256("test")`

**`sort (ascending order)`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: sort action_file_size`

**`sort (descending order)`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: sort -action_file_size`

**`spath`**
- Splunk Query Example: `index = xdr_data \
- Resulting XQL Query Example: spath output=myfield input=action_network_http path=headers.User-Agent`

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

    You can now decide what to do with this query based on the instructions explained in Create XQL query.

### Graph query results

> **Note:** ### Notice
>
> **Note:** Building Cortex Query Language (XQL) queries in XQL Search requires a Data Collection add-on.

To help you better understand your Cortex Query Language (XQL) query results and share your insights with others, Cortex Cloud enables you to generate graphs and outputs of your query data directly from query results page.

> **Note:** ### Tip
>
> **Note:** Alternatively, you can use the Cortex Agentic Assistant to generate custom graphs and charts using natural language prompts. By simply prompting the agent, it will build and execute the query, returning the visual representation. For more information, see Use natural language to query and visualize your data.

1. Select **Investigation & Response** → **Search** → **XQL Search**.
2.  Run an XQL query.

    **Example**

    Enter the following query:

    ```programlisting
    dataset = xdr_data 
    | fields action_total_upload, _time 
    | limit 10
    ```

    The query returns the `action_total_upload`, a number field, and `_time`, a string field, for up to 10 results.
3. In the **Query Results** section, to graph the results either:

**Use Chart Editor**

Navigate to **Query Results** → **Chart Editor ()** to manually build and view the graph using the selected graph parameters:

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
