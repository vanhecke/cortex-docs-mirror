# Translate to XQL
> Translate Splunk queries into XQL in Cortex AgentiX.
Applies to: AGENTIX
Other versions: CLOUD-PM CLOUD-RT `../../../../cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/translate-to-xql.md`; XDR `../../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/how-to-build-xql-queries/translate-to-xql.md`; XDR `../../../cortex-xdr-xql/build-xql-queries/how-to-build-xql-queries/translate-to-xql.md`; XSIAM `../../../../detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/how-to-build-xql-queries/translate-to-xql.md`; XSIAM `translate-to-xql~xsiam.md`
src: cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/how-to-build-xql-queries/translate-to-xql

To help you easily convert your existing Splunk queries to the Cortex Query Language (XQL) syntax, Cortex AgentiX includes a toggle called **Translate to XQL** in the query ﬁeld in the user interface. When building your XQL query and this option is selected, both a **SPL query** field and **XQL query** field are displayed, so you can easily add a Splunk query, which is converted to XQL in the XQL query field. This option is disabled by default, so only the **XQL query** field is displayed.

**Warning:**
This feature is still in a Beta state and you will find that not all Splunk queries can be converted to XQL. This feature will be improved upon in the upcoming releases to support greater Splunk query translations to XQL.

**Supported functions in Splunk**

The following table details the supported functions in Splunk that can be converted to XQL in Cortex AgentiX with an example of a Splunk query and the resulting XQL query. Most examples use the `playbook_runs` dataset. Examples that need an array, JSON, or IP address field use the `<dataset_name>`, `<array_field>`, `<json_field>`, and `<ip_field>` placeholders.

| Splunk Function/Stage | Splunk Query Example | Resulting XQL Query Example |
|---|---|---|
| `avg` | `index=playbook_runs \| stats avg(run_time)` | `dataset in (playbook_runs) \| comp avg(run_time)` |
| `bin` | `index = playbook_runs \| bin _time span=5m` | `dataset in (playbook_runs) \| bin _time span=5m` |
| `coalesce` | `index= playbook_runs \| eval name_not_null=coalesce(parent_playbooks, playbook_name )` | `dataset in (playbook_runs) \| alter name_not_null = coalesce(parent_playbooks, playbook_name)` |
| `count` | `index=playbook_runs \| stats count(playbook_id) BY _time` | `dataset in (playbook_runs) \| comp count(playbook_id) by _time` |
| `ctime` | `index=playbook_runs \| convert ctime(field) as field` | `dataset in (playbook_runs) \| alter field = format_timestamp("%m/%d/%Y %H:%M:%S", to_timestamp(field))` |
| `earliest` | `index = playbook_runs earliest=24d` | `dataset in (playbook_runs) \| filter _time >= to_timestamp(add(to_epoch(current_time()),2073600000))` |
| `eval` | `index=playbook_runs \| eval field = "test"` | `dataset in (playbook_runs) \| alter field = "test"` |
| `fillnull` | `index=playbook_runs \| fillnull value = "main playbook" parent_playbooks` | `dataset in (playbook_runs) \| replacenull parent_playbooks = "main playbook"` |
| `floor` | `index=playbook_runs \| eval floor_test = floor(1.9)` | `dataset in (playbook_runs) \| alter floor_test = floor(1.9)` |
| `inputlookup` | `index=playbook_runs \| inputlookup append=true my_lookup.csv` | `dataset in (playbook_runs) \| union (dataset=my_lookup \| limit 100000000)` |
| `iplocation` | `index = <dataset_name> \| inputlookup <ip_field>` | `dataset in (<dataset_name>) \| iploc <ip_field> loc_continent AS Continent, loc_country AS Country, loc_region AS Region, loc_city AS City, loc_latlon AS lon` |
| `isnotnull` | `index=playbook_runs \| eval x = isnotnull(parent_playbooks)` | `dataset in (playbook_runs) \| alter x = if(parent_playbooks != null, true, false)` |
| `isnull` | `index=playbook_runs \| eval x = isnull(parent_playbooks)` | `dataset in (playbook_runs) \| alter x = if(parent_playbooks = null, true, false)` |
| `json_extract` | `index= <dataset_name> \| eval London=json_extract(<json_field>,"<json_field>{0}")` | `dataset in (<dataset_name>) \| alter London = <json_field> -> <json_field>[0]{}` |
| `join` | `join playbook_id [index = playbook_runs]` | `join type=left conflict_strategy=right (dataset in (playbook_runs)) as inner playbook_id = inner.playbook_id` |
| `latest` | `index = playbook_runs latest=-24d` | `dataset in (playbook_runs) \| filter _time <= to_timestamp(add(to_epoch(date_floor(current_time(),"d")),-2073600000))` |
| `len` | `index = playbook_runs \| where playbook_name != null \| eval name_length = len(playbook_name)` | `dataset in (playbook_runs) \| filter playbook_name != null \| alter name_length = len(playbook_name)` |
| `ltrim(<str>,<trim_chars>)` | `index=playbook_runs \| eval trimmed_name=ltrim("playbook_name", "playbook_")` | `dataset in (playbook_runs) \| alter trimmed_name = ltrim("playbook_name", "playbook_")` |
| `lower` | `index = playbook_runs \| eval field = lower("TEST")` | `dataset in (playbook_runs) \| alter field = lowercase("TEST")` |
| `max` | `index =playbook_runs \| stats max(run_time) by playbook_name` | `dataset in (playbook_runs) \| comp max(run_time) by playbook_name` |
| `md5` | `index=playbook_runs \| eval md5_test = md5("test")` | `dataset in (playbook_runs) \| alter md5_test = md5("test")` |
| `median` | `index = playbook_runs \| stats median(run_time) by _time` | `dataset in (playbook_runs) \| comp median(run_time) by _time` |
| `min` | `index =playbook_runs \| stats min(run_time) by playbook_name` | `dataset in (playbook_runs) \| comp min(run_time) by playbook_name` |
| `mvcount` | `index = <dataset_name> \| where <array_field> != null \| eval array_length_result = mvcount(<array_field>)` | `dataset in (<dataset_name>) \| filter <array_field> != null \| alter array_length_result = array_length(<array_field>)` |
| `mvdedup` | `index = <dataset_name> \| eval s=mvdedup(<array_field>)` | `dataset in (<dataset_name>) \| alter s = arraydistinct(<array_field>)` |
| `mvexpand` | `index = <dataset_name> \| mvexpand <array_field> limit = 100` | `dataset in (<dataset_name>) \| arrayexpand <array_field> limit 100` |
| `mvfilter` | `index = <dataset_name> \| eval x = mvfilter(isnull(<array_field>))` | `dataset in (<dataset_name>) \| alter x = arrayfilter(<array_field>, if("@element" = null, true, false) = true)` |
| `mvindex` | `index=<dataset_name> \| eval field = mvindex(<array_field>, 0)` | `dataset in (<dataset_name>) \| alter field = arrayindex(<array_field>, 0)` |
| `mvjoin` | `index=<dataset_name> \| eval n=mvjoin(<array_field>, ";")` | `dataset in (<dataset_name>) \| alter n = arraystring(<array_field>, ";")` |
| `pow` | `index=playbook_runs \| eval pow_test = pow(2, 3)` | `dataset in (playbook_runs) \| alter pow_test = pow(2, 3)` |
| `relative_time(X,Y)` (`-7d@d`) | `index="playbook_runs" \| where _time > relative_time(now(),"-7d@d")` | `dataset in (playbook_runs) \| filter _time > to_timestamp(add(to_epoch(date_floor(current_time(),"d")),-604800000))` |
| `relative_time(X,Y)` (`+7d@d`) | `index="playbook_runs" \| where _time > relative_time(now(),"+7d@d")` | `dataset in (playbook_runs) \| filter _time > to_timestamp(add(to_epoch(date_floor(current_time(),"d")),604800000))` |
| `replace` | `index= playbook_runs \| eval description = replace(playbook_name,"\(","NEW")` | `dataset in (playbook_runs) \| alter description = replace(playbook_name, concat("\\(", "NEW"))` |
| `rex` | `index=playbook_runs playbook_name!="" \| rex field=playbook_name "(?<version>v\d+)$" \| where version != "" \| table playbook_name version` | `dataset in (playbook_runs) \| filter (playbook_name != "" AND playbook_name != null) \| alter version = arrayindex(regextract(playbook_name, "(v\d+)$"), 0) \| filter version != "" \| fields playbook_name, version` |
| `round` | `index=playbook_runs \| eval round_num = round(3.5)` | `dataset in (playbook_runs) \| alter round_num = round(3.5)` |
| `rtrim` | `index=playbook_runs \| eval trimmed_name=rtrim("playbook_name", "name")` | `dataset in (playbook_runs) \| alter trimmed_name = rtrim("playbook_name", "name")` |
| `search` | `index = playbook_runs \| eval ip="192.0.2.56" \| search ip="192.0.2.0/24"` | `dataset in (playbook_runs) \| alter ip = "192.0.2.56" \| filter incidr(ip,"192.0.2.0/24") = true` |
| `sha256` | `index = playbook_runs \| eval sha256_test = sha256("test")` | `dataset in (playbook_runs) \| alter sha256_test = sha256("test")` |
| `sort (ascending order)` | `index = playbook_runs \| sort run_time` | `dataset in (playbook_runs) \| sort asc run_time \| limit 10000` |
| `sort (descending order)` | `index = playbook_runs \| sort -run_time` | `dataset in (playbook_runs) \| sort desc run_time \| limit 10000` |
| `spath` | `index = <dataset_name> \| spath output=myfield input=<json_field> path=headers.User-Agent` | `dataset in (<dataset_name>) \| alter myfield = json_extract(<json_field>,"$.headers.User-Agent")` |
| `split` | `index = playbook_runs \| where playbook_name != null \| eval split_name = split(playbook_name," ")` | `dataset in (playbook_runs) \| filter playbook_name != null \| alter split_name = split(playbook_name, " ")` |
| `stats` | `index=playbook_runs \| stats count(playbook_id) by _time` | `dataset in (playbook_runs) \| comp count(playbook_id) by _time` |
| `stats dc` | `index = playbook_runs \| stats dc(playbook_name) BY _time` | `dataset in (playbook_runs) \| comp count_distinct(playbook_name) by _time` |
| `strcat` | `index=playbook_runs \| strcat playbook_name "/" playbook_id comboID` | `dataset in (playbook_runs) \| alter comboID=concat(if(playbook_name!=null,playbook_name,""),"/",if(playbook_id!=null,playbook_id,""))` |
| `sum` | `index=playbook_runs \| where run_time != null \| stats sum(run_time) by _time` | `dataset in (playbook_runs) \| filter run_time != null \| comp sum(run_time) by _time` |
| `table` | `index = playbook_runs \| table _time, playbook_name, playbook_status, run_time` | `dataset in (playbook_runs) \| fields _time, playbook_name, playbook_status, run_time` |
| `tonumber` | `index=playbook_runs \| eval tonumber_test = tonumber("90210")` | `dataset in (playbook_runs) \| alter tonumber_test = to_number("90210")` |
| `top` (`limit`) | `index = playbook_runs \| where net_duration > 0 \| top limit=20 net_duration` | `dataset in (playbook_runs) \| filter net_duration > 0 \| top 20 net_duration top_count as count, top_percent as percent` |
| `top` (`countfield`) | `index = playbook_runs \| top countfield=count_playbook_name playbook_name by _time` | `dataset in (playbook_runs) \| top 10 playbook_name by _time top_count as count_playbook_name, top_percent as percent` |
| `top` (`showcount`) | `index = playbook_runs \| where net_duration > 0 \| top 3 showcount=t net_duration` | `dataset in (playbook_runs) \| filter net_duration > 0 \| top 3 net_duration top_count as count, top_percent as percent` |
| `top` (`showperc`) | `index = playbook_runs \| where net_duration > 0 \| top 3 showperc=t net_duration` | `dataset in (playbook_runs) \| filter net_duration > 0 \| top 3 net_duration top_count as count, top_percent as percent` |
| `top` (`percentfield`) | `index = playbook_runs \| top percentfield=playbook_name_percentage playbook_name by _time` | `dataset in (playbook_runs) \| top 10 playbook_name by _time top_count as count, top_percent as playbook_name_percentage` |
| `upper` | `index=playbook_runs \| eval field = upper("test")` | `dataset in (playbook_runs) \| alter field = uppercase("test")` |
| `var` | `index=playbook_runs \| stats var (run_time) by _time` | `dataset in (playbook_runs) \| comp var(run_time) by _time` |

**How to translate a Splunk query to XQL syntax**

1. Select **Investigation & Response** → **Search** → **XQL Search**.
2. Toggle to **Translate to XQL**, where both an **SPL query** field and an **XQL query** field are displayed.
3. Add your Splunk query to the **SPL query** field.
4.  Click the arrow ([icon: translate to spl arrow]).

    The **XQL query** field displays the equivalent Splunk query using the XQL syntax.

    You can now decide what to do with this query based on the instructions in [Create XQL query](create-xql-query.md).
