# limit

Path: Cortex XQL Command Reference > Stages > limit
Source: https://cortex-docs.paloaltonetworks.com/xql-command-reference-guide/readme/stages/limit
Products: cortex-xsiam, cortex-xdr
Use the `limit` stage to explicitly set the upper bound for the number of records returned by an XQL query. This is crucial for optimizing query performance, reducing data processing volume, and minimizing memory usage for operations like sorting.

## Syntax

```sql
limit <number>
```

## Parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `<number>` | integer | Yes | The maximum number of records to return in the result set. |

## Returns

The `limit` stage returns a subset of the input records, restricted to the maximum count specified by the `<number>` parameter.

## Usage notes

* Unless a `limit` stage is explicitly stated, standard XQL queries have a default maximum limit of 1,000,000 results.
* Basic XQL queries (and XDM queries in Cortex XSIAM) that contain no stages beyond a `fields` stage have a default limit of 1,000 results.
* The 1,000-result default limit for basic queries does not apply to widgets, Correlation Rules, public APIs, saved queries, or scheduled queries, which maintain the 1,000,000-result limit if unspecified.
* We recommend placing the `limit` stage after sorting (`sort`) to ensure you are retrieving the top or bottom records based on your criteria, rather than an arbitrary subset.
* Applying `limit` after filtering (`filter`) ensures that the limit applies only to the relevant records, optimizing data processing.

## Examples

### Example 1: Basic limit to restrict total records

**Goal**: Retrieve a specified number of records from the dataset without specific ordering or filtering.

**XQL code**:

```sql
dataset = sample_xql_raw
| limit 5
```

**Explanation**: This query returns the first 5 records found in the `sample_xql_raw` dataset. Since no sort order is defined, the records are returned in the order they appear in the source.

**Output**:

**101**
- _time: 2023-10-26 10:00:00 UTC
- event_description: "User login successful"
- is_successful: true
- duration_seconds: 1.5
- simple_json_data: {"status": "ok", "code": 200}
- nested_json_data: {"user": {"id": "U1", "name": "Alice"}, "session": {"start": "10:00", "type": "web"\}}
- array_of_json_objects: \[{"action": "read", "file": "doc1.txt"}, {"action": "write", "file": "report.log"}]
- string_tags: \["security", "login"]
- numeric_codes: \[13, -47, 29, 82, -15]
- raw_log_data: "User Alice logged in from 192.168.1.10"
- ipv4_address: "192.168.1.10"
- ipv6_address: NULL

**102**
- _time: 2023-10-26 10:05:30 UTC
- event_description: "File access attempt"
- is_successful: false
- duration_seconds: 0.8
- simple_json_data: {"status": "fail", "error": "access_denied"}
- nested_json_data: {"process": {"name": "cmd.exe", "pid": 1234}, "target": {"path": "/var/log", "permission": "rwx"\}}
- array_of_json_objects: \[{"event": "file_open", "path": "/etc/passwd"}]
- string_tags: \["filesystem", "critical"]
- numeric_codes: \[-21, 56, 13, -88, 42]
- raw_log_data: "Process cmd.exe attempted to access /etc/passwd"
- ipv4_address: "10.0.0.5"
- ipv6_address: NULL

**103**
- _time: 2023-10-26 10:15:15 UTC
- event_description: "Network connection established"
- is_successful: true
- duration_seconds: 10.2
- simple_json_data: {"connection_id": "CONN-001", "protocol": "TCP"}
- nested_json_data: {"source": {"ip": "172.16.0.1", "port": 5000}, "destination": {"ip": "1.1.1.1", "port": 443\}}
- array_of_json_objects: \[{"conn_type": "outbound", "bytes": 1024}, {"conn_type": "inbound", "bytes": 512}]
- string_tags: \["network", "cloud"]
- numeric_codes: \[90, -33, 7, 51, -62, 18]
- raw_log_data: "Outbound connection to 1.1.1.1:443 initiated by AppX"
- ipv4_address: NULL
- ipv6_address: "2001:0db8::1"

**104**
- _time: 2023-10-26 10:20:00 UTC
- event_description: "System heartbeat"
- is_successful: true
- duration_seconds: 0.1
- simple_json_data: {"health": "good"}
- nested_json_data: {"system": {"cpu_util": 0.15, "mem_free": "80%"}, "status": "active"}
- array_of_json_objects: \[]
- string_tags: \["monitoring"]
- numeric_codes: \[]
- raw_log_data: "System health check passed"
- ipv4_address: "172.31.255.255"
- ipv6_address: NULL

**105**
- _time: 2023-10-26 10:30:45 UTC
- event_description: "Data transformation"
- is_successful: true
- duration_seconds: 5.0
- simple_json_data: {"transform_stage": 1}
- nested_json_data: {"pipeline": {"id": "P5", "status": "running"}, "data": {"records_in": 1000, "records_out": 950\}}
- array_of_json_objects: \[{"step": "parse", "time_ms": 100}, {"step": "filter", "time_ms": 200}, {"step": "enrich", "time_ms": 300}]
- string_tags: \["data_ops"]
- numeric_codes: \[77, -9, 35, -47, 61]
- raw_log_data: "Transformed data from source X, processed 1000 records."
- ipv4_address: "192.168.10.20"
- ipv6_address: NULL

### Example 2: Limit after a filter stage

**Goal**: Restrict the number of results returned after applying specific criteria to the dataset.

**XQL code**:

```sql
dataset = sample_xql_raw
| filter is_successful = false
| limit 2
```

**Explanation**: The query first filters for events where `is_successful` is false. The `limit` stage then restricts the output to the first 2 of these filtered records.

**Output**:

**102**
- _time: 2023-10-26 10:05:30 UTC
- event_description: "File access attempt"
- is_successful: false
- duration_seconds: 0.8
- simple_json_data: {"status": "fail", "error": "access_denied"}
- nested_json_data: {"process": {"name": "cmd.exe", "pid": 1234}, "target": {"path": "/var/log", "permission": "rwx"\}}
- array_of_json_objects: \[{"event": "file_open", "path": "/etc/passwd"}]
- string_tags: \["filesystem", "critical"]
- numeric_codes: \[-21, 56, 13, -88, 42]
- raw_log_data: "Process cmd.exe attempted to access /etc/passwd"
- ipv4_address: "10.0.0.5"
- ipv6_address: NULL

**106**
- _time: 2023-10-26 10:40:10 UTC
- event_description: "Unauthorized access detected"
- is_successful: false
- duration_seconds: 2.1
- simple_json_data: {"alert_id": "SEC-001", "severity": "high"}
- nested_json_data: {"actor": {"type": "user", "name": "unknown"}, "target": {"resource": "db_server", "action": "read"\}}
- array_of_json_objects: \[{"alert_type": "login_fail", "count": 5}, {"alert_source": "IDS"}]
- string_tags: \["security", "attack"]
- numeric_codes: \[-12, 24, 68, -59, 37, 80]
- raw_log_data: "Multiple failed login attempts to db_server from external source."
- ipv4_address: "203.0.113.15"
- ipv6_address: NULL

### Example 3: Limit after a sort stage

**Goal**: Retrieve a specific number of top or bottom records based on a field's value.

**XQL code**:

```sql
dataset = sample_xql_raw
| sort desc duration_seconds
| limit 3
```

**Explanation**: The query sorts all records by `duration_seconds` in descending order. The `limit` stage then returns the top 3 records, effectively showing the three events with the longest duration.

**Output**:

**110**
- _time: 2023-10-26 11:00:10 UTC
- event_description: "Database backup completed"
- is_successful: true
- duration_seconds: 60.0
- simple_json_data: {"backup_id": "DB-005", "size_gb": 500}
- nested_json_data: {"db": {"name": "prod_db", "type": "SQL"}, "storage": {"location": "S3", "cost_usd": 15\}}
- array_of_json_objects: \[{"stage": "compress", "time_s": 120}, {"stage": "upload", "time_s": 480}]
- string_tags: \["database", "backup", "successful"]
- numeric_codes: \[27, -70, 92, 11, -36, 64]
- raw_log_data: "Full backup of prod_db to S3 completed."
- ipv4_address: "192.168.50.5"
- ipv6_address: NULL

**108**
- _time: 2023-10-26 10:50:20 UTC
- event_description: "Software update initiated"
- is_successful: true
- duration_seconds: 15.3
- simple_json_data: {"update_id": "SW-789", "status": "pending"}
- nested_json_data: {"system": {"hostname": "webserver01", "os": "Linux"}, "patch": {"version": "1.2.3"\}}
- array_of_json_objects: \[]
- string_tags: \["maintenance", "system"]
- numeric_codes: \[38, -25, 73, 19, -81]
- raw_log_data: "Patch deployment started on webserver01. Expected downtime: 15 min."
- ipv4_address: "172.20.1.100"
- ipv6_address: NULL

**103**
- _time: 2023-10-26 10:15:15 UTC
- event_description: "Network connection established"
- is_successful: true
- duration_seconds: 10.2
- simple_json_data: {"connection_id": "CONN-001", "protocol": "TCP"}
- nested_json_data: {"source": {"ip": "172.16.0.1", "port": 5000}, "destination": {"ip": "1.1.1.1", "port": 443\}}
- array_of_json_objects: \[{"conn_type": "outbound", "bytes": 1024}, {"conn_type": "inbound", "bytes": 512}]
- string_tags: \["network", "cloud"]
- numeric_codes: \[90, -33, 7, 51, -62, 18]
- raw_log_data: "Outbound connection to 1.1.1.1:443 initiated by AppX"
- ipv4_address: NULL
- ipv6_address: "2001:0db8::1"

### Example 4: Limit after comp (aggregation)

**Goal**: Restrict the number of aggregated groups returned in the result set.

**XQL code**:

```sql
dataset = sample_xql_raw
| filter is_successful = true
| comp count(event_id) as successful_events by string_tags
| limit 2
```

**Explanation**: The query filters for successful events and then counts them, grouping by their `string_tags`. The `limit` stage restricts the output to just 2 of these aggregated groups.

**Output**:

| string_tags | successful_events |
| --- | --- |
| \["security", "login"] | 1 |
| \["network", "cloud"] | 1 |

## Related articles

* **Stages**: [`comp`](comp.md), [`fields`](fields.md), [`filter`](filter.md), [`sort`](sort.md)
* **Functions**: [`count`](../functions/count_with_windowcomp_stage.md)
