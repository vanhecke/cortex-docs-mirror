# Endpoint commands

Path: Cortex Commands Guide > Endpoint commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/endpoint-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
Part: 3 of 4
### getEndpointUpdateVersion

***

Returns the agent update version distribution for the provided endpoint IDs.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_ids | A comma-separated list of endpoint IDs. | Required |

**Outputs**

**Core.EndpointUpdateVersion.TotalCount** _number_

The total number of endpoints.

**Core.EndpointUpdateVersion.PlatformCount** _unknown_

The per-platform endpoint counts.

**Core.EndpointUpdateVersion.Distributions.Platform** _string_

The platform of the endpoints.

**Core.EndpointUpdateVersion.Distributions.Version** _string_

The agent version.

**Core.EndpointUpdateVersion.Distributions.EndpointsWithHigherVersionCount** _number_

The number of endpoints running a higher version.

**Core.EndpointUpdateVersion.Distributions.EndpointsWithSameVersionCount** _number_

The number of endpoints running the same version.

**Core.EndpointUpdateVersion.Distributions.EndpointsWithLowerVersionCount** _number_

The number of endpoints running a lower version.

### getEndpointDeviceControlViolations

***

Gets a list of device control violations filtered by selected fields. Returns up to 100 violations. When no endpoint ID, hostname, type, or other filter is given, the command returns the most recent device control violations for the tenant.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_ids | A comma-separated list of endpoint IDs. | Optional |
| types | A comma-separated list of device types that triggered the violation. Possible values are: bluetooth, cd-rom, disk drive, floppy disk, windows portable devices, print job, sd card. | Optional |
| timestamp_gte | Returns violations whose timestamp is greater than or equal to this value (epoch milliseconds). Supports milliseconds (e.g. 1579039377301), relative time (e.g. "3 days"), or ISO date (e.g. "2019-10-21T23:45:00"). | Optional |
| timestamp_lte | Returns violations whose timestamp is less than or equal to this value (epoch milliseconds). Supports milliseconds (e.g. 1579039377301), relative time (e.g. "3 days"), or ISO date (e.g. "2019-10-21T23:45:00"). | Optional |
| ip_list | A comma-separated list of IP addresses. | Optional |
| vendors | A comma-separated list of vendor names. | Optional |
| vendor_ids | A comma-separated list of vendor IDs. | Optional |
| products | A comma-separated list of product names. | Optional |
| product_ids | A comma-separated list of product IDs. | Optional |
| serials | A comma-separated list of serial numbers. | Optional |
| hostnames | A comma-separated list of hostnames. | Optional |
| violation_id_list | A comma-separated list of violation IDs. | Optional |
| usernames | A comma-separated list of usernames. | Optional |

**Outputs**

**Core.EndpointViolations.violation_id** _number_

The unique ID of the device control violation.

**Core.EndpointViolations.endpoint_id** _string_

The endpoint where the violation occurred.

**Core.EndpointViolations.hostname** _string_

The hostname of the endpoint.

**Core.EndpointViolations.type** _string_

The type of device that triggered the violation.

**Core.EndpointViolations.vendor** _string_

The vendor of the device.

**Core.EndpointViolations.vendor_id** _string_

The USB vendor ID.

**Core.EndpointViolations.product** _string_

The product name of the device.

**Core.EndpointViolations.product_id** _string_

The USB product ID.

**Core.EndpointViolations.serial** _string_

The serial number of the device.

**Core.EndpointViolations.ip** _string_

The IP address of the endpoint at the time of the violation.

**Core.EndpointViolations.os_type** _string_

The operating system family of the endpoint.

**Core.EndpointViolations.username** _string_

The user logged in when the violation occurred.

**Core.EndpointViolations.timestamp** _number_

Time of the violation in epoch milliseconds.

**Core.EndpointViolations.date** _string_

Human-readable date derived from Timestamp.

### addEndpointTag

***

Add a tag to one or more endpoints. If no filters are provided, the tag will be added to all endpoints.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| tag | The tag name to assign to the endpoint(s). | Required |
| endpoint_id_list | A comma-separated list of endpoint IDs by which to filter the results. | Optional |
| dist_name | A comma-separated list of distribution package names or installation package names. Example: dist_name1,dist_name2. | Optional |
| ip_list | A comma-separated list of IP addresses. Example: 8.8.8.8,1.1.1.1. | Optional |
| group_name | A comma-separated list of group name to which the agent belongs. | Optional |
| platform | The endpoint platform. Possible values are: windows, linux, macos, android. | Optional |
| alias_name | A comma-separated list of alias names. | Optional |
| isolate | Specifies whether the endpoint was isolated or unisolated. Possible values are: isolated, unisolated. | Optional |
| hostname | A comma-separated list of hostnames. | Optional |
| first_seen_gte | All the agents that were first seen after the first_seen_gte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date). | Optional |
| first_seen_lte | All the agents that were first seen before the first_seen_lte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date). | Optional |
| last_seen_gte | All the agents that were last seen before the last_seen_gte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date). | Optional |
| last_seen_lte | All the agents that were last seen before the last_seen_lte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date). | Optional |
| status | A comma-separated list of endpoint statuses to filter. Possible values are: connected, lost, disconnected, uninstalled. | Optional |

There are no outputs for this command.

### setEndpointAlias

***

Gets a list of endpoints according to the passed filters, and changes their alias name. If no filters are provided, the alias will be changed for all endpoints. Filtering by multiple fields will be concatenated using the AND condition (OR is not supported).

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| status | A comma-separated list of endpoint statuses to use as a filter. Possible values are: connected, lost, disconnected, uninstalled. | Optional |
| endpoint_id_list | A comma-separated list of endpoint IDs to use as a filter. | Optional |
| dist_name | A comma-separated list of distribution package names or installation package names to use as a filter. Example: dist_name1,dist_name2. | Optional |
| ip_list | A comma-separated list of IP addresses to use as a filter. Example: 8.8.8.8,1.1.1.1. | Optional |
| group_name | A comma-separated list of group names to which the agent belongs to use as a filter. | Optional |
| platform | The endpoint platform to use as a filter. Possible values are: windows, linux, macos, android. | Optional |
| alias_name | A comma-separated list of alias names to use as a filter. Examples: alias_name1,alias_name2. | Optional |
| isolate | Specifies whether the endpoint was isolated or unisolated to use as a filter. Possible values are: isolated, unisolated. | Optional |
| hostname | A comma-separated list of hostnames to use as a filter. | Optional |
| first_seen_gte | All the agents that were first seen after {first_seen_gte} to use as a filter. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date). | Optional |
| first_seen_lte | All the agents that were first seen before {first_seen_lte} to use as a filter. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date). | Optional |
| last_seen_gte | All the agents that were last seen after {last_seen_gte} to use as a filter. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date). | Optional |
| last_seen_lte | All the agents that were last seen before {last_seen_lte} to use as a filter. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date). | Optional |
| username | A comma-separated list of usernames to use as a filter. | Optional |
| new_alias_name | The alias name to change to. Note: If you send an empty field, (e.g., new_alias_name="") the current alias name is deleted. | Required |
| scan_status | A comma-separated list of scan statuses of the endpoint to use as a filter. Possible values are: none, pending, in_progress, canceled, aborted, timeout, pending_cancellation, success, error. | Optional |

There are no outputs for this command.

### setEndpointVersion

***

Updates the agent version on the specified endpoints, optionally within a scheduled day and time window.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_ids | A comma-separated list of endpoint IDs. | Required |
| platform | The platform of the endpoints. Possible values are: windows, linux, macos. | Required |
| version | The target version for updating the endpoints. | Required |
| start_time | The start time for the update, in 24-hour format (HH:MM). Must be provided together with end_time. Ensure that there are at least two hours between the start time and the end time. | Optional |
| end_time | The end time for the update, in 24-hour format (HH:MM). Must be provided together with start_time. | Optional |
| days | A comma-separated list of days of the week the update may run. Possible values are: Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday. | Optional |

**Outputs**

**Core.EndpointUpdate.EndpointIDs** _string_

The endpoint IDs targeted by the update.

**Core.EndpointUpdate.ActionID** _string_

The resulting group action ID ('0' indicates failure).

### blockIPs

***

Blocks one or more malicious or suspicious IPv4 or IPv6 addresses on the specified endpoints.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_ids | A comma-separated list of endpoint IDs that support the block-IP operation. Endpoint IDs can be obtained using the getEndpoints command. | Required |
| ip_addresses | A comma-separated list of IPv4 or IPv6 addresses to block. | Required |
| duration | Number of minutes to block the addresses (1 – 518,399). Defaults to 300. | Optional |
| interval_in_seconds | Seconds to wait between polling cycles. Default is 10. | Optional |
| timeout_in_seconds | Maximum polling duration in seconds. Default is 60. | Optional |

**Outputs**

**Core.ip_block_results.ip_address** _string_

The IPv4 or IPv6 address that was processed.

**Core.ip_block_results.endpoint_id** _string_

The endpoint on which the block-IP action was attempted.

**Core.ip_block_results.reason** _string_

'Success' on success, or ': ' describing the failure.

### removeEndpointTag

***

Remove a tag from one or more endpoints. If no filters are provided, the tag will be removed from all endpoints.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| tag | The tag name to remove from the endpoint(s). | Required |
| endpoint_id_list | A comma-separated list of endpoint IDs to filter by them. | Optional |
| dist_name | A comma-separated list of distribution package names or installation package names. Example: dist_name1,dist_name2. | Optional |
| ip_list | A comma-separated list of IP addresses. Example: 8.8.8.8,1.1.1.1. | Optional |
| group_name | A comma-separated list of group names to which the agent belongs. Example: group_name1,group_name2. | Optional |
| platform | The endpoint platform. Possible values are: windows, linux, macos, android. | Optional |
| alias_name | A comma-separated list of alias names. Examples: alias_name1,alias_name2. | Optional |
| isolate | Specifies whether the endpoint was isolated or unisolated. Possible values are: isolated, unisolated. | Optional |
| hostname | A comma-separated list of hostnames. Example: hostname1,hostname2. | Optional |
| first_seen_gte | All the agents that were first seen after {first_seen_gte}. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date). | Optional |
| first_seen_lte | All the agents that were first seen before {first_seen_lte}. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date). | Optional |
| last_seen_gte | All the agents that were last seen before {last_seen_gte}. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date). | Optional |
| last_seen_lte | All the agents that were last seen before {last_seen_lte}. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date). | Optional |
| status | A comma-separated list of endpoint statuses to filter. Possible values are: connected, lost, disconnected, uninstalled. | Optional |

There are no outputs for this command.

### retrieveFiles

***

Retrieves files from the selected endpoints and uploads them for forensic analysis. Up to 20 files from no more than 10 endpoints can be retrieved per call.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_ids | A comma-separated list of endpoint IDs to retrieve files from. Endpoint IDs can be obtained using the getEndpoints command. | Required |
| windows_file_paths | A comma-separated list of file paths on Windows endpoints. | Optional |
| linux_file_paths | A comma-separated list of file paths on Linux endpoints. | Optional |
| mac_file_paths | A comma-separated list of file paths on macOS endpoints. | Optional |
| generic_file_path | A comma-separated list of file paths used in parallel with endpoint_ids (the n-th file path is retrieved from the n-th endpoint). Use instead of the per-OS path arguments. | Optional |
| alert_id | Links the response action to the case that triggered it. | Optional |
| interval_in_seconds | Seconds to wait between polling cycles. Default is 10. | Optional |
| timeout_in_seconds | Maximum polling duration in seconds. Default is 600. | Optional |

**Outputs**

**File.Size** _number_

The size of the file.

**File.SHA1** _string_

The SHA1 hash of the file.

**File.SHA256** _string_

The SHA256 hash of the file.

**File.Name** _string_

The name of the file.

**File.SSDeep** _string_

The SSDeep hash of the file.

**File.EntryID** _string_

The entry ID of the file.

**File.Info** _string_

File information.

**File.Type** _string_

The file type.

**File.MD5** _string_

The MD5 hash of the file.

**File.Extension** _string_

The file extension.

### terminateCausality

***

Terminates a process tree on an agent by its causality ID.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| agent_id | The agent (endpoint) ID on which to terminate the causality. Agent IDs can be obtained using the getEndpoints command. | Required |
| causality_id | A comma-separated list of causality IDs to terminate. | Required |
| process_name | The name of the process being terminated. Used in the human-readable output. | Optional |
| alert_id | Links the response action to the case that triggered it. | Optional |
| interval_in_seconds | Seconds to wait between polling cycles. Default is 10. | Optional |
| timeout_in_seconds | Maximum polling duration in seconds. Default is 600. | Optional |

**Outputs**

**Core.TerminateCausality(val.action_id &amp;&amp; val.action_id == obj.action_id).action_id** _number_

The group action ID returned for the terminate request.

**Core.GetActionStatus.action_id** _number_

The specified action ID.

**Core.GetActionStatus.endpoint_id** _string_

Endpoint ID.

**Core.GetActionStatus.status** _string_

The status of the specific endpoint ID.

**Core.GetActionStatus.error_description** _string_

Description of the error if the action failed.

**Core.GetActionStatus.ErrorReasons.bucket** _string_

The bucket in which the error occurred.

**Core.GetActionStatus.ErrorReasons.file_name** _string_

The name of the file that caused the error.

**Core.GetActionStatus.ErrorReasons.file_path** _string_

The path of the file that caused the error.

**Core.GetActionStatus.ErrorReasons.file_size** _number_

The size of the file that caused the error.

**Core.GetActionStatus.ErrorReasons.missing_files** _unknown_

The missing files that caused the error.

**Core.GetActionStatus.ErrorReasons.errorData** _string_

The error reason data.

**Core.GetActionStatus.ErrorReasons.terminated_by** _string_

The instance ID which terminated the action and caused the error.

**Core.GetActionStatus.ErrorReasons.errorDescription** _string_

The error reason description.

**Core.GetActionStatus.ErrorReasons.terminate_result.path** _string_

The path of the file the terminate action targeted.

**Core.GetActionStatus.ErrorReasons.terminate_result.status** _number_

The terminate result status code for the file.

