# Endpoint commands

Path: Cortex Commands Guide > Endpoint commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/endpoint-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
Part: 2 of 4
### endpoint

***

Returns information about an endpoint.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| id | The endpoint ID. | Optional |
| ip | The endpoint IP address. | Optional |
| hostname | The endpoint hostname. | Optional |

**Outputs**

**Endpoint.Hostname** _string_

The hostname of the endpoint.

**Endpoint.OS** _string_

The endpoint's operation system.

**Endpoint.IPAddress** _string_

The IP address of the endpoint.

**Endpoint.ID** _string_

The endpoint's ID.

**Endpoint.Status** _string_

The endpoint's status.

**Endpoint.IsIsolated** _string_

The endpoint's isolation status.

**Endpoint.MACAddress** _string_

The endpoint's MAC address.

**Endpoint.Vendor** _string_

The integration name of the endpoint vendor.

**Endpoint.Domain** _string_

The domain of the endpoint.

### getEndpoints

***

Gets a list of endpoints, according to the passed filters. If there are no filters, all endpoints are returned. Filtering by multiple fields will be concatenated using AND condition. Maximum result set size is 100. Offset is the zero-based number of endpoint from the start of the result set (start by counting from 0).

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

**endpoint_id_list**
- Description: A comma-separated list of endpoint IDs.
- Required: Optional

**dist_name**
- Description: A comma-separated list of distribution package names or installation package names.
- Required: Optional

**ip_list**
- Description: A comma-separated list of private IP addresses. Example: 10.1.1.1,192.168.1.1.
- Required: Optional

**public_ip_list**
- Description: A comma-separated list of public IP addresses that correlate to the last IPv4 address from which the Cortex XDR agent connected (know as 'Last Origin IP'). Example: 8.8.8.8,1.1.1.1.
- Required: Optional

**group_name**
- Description: A comma-separated list of group names to which the agent belongs.
- Required: Optional

**platform**
- Description: The endpoint platform. Valid values are: "windows", "linux", "macos", or "android". Possible values are: windows, linux, macos, android.
- Required: Optional

**alias_name**
- Description: A comma-separated list of alias names.
- Required: Optional

**isolate**
- Description: Specifies whether the endpoint was isolated or unisolated. Possible values are: isolated, unisolated.
- Required: Optional

**hostname**
- Description: A comma-separated list of endpoint hostnames.
- Required: Optional

**first_seen_gte**
- Description: All the agents that were first seen after the first_seen_gte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).
- Required: Optional

**first_seen_lte**
- Description: All the agents that were first seen before the first_seen_lte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).
- Required: Optional

**last_seen_gte**
- Description: All the agents that were last seen before the last_seen_gte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).
- Required: Optional

**last_seen_lte**
- Description: All the agents that were last seen before the last_seen_lte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).
- Required: Optional

**page**
- Description: Page number for pagination. The default is 0 (the first page). Default is 0.
- Required: Optional

**limit**
- Description: Maximum number of endpoints to return per page. The default is 30. Default is 30.
- Required: Optional

**sort_by**
- Description: Specifies the field by which to sort endpoints. Possible values are: first_seen, last_seen, endpoint_id.
- Required: Optional

**sort_order**
- Description: The order by which to sort results. Can be "asc" (ascending) or "desc" (descending). Default set to asc. Possible values are: asc, desc. Default is asc.
- Required: Optional

**status**
- Description: A comma-separated list of endpoints statuses to filter. Possible values are: connected, lost, disconnected, uninstalled.
- Required: Optional

**username**
- Description: A comma-separated list of usernames to query for.
- Required: Optional

**endpoint_type**
- Description: A comma-separated list of endpoint types. Possible values are: mobile, server, workstation, containerized, serverless.
- Required: Optional

**operating_system**
- Description: A comma-separated list of operating system names (e.g., Windows 10, Ubuntu 24.04).
- Required: Optional

**agent_version**
- Description: A comma-separated list of agent versions. For example, 8.9.0.14028.
- Required: Optional

**agent_eol**
- Description: Indicates whether the endpoint is running an End-of-Life (EOL) agent version. Possible values are: true, false.
- Required: Optional

**os_version**
- Description: A comma-separated list of OS versions. For example, 10.0.22621.
- Required: Optional

**domain**
- Description: A comma-separated list of domains.
- Required: Optional

**assigned_prevention_policy**
- Description: A comma-separated list of assigned prevention policies. Possible values are: pcastro, Caas Default, kris, democloud, Linux Default, Android Default, Serverless Function Default, macOS Default, iOS Default, Windows Default, bcpolicy.
- Required: Optional

**tags**
- Description: A comma-separated list of endpoint tags.
- Required: Optional

**operational_status**
- Description: A comma-separated list of endpoint operational protection statuses. Possible values are: protected, partially protected, unprotected.
- Required: Optional

**cloud_provider**
- Description: A comma-separated list of cloud providers. Possible values are: aws, azure, gcp, alibaba, oracle, on_prem.
- Required: Optional

**cloud_region**
- Description: A comma-separated list of cloud regions.
- Required: Optional

**all_results**
- Description: Whether to return all endpoints. If true, will override the 'limit' and 'page' arguments. Possible values are: false, true. Default is false.
- Required: Optional

**Outputs**

**Core.Endpoint.endpoint_id** _string_

The endpoint ID.

**Core.Endpoint.endpoint_name** _string_

The endpoint name.

**Core.Endpoint.host_name** _string_

The hostname of the endpoint.

**Core.Endpoint.endpoint_type** _string_

The endpoint type.

**Core.Endpoint.endpoint_status** _string_

The status of the endpoint.

**Core.Endpoint.os_type** _string_

The endpoint OS type.

**Core.Endpoint.os_version** _string_

The version of the operating system.

**Core.Endpoint.ip** _string_

A list of IP addresses.

**Core.Endpoint.ipv6** _string_

A list of IPv6 addresses associated with the endpoint.

**Core.Endpoint.public_ip** _string_

The public IP address of the endpoint.

**Core.Endpoint.users** _string_

A list of users.

**Core.Endpoint.domain** _string_

The endpoint domain.

**Core.Endpoint.alias** _string_

The endpoint's aliases.

**Core.Endpoint.first_seen** _number_

First seen date/time in Epoch (milliseconds).

**Core.Endpoint.last_seen** _number_

Last seen date/time in Epoch (milliseconds).

**Core.Endpoint.content_version** _string_

Content version.

**Core.Endpoint.installation_package** _string_

Installation package.

**Core.Endpoint.active_directory** _string_

Active directory.

**Core.Endpoint.install_date** _number_

Install date in Epoch (milliseconds).

**Core.Endpoint.endpoint_version** _string_

Endpoint version.

**Core.Endpoint.is_isolated** _string_

Whether the endpoint is isolated.

**Core.Endpoint.isolated_date** _number_

The timestamp when the endpoint was isolated.

**Core.Endpoint.group_name** _string_

The name of the group to which the endpoint belongs.

**Core.Endpoint.operational_status** _string_

The operational status of the endpoint agent.

**Core.Endpoint.operational_status_description** _string_

A description of the operational status.

**Core.Endpoint.operational_status_details** _unknown_

Detailed information about the operational status.

**Core.Endpoint.scan_status** _string_

The status of the last scan.

**Core.Endpoint.content_release_timestamp** _number_

The timestamp of the content release.

**Core.Endpoint.last_content_update_time** _number_

The timestamp of the last content update.

**Core.Endpoint.operating_system** _string_

The full operating system name.

**Core.Endpoint.mac_address** _string_

A list of MAC addresses for the endpoint.

**Core.Endpoint.assigned_prevention_policy** _string_

The prevention policy assigned to the endpoint.

**Core.Endpoint.assigned_extensions_policy** _string_

The extensions policy assigned to the endpoint.

**Core.Endpoint.token_hash** _string_

The token hash for the endpoint.

**Core.Endpoint.tags.server_tags** _string_

Tags associated with the endpoint.

**Core.Endpoint.tags.endpoint_tags** _string_

Tags associated with the endpoint.

**Core.Endpoint.cloud_provider** _string_

The cloud provider (if applicable).

**Core.Endpoint.cloud_region** _string_

The cloud region (if applicable).

**Core.Endpoint.cloud_provider_account_id** _string_

The cloud provider account ID (if applicable).

**Core.Endpoint.cloud_instance_id** _string_

The cloud instance ID (if applicable).

**Core.Endpoint.cloud_id** _string_

The cloud ID (if applicable).

**Core.Endpoint.content_status** _string_

The status of the content on the endpoint.

**Endpoint.Hostname** _string_

The hostname of the endpoint.

**Endpoint.OS** _string_

The endpoint's operation system.

**Endpoint.IPAddress** _string_

The IP address of the endpoint.

**Endpoint.ID** _string_

The endpoint's ID.

**Endpoint.Status** _string_

The endpoint's status.

**Endpoint.IsIsolated** _string_

The endpoint's isolation status.

**Endpoint.MACAddress** _string_

The endpoint's MAC address.

**Endpoint.Vendor** _string_

The integration name of the endpoint vendor.

**Endpoint.Domain** _string_

The domain of the endpoint.

**Account.Username** _string_

The username in the relevant system.

**Account.Domain** _string_

The domain of the account.

### deleteEndpoints

***

Deletes selected endpoints in the Cortex app. You can delete up to 1000 endpoints. This removes the endpoint record only. It does not uninstall the agent from the device.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_ids | Comma-separated list of endpoint IDs. You can retrieve the endpoint IDs from the core-get-endpoints command. | Required |

There are no outputs for this command.

### isolateEndpoint

***

Isolates the specified endpoint, blocking all network traffic except its connection to the management console. Use unisolateEndpoint to reverse this action once the threat has been contained.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_id | The endpoint ID to isolate. Retrieve it from the getEndpoints command. | Required |
| case_id | Links the response action to the case that triggered it. | Optional |
| suppress_disconnected_endpoint_error | Suppress an error when trying to isolate a disconnected endpoint. When set to false, an error is returned. Possible values are: true, false. Default is false. | Optional |
| interval_in_seconds | Interval in seconds between each poll. | Optional |
| timeout_in_seconds | Polling timeout in seconds. | Optional |

**Outputs**

**Core.Isolation.endpoint_id** _string_

The endpoint ID.

### unisolateEndpoint

***

Reverses the isolation of an endpoint, restoring its normal network connectivity.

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
| endpoint_id | The endpoint ID to reverse the isolation. Retrieve it from the getEndpoints command. | Required |
| case_id | Links the response action to the case that triggered it. | Optional |
| suppress_disconnected_endpoint_error | Suppress an error when trying to unisolate a disconnected endpoint. When set to false, an error is returned. Possible values are: true, false. Default is false. | Optional |
| interval_in_seconds | Interval in seconds between each poll. | Optional |
| timeout_in_seconds | Polling timeout in seconds. | Optional |

**Outputs**

**Core.UnIsolation.endpoint_id** _string_

The endpoint ID.

### endpointScan

***

Runs a scan on selected endpoints. To scan all endpoints, use the argument all=true. Scanning all endpoints may affect performance and cause latency.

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
| case_id | Links the response action to the case that triggered it. | Optional |
| endpoint_ids | A comma-separated list of endpoint IDs. | Optional |
| dist_name | A comma-separated list of distribution names. | Optional |
| gte_first_seen | Epoch timestamp in milliseconds. | Optional |
| gte_last_seen | Epoch timestamp in milliseconds. | Optional |
| lte_first_seen | Epoch timestamp in milliseconds. | Optional |
| lte_last_seen | Epoch timestamp in milliseconds. | Optional |
| ip_list | A comma-separated list of IP addresses. | Optional |
| group_name | A comma-separated list of endpoint group names. | Optional |
| platform | Type of operating system. Possible values are: windows, linux, macos, android. | Optional |
| alias | A comma-separated list of endpoint alias names. | Optional |
| isolate | Filters endpoints by their isolation status. Possible values are: isolated, unisolated. | Optional |
| hostname | A comma-separated list of hosts. | Optional |
| filter_object | A JSON string of a list of filter objects. Overrides individual filter arguments when provided. Each object must have field, operator, and value keys. Example: \[{"field":"endpoint_id_list","operator":"in","value":\["ep1","ep2"]}] | Optional |
| all | Whether to scan all of the endpoints or not. Default is false. Note that scanning all of the endpoints may cause performance issues and latency. Possible values are: true, false. Default is false. | Optional |
| interval_in_seconds | Interval in seconds between each poll. | Optional |
| timeout_in_seconds | Polling timeout in seconds. | Optional |

**Outputs**

**Core.endpointScan.actionId** _number_

The action ID of the abort scan request.

**Core.endpointScan.aborted** _boolean_

Was the scan canceled.

### abortEndpointScan

***

Cancels the scan on the selected endpoints. A scan can only be canceled if the selected endpoints are Pending or In Progress. To scan all endpoints, run the command with the argument all=true. Scanning all endpoints may impact performance and cause latency.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| incident_id | Links the response action to the incident that triggered it. | Optional |
| endpoint_id_list | A comma-separated list of endpoint IDs. | Optional |
| dist_name | A comma-separated list of distribution names. | Optional |
| gte_first_seen | Epoch timestamp in milliseconds. | Optional |
| gte_last_seen | Epoch timestamp in milliseconds. | Optional |
| lte_first_seen | Epoch timestamp in milliseconds. | Optional |
| lte_last_seen | Epoch timestamp in milliseconds. | Optional |
| ip_list | A comma-separated list of IP addresses. | Optional |
| group_name | A comma-separated list of endpoint group names. | Optional |
| platform | Type of operating system. Possible values are: windows, linux, macos, android. | Optional |
| alias | A comma-separated list of endpoint alias names. | Optional |
| isolate | Choose whether an endpoint has been isolated. Select "isolated" or "unisolated". Possible values are: isolated, unisolated. | Optional |
| hostname | A comma-separated list of hosts. | Optional |
| all | Whether to scan all of the endpoints or not. Default is false. Note that scanning all of the endpoints may cause performance issues and latency. Possible values are: true, false. Default is false. | Optional |

**Outputs**

**Core.endpointScan.actionId** _number_

The action ID of the abort scan request.

**Core.endpointScan.aborted** _boolean_

Was the scan canceled.

### getEndpointPolicy

***

Retrieves the name of the security policy currently assigned to a specific endpoint.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_id | The endpoint ID. | Required |

**Outputs**

**Core.Policy.endpoint_id** _string_

The endpoint ID.

**Core.Policy.policy_name** _string_

The policy name assigned to the endpoint.

### getEndpointPolicyConfig

***

Returns the full policy configuration applied to a specific endpoint, including calculated and applied profile details.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_id | The ID of the endpoint for which to retrieve the policy configuration. | Required |

**Outputs**

**Core.EndpointPolicy.endpoint_id** _string_

The ID of the endpoint.

**Core.EndpointPolicy.calculated** _unknown_

The calculated (effective) policy profiles for the endpoint.

**Core.EndpointPolicy.applied** _unknown_

The applied policy modules for the endpoint.

