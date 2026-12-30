# XQL commands

Path: Cortex Commands Guide > XQL commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/xql-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
Part: 3 of 4
### runXQLFileEventQuery

***

Returns file events filtered by SHA256 file hash using a built-in XQL query.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| file_sha256 | A comma-separated list of SHA256 file hashes to filter on. | Required |
| endpoint_id | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints. | Optional |
| extra_fields | A comma-separated list of extra fields to add to the query results. | Optional |
| query_name | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context. | Optional |
| timeframe | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days. | Optional |
| limit | The maximum number of results to return. Default is 100. | Optional |
| interval_in_seconds | The polling interval in seconds between each query-status check. Default is 30. | Optional |
| timeout_in_seconds | The total polling timeout in seconds. Default is 600. | Optional |
| tenant_id | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

**Outputs**

**PaloAltoNetworksXQL.FileEvent.execution_id** _string_

An integer representing the unique ID of the XQL query execution.

**PaloAltoNetworksXQL.FileEvent.status** _string_

String representing the status of the Query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.FileEvent.error_details** _string_

Error information in case of a failed query.

**PaloAltoNetworksXQL.FileEvent.query_url** _string_

URL to view the complete query results in the Query Center.

**PaloAltoNetworksXQL.FileEvent.number_of_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.FileEvent.results** _unknown_

The results returned by the query.

**PaloAltoNetworksXQL.FileEvent.query_limit_modified** _string_

Contains a message if the query's LIMIT clauses were automatically reduced to the maximum supported limit.

**PaloAltoNetworksXQL.FileEvent.widget_name** _string_

The name of the widget to display the query results.

**PaloAltoNetworksXQL.FileEvent.widget_description** _string_

A description of the widget associated with the query results.

**PaloAltoNetworksXQL.FileEvent.query_name** _string_

The name of the query, used for identification purposes.

**PaloAltoNetworksXQL.FileEvent.timeframe** _unknown_

The timeframe used for the query execution.

**PaloAltoNetworksXQL.FileEvent.view_def** _unknown_

The view definition data for the query graph.

**PaloAltoNetworksXQL.FileEvent.graph_data** _unknown_

The graph data for the query visualization.

### runXQLNetworkConnectionQuery

***

Query network connections between a source IP, destination IP and port.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| remote_ip | A comma-separated list of destination IPs of the network connection query. | Required |
| local_ip | A comma-separated list of source IPs of the network connection query. | Optional |
| port | A comma-separated list of destination ports of the network connection query. | Optional |
| endpoint_id | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints. | Optional |
| extra_fields | A comma-separated list of extra fields to add to the query results. | Optional |
| query_name | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context. | Optional |
| timeframe | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days. | Optional |
| limit | The maximum number of results to return. Default is 100. | Optional |
| interval_in_seconds | The polling interval in seconds between each query-status check. Default is 30. | Optional |
| timeout_in_seconds | The total polling timeout in seconds. Default is 600. | Optional |
| tenant_id | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

**Outputs**

**PaloAltoNetworksXQL.NetworkConnection.query_name** _string_

The given name of the query.

**PaloAltoNetworksXQL.NetworkConnection.execution_id** _string_

A unique ID of the XQL query execution.

**PaloAltoNetworksXQL.NetworkConnection.status** _string_

String representing the status of the query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.NetworkConnection.number_of_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.NetworkConnection.results.agent_hostname** _string_

The agent host name.

**PaloAltoNetworksXQL.NetworkConnection.results.agent_ip_addresses** _unknown_

The agent IP addresses.

**PaloAltoNetworksXQL.NetworkConnection.results.agent_id** _string_

Endpoint ID.

**PaloAltoNetworksXQL.NetworkConnection.results.actor_effective_username** _string_

Parent user name.

**PaloAltoNetworksXQL.NetworkConnection.results.action_local_ip** _string_

Local IP address.

**PaloAltoNetworksXQL.NetworkConnection.results.action_remote_ip** _string_

Remote IP address.

**PaloAltoNetworksXQL.NetworkConnection.results.action_remote_port** _string_

Remote port.

**PaloAltoNetworksXQL.NetworkConnection.results.dst_action_external_hostname** _string_

External hostname.

**PaloAltoNetworksXQL.NetworkConnection.results.action_country** _string_

Action country.

**PaloAltoNetworksXQL.NetworkConnection.results.actor_process_image_name** _string_

The name of the process that initiated the activity.

**PaloAltoNetworksXQL.NetworkConnection.results.actor_process_image_path** _string_

Path of the initiating process.

**PaloAltoNetworksXQL.NetworkConnection.results.actor_process_command_line** _string_

Command line arguments of the initiator.

**PaloAltoNetworksXQL.NetworkConnection.results.actor_process_image_sha256** _string_

The SHA256 value of the initiator.

**PaloAltoNetworksXQL.NetworkConnection.results.actor_process_instance_id** _string_

Initiator instance ID.

**PaloAltoNetworksXQL.NetworkConnection.results.actor_process_causality_id** _string_

Initiator causality ID.

**PaloAltoNetworksXQL.NetworkConnection.results._vendor** _string_

The result vendor.

**PaloAltoNetworksXQL.NetworkConnection.results._time** _string_

Result time.

**PaloAltoNetworksXQL.NetworkConnection.results.insert_timestamp** _string_

Result insert timestamp.

**PaloAltoNetworksXQL.NetworkConnection.results._product** _string_

The result product.

### runXQLProcessCausalityNetworkActivityQuery

***

Search for network connection created by a given process causality ID.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| process_causality_id | A comma-separated list of process causality IDs to search on the XDR dataset. | Required |
| endpoint_id | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints. | Optional |
| extra_fields | A comma-separated list of extra fields to add to the query results. | Optional |
| query_name | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context. | Optional |
| timeframe | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days. | Optional |
| limit | The maximum number of results to return. Default is 100. | Optional |
| interval_in_seconds | The polling interval in seconds between each query-status check. Default is 30. | Optional |
| timeout_in_seconds | The total polling timeout in seconds. Default is 600. | Optional |
| tenant_id | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

**Outputs**

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.query_name** _string_

The given name of the query.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.execution_id** _string_

A unique ID of the XQL query execution.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.status** _string_

String representing the status of the query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.number_of_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.agent_hostname** _string_

The agent host name.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.agent_ip_addresses** _unknown_

The agent IP addresses.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.agent_id** _string_

Endpoint ID.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action_local_ip** _string_

Local IP address.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action_remote_ip** _string_

Remote IP address.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action_remote_port** _string_

Remote port.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.dst_action_external_hostname** _string_

External hostname.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.dns_query_name** _string_

DNS query name.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action_app_id_transitions** _unknown_

List of application IDs action. Actual activities that took place and recorded by the agent.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action_total_download** _string_

Total downloads.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action_total_upload** _string_

Total uploads.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action_country** _string_

Action country.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action_as_data** _string_

The action as data.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor_process_image_sha256** _string_

The SHA256 value of the initiator.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor_process_image_name** _string_

The name of the process that initiated the activity.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor_process_image_path** _string_

Path of the initiating process.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor_process_signature_vendor** _string_

Initiator signer.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor_process_signature_product** _string_

Initiator product.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor_causality_id** _string_

Causality identifier (CID).

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor_process_image_command_line** _string_

Image command line.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor_process_instance_id** _string_

Initiator instance ID.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results._vendor** _string_

The result vendor.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results._time** _string_

Result time.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.insert_timestamp** _string_

Result insert timestamp.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results._product** _string_

The result product.

### runXQLProcessEventQuery

***

Returns process events filtered by SHA256 process image hash using a built-in XQL query.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| process_sha256 | A comma-separated list of SHA256 process image hashes to filter on. | Required |
| endpoint_id | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints. | Optional |
| extra_fields | A comma-separated list of extra fields to add to the query results. | Optional |
| query_name | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context. | Optional |
| timeframe | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days. | Optional |
| limit | The maximum number of results to return. Default is 100. | Optional |
| interval_in_seconds | The polling interval in seconds between each query-status check. Default is 30. | Optional |
| timeout_in_seconds | The total polling timeout in seconds. Default is 600. | Optional |
| tenant_id | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

**Outputs**

**PaloAltoNetworksXQL.ProcessEvent.execution_id** _string_

An integer representing the unique ID of the XQL query execution.

**PaloAltoNetworksXQL.ProcessEvent.status** _string_

String representing the status of the Query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.ProcessEvent.error_details** _string_

Error information in case of a failed query.

**PaloAltoNetworksXQL.ProcessEvent.query_url** _string_

URL to view the complete query results in the Query Center.

**PaloAltoNetworksXQL.ProcessEvent.number_of_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.ProcessEvent.results** _unknown_

The results returned by the query.

**PaloAltoNetworksXQL.ProcessEvent.query_limit_modified** _string_

Contains a message if the query's LIMIT clauses were automatically reduced to the maximum supported limit.

**PaloAltoNetworksXQL.ProcessEvent.widget_name** _string_

The name of the widget to display the query results.

**PaloAltoNetworksXQL.ProcessEvent.widget_description** _string_

A description of the widget associated with the query results.

**PaloAltoNetworksXQL.ProcessEvent.query_name** _string_

The name of the query, used for identification purposes.

**PaloAltoNetworksXQL.ProcessEvent.timeframe** _unknown_

The timeframe used for the query execution.

**PaloAltoNetworksXQL.ProcessEvent.view_def** _unknown_

The view definition data for the query graph.

**PaloAltoNetworksXQL.ProcessEvent.graph_data** _unknown_

The graph data for the query visualization.

