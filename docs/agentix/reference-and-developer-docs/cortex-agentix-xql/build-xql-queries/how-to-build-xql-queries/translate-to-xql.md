# Translate to XQL

Path: Cortex AgentiX Documentation > Reference and Developer Docs > Cortex AgentiX XQL > Build XQL queries > How to build XQL queries > Translate to XQL
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/how-to-build-xql-queries/translate-to-xql
Products: cortex-agentix
Summary: Translate Splunk queries into XQL in Cortex AgentiX.
To help you easily convert your existing Splunk queries to the Cortex Query Language (XQL) syntax, Cortex AgentiX includes a toggle called **Translate to XQL** in the query ﬁeld in the user interface. When building your XQL query and this option is selected, both a **SPL query** field and **XQL query** field are displayed, so you can easily add a Splunk query, which is converted to XQL in the XQL query field. This option is disabled by default, so only the **XQL query** field is displayed.

> **Warning:** This feature is still in a Beta state and you will find that not all Splunk queries can be converted to XQL. This feature will be improved upon in the upcoming releases to support greater Splunk query translations to XQL.

**Supported functions in Splunk**

The following table details the supported functions in Splunk that can be converted to XQL in Cortex AgentiX with an example of a Splunk query and the resulting XQL query. Most examples use the `playbook_runs` dataset. Examples that need an array, JSON, or IP address field use the `<dataset_name>`, `<array_field>`, `<json_field>`, and `<ip_field>` placeholders.

**`avg`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: stats avg(run_time)`

**`bin`**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: bin _time span=5m`

**`coalesce`**
- Splunk Query Example: `index= playbook_runs \
- Resulting XQL Query Example: eval name_not_null=coalesce(parent_playbooks, playbook_name )`

**`count`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: stats count(playbook_id) BY _time`

**`ctime`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: convert ctime(field) as field`

**`earliest`**
- Splunk Query Example: `index = playbook_runs earliest=24d`
- Resulting XQL Query Example: `dataset in (playbook_runs) \

**`eval`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: eval field = "test"`

**`fillnull`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: fillnull value = "main playbook" parent_playbooks`

**`floor`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: eval floor_test = floor(1.9)`

**`inputlookup`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: inputlookup append=true my_lookup.csv`

**`iplocation`**
- Splunk Query Example: `index = <dataset_name> \
- Resulting XQL Query Example: inputlookup <ip_field>`

**`isnotnull`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: eval x = isnotnull(parent_playbooks)`

**`isnull`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: eval x = isnull(parent_playbooks)`

**`json_extract`**
- Splunk Query Example: `index= <dataset_name> \
- Resulting XQL Query Example: eval London=json_extract(<json_field>,"<json_field>{0}")`

**`join`**
- Splunk Query Example: `join playbook_id [index = playbook_runs]`
- Resulting XQL Query Example: `join type=left conflict_strategy=right (dataset in (playbook_runs)) as inner playbook_id = inner.playbook_id`

**`latest`**
- Splunk Query Example: `index = playbook_runs latest=-24d`
- Resulting XQL Query Example: `dataset in (playbook_runs) \

**`len`**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: where playbook_name != null \

**`ltrim(<str>,<trim_chars>)`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: eval trimmed_name=ltrim("playbook_name", "playbook_")`

**`lower`**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: eval field = lower("TEST")`

**`max`**
- Splunk Query Example: `index =playbook_runs \
- Resulting XQL Query Example: stats max(run_time) by playbook_name`

**`md5`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: eval md5_test = md5("test")`

**`median`**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: stats median(run_time) by _time`

**`min`**
- Splunk Query Example: `index =playbook_runs \
- Resulting XQL Query Example: stats min(run_time) by playbook_name`

**`mvcount`**
- Splunk Query Example: `index = <dataset_name> \
- Resulting XQL Query Example: where <array_field> != null \

**`mvdedup`**
- Splunk Query Example: `index = <dataset_name> \
- Resulting XQL Query Example: eval s=mvdedup(<array_field>)`

**`mvexpand`**
- Splunk Query Example: `index = <dataset_name> \
- Resulting XQL Query Example: mvexpand <array_field> limit = 100`

**`mvfilter`**
- Splunk Query Example: `index = <dataset_name> \
- Resulting XQL Query Example: eval x = mvfilter(isnull(<array_field>))`

**`mvindex`**
- Splunk Query Example: `index=<dataset_name> \
- Resulting XQL Query Example: eval field = mvindex(<array_field>, 0)`

**`mvjoin`**
- Splunk Query Example: `index=<dataset_name> \
- Resulting XQL Query Example: eval n=mvjoin(<array_field>, ";")`

**`pow`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: eval pow_test = pow(2, 3)`

**`relative_time(X,Y)` (`-7d@d`)**
- Splunk Query Example: `index="playbook_runs" \
- Resulting XQL Query Example: where _time &gt; relative_time(now(),"-7d@d")`

**`relative_time(X,Y)` (`+7d@d`)**
- Splunk Query Example: `index="playbook_runs" \
- Resulting XQL Query Example: where _time &gt; relative_time(now(),"+7d@d")`

**`replace`**
- Splunk Query Example: `index= playbook_runs \
- Resulting XQL Query Example: eval description = replace(playbook_name,"\(","NEW")`

**`rex`**
- Splunk Query Example: `index=playbook_runs playbook_name!="" \
- Resulting XQL Query Example: rex field=playbook_name "(?<version>v\d+)$" \

**`round`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: eval round_num = round(3.5)`

**`rtrim`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: eval trimmed_name=rtrim("playbook_name", "name")`

**`search`**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: eval ip="192.0.2.56" \

**`sha256`**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: eval sha256_test = sha256("test")`

**`sort (ascending order)`**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: sort run_time`

**`sort (descending order)`**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: sort -run_time`

**`spath`**
- Splunk Query Example: `index = <dataset_name> \
- Resulting XQL Query Example: spath output=myfield input=<json_field> path=headers.User-Agent`

**`split`**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: where playbook_name != null \

**`stats`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: stats count(playbook_id) by _time`

**`stats dc`**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: stats dc(playbook_name) BY _time`

**`strcat`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: strcat playbook_name "/" playbook_id comboID`

**`sum`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: where run_time != null \

**`table`**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: table _time, playbook_name, playbook_status, run_time`

**`tonumber`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: eval tonumber_test = tonumber("90210")`

**`top` (`limit`)**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: where net_duration &gt; 0 \

**`top` (`countfield`)**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: top countfield=count_playbook_name playbook_name by _time`

**`top` (`showcount`)**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: where net_duration &gt; 0 \

**`top` (`showperc`)**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: where net_duration &gt; 0 \

**`top` (`percentfield`)**
- Splunk Query Example: `index = playbook_runs \
- Resulting XQL Query Example: top percentfield=playbook_name_percentage playbook_name by _time`

**`upper`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: eval field = upper("test")`

**`var`**
- Splunk Query Example: `index=playbook_runs \
- Resulting XQL Query Example: stats var (run_time) by _time`

</json_field></dataset_name></json_field></dataset_name></version></array_field></dataset_name></array_field></dataset_name></array_field></dataset_name></array_field></dataset_name></array_field></dataset_name></array_field></dataset_name></array_field></dataset_name></array_field></dataset_name></array_field></dataset_name></array_field></dataset_name></array_field></array_field></dataset_name></array_field></array_field></dataset_name></trim_chars></str></json_field></json_field></dataset_name></json_field></json_field></dataset_name></ip_field></dataset_name></ip_field></dataset_name></ip_field></json_field></array_field></dataset_name>

**How to translate a Splunk query to XQL syntax**

1. Select **Investigation &amp; Response** → **Search** → **XQL Search**.
2. Toggle to **Translate to XQL**, where both an **SPL query** field and an **XQL query** field are displayed.
3. Add your Splunk query to the **SPL query** field.
4.  Click the arrow ([image: translate-to-spl-arrow.png]).

    The **XQL query** field displays the equivalent Splunk query using the XQL syntax.

    You can now decide what to do with this query based on the instructions in [Create XQL query](create-xql-query.md).
