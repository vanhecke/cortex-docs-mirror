# XQL Query best practices

Path: Cortex AgentiX Documentation > Reference and Developer Docs > Cortex AgentiX XQL > Build XQL queries > How to build XQL queries > XQL Query best practices
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/how-to-build-xql-queries/xql-query-best-practices
Products: cortex-agentix
Summary: Write effective and performant XQL queries in Cortex AgentiX
Part: 3 of 3
### Monitor query performance and cost

#### Use the **Query Center**

The **Query Center** shows the **Simulated Compute Units** and **Duration (SEC)** for each query. High compute unit usage or long run times indicate that a query should be simplified and optimized. You can also view your **In Progress** queries and cancel queries that you no longer need.

#### Query the **Query Center** history with XQL

The `xql_query_center_history` dataset contains the execution history of queries, including compute units, duration, query text, source, and the user who ran the query.

**Example: Find your most expensive queries**

```sql
dataset = xql_query_center_history
| fields query_name, issuer, compute_units, execution_duration_secs, is_xql
| filter is_xql = true
| comp avg(compute_units) as avg_cu, max(compute_units) as max_cu, max(execution_duration_secs) as max_duration, count() as runs by query_name, issuer
| sort desc max_cu
| limit 20
```

**Example: Calculate thresholds for high compute unit usage and duration**

The following query calculates the 99th percentile of compute units and duration in your environment. Use the results as thresholds to identify queries to optimize, and adjust them for your environment.

```sql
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

```sql
dataset = xql_query_center_history 
| fields query_name, xql_query, compute_units, execution_duration_secs, is_xql 
| filter is_xql = true | alter stage_breakout = split(xql_query, "|") 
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

```sql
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

* XQL investigation queries, including Cortex Data Model and XDR templates, free text search, and queries from the **Query Library**.
* Scheduled queries and scheduled reports. These run on behalf of the user who created them.
* XQL widget queries in dashboards and reports.
* XQL public API queries.
* Correlation rule test queries.
* XQL queries that run from playbook tasks.

Queries run by correlation rules aren't restricted by the query limit, and very short queries don't count toward concurrent queries.

> **Note:** If you're blocked, open the **Query Center**, review your **In Progress** queries, and cancel the queries you no longer need. Stagger scheduled queries and avoid opening many heavy dashboards at the same time.

#### Query timeout

All queries are subject to a default timeout of 60 minutes, which takes priority over the administrator-defined value. To allow a specific query to run longer, add the `config max_runtime_minutes` stage to the query. The value can't exceed the timeout defined by the administrator. The timeout is approximate.

If a query times out, reduce the timeframe, add an early `fields` stage, or split the query into smaller time segments.

#### Compute units

Cortex AgentiX provides a free daily quota of compute units according to your license size. Compute units are consumed by XQL public API queries. Queries that run without sufficient quota fail.

You can view consumption and set a daily limit under **Settings** → **Configurations** → **Data Management** → **Compute Unit Consumption**. The daily usage is calculated at 00:00 UTC. You can raise the daily limit temporarily during an incident investigation.

### Example: Optimize a query step by step

The following example applies the practices in this guide to a query that finds slow runs of phishing playbooks.

**Step 1: Original query**

The query reads all fields, scans the default timeframe, and uses a substring match.

```sql
dataset = playbook_runs
| filter playbook_name contains "phishing"
```

**Step 2: Set a timeframe and use exact matches**

Setting a short timeframe reduces the data scanned, and exact matches are less expensive than substring matches.

```sql
config timeframe = 1d
| dataset = playbook_runs
| filter playbook_name in ("Phishing*") and playbook_status = "completed"
```

**Step 3: Select fields, aggregate, and limit**

An early `fields` stage reduces the columns read, `comp` returns a small result set, and `limit` bounds the output.

```sql
config timeframe = 1d
| dataset = playbook_runs
| filter playbook_name in ("Phishing*") and playbook_status = "completed"
| fields playbook_name, run_time
| comp avg(run_time) as avg_run_time, max(run_time) as max_run_time by playbook_name
| sort desc max_run_time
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

```sql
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
