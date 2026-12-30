# XQL Query best practices

Path: Cortex XDR Documentation > Reference and developer docs > Cortex XDR XQL > Build XQL queries > How to build XQL queries > XQL Query best practices
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/cortex-xdr-xql/build-xql-queries/how-to-build-xql-queries/xql-query-best-practices
Products: cortex-xdr
Summary: Write effective and performant XQL queries in Cortex XDR.
Part: 3 of 3
### Optimize queries for widgets and dashboards

Widgets run their queries every time a dashboard loads or refreshes, and each widget query counts toward the concurrent query limit of the user who views the dashboard. Fast widget queries make dashboards load faster and reduce the chance of blocked queries.

* **Aggregate in the query.** Use `comp` to return a small, aggregated result set and display it with the `view` stage, instead of returning raw rows to the chart.
* **Bound every widget query.** Add a `limit` stage, or select **Apply default limit** in the **Chart Editor**.
* **Use a short query window.** When you change the widget's time period, the `config timeframe` updates automatically, although it isn't visible in the query unless you add it manually.
* **Query `xdr_data` directly.** For speed, use an early `fields` stage and an `event_type` filter rather than a preset.
* **Group small values.** Select **Group additional values as Others** to limit the number of displayed values.
* **Don't use the `search` stage.** It isn't supported in widgets.

> **Note:** ### Note
>
> **Note:** XQL queries generated in the **Widget Library** don't appear in the **Query Center**. Their results are used only to build the widget.

**Example: Aggregated column chart**

```programlisting
config timeframe = 1d
| dataset = xdr_data
| filter event_type = ENUM.PROCESS
| fields action_process_image_name
| comp count() as cnt by action_process_image_name
| sort desc cnt
| limit 10
| view graph type = column xaxis = action_process_image_name yaxis = cnt
```

**Example: Time series chart**

To display results over time, group events into time buckets with the `bin` stage, and then display them with `view`:

```programlisting
dataset = playbook_runs
| bin _time span = 120m
| comp latest(playbook_status) as playbook_status by playbook_id, start_date, _time
| comp sum(if(playbook_status = "completed", 1, 0)) as completed,
       sum(if(playbook_status = "waiting", 1, 0)) as waiting,
       sum(if(playbook_status not in ("waiting", "completed"), 1, 0)) as other by _time
| sort asc _time
| view graph type = area subtype = standard xaxis = _time yaxis = completed,waiting,other
```

### Write readable, maintainable queries

Readable queries are easier to review, optimize, and reuse.

* **Write each stage on a separate line.** This makes it easier to identify and modify individual stages.
* **Add comments.** Use `//` for single-line comments and `/* */` for multi-line comments. Comment the purpose of the query and the reason for non-obvious stages.
* **Keep previous versions.** When you optimize a query, keep the original in a comment block below the optimized version.
* **Rename fields for clarity.** Use `as` in the `fields` and `comp` stages.
* **Save reusable queries.** Save queries to the **Query Library**, and use the `call` stage to reuse saved queries in other queries.

```programlisting
// Purpose: Count PowerShell executions per host in the last 7 days
config timeframe = 7d
| dataset = xdr_data
// Filter on the clustered event_type field first
| filter event_type = ENUM.PROCESS and action_process_image_name = "powershell.exe"
| fields agent_hostname
| comp count() as executions by agent_hostname
/* Original version (before optimization):
dataset = xdr_data
| filter action_process_image_name contains "powershell"
| comp count() by agent_hostname
*/
```

#### Build queries systematically

When you build a reusable query, building block, or detection, use the following approach:

1. **Define the goal.** State the specific analytical or detection objective.
2. **Identify the data source.** Choose the most relevant dataset or Cortex Data Model dataset. Avoid presets when their overhead isn't necessary.
3. **Filter first.** Apply the most restrictive filters and set the smallest relevant timeframe with `config timeframe`.
4. **Select fields early.** Immediately after the initial filters, keep only the fields that later stages and the results need.
5. **Transform.** Use functions in `alter` stages to prepare the data. Prefer native functions over `join`.
6. **Aggregate.** Use `comp` or `windowcomp` for statistics and grouping.
7. **Order and limit.** Use `sort` when order matters, and `limit` to control the result size.
8. **Refine and test.** Review the compute units and duration in the **Query Center**, and refine filters, fields, and functions.
9. **Document.** Add comments and save the query to the **Query Library**.

### Monitor query performance and cost

#### Use the **Query Center**

The **Query Center** shows the **Simulated Compute Units** and **Duration (SEC)** for each query. High compute unit usage or long run times indicate that a query should be simplified and optimized. You can also view your **In Progress** queries and cancel queries that you no longer need.

#### Query the **Query Center** history with XQL

The `xql_query_center_history` dataset contains the execution history of queries, including compute units, duration, query text, source, and the user who ran the query.

**Example: Find your most expensive queries**

```programlisting
dataset = xql_query_center_history
| fields query_name, issuer, compute_units, execution_duration_secs, is_xql
| filter is_xql = true
| comp avg(compute_units) as avg_cu, max(compute_units) as max_cu, max(execution_duration_secs) as max_duration, count() as runs by query_name, issuer
| sort desc max_cu
| limit 20
```

**Example: Calculate thresholds for high compute unit usage and duration**

The following query calculates the 99th percentile of compute units and duration in your environment. Use the results as thresholds to identify queries to optimize, and adjust them for your environment.

```programlisting
dataset = xql_query_center_history
| fields compute_units, is_xql, execution_duration_secs
| filter is_xql = true
// Calculate percentiles for compute unit usage and execution duration
| comp approx_quantiles(compute_units, 100) as cu_percentiles, approx_quantiles(execution_duration_secs, 100) as duration_percentiles
// Select the 99th percentile
| alter cu_thresh = arrayindex(cu_percentiles, -2), duration_thresh = arrayindex(duration_percentiles, -2)
```

**Example: Identify queries with optimization opportunities**

You can split the query text into stages to flag common issues. The following example identifies queries that use `dedup` in the first third of the query, where it's rarely necessary, and queries that select fields early:

```programlisting
dataset = xql_query_center_history
| fields query_name, xql_query, compute_units, execution_duration_secs, is_xql
| filter is_xql = true
| alter stage_breakout = split(xql_query, "|")
| arrayexpand stage_breakout
| filter stage_breakout != ""
| windowcomp row_number() by query_name as stage_sequence
| windowcomp max(stage_sequence) by query_name as total_stages
| alter stage_called = arrayindex(split(trim(stage_breakout), " "), 0)
| alter early_fields_flag = if(lowercase(stage_called) = "fields" and stage_sequence <= divide(total_stages, 3), true, null)
| alter early_dedup_flag = if(lowercase(stage_called) = "dedup" and stage_sequence <= divide(total_stages, 3), true, null)
| comp values(early_fields_flag) as early_fields, values(early_dedup_flag) as early_dedup, max(compute_units) as max_compute_units, max(execution_duration_secs) as max_execution_duration by query_name
| sort desc max_execution_duration, desc max_compute_units
| view highlight fields = early_dedup values = "true"
```

#### Track playbook and script performance

Use the following datasets to analyze playbook and script performance with XQL:

| Dataset | Contents |
| --- | --- |
| `playbook_tasks` | Data about failed tasks and tasks that were retried. |
| `playbook_runs` | Data about playbook runs and statuses. |
| `scripts_and_commands_metrics` | Data about scripts and commands used in playbook tasks. |

You can also use the **Troubleshooting Playbooks** dashboard to view playbook and task errors and average run times, and pivot to XQL for detailed analysis.

**Example: Find playbooks with highly variable run times**

```programlisting
dataset = playbook_runs
| comp latest(_time) as _time, latest(run_time) as run_time, latest(playbook_status) as playbook_status
     by playbook_name, playbook_id, start_date, entity_trigger_type
| filter playbook_status = "completed"
| comp avg(divide(run_time, 1000)) as avg_run_time, max(divide(run_time, 1000)) as max_run_time
     by playbook_name, playbook_id
| alter delta = subtract(max_run_time, avg_run_time)
| sort desc avg_run_time, desc max_run_time
| view graph type = column subtype = grouped xaxis = playbook_name yaxis = avg_run_time,max_run_time,delta
```

### Query limits, timeouts, and compute units

#### Concurrent queries per user

Administrators can set a maximum number of concurrent queries per user under **Settings** → **Configurations** → **General** → **Query Management**. When a user approaches the limit, a system message warns about the high query load. When a user exceeds the limit, new queries are blocked until the number of active queries drops below the limit. Other users can continue to run queries.

The following queries count toward the concurrent query limit:

* XQL investigation queries, including cold and hot storage queries, Cortex Data Model and XDR templates, free text search, and queries from the **Query Library**.
* Scheduled queries and scheduled reports. These run on behalf of the user who created them.
* XQL widget queries in dashboards and reports.
* XQL public API queries.
* BIOC and correlation rule test queries.
* XQL queries that run from playbook tasks.

Queries run by correlation rules aren't restricted by the query limit, and very short queries don't count toward concurrent queries.

> **Note:** ### Tip
>
> **Note:** If you're blocked, open the **Query Center**, review your **In Progress** queries, and cancel the queries you no longer need. Stagger scheduled queries and avoid opening many heavy dashboards at the same time.

#### Query timeout

All queries are subject to a default timeout of 60 minutes, which takes priority over the administrator-defined value. To allow a specific query to run longer, add the `config max_runtime_minutes` stage to the query. The value can't exceed the timeout defined by the administrator. The timeout is approximate.

If a query times out, reduce the timeframe, add an early `fields` stage, filter on `event_type`, or split the query into smaller time segments.

#### Compute units

Cortex XDR provides a free daily quota of compute units according to your license size. Compute units are consumed by XQL public API queries and cold storage queries. Queries that run without sufficient quota fail.

You can view consumption and set a daily limit under **Settings** → **Configurations** → **Data Management** → **Compute Unit Consumption**. The daily usage is calculated at 00:00 UTC. You can raise the daily limit temporarily during an incident investigation.

### Example: Optimize a query step by step

The following example applies the practices in this guide to a query that finds PowerShell executions on specific endpoints.

**Step 1: Original query**

The query reads all fields, scans the default timeframe, and uses a substring match on an unclustered field.

```programlisting
dataset = xdr_data
| filter action_process_image_name contains "powershell"
```

**Step 2: Set a timeframe and filter on a clustered field**

Filtering on `event_type` and setting a short timeframe reduces the data scanned.

```programlisting
config timeframe = 1d
| dataset = xdr_data
| filter event_type = ENUM.PROCESS and action_process_image_name = "powershell.exe"
```

**Step 3: Narrow to specific endpoints**

Filtering on `agent_id`, which is also a clustered field, with an `in` list further reduces the data scanned.

```programlisting
config timeframe = 1d
| dataset = xdr_data
| filter event_type = ENUM.PROCESS and agent_id in ("<agent_id_1>", "<agent_id_2>")
| filter action_process_image_name = "powershell.exe"
```

**Step 4: Select fields, aggregate, and limit**

An early `fields` stage reduces the columns read, `comp` returns a small result set, and `limit` bounds the output.

```programlisting
config timeframe = 1d
| dataset = xdr_data
| filter event_type = ENUM.PROCESS and agent_id in ("<agent_id_1>", "<agent_id_2>")
| filter action_process_image_name = "powershell.exe"
| fields agent_hostname, action_process_image_command_line
| comp count() as executions by agent_hostname, action_process_image_command_line
| sort desc executions
| limit 100
```

Compare the **Simulated Compute Units** and **Duration (SEC)** of each version in the **Query Center** to measure the improvement.

### Common XQL syntax considerations

XQL isn't SQL, Splunk SPL, or Microsoft KQL, although it shares some concepts. Use only supported XQL stages and functions. If you're familiar with other query languages, note the following:

| Task | How to do it in XQL |
| --- | --- |
| Arithmetic | Use math functions instead of operators. For example, `1 + 3 * 3` is written as `add(1, multiply(3, 3))`. |
| Conditional aggregation (for example, count if) | Use `alter` with `if()` to set a conditional value, and then aggregate the new field with `comp`. |
| Fill null values | Use `coalesce()` or `if()` in an `alter` stage, or the `replacenull` stage. |
| Nested JSON fields | Use JSON functions or the `->` syntactic sugar in an `alter` stage. |
| Time series charts | Use the `bin` stage to group events into time buckets, and the `view` stage to display the chart. |
| Expand arrays into rows | Use the `arrayexpand` stage. |
| Percentiles | Use `approx_quantiles` in a `comp` stage. |
| Reusable query logic | Save queries to the **Query Library** and reuse them with the `call` stage. |

**Example: Conditional aggregation**

The following example counts completed and waiting playbook runs in a single `comp` stage by aggregating `if()` expressions:

```programlisting
dataset = playbook_runs
| comp sum(if(playbook_status = "completed", 1, 0)) as completed,
       sum(if(playbook_status = "waiting", 1, 0)) as waiting,
       count() as total_runs by playbook_name
| alter completed_ratio = divide(completed, total_runs)
```

### Optimization checklist

Before you save or schedule a query, verify the following:

* [ ] The timeframe is the smallest that answers the question.
* [ ] A `fields` stage follows the data source or the first `filter`, and `fields *` isn't used.
* [ ] `xdr_data` queries filter on `event_type`, and on `agent_id` where applicable.
* [ ] The query uses `xdr_data` with an `event_type` filter instead of a preset where speed matters.
* [ ] Filters on raw values appear before `alter` stages and functions.
* [ ] Exact matches and `in` lists are used instead of `contains`, regular expressions, or chained `or` conditions where possible.
* [ ] Null and empty values are excluded where they aren't needed.
* [ ] Both sides of each `join` are filtered and aggregated, and the larger data set is on the left.
* [ ] `windowcomp` is used instead of self-joins.
* [ ] `comp count_distinct` is used instead of `dedup` where possible, and `dedup` doesn't appear early in the query.
* [ ] Expensive functions (regular expressions, JSON parsing, complex math) run after data reduction.
* [ ] A `limit` stage bounds the results.
* [ ] Widget queries are aggregated, bounded, and don't use the `search` stage.
* [ ] Very long timeframes are split into segments.
* [ ] Each stage is on its own line, and the query is commented.
* [ ] The compute units and duration have been reviewed in the **Query Center**.
