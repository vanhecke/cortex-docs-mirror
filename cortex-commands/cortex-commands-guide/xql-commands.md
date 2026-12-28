---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# XQL commands

* [getXQLQueryResults](#getxqlqueryresults)
* [getXQLQuota](#getxqlquota)
* [runXQLDNSQuery](#runxqldnsquery)
* [runXQLDllModuleQuery](#runxqldllmodulequery)
* [runXQLEventLogQuery](#runxqleventlogquery)
* [runXQLFileDropperQuery](#runxqlfiledropperquery)
* [runXQLFileEventQuery](#runxqlfileeventquery)
* [runXQLNetworkConnectionQuery](#runxqlnetworkconnectionquery)
* [runXQLProcessCausalityNetworkActivityQuery](#runxqlprocesscausalitynetworkactivityquery)
* [runXQLProcessEventQuery](#runxqlprocesseventquery)
* [runXQLProcessInstanceNetworkActivityQuery](#runxqlprocessinstancenetworkactivityquery)
* [runXQLQuery](#runxqlquery)
* [runXQLRegistryQuery](#runxqlregistryquery)

### getXQLQueryResults

***

Returns the results of a previously executed XQL query using its execution ID.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                                           | Required |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| query\_id             | The execution ID returned when starting an XQL query.                                                                                 | Required |
| query\_name           | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context. | Optional |
| interval\_in\_seconds | The polling interval in seconds between each query-status check. Default is 30.                                                       | Optional |
| timeout\_in\_seconds  | The total polling timeout in seconds. Default is 600.                                                                                 | Optional |

</details>

<details>

<summary>Outputs</summary>

**GenericXQLQuery.execution\_id** _string_

An integer representing the unique ID of the XQL query execution.

**GenericXQLQuery.status** _string_

String representing the status of the Query; SUCCESS, FAIL, or PENDING.

**GenericXQLQuery.error\_details** _string_

Error information in case of a failed query.

**GenericXQLQuery.query\_url** _string_

URL to view the complete query results in the Query Center.

**GenericXQLQuery.number\_of\_results** _number_

Integer representing the number of results returned.

**GenericXQLQuery.results** _unknown_

The results returned by the query.

**GenericXQLQuery.query\_limit\_modified** _string_

Contains a message if the query's LIMIT clauses were automatically reduced to the maximum supported limit.

**GenericXQLQuery.widget\_name** _string_

The name of the widget to display the query results.

**GenericXQLQuery.widget\_description** _string_

A description of the widget associated with the query results.

**GenericXQLQuery.query\_name** _string_

The name of the query, used for identification purposes.

**GenericXQLQuery.timeframe** _unknown_

The timeframe used for the query execution.

**GenericXQLQuery.view\_def** _unknown_

The view definition data for the query graph.

**GenericXQLQuery.graph\_data** _unknown_

The graph data for the query visualization.

</details>

### getXQLQuota

***

Returns the XQL query quota allocated to and used by the tenant.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

There are no input arguments for this command.

<details>

<summary>Outputs</summary>

**PaloAltoNetworksXQL.Quota.additional\_purchased\_quota** _number_

Amount of query quota purchased.

**PaloAltoNetworksXQL.Quota.current\_concurrent\_active\_queries\_count** _number_

Amount of currently active concurrent queries.

**PaloAltoNetworksXQL.Quota.daily\_used\_quota** _number_

Amount of query quota used over the past 24 hours.

**PaloAltoNetworksXQL.Quota.eval\_quota** _number_

Amount of evaluation query quota.

**PaloAltoNetworksXQL.Quota.license\_quota** _number_

Amount of daily quota allocated to the tenant based on license type and size.

**PaloAltoNetworksXQL.Quota.max\_daily\_concurrent\_active\_query\_count** _number_

Maximum number of daily concurrent active queries.

**PaloAltoNetworksXQL.Quota.total\_daily\_concurrent\_rejected\_queries** _number_

Total number of daily concurrent rejected queries.

**PaloAltoNetworksXQL.Quota.total\_daily\_running\_queries** _number_

Total number of daily running queries.

**PaloAltoNetworksXQL.Quota.used\_quota** _number_

Amount of query quota used over the past 24 hours.

</details>

### runXQLDNSQuery

***

Query by DNS query or domain name.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                                                                                                                                                                                                                                                                                                               | Required |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| external\_domain      | A comma-separated list of external domain names to query by.                                                                                                                                                                                                                                                                                                                                              | Optional |
| dns\_query            | A comma-separated list of DNS queries to query by.                                                                                                                                                                                                                                                                                                                                                        | Optional |
| endpoint\_id          | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints.                                                                                                                                                                                                                                                                                                                 | Optional |
| extra\_fields         | A comma-separated list of extra fields to add to the query results.                                                                                                                                                                                                                                                                                                                                       | Optional |
| query\_name           | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context.                                                                                                                                                                                                                                                                     | Optional |
| timeframe             | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days.                                                                                                                                                                                                      | Optional |
| limit                 | The maximum number of results to return. Default is 100.                                                                                                                                                                                                                                                                                                                                                  | Optional |
| interval\_in\_seconds | The polling interval in seconds between each query-status check. Default is 30.                                                                                                                                                                                                                                                                                                                           | Optional |
| timeout\_in\_seconds  | The total polling timeout in seconds. Default is 600.                                                                                                                                                                                                                                                                                                                                                     | Optional |
| tenant\_id            | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

</details>

<details>

<summary>Outputs</summary>

**PaloAltoNetworksXQL.DNS.query\_name** _string_

The given name of the query.

**PaloAltoNetworksXQL.DNS.execution\_id** _string_

A unique ID of the XQL query execution.

**PaloAltoNetworksXQL.DNS.status** _string_

String representing the status of the query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.DNS.number\_of\_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.DNS.results.agent\_hostname** _string_

The agent host name.

**PaloAltoNetworksXQL.DNS.results.agent\_ip\_addresses** _unknown_

The agent IP addresses.

**PaloAltoNetworksXQL.DNS.results.agent\_id** _string_

Endpoint ID.

**PaloAltoNetworksXQL.DNS.results.agent\_os\_type** _string_

Host operating system.

**PaloAltoNetworksXQL.DNS.results.agent\_os\_sub\_type** _string_

Agent operating system subtype.

**PaloAltoNetworksXQL.DNS.results.action\_local\_ip** _string_

Local IP address.

**PaloAltoNetworksXQL.DNS.results.action\_remote\_ip** _string_

Remote IP address.

**PaloAltoNetworksXQL.DNS.results.action\_remote\_port** _string_

Remote port.

**PaloAltoNetworksXQL.DNS.results.dst\_action\_external\_hostname** _string_

External hostname.

**PaloAltoNetworksXQL.DNS.results.dns\_query\_name** _string_

DNS query name.

**PaloAltoNetworksXQL.DNS.results.action\_app\_id\_transitions** _unknown_

List of application IDs action. Actual activities that took place and recorded by the agent.

**PaloAltoNetworksXQL.DNS.results.action\_total\_download** _string_

Total downloads.

**PaloAltoNetworksXQL.DNS.results.action\_total\_upload** _string_

Total uploads.

**PaloAltoNetworksXQL.DNS.results.action\_country** _string_

Action country.

**PaloAltoNetworksXQL.DNS.results.action\_as\_data** _string_

The action as data.

**PaloAltoNetworksXQL.DNS.results.os\_actor\_process\_image\_path** _string_

Operating system parent path.

**PaloAltoNetworksXQL.DNS.results.os\_actor\_process\_command\_line** _string_

Command line arguments of the operating system parent.

**PaloAltoNetworksXQL.DNS.results.os\_actor\_process\_instance\_id** _string_

Initiator instance ID.

**PaloAltoNetworksXQL.DNS.results.os\_actor\_process\_causality\_id** _string_

Initiator causality ID.

**PaloAltoNetworksXQL.DNS.results.\_vendor** _string_

The result vendor.

**PaloAltoNetworksXQL.DNS.results.\_time** _string_

Result time.

**PaloAltoNetworksXQL.DNS.results.insert\_timestamp** _string_

Result insert timestamp.

**PaloAltoNetworksXQL.DNS.results.\_product** _string_

The result product.

</details>

### runXQLDllModuleQuery

***

Returns DLL module load events filtered by SHA256 module hash using a built-in XQL query.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name          | Description                                                                                                                                                                                                                                                                                                                                                                                               | Required |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| loaded\_module\_sha256 | A comma-separated list of SHA256 loaded-module hashes to filter on.                                                                                                                                                                                                                                                                                                                                       | Required |
| endpoint\_id           | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints.                                                                                                                                                                                                                                                                                                                 | Optional |
| extra\_fields          | A comma-separated list of extra fields to add to the query results.                                                                                                                                                                                                                                                                                                                                       | Optional |
| query\_name            | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context.                                                                                                                                                                                                                                                                     | Optional |
| timeframe              | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days.                                                                                                                                                                                                      | Optional |
| limit                  | The maximum number of results to return. Default is 100.                                                                                                                                                                                                                                                                                                                                                  | Optional |
| interval\_in\_seconds  | The polling interval in seconds between each query-status check. Default is 30.                                                                                                                                                                                                                                                                                                                           | Optional |
| timeout\_in\_seconds   | The total polling timeout in seconds. Default is 600.                                                                                                                                                                                                                                                                                                                                                     | Optional |
| tenant\_id             | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

</details>

<details>

<summary>Outputs</summary>

**PaloAltoNetworksXQL.DllModule.execution\_id** _string_

An integer representing the unique ID of the XQL query execution.

**PaloAltoNetworksXQL.DllModule.status** _string_

String representing the status of the Query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.DllModule.error\_details** _string_

Error information in case of a failed query.

**PaloAltoNetworksXQL.DllModule.query\_url** _string_

URL to view the complete query results in the Query Center.

**PaloAltoNetworksXQL.DllModule.number\_of\_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.DllModule.results** _unknown_

The results returned by the query.

**PaloAltoNetworksXQL.DllModule.query\_limit\_modified** _string_

Contains a message if the query's LIMIT clauses were automatically reduced to the maximum supported limit.

**PaloAltoNetworksXQL.DllModule.widget\_name** _string_

The name of the widget to display the query results.

**PaloAltoNetworksXQL.DllModule.widget\_description** _string_

A description of the widget associated with the query results.

**PaloAltoNetworksXQL.DllModule.query\_name** _string_

The name of the query, used for identification purposes.

**PaloAltoNetworksXQL.DllModule.timeframe** _unknown_

The timeframe used for the query execution.

**PaloAltoNetworksXQL.DllModule.view\_def** _unknown_

The view definition data for the query graph.

**PaloAltoNetworksXQL.DllModule.graph\_data** _unknown_

The graph data for the query visualization.

</details>

### runXQLEventLogQuery

***

Query event logs by event ID.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                                                                                                                                                                                                                                                                                                               | Required |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| event\_id             | A comma-separated list of numeric event log IDs to search.                                                                                                                                                                                                                                                                                                                                                | Required |
| endpoint\_id          | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints.                                                                                                                                                                                                                                                                                                                 | Optional |
| extra\_fields         | A comma-separated list of extra fields to add to the query results.                                                                                                                                                                                                                                                                                                                                       | Optional |
| query\_name           | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context.                                                                                                                                                                                                                                                                     | Optional |
| timeframe             | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days.                                                                                                                                                                                                      | Optional |
| limit                 | The maximum number of results to return. Default is 100.                                                                                                                                                                                                                                                                                                                                                  | Optional |
| interval\_in\_seconds | The polling interval in seconds between each query-status check. Default is 30.                                                                                                                                                                                                                                                                                                                           | Optional |
| timeout\_in\_seconds  | The total polling timeout in seconds. Default is 600.                                                                                                                                                                                                                                                                                                                                                     | Optional |
| tenant\_id            | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

</details>

<details>

<summary>Outputs</summary>

**PaloAltoNetworksXQL.EventLog.query\_name** _string_

The given name of the query.

**PaloAltoNetworksXQL.EventLog.execution\_id** _string_

A unique ID of the XQL query execution.

**PaloAltoNetworksXQL.EventLog.status** _string_

String representing the status of the query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.EventLog.number\_of\_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.EventLog.results.agent\_hostname** _string_

The agent host name.

**PaloAltoNetworksXQL.EventLog.results.agent\_ip\_addresses** _unknown_

The agent IP addresses.

**PaloAltoNetworksXQL.EventLog.results.agent\_id** _string_

Endpoint ID.

**PaloAltoNetworksXQL.EventLog.results.agent\_os\_type** _string_

Host operating system.

**PaloAltoNetworksXQL.EventLog.results.agent\_os\_sub\_type** _string_

Agent operating system subtype.

**PaloAltoNetworksXQL.EventLog.results.action\_evtlog\_event\_id** _string_

Event log ID.

**PaloAltoNetworksXQL.EventLog.results.event\_type** _string_

Event type.

**PaloAltoNetworksXQL.EventLog.results.event\_sub\_type** _string_

Event subtype.

**PaloAltoNetworksXQL.EventLog.results.action\_evtlog\_message** _string_

Event log message.

**PaloAltoNetworksXQL.EventLog.results.action\_evtlog\_provider\_name** _string_

Event log provider name.

**PaloAltoNetworksXQL.EventLog.results.\_vendor** _string_

The result vendor.

**PaloAltoNetworksXQL.EventLog.results.\_time** _string_

Result time.

**PaloAltoNetworksXQL.EventLog.results.insert\_timestamp** _string_

Result insert timestamp.

**PaloAltoNetworksXQL.EventLog.results.\_product** _string_

The result product.

</details>

### runXQLFileDropperQuery

***

Returns file dropper events filtered by file path and/or SHA256 file hash using a built-in XQL query.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                                                                                                                                                                                                                                                                                                               | Required |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| file\_path            | A comma-separated list of file paths to filter on. At least one of 'file\_path' or 'file\_sha256' is required.                                                                                                                                                                                                                                                                                            | Optional |
| file\_sha256          | A comma-separated list of SHA256 file hashes to filter on. At least one of 'file\_path' or 'file\_sha256' is required.                                                                                                                                                                                                                                                                                    | Optional |
| endpoint\_id          | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints.                                                                                                                                                                                                                                                                                                                 | Optional |
| extra\_fields         | A comma-separated list of extra fields to add to the query results.                                                                                                                                                                                                                                                                                                                                       | Optional |
| query\_name           | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context.                                                                                                                                                                                                                                                                     | Optional |
| timeframe             | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days.                                                                                                                                                                                                      | Optional |
| limit                 | The maximum number of results to return. Default is 100.                                                                                                                                                                                                                                                                                                                                                  | Optional |
| interval\_in\_seconds | The polling interval in seconds between each query-status check. Default is 30.                                                                                                                                                                                                                                                                                                                           | Optional |
| timeout\_in\_seconds  | The total polling timeout in seconds. Default is 600.                                                                                                                                                                                                                                                                                                                                                     | Optional |
| tenant\_id            | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

</details>

<details>

<summary>Outputs</summary>

**PaloAltoNetworksXQL.FileDropper.execution\_id** _string_

An integer representing the unique ID of the XQL query execution.

**PaloAltoNetworksXQL.FileDropper.status** _string_

String representing the status of the Query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.FileDropper.error\_details** _string_

Error information in case of a failed query.

**PaloAltoNetworksXQL.FileDropper.query\_url** _string_

URL to view the complete query results in the Query Center.

**PaloAltoNetworksXQL.FileDropper.number\_of\_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.FileDropper.results** _unknown_

The results returned by the query.

**PaloAltoNetworksXQL.FileDropper.query\_limit\_modified** _string_

Contains a message if the query's LIMIT clauses were automatically reduced to the maximum supported limit.

**PaloAltoNetworksXQL.FileDropper.widget\_name** _string_

The name of the widget to display the query results.

**PaloAltoNetworksXQL.FileDropper.widget\_description** _string_

A description of the widget associated with the query results.

**PaloAltoNetworksXQL.FileDropper.query\_name** _string_

The name of the query, used for identification purposes.

**PaloAltoNetworksXQL.FileDropper.timeframe** _unknown_

The timeframe used for the query execution.

**PaloAltoNetworksXQL.FileDropper.view\_def** _unknown_

The view definition data for the query graph.

**PaloAltoNetworksXQL.FileDropper.graph\_data** _unknown_

The graph data for the query visualization.

</details>

### runXQLFileEventQuery

***

Returns file events filtered by SHA256 file hash using a built-in XQL query.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                                                                                                                                                                                                                                                                                                               | Required |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| file\_sha256          | A comma-separated list of SHA256 file hashes to filter on.                                                                                                                                                                                                                                                                                                                                                | Required |
| endpoint\_id          | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints.                                                                                                                                                                                                                                                                                                                 | Optional |
| extra\_fields         | A comma-separated list of extra fields to add to the query results.                                                                                                                                                                                                                                                                                                                                       | Optional |
| query\_name           | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context.                                                                                                                                                                                                                                                                     | Optional |
| timeframe             | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days.                                                                                                                                                                                                      | Optional |
| limit                 | The maximum number of results to return. Default is 100.                                                                                                                                                                                                                                                                                                                                                  | Optional |
| interval\_in\_seconds | The polling interval in seconds between each query-status check. Default is 30.                                                                                                                                                                                                                                                                                                                           | Optional |
| timeout\_in\_seconds  | The total polling timeout in seconds. Default is 600.                                                                                                                                                                                                                                                                                                                                                     | Optional |
| tenant\_id            | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

</details>

<details>

<summary>Outputs</summary>

**PaloAltoNetworksXQL.FileEvent.execution\_id** _string_

An integer representing the unique ID of the XQL query execution.

**PaloAltoNetworksXQL.FileEvent.status** _string_

String representing the status of the Query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.FileEvent.error\_details** _string_

Error information in case of a failed query.

**PaloAltoNetworksXQL.FileEvent.query\_url** _string_

URL to view the complete query results in the Query Center.

**PaloAltoNetworksXQL.FileEvent.number\_of\_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.FileEvent.results** _unknown_

The results returned by the query.

**PaloAltoNetworksXQL.FileEvent.query\_limit\_modified** _string_

Contains a message if the query's LIMIT clauses were automatically reduced to the maximum supported limit.

**PaloAltoNetworksXQL.FileEvent.widget\_name** _string_

The name of the widget to display the query results.

**PaloAltoNetworksXQL.FileEvent.widget\_description** _string_

A description of the widget associated with the query results.

**PaloAltoNetworksXQL.FileEvent.query\_name** _string_

The name of the query, used for identification purposes.

**PaloAltoNetworksXQL.FileEvent.timeframe** _unknown_

The timeframe used for the query execution.

**PaloAltoNetworksXQL.FileEvent.view\_def** _unknown_

The view definition data for the query graph.

**PaloAltoNetworksXQL.FileEvent.graph\_data** _unknown_

The graph data for the query visualization.

</details>

### runXQLNetworkConnectionQuery

***

Query network connections between a source IP, destination IP and port.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                                                                                                                                                                                                                                                                                                               | Required |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| remote\_ip            | A comma-separated list of destination IPs of the network connection query.                                                                                                                                                                                                                                                                                                                                | Required |
| local\_ip             | A comma-separated list of source IPs of the network connection query.                                                                                                                                                                                                                                                                                                                                     | Optional |
| port                  | A comma-separated list of destination ports of the network connection query.                                                                                                                                                                                                                                                                                                                              | Optional |
| endpoint\_id          | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints.                                                                                                                                                                                                                                                                                                                 | Optional |
| extra\_fields         | A comma-separated list of extra fields to add to the query results.                                                                                                                                                                                                                                                                                                                                       | Optional |
| query\_name           | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context.                                                                                                                                                                                                                                                                     | Optional |
| timeframe             | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days.                                                                                                                                                                                                      | Optional |
| limit                 | The maximum number of results to return. Default is 100.                                                                                                                                                                                                                                                                                                                                                  | Optional |
| interval\_in\_seconds | The polling interval in seconds between each query-status check. Default is 30.                                                                                                                                                                                                                                                                                                                           | Optional |
| timeout\_in\_seconds  | The total polling timeout in seconds. Default is 600.                                                                                                                                                                                                                                                                                                                                                     | Optional |
| tenant\_id            | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

</details>

<details>

<summary>Outputs</summary>

**PaloAltoNetworksXQL.NetworkConnection.query\_name** _string_

The given name of the query.

**PaloAltoNetworksXQL.NetworkConnection.execution\_id** _string_

A unique ID of the XQL query execution.

**PaloAltoNetworksXQL.NetworkConnection.status** _string_

String representing the status of the query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.NetworkConnection.number\_of\_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.NetworkConnection.results.agent\_hostname** _string_

The agent host name.

**PaloAltoNetworksXQL.NetworkConnection.results.agent\_ip\_addresses** _unknown_

The agent IP addresses.

**PaloAltoNetworksXQL.NetworkConnection.results.agent\_id** _string_

Endpoint ID.

**PaloAltoNetworksXQL.NetworkConnection.results.actor\_effective\_username** _string_

Parent user name.

**PaloAltoNetworksXQL.NetworkConnection.results.action\_local\_ip** _string_

Local IP address.

**PaloAltoNetworksXQL.NetworkConnection.results.action\_remote\_ip** _string_

Remote IP address.

**PaloAltoNetworksXQL.NetworkConnection.results.action\_remote\_port** _string_

Remote port.

**PaloAltoNetworksXQL.NetworkConnection.results.dst\_action\_external\_hostname** _string_

External hostname.

**PaloAltoNetworksXQL.NetworkConnection.results.action\_country** _string_

Action country.

**PaloAltoNetworksXQL.NetworkConnection.results.actor\_process\_image\_name** _string_

The name of the process that initiated the activity.

**PaloAltoNetworksXQL.NetworkConnection.results.actor\_process\_image\_path** _string_

Path of the initiating process.

**PaloAltoNetworksXQL.NetworkConnection.results.actor\_process\_command\_line** _string_

Command line arguments of the initiator.

**PaloAltoNetworksXQL.NetworkConnection.results.actor\_process\_image\_sha256** _string_

The SHA256 value of the initiator.

**PaloAltoNetworksXQL.NetworkConnection.results.actor\_process\_instance\_id** _string_

Initiator instance ID.

**PaloAltoNetworksXQL.NetworkConnection.results.actor\_process\_causality\_id** _string_

Initiator causality ID.

**PaloAltoNetworksXQL.NetworkConnection.results.\_vendor** _string_

The result vendor.

**PaloAltoNetworksXQL.NetworkConnection.results.\_time** _string_

Result time.

**PaloAltoNetworksXQL.NetworkConnection.results.insert\_timestamp** _string_

Result insert timestamp.

**PaloAltoNetworksXQL.NetworkConnection.results.\_product** _string_

The result product.

</details>

### runXQLProcessCausalityNetworkActivityQuery

***

Search for network connection created by a given process causality ID.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name          | Description                                                                                                                                                                                                                                                                                                                                                                                               | Required |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| process\_causality\_id | A comma-separated list of process causality IDs to search on the XDR dataset.                                                                                                                                                                                                                                                                                                                             | Required |
| endpoint\_id           | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints.                                                                                                                                                                                                                                                                                                                 | Optional |
| extra\_fields          | A comma-separated list of extra fields to add to the query results.                                                                                                                                                                                                                                                                                                                                       | Optional |
| query\_name            | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context.                                                                                                                                                                                                                                                                     | Optional |
| timeframe              | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days.                                                                                                                                                                                                      | Optional |
| limit                  | The maximum number of results to return. Default is 100.                                                                                                                                                                                                                                                                                                                                                  | Optional |
| interval\_in\_seconds  | The polling interval in seconds between each query-status check. Default is 30.                                                                                                                                                                                                                                                                                                                           | Optional |
| timeout\_in\_seconds   | The total polling timeout in seconds. Default is 600.                                                                                                                                                                                                                                                                                                                                                     | Optional |
| tenant\_id             | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

</details>

<details>

<summary>Outputs</summary>

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.query\_name** _string_

The given name of the query.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.execution\_id** _string_

A unique ID of the XQL query execution.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.status** _string_

String representing the status of the query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.number\_of\_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.agent\_hostname** _string_

The agent host name.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.agent\_ip\_addresses** _unknown_

The agent IP addresses.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.agent\_id** _string_

Endpoint ID.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action\_local\_ip** _string_

Local IP address.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action\_remote\_ip** _string_

Remote IP address.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action\_remote\_port** _string_

Remote port.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.dst\_action\_external\_hostname** _string_

External hostname.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.dns\_query\_name** _string_

DNS query name.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action\_app\_id\_transitions** _unknown_

List of application IDs action. Actual activities that took place and recorded by the agent.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action\_total\_download** _string_

Total downloads.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action\_total\_upload** _string_

Total uploads.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action\_country** _string_

Action country.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.action\_as\_data** _string_

The action as data.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor\_process\_image\_sha256** _string_

The SHA256 value of the initiator.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor\_process\_image\_name** _string_

The name of the process that initiated the activity.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor\_process\_image\_path** _string_

Path of the initiating process.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor\_process\_signature\_vendor** _string_

Initiator signer.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor\_process\_signature\_product** _string_

Initiator product.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor\_causality\_id** _string_

Causality identifier (CID).

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor\_process\_image\_command\_line** _string_

Image command line.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.actor\_process\_instance\_id** _string_

Initiator instance ID.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.\_vendor** _string_

The result vendor.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.\_time** _string_

Result time.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.insert\_timestamp** _string_

Result insert timestamp.

**PaloAltoNetworksXQL.ProcessCausalityNetworkActivity.results.\_product** _string_

The result product.

</details>

### runXQLProcessEventQuery

***

Returns process events filtered by SHA256 process image hash using a built-in XQL query.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                                                                                                                                                                                                                                                                                                               | Required |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| process\_sha256       | A comma-separated list of SHA256 process image hashes to filter on.                                                                                                                                                                                                                                                                                                                                       | Required |
| endpoint\_id          | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints.                                                                                                                                                                                                                                                                                                                 | Optional |
| extra\_fields         | A comma-separated list of extra fields to add to the query results.                                                                                                                                                                                                                                                                                                                                       | Optional |
| query\_name           | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context.                                                                                                                                                                                                                                                                     | Optional |
| timeframe             | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days.                                                                                                                                                                                                      | Optional |
| limit                 | The maximum number of results to return. Default is 100.                                                                                                                                                                                                                                                                                                                                                  | Optional |
| interval\_in\_seconds | The polling interval in seconds between each query-status check. Default is 30.                                                                                                                                                                                                                                                                                                                           | Optional |
| timeout\_in\_seconds  | The total polling timeout in seconds. Default is 600.                                                                                                                                                                                                                                                                                                                                                     | Optional |
| tenant\_id            | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

</details>

<details>

<summary>Outputs</summary>

**PaloAltoNetworksXQL.ProcessEvent.execution\_id** _string_

An integer representing the unique ID of the XQL query execution.

**PaloAltoNetworksXQL.ProcessEvent.status** _string_

String representing the status of the Query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.ProcessEvent.error\_details** _string_

Error information in case of a failed query.

**PaloAltoNetworksXQL.ProcessEvent.query\_url** _string_

URL to view the complete query results in the Query Center.

**PaloAltoNetworksXQL.ProcessEvent.number\_of\_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.ProcessEvent.results** _unknown_

The results returned by the query.

**PaloAltoNetworksXQL.ProcessEvent.query\_limit\_modified** _string_

Contains a message if the query's LIMIT clauses were automatically reduced to the maximum supported limit.

**PaloAltoNetworksXQL.ProcessEvent.widget\_name** _string_

The name of the widget to display the query results.

**PaloAltoNetworksXQL.ProcessEvent.widget\_description** _string_

A description of the widget associated with the query results.

**PaloAltoNetworksXQL.ProcessEvent.query\_name** _string_

The name of the query, used for identification purposes.

**PaloAltoNetworksXQL.ProcessEvent.timeframe** _unknown_

The timeframe used for the query execution.

**PaloAltoNetworksXQL.ProcessEvent.view\_def** _unknown_

The view definition data for the query graph.

**PaloAltoNetworksXQL.ProcessEvent.graph\_data** _unknown_

The graph data for the query visualization.

</details>

### runXQLProcessInstanceNetworkActivityQuery

***

Search for network connection created by a given process instance ID.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                                                                                                                                                                                                                                                                                                               | Required |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| process\_instance\_id | A comma-separated list of process instance IDs to search on the XDR dataset.                                                                                                                                                                                                                                                                                                                              | Required |
| endpoint\_id          | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints.                                                                                                                                                                                                                                                                                                                 | Optional |
| extra\_fields         | A comma-separated list of extra fields to add to the query results.                                                                                                                                                                                                                                                                                                                                       | Optional |
| query\_name           | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context.                                                                                                                                                                                                                                                                     | Optional |
| timeframe             | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days.                                                                                                                                                                                                      | Optional |
| limit                 | The maximum number of results to return. Default is 100.                                                                                                                                                                                                                                                                                                                                                  | Optional |
| interval\_in\_seconds | The polling interval in seconds between each query-status check. Default is 30.                                                                                                                                                                                                                                                                                                                           | Optional |
| timeout\_in\_seconds  | The total polling timeout in seconds. Default is 600.                                                                                                                                                                                                                                                                                                                                                     | Optional |
| tenant\_id            | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

</details>

<details>

<summary>Outputs</summary>

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.query\_name** _string_

The given name of the query.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.execution\_id** _string_

A unique ID of the XQL query execution.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.status** _string_

String representing the status of the query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.number\_of\_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.agent\_hostname** _string_

The agent host name.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.agent\_ip\_addresses** _unknown_

The agent IP addresses.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.agent\_id** _string_

Endpoint ID.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action\_local\_ip** _string_

Local IP address.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action\_remote\_ip** _string_

Remote IP address.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action\_remote\_port** _string_

Remote port.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.dst\_action\_external\_hostname** _string_

External hostname.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.dns\_query\_name** _string_

DNS query name.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action\_app\_id\_transitions** _unknown_

List of application IDs action. Actual activities that took place and recorded by the agent.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action\_total\_download** _string_

Total downloads.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action\_total\_upload** _string_

Total uploads.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action\_country** _string_

Action country.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.action\_as\_data** _string_

The action as data.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor\_process\_image\_sha256** _string_

The SHA256 value of the initiator.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor\_process\_image\_name** _string_

The name of the process that initiated the activity.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor\_process\_image\_path** _string_

Path of the initiating process.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor\_process\_signature\_vendor** _string_

Initiator signer.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor\_process\_signature\_product** _string_

Initiator product.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor\_causality\_id** _string_

Causality identifier (CID).

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor\_process\_image\_command\_line** _string_

Image command line.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.actor\_process\_instance\_id** _string_

Initiator instance ID.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.\_vendor** _string_

The result vendor.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.\_time** _string_

Result time.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.insert\_timestamp** _string_

Result insert timestamp.

**PaloAltoNetworksXQL.ProcessInstanceNetworkActivity.results.\_product** _string_

The result product.

</details>

### runXQLQuery

***

Executes an XQL query. Write operations (e.g., queries containing a 'target' clause) are not supported.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                                                                                                          | Required |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| query                 | The XQL query to execute.                                                                                                                                                                            | Required |
| query\_name           | A name for the query, used to identify it in the results. When omitted, the auto-generated execution name is used.                                                                                   | Optional |
| widget\_name          | The name of the widget that will display the query results. Default is XQL Query Results.                                                                                                            | Optional |
| widget\_description   | A description of the widget associated with the query results. Default is Widget displaying XQL query results.                                                                                       | Optional |
| timeframe             | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days. | Optional |
| wait\_for\_results    | If true, polls for and returns the full query results. Otherwise, only starts the query and returns the execution ID. Possible values are: true, false. Default is true.                             | Optional |
| interval\_in\_seconds | Interval in seconds between each poll when waiting for results. The default is 2 seconds. Default is 2.                                                                                              | Optional |
| timeout\_in\_seconds  | Polling timeout in seconds when waiting for results. The default is 180 seconds. Default is 180.                                                                                                     | Optional |
| execution\_id         | The ID of a previous query execution to fetch results from. If provided, the 'query' and 'timeframe' arguments are ignored.                                                                          | Optional |

</details>

<details>

<summary>Outputs</summary>

**GenericXQLQuery.execution\_id** _string_

An integer representing the unique ID of the XQL query execution.

**GenericXQLQuery.status** _string_

String representing the status of the Query; SUCCESS, FAIL, or PENDING.

**GenericXQLQuery.error\_details** _string_

Error information in case of a failed query.

**GenericXQLQuery.query\_url** _string_

URL to view the complete query results in the Query Center.

**GenericXQLQuery.number\_of\_results** _number_

Integer representing the number of results returned.

**GenericXQLQuery.results** _unknown_

The results returned by the query.

**GenericXQLQuery.query\_limit\_modified** _string_

Contains a message if the query's LIMIT clauses were automatically reduced to the maximum supported limit.

**GenericXQLQuery.widget\_name** _string_

The name of the widget to display the query results.

**GenericXQLQuery.widget\_description** _string_

A description of the widget associated with the query results.

**GenericXQLQuery.query\_name** _string_

The name of the query, used for identification purposes.

**GenericXQLQuery.timeframe** _unknown_

The timeframe used for the query execution.

**GenericXQLQuery.view\_def** _unknown_

The view definition data for the query graph.

**GenericXQLQuery.graph\_data** _unknown_

The graph data for the query visualization.

</details>

### runXQLRegistryQuery

***

Query Windows registry by registry key name.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                                                                                                                                                                                                                                                                                                               | Required |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| reg\_key\_name        | A comma-separated list of registry key names to search.                                                                                                                                                                                                                                                                                                                                                   | Required |
| endpoint\_id          | A comma-separated list of endpoint IDs to run the query on. The default is all endpoints.                                                                                                                                                                                                                                                                                                                 | Optional |
| extra\_fields         | A comma-separated list of extra fields to add to the query results.                                                                                                                                                                                                                                                                                                                                       | Optional |
| query\_name           | An optional display label for the query results. When provided, it overrides the server-derived execution name in the output context.                                                                                                                                                                                                                                                                     | Optional |
| timeframe             | Time in relative date or range format (for example: "1 day", "3 weeks ago", "between 2021-01-01 12:34:56 +02:00 and 2021-02-01 12:34:56 +02:00"). The default is the last 7 days. Default is 7 days.                                                                                                                                                                                                      | Optional |
| limit                 | The maximum number of results to return. Default is 100.                                                                                                                                                                                                                                                                                                                                                  | Optional |
| interval\_in\_seconds | The polling interval in seconds between each query-status check. Default is 30.                                                                                                                                                                                                                                                                                                                           | Optional |
| timeout\_in\_seconds  | The total polling timeout in seconds. Default is 600.                                                                                                                                                                                                                                                                                                                                                     | Optional |
| tenant\_id            | A comma-separated list of tenant IDs used for running APIs on local and Managed Security tenants. For a single tenant (local tenant) query, provide a single tenant ID; an empty value (default) runs on the local tenant. For multi-tenant investigations (a Managed Security parent investigating children and/or local), provide multiple tenant IDs, which can include the parent, children, or both. | Optional |

</details>

<details>

<summary>Outputs</summary>

**PaloAltoNetworksXQL.Registry.query\_name** _string_

The given name of the query.

**PaloAltoNetworksXQL.Registry.execution\_id** _string_

A unique ID of the XQL query execution.

**PaloAltoNetworksXQL.Registry.status** _string_

String representing the status of the query; SUCCESS, FAIL, or PENDING.

**PaloAltoNetworksXQL.Registry.number\_of\_results** _number_

Integer representing the number of results returned.

**PaloAltoNetworksXQL.Registry.results.agent\_hostname** _string_

The agent host name.

**PaloAltoNetworksXQL.Registry.results.agent\_id** _string_

Endpoint ID.

**PaloAltoNetworksXQL.Registry.results.agent\_ip\_addresses** _unknown_

The agent IP addresses.

**PaloAltoNetworksXQL.Registry.results.agent\_os\_type** _string_

Host operating system.

**PaloAltoNetworksXQL.Registry.results.agent\_os\_sub\_type** _string_

Agent operating system subtype.

**PaloAltoNetworksXQL.Registry.results.event\_type** _string_

Event type.

**PaloAltoNetworksXQL.Registry.results.event\_sub\_type** _string_

Event subtype.

**PaloAltoNetworksXQL.Registry.results.action\_registry\_key\_name** _string_

Registry key name.

**PaloAltoNetworksXQL.Registry.results.action\_registry\_value\_name** _string_

Registry value name.

**PaloAltoNetworksXQL.Registry.results.action\_registry\_data** _string_

Registry data.

**PaloAltoNetworksXQL.Registry.results.\_vendor** _string_

The result vendor.

**PaloAltoNetworksXQL.Registry.results.\_time** _string_

Result time.

**PaloAltoNetworksXQL.Registry.results.insert\_timestamp** _string_

Result insert timestamp.

**PaloAltoNetworksXQL.Registry.results.\_product** _string_

The result product.

</details>
