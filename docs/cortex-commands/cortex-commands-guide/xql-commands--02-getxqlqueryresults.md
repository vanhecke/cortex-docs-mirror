# XQL commands

Path: Cortex Commands Guide > XQL commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/xql-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
Part: 2 of 4
### getXQLQueryResults

***

Returns the results of a previously executed XQL query using its execution ID.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| query_id | The execution ID returned when starting an XQL query. | Required |
| query_name | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context. | Optional |
| interval_in_seconds | The polling interval in seconds between each query-status check. Default is 30. | Optional |
| timeout_in_seconds | The total polling timeout in seconds. Default is 600. | Optional |

**Outputs**

**GenericXQLQuery.execution_id** _string_

An integer representing the unique ID of the XQL query execution.

**GenericXQLQuery.status** _string_

String representing the status of the Query; SUCCESS, FAIL, or PENDING.

**GenericXQLQuery.error_details** _string_

Error information in case of a failed query.

**GenericXQLQuery.query_url** _string_

URL to view the complete query results in the Query Center.

**GenericXQLQuery.number_of_results** _number_

Integer representing the number of results returned.

**GenericXQLQuery.results** _unknown_

The results returned by the query.

**GenericXQLQuery.query_limit_modified** _string_

Contains a message if the query's LIMIT clauses were automatically reduced to the maximum supported limit.

**GenericXQLQuery.widget_name** _string_

The name of the widget to display the query results.

**GenericXQLQuery.widget_description** _string_

A description of the widget associated with the query results.

**GenericXQLQuery.query_name** _string_

The name of the query, used for identification purposes.

**GenericXQLQuery.timeframe** _unknown_

The timeframe used for the query execution.

**GenericXQLQuery.view_def** _unknown_

The view definition data for the query graph.

**GenericXQLQuery.graph_data** _unknown_

The graph data for the query visualization.

### getXQLQuota

***

Returns the XQL query quota allocated to and used by the tenant.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

There are no input arguments for this command.

**Outputs**

**PaloAltoNetworksXQL.Quota.additional_purchased_quota** _number_

Amount of query quota purchased.

**PaloAltoNetworksXQL.Quota.current_concurrent_active_queries_count** _number_

Amount of currently active concurrent queries.

**PaloAltoNetworksXQL.Quota.daily_used_quota** _number_

Amount of query quota used over the past 24 hours.

**PaloAltoNetworksXQL.Quota.eval_quota** _number_

Amount of evaluation query quota.

**PaloAltoNetworksXQL.Quota.license_quota** _number_

Amount of daily quota allocated to the tenant based on license type and size.

**PaloAltoNetworksXQL.Quota.max_daily_concurrent_active_query_count** _number_

Maximum number of daily concurrent active queries.

**PaloAltoNetworksXQL.Quota.total_daily_concurrent_rejected_queries** _number_

Total number of daily concurrent rejected queries.

**PaloAltoNetworksXQL.Quota.total_daily_running_queries** _number_

Total number of daily running queries.

**PaloAltoNetworksXQL.Quota.used_quota** _number_

Amount of query quota used over the past 24 hours.

### runXQLDNSQuery

***

Query by DNS query or domain name.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| external_domain | A comma-separated list of external domain names to query by. | Optional |
| dns_query | A comma-separated list of DNS queries to query by. | Optional |
| endpoint_id | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints. | Optional |
| extra_fields | A comma-separated list of extra fields to add to the query results. | Optional |
| query_name | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context. | Optional |
| timeframe | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days. | Optional |
| limit | The maximum number of results to return. Default is 100. | Optional |
| interval_in_seconds | The polling interval in seconds between each query-status check. Default is 30. | Optional |
| timeout_in_seconds | The total polling timeout in seconds. Default is 600. | Optional |
| tenant_id | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

**Outputs**

**PaloAltoNetworksXQL.DNS.query_name** _string_

The given name of the query.

**PaloAltoNetworksXQL.DNS.execution_id** _string_

A unique ID of the XQL query execution.

**PaloAltoNetworksXQL.DNS.status** _string_

String representing the status of the query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.DNS.number_of_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.DNS.results.agent_hostname** _string_

The agent host name.

**PaloAltoNetworksXQL.DNS.results.agent_ip_addresses** _unknown_

The agent IP addresses.

**PaloAltoNetworksXQL.DNS.results.agent_id** _string_

Endpoint ID.

**PaloAltoNetworksXQL.DNS.results.agent_os_type** _string_

Host operating system.

**PaloAltoNetworksXQL.DNS.results.agent_os_sub_type** _string_

Agent operating system subtype.

**PaloAltoNetworksXQL.DNS.results.action_local_ip** _string_

Local IP address.

**PaloAltoNetworksXQL.DNS.results.action_remote_ip** _string_

Remote IP address.

**PaloAltoNetworksXQL.DNS.results.action_remote_port** _string_

Remote port.

**PaloAltoNetworksXQL.DNS.results.dst_action_external_hostname** _string_

External hostname.

**PaloAltoNetworksXQL.DNS.results.dns_query_name** _string_

DNS query name.

**PaloAltoNetworksXQL.DNS.results.action_app_id_transitions** _unknown_

List of application IDs action. Actual activities that took place and recorded by the agent.

**PaloAltoNetworksXQL.DNS.results.action_total_download** _string_

Total downloads.

**PaloAltoNetworksXQL.DNS.results.action_total_upload** _string_

Total uploads.

**PaloAltoNetworksXQL.DNS.results.action_country** _string_

Action country.

**PaloAltoNetworksXQL.DNS.results.action_as_data** _string_

The action as data.

**PaloAltoNetworksXQL.DNS.results.os_actor_process_image_path** _string_

Operating system parent path.

**PaloAltoNetworksXQL.DNS.results.os_actor_process_command_line** _string_

Command line arguments of the operating system parent.

**PaloAltoNetworksXQL.DNS.results.os_actor_process_instance_id** _string_

Initiator instance ID.

**PaloAltoNetworksXQL.DNS.results.os_actor_process_causality_id** _string_

Initiator causality ID.

**PaloAltoNetworksXQL.DNS.results._vendor** _string_

The result vendor.

**PaloAltoNetworksXQL.DNS.results._time** _string_

Result time.

**PaloAltoNetworksXQL.DNS.results.insert_timestamp** _string_

Result insert timestamp.

**PaloAltoNetworksXQL.DNS.results._product** _string_

The result product.

### runXQLDllModuleQuery

***

Returns DLL module load events filtered by SHA256 module hash using a built-in XQL query.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| loaded_module_sha256 | A comma-separated list of SHA256 loaded-module hashes to filter on. | Required |
| endpoint_id | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints. | Optional |
| extra_fields | A comma-separated list of extra fields to add to the query results. | Optional |
| query_name | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context. | Optional |
| timeframe | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days. | Optional |
| limit | The maximum number of results to return. Default is 100. | Optional |
| interval_in_seconds | The polling interval in seconds between each query-status check. Default is 30. | Optional |
| timeout_in_seconds | The total polling timeout in seconds. Default is 600. | Optional |
| tenant_id | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

**Outputs**

**PaloAltoNetworksXQL.DllModule.execution_id** _string_

An integer representing the unique ID of the XQL query execution.

**PaloAltoNetworksXQL.DllModule.status** _string_

String representing the status of the Query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.DllModule.error_details** _string_

Error information in case of a failed query.

**PaloAltoNetworksXQL.DllModule.query_url** _string_

URL to view the complete query results in the Query Center.

**PaloAltoNetworksXQL.DllModule.number_of_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.DllModule.results** _unknown_

The results returned by the query.

**PaloAltoNetworksXQL.DllModule.query_limit_modified** _string_

Contains a message if the query's LIMIT clauses were automatically reduced to the maximum supported limit.

**PaloAltoNetworksXQL.DllModule.widget_name** _string_

The name of the widget to display the query results.

**PaloAltoNetworksXQL.DllModule.widget_description** _string_

A description of the widget associated with the query results.

**PaloAltoNetworksXQL.DllModule.query_name** _string_

The name of the query, used for identification purposes.

**PaloAltoNetworksXQL.DllModule.timeframe** _unknown_

The timeframe used for the query execution.

**PaloAltoNetworksXQL.DllModule.view_def** _unknown_

The view definition data for the query graph.

**PaloAltoNetworksXQL.DllModule.graph_data** _unknown_

The graph data for the query visualization.

### runXQLEventLogQuery

***

Query event logs by event ID.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| event_id | A comma-separated list of numeric event log IDs to search. | Required |
| endpoint_id | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints. | Optional |
| extra_fields | A comma-separated list of extra fields to add to the query results. | Optional |
| query_name | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context. | Optional |
| timeframe | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days. | Optional |
| limit | The maximum number of results to return. Default is 100. | Optional |
| interval_in_seconds | The polling interval in seconds between each query-status check. Default is 30. | Optional |
| timeout_in_seconds | The total polling timeout in seconds. Default is 600. | Optional |
| tenant_id | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

**Outputs**

**PaloAltoNetworksXQL.EventLog.query_name** _string_

The given name of the query.

**PaloAltoNetworksXQL.EventLog.execution_id** _string_

A unique ID of the XQL query execution.

**PaloAltoNetworksXQL.EventLog.status** _string_

String representing the status of the query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.EventLog.number_of_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.EventLog.results.agent_hostname** _string_

The agent host name.

**PaloAltoNetworksXQL.EventLog.results.agent_ip_addresses** _unknown_

The agent IP addresses.

**PaloAltoNetworksXQL.EventLog.results.agent_id** _string_

Endpoint ID.

**PaloAltoNetworksXQL.EventLog.results.agent_os_type** _string_

Host operating system.

**PaloAltoNetworksXQL.EventLog.results.agent_os_sub_type** _string_

Agent operating system subtype.

**PaloAltoNetworksXQL.EventLog.results.action_evtlog_event_id** _string_

Event log ID.

**PaloAltoNetworksXQL.EventLog.results.event_type** _string_

Event type.

**PaloAltoNetworksXQL.EventLog.results.event_sub_type** _string_

Event subtype.

**PaloAltoNetworksXQL.EventLog.results.action_evtlog_message** _string_

Event log message.

**PaloAltoNetworksXQL.EventLog.results.action_evtlog_provider_name** _string_

Event log provider name.

**PaloAltoNetworksXQL.EventLog.results._vendor** _string_

The result vendor.

**PaloAltoNetworksXQL.EventLog.results._time** _string_

Result time.

**PaloAltoNetworksXQL.EventLog.results.insert_timestamp** _string_

Result insert timestamp.

**PaloAltoNetworksXQL.EventLog.results._product** _string_

The result product.

### runXQLFileDropperQuery

***

Returns file dropper events filtered by file path and/or SHA256 file hash using a built-in XQL query.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| file_path | A comma-separated list of file paths to filter on. At least one of 'file_path' or 'file_sha256' is required. | Optional |
| file_sha256 | A comma-separated list of SHA256 file hashes to filter on. At least one of 'file_path' or 'file_sha256' is required. | Optional |
| endpoint_id | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints. | Optional |
| extra_fields | A comma-separated list of extra fields to add to the query results. | Optional |
| query_name | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context. | Optional |
| timeframe | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days. | Optional |
| limit | The maximum number of results to return. Default is 100. | Optional |
| interval_in_seconds | The polling interval in seconds between each query-status check. Default is 30. | Optional |
| timeout_in_seconds | The total polling timeout in seconds. Default is 600. | Optional |
| tenant_id | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

**Outputs**

**PaloAltoNetworksXQL.FileDropper.execution_id** _string_

An integer representing the unique ID of the XQL query execution.

**PaloAltoNetworksXQL.FileDropper.status** _string_

String representing the status of the Query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.FileDropper.error_details** _string_

Error information in case of a failed query.

**PaloAltoNetworksXQL.FileDropper.query_url** _string_

URL to view the complete query results in the Query Center.

**PaloAltoNetworksXQL.FileDropper.number_of_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.FileDropper.results** _unknown_

The results returned by the query.

**PaloAltoNetworksXQL.FileDropper.query_limit_modified** _string_

Contains a message if the query's LIMIT clauses were automatically reduced to the maximum supported limit.

**PaloAltoNetworksXQL.FileDropper.widget_name** _string_

The name of the widget to display the query results.

**PaloAltoNetworksXQL.FileDropper.widget_description** _string_

A description of the widget associated with the query results.

**PaloAltoNetworksXQL.FileDropper.query_name** _string_

The name of the query, used for identification purposes.

**PaloAltoNetworksXQL.FileDropper.timeframe** _unknown_

The timeframe used for the query execution.

**PaloAltoNetworksXQL.FileDropper.view_def** _unknown_

The view definition data for the query graph.

**PaloAltoNetworksXQL.FileDropper.graph_data** _unknown_

The graph data for the query visualization.

