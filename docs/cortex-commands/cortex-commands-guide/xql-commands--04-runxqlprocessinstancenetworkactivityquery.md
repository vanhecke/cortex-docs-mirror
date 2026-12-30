# XQL commands

Path: Cortex Commands Guide > XQL commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/xql-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
Part: 4 of 4
### runXQLProcessInstanceNetworkActivityQuery

***

Search for network connection created by a given process instance ID.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| process_instance_id | A comma-separated list of process instance IDs to search on the XDR dataset. | Required |
| endpoint_id | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints. | Optional |
| extra_fields | A comma-separated list of extra fields to add to the query results. | Optional |
| query_name | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context. | Optional |
| timeframe | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days. | Optional |
| limit | The maximum number of results to return. Default is 100. | Optional |
| interval_in_seconds | The polling interval in seconds between each query-status check. Default is 30. | Optional |
| timeout_in_seconds | The total polling timeout in seconds. Default is 600. | Optional |
| tenant_id | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

**Outputs**

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.query_name** _string_

The given name of the query.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.execution_id** _string_

A unique ID of the XQL query execution.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.status** _string_

String representing the status of the query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.number_of_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.agent_hostname** _string_

The agent host name.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.agent_ip_addresses** _unknown_

The agent IP addresses.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.agent_id** _string_

Endpoint ID.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action_local_ip** _string_

Local IP address.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action_remote_ip** _string_

Remote IP address.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action_remote_port** _string_

Remote port.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.dst_action_external_hostname** _string_

External hostname.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.dns_query_name** _string_

DNS query name.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action_app_id_transitions** _unknown_

List of application IDs action. Actual activities that took place and recorded by the agent.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action_total_download** _string_

Total downloads.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action_total_upload** _string_

Total uploads.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action_country** _string_

Action country.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action_as_data** _string_

The action as data.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor_process_image_sha256** _string_

The SHA256 value of the initiator.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor_process_image_name** _string_

The name of the process that initiated the activity.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor_process_image_path** _string_

Path of the initiating process.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor_process_signature_vendor** _string_

Initiator signer.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor_process_signature_product** _string_

Initiator product.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor_causality_id** _string_

Causality identifier (CID).

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor_process_image_command_line** _string_

Image command line.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor_process_instance_id** _string_

Initiator instance ID.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results._vendor** _string_

The result vendor.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results._time** _string_

Result time.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.insert_timestamp** _string_

Result insert timestamp.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results._product** _string_

The result product.

### runXQLQuery

***

Executes an XQL query. Write operations (e.g., queries containing a 'target' clause) are not supported.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| query | The XQL query to execute. | Required |
| query_name | A name for the query, used to identify it in the results. When omitted, the auto-generated execution name is used. | Optional |
| widget_name | The name of the widget that will display the query results. Default is XQL Query Results. | Optional |
| widget_description | A description of the widget associated with the query results. Default is Widget displaying XQL query results. | Optional |
| timeframe | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days. | Optional |
| wait_for_results | If true, polls for and returns the full query results. Otherwise, only starts the query and returns the execution ID. Possible values are: true, false. Default is true. | Optional |
| interval_in_seconds | Interval in seconds between each poll when waiting for results. The default is 2 seconds. Default is 2. | Optional |
| timeout_in_seconds | Polling timeout in seconds when waiting for results. The default is 180 seconds. Default is 180. | Optional |
| execution_id | The ID of a previous query execution to fetch results from. If provided, the 'query' and 'timeframe' arguments are ignored. | Optional |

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

### runXQLRegistryQuery

***

Query Windows registry by registry key name.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| reg_key_name | A comma-separated list of registry key names to search. | Required |
| endpoint_id | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints. | Optional |
| extra_fields | A comma-separated list of extra fields to add to the query results. | Optional |
| query_name | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context. | Optional |
| timeframe | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days. | Optional |
| limit | The maximum number of results to return. Default is 100. | Optional |
| interval_in_seconds | The polling interval in seconds between each query-status check. Default is 30. | Optional |
| timeout_in_seconds | The total polling timeout in seconds. Default is 600. | Optional |
| tenant_id | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

**Outputs**

**PaloAltoNetworksXQL.Registry.query_name** _string_

The given name of the query.

**PaloAltoNetworksXQL.Registry.execution_id** _string_

A unique ID of the XQL query execution.

**PaloAltoNetworksXQL.Registry.status** _string_

String representing the status of the query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.Registry.number_of_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.Registry.results.agent_hostname** _string_

The agent host name.

**PaloAltoNetworksXQL.Registry.results.agent_id** _string_

Endpoint ID.

**PaloAltoNetworksXQL.Registry.results.agent_ip_addresses** _unknown_

The agent IP addresses.

**PaloAltoNetworksXQL.Registry.results.agent_os_type** _string_

Host operating system.

**PaloAltoNetworksXQL.Registry.results.agent_os_sub_type** _string_

Agent operating system subtype.

**PaloAltoNetworksXQL.Registry.results.event_type** _string_

Event type.

**PaloAltoNetworksXQL.Registry.results.event_sub_type** _string_

Event subtype.

**PaloAltoNetworksXQL.Registry.results.action_registry_key_name** _string_

Registry key name.

**PaloAltoNetworksXQL.Registry.results.action_registry_value_name** _string_

Registry value name.

**PaloAltoNetworksXQL.Registry.results.action_registry_data** _string_

Registry data.

**PaloAltoNetworksXQL.Registry.results._vendor** _string_

The result vendor.

**PaloAltoNetworksXQL.Registry.results._time** _string_

Result time.

**PaloAltoNetworksXQL.Registry.results.insert_timestamp** _string_

Result insert timestamp.

**PaloAltoNetworksXQL.Registry.results._product** _string_

The result product.
