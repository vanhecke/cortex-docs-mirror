# How to build XQL queries

Path: Cortex Cloud Runtime Security > Cortex Cloud XQL > Build XQL queries > How to build XQL queries
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-xql/build-xql-queries/how-to-build-xql-queries
Products: cortex-cloud-runtime, cortex-cloud
Summary: Learn more about how to build XQL queries in the Query Builder.
Part: 2 of 3
**Table tab**
- Use: Displays results in rows and columns according to the entity ﬁelds. Columns can be filtered, using their filter icons.
More options () displays table layout options, which are divided into different sections:
- In the **Appearance** section, you can **Show line breaks** for any text field in the **Query Results**. By default, the text in these fields are wrapped unless the **Show line breaks** option is selected. In addition, you can change the way rows and columns are displayed.
- In the **Log Format** section, you can change the way that logs are displayed: - **RAW**: Raw format of the entity in the database. - **JSON**: Condensed JSON format with key value distinctions. NULL values are not displayed. - **TREE**: Dynamic view of the JSON hierarchy with the option to collapse and expand the different hierarchies.
- In the **Search column** section, you can find a specific column; enable or disable display of columns using the checkboxes.
Show and hide rows according to a specific field in a specific event: select a cell, right-click it, and then select either **Show rows with …** or **Hide rows with …**
 |
| Graph tab        | Use the **Chart Editor** to visualize the query results.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Advanced tab     | Displays results in a table format which aggregates the entity ﬁelds into one column. You can change the layout, decide whether to **Show line breaks** for any text field in the results table, and change the log format from the  menu.
Select **Show more** to pivot an **Expanded View** of the event results that include NULL values. You can toggle between the **JSON** and **Tree** views, search, and **Copy to clipboard**.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Export to File   | Exports the results to a TSV (tab-separated values) ﬁle.
- More options ([image: table-settings.png]) works in a similar way to how it works on the **Table** tab.
- **Show more** in the bottom left corner of each row opens the **Expanded View** of the event results that also include NULL values. Here, you can toggle between the **JSON** and **Tree** views, search, and **Copy to clipboard**.
- **Log format** options change the way that logs are displayed: - **RAW**: Raw format of the entity in the database. - **JSON**: Condensed JSON format with key value distinctions. NULL values are not displayed. - **TREE**: Dynamic view of the JSON hierarchy with the option to collapse and expand the diﬀerent hierarchies.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Refresh          | Refreshes the query results.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Free text search | Searches the query results for text that you specify in the free text search. Click the **Free text search** icon to reveal or hide the free text search field.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Filter           | Enables you to ﬁlter a particular ﬁeld in the interface that is displayed to specify your ﬁlter criteria.
For integer, boolean, and timestamp (such as `_time`) ﬁelds, we recommend that you use the **Filter** instead of the **Free text** search, in order to retrieve the most accurate query results.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Fields menu      | Filters query results. To quickly set a ﬁlter, Cortex Cloud displays the top ten results from which you can choose to build your ﬁlter. This option is only available in the **Table** and **Advanced** tabs,
From within the Fields menu, click on any ﬁeld (excluding JSON and array ﬁelds) to see a histogram of all the values found in the result set for that ﬁeld. This histogram includes:
- A count of the total number of times a value was found in the result set.
- The value's frequency as a percentage of the total number of values found for the ﬁeld.
- A bar chart showing the value's frequency.
&gt; **Note:**
&gt; In order for Cortex Cloud to provide a histogram for a ﬁeld, the ﬁeld must not contain an array or a JSON object.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

**Available options for saving results**

The Save As options save your query for future use:

* **BIOC Rule**: When compatible, saves the query as a BIOC rule. The XQL query must contain a filter for the **event_type** field.
* **Correlation Rule**: When compatible, saves the query as a Correlation Rule. For more information, see [What's a correlation rule?](../../threat-management/detection-rules/what-are-detection-rules/whats-a-correlation-rule.md).
* **Query to Library**: Saves the query to your personal query library. For more information, see [Manage the Graph Search Query Library](../../graph-search/manage-the-graph-search-query-library.md).
* **Widget to Library**: For more information, see Create XQL widgets.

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

For network stories, you can pivot to the Causality View only. For cloud Cortex Cloud events and Cloud Audit Logs, you can only pivot to the Cloud Causality View, while software-as-a-service (SaaS) related issues for audit stories, such as Office 365 audit logs and normalized logs, you can only pivot to the SaaS Causality View.

**Add file path to Malware Profile allowed list**

Add a file path to your existing Malware Profile allowed list by right-clicking a \<path> field, such as **target_process_path**, and select **Add \<path type=""> to malware profile allow list**.

</path></path>

**Translate to XQL**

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

