---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Endpoint commands

* [endpoint](#endpoint)
* [getEndpoints](#getendpoints)
* [deleteEndpoints](#deleteendpoints)
* [isolateEndpoint](#isolateendpoint)
* [unisolateEndpoint](#unisolateendpoint)
* [endpointScan](#endpointscan)
* [abortEndpointScan](#abortendpointscan)
* [getEndpointPolicy](#getendpointpolicy)
* [getEndpointPolicyConfig](#getendpointpolicyconfig)
* [getEndpointUpdateVersion](#getendpointupdateversion)
* [getEndpointDeviceControlViolations](#getendpointdevicecontrolviolations)
* [addEndpointTag](#addendpointtag)
* [setEndpointAlias](#setendpointalias)
* [setEndpointVersion](#setendpointversion)
* [blockIPs](#blockips)
* [removeEndpointTag](#removeendpointtag)
* [retrieveFiles](#retrievefiles)
* [terminateCausality](#terminatecausality)
* [terminateProcess](#terminateprocess)
* [getYaraRules](#getyararules)
* [deleteYaraRules](#deleteyararules)
* [addYaraRules](#addyararules)
* [startYaraScan](#startyarascan)
* [abortYaraScan](#abortyarascan)

### endpoint

***

Returns information about an endpoint.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name | Description              | Required |
| ------------- | ------------------------ | -------- |
| id            | The endpoint ID.         | Optional |
| ip            | The endpoint IP address. | Optional |
| hostname      | The endpoint hostname.   | Optional |

</details>

<details>

<summary>Outputs</summary>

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

</details>

### getEndpoints

***

Gets a list of endpoints, according to the passed filters. If there are no filters, all endpoints are returned. Filtering by multiple fields will be concatenated using AND condition. Maximum result set size is 100. Offset is the zero-based number of endpoint from the start of the result set (start by counting from 0).

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

<table><thead><tr><th width="228">Argument Name</th><th>Description</th><th>Required</th></tr></thead><tbody><tr><td>endpoint_id_list</td><td>A comma-separated list of endpoint IDs.</td><td>Optional</td></tr><tr><td>dist_name</td><td>A comma-separated list of distribution package names or installation package names.</td><td>Optional</td></tr><tr><td>ip_list</td><td>A comma-separated list of private IP addresses. Example: 10.1.1.1,192.168.1.1.</td><td>Optional</td></tr><tr><td>public_ip_list</td><td>A comma-separated list of public IP addresses that correlate to the last IPv4 address from which the Cortex XDR agent connected (know as 'Last Origin IP'). Example: 8.8.8.8,1.1.1.1.</td><td>Optional</td></tr><tr><td>group_name</td><td>A comma-separated list of group names to which the agent belongs.</td><td>Optional</td></tr><tr><td>platform</td><td>The endpoint platform. Valid values are: "windows", "linux", "macos", or "android". Possible values are: windows, linux, macos, android.</td><td>Optional</td></tr><tr><td>alias_name</td><td>A comma-separated list of alias names.</td><td>Optional</td></tr><tr><td>isolate</td><td>Specifies whether the endpoint was isolated or unisolated. Possible values are: isolated, unisolated.</td><td>Optional</td></tr><tr><td>hostname</td><td>A comma-separated list of endpoint hostnames.</td><td>Optional</td></tr><tr><td>first_seen_gte</td><td>All the agents that were first seen after the first_seen_gte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).</td><td>Optional</td></tr><tr><td>first_seen_lte</td><td>All the agents that were first seen before the first_seen_lte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).</td><td>Optional</td></tr><tr><td>last_seen_gte</td><td>All the agents that were last seen before the last_seen_gte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).</td><td>Optional</td></tr><tr><td>last_seen_lte</td><td>All the agents that were last seen before the last_seen_lte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).</td><td>Optional</td></tr><tr><td>page</td><td>Page number for pagination. The default is 0 (the first page). Default is 0.</td><td>Optional</td></tr><tr><td>limit</td><td>Maximum number of endpoints to return per page. The default is 30. Default is 30.</td><td>Optional</td></tr><tr><td>sort_by</td><td>Specifies the field by which to sort endpoints. Possible values are: first_seen, last_seen, endpoint_id.</td><td>Optional</td></tr><tr><td>sort_order</td><td>The order by which to sort results. Can be "asc" (ascending) or "desc" (descending). Default set to asc. Possible values are: asc, desc. Default is asc.</td><td>Optional</td></tr><tr><td>status</td><td>A comma-separated list of endpoints statuses to filter. Possible values are: connected, lost, disconnected, uninstalled.</td><td>Optional</td></tr><tr><td>username</td><td>A comma-separated list of usernames to query for.</td><td>Optional</td></tr><tr><td>endpoint_type</td><td>A comma-separated list of endpoint types. Possible values are: mobile, server, workstation, containerized, serverless.</td><td>Optional</td></tr><tr><td>operating_system</td><td>A comma-separated list of operating system names (e.g., Windows 10, Ubuntu 24.04). | Optional | | agent_version | A comma-separated list of agent versions. For example, 8.9.0.14028.</td><td>Optional</td></tr><tr><td>agent_version</td><td>A comma-separated list of agent versions. For example, 8.9.0.14028.</td><td>Optional</td></tr><tr><td>agent_eol</td><td>Indicates whether the endpoint is running an End-of-Life (EOL) agent version. Possible values are: true, false.</td><td>Optional</td></tr><tr><td>os_version</td><td>A comma-separated list of OS versions. For example, 10.0.22621.</td><td>Optional</td></tr><tr><td>domain</td><td>A comma-separated list of domains.</td><td>Optional</td></tr><tr><td>assigned_prevention_policy</td><td>A comma-separated list of assigned prevention policies. Possible values are: pcastro, Caas Default, kris, democloud, Linux Default, Android Default, Serverless Function Default, macOS Default, iOS Default, Windows Default, bcpolicy.</td><td>Optional</td></tr><tr><td>tags</td><td>A comma-separated list of endpoint tags.</td><td>Optional</td></tr><tr><td>operational_status</td><td>A comma-separated list of endpoint operational protection statuses. Possible values are: protected, partially protected, unprotected.</td><td>Optional</td></tr><tr><td>cloud_provider</td><td>A comma-separated list of cloud providers. Possible values are: aws, azure, gcp, alibaba, oracle, on_prem.</td><td>Optional</td></tr><tr><td>cloud_region</td><td>A comma-separated list of cloud regions.</td><td>Optional</td></tr><tr><td>all_results</td><td>Whether to return all endpoints. If true, will override the 'limit' and 'page' arguments. Possible values are: false, true. Default is false.</td><td>Optional</td></tr></tbody></table>

</details>

<details>

<summary>Outputs</summary>

**Core.Endpoint.endpoint\_id** _string_

The endpoint ID.

**Core.Endpoint.endpoint\_name** _string_

The endpoint name.

**Core.Endpoint.host\_name** _string_

The hostname of the endpoint.

**Core.Endpoint.endpoint\_type** _string_

The endpoint type.

**Core.Endpoint.endpoint\_status** _string_

The status of the endpoint.

**Core.Endpoint.os\_type** _string_

The endpoint OS type.

**Core.Endpoint.os\_version** _string_

The version of the operating system.

**Core.Endpoint.ip** _string_

A list of IP addresses.

**Core.Endpoint.ipv6** _string_

A list of IPv6 addresses associated with the endpoint.

**Core.Endpoint.public\_ip** _string_

The public IP address of the endpoint.

**Core.Endpoint.users** _string_

A list of users.

**Core.Endpoint.domain** _string_

The endpoint domain.

**Core.Endpoint.alias** _string_

The endpoint's aliases.

**Core.Endpoint.first\_seen** _number_

First seen date/time in Epoch (milliseconds).

**Core.Endpoint.last\_seen** _number_

Last seen date/time in Epoch (milliseconds).

**Core.Endpoint.content\_version** _string_

Content version.

**Core.Endpoint.installation\_package** _string_

Installation package.

**Core.Endpoint.active\_directory** _string_

Active directory.

**Core.Endpoint.install\_date** _number_

Install date in Epoch (milliseconds).

**Core.Endpoint.endpoint\_version** _string_

Endpoint version.

**Core.Endpoint.is\_isolated** _string_

Whether the endpoint is isolated.

**Core.Endpoint.isolated\_date** _number_

The timestamp when the endpoint was isolated.

**Core.Endpoint.group\_name** _string_

The name of the group to which the endpoint belongs.

**Core.Endpoint.operational\_status** _string_

The operational status of the endpoint agent.

**Core.Endpoint.operational\_status\_description** _string_

A description of the operational status.

**Core.Endpoint.operational\_status\_details** _unknown_

Detailed information about the operational status.

**Core.Endpoint.scan\_status** _string_

The status of the last scan.

**Core.Endpoint.content\_release\_timestamp** _number_

The timestamp of the content release.

**Core.Endpoint.last\_content\_update\_time** _number_

The timestamp of the last content update.

**Core.Endpoint.operating\_system** _string_

The full operating system name.

**Core.Endpoint.mac\_address** _string_

A list of MAC addresses for the endpoint.

**Core.Endpoint.assigned\_prevention\_policy** _string_

The prevention policy assigned to the endpoint.

**Core.Endpoint.assigned\_extensions\_policy** _string_

The extensions policy assigned to the endpoint.

**Core.Endpoint.token\_hash** _string_

The token hash for the endpoint.

**Core.Endpoint.tags.server\_tags** _string_

Tags associated with the endpoint.

**Core.Endpoint.tags.endpoint\_tags** _string_

Tags associated with the endpoint.

**Core.Endpoint.cloud\_provider** _string_

The cloud provider (if applicable).

**Core.Endpoint.cloud\_region** _string_

The cloud region (if applicable).

**Core.Endpoint.cloud\_provider\_account\_id** _string_

The cloud provider account ID (if applicable).

**Core.Endpoint.cloud\_instance\_id** _string_

The cloud instance ID (if applicable).

**Core.Endpoint.cloud\_id** _string_

The cloud ID (if applicable).

**Core.Endpoint.content\_status** _string_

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

</details>

### deleteEndpoints

***

Deletes selected endpoints in the Cortex app. You can delete up to 1000 endpoints. This removes the endpoint record only. It does not uninstall the agent from the device.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                                                                  | Required |
| ------------- | ------------------------------------------------------------------------------------------------------------ | -------- |
| endpoint\_ids | Comma-separated list of endpoint IDs. You can retrieve the endpoint IDs from the core-get-endpoints command. | Required |

</details>

There are no outputs for this command.

### isolateEndpoint

***

Isolates the specified endpoint, blocking all network traffic except its connection to the management console. Use unisolateEndpoint to reverse this action once the threat has been contained.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name                           | Description                                                                                                                                                    | Required |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| endpoint\_id                            | The endpoint ID to isolate. Retrieve it from the getEndpoints command.                                                                                         | Required |
| case\_id                                | Links the response action to the case that triggered it.                                                                                                       | Optional |
| suppress\_disconnected\_endpoint\_error | Suppress an error when trying to isolate a disconnected endpoint. When set to false, an error is returned. Possible values are: true, false. Default is false. | Optional |
| interval\_in\_seconds                   | Interval in seconds between each poll.                                                                                                                         | Optional |
| timeout\_in\_seconds                    | Polling timeout in seconds.                                                                                                                                    | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.Isolation.endpoint\_id** _string_

The endpoint ID.

</details>

### unisolateEndpoint

***

Reverses the isolation of an endpoint, restoring its normal network connectivity.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name                           | Description                                                                                                                                                      | Required |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| endpoint\_id                            | The endpoint ID to reverse the isolation. Retrieve it from the getEndpoints command.                                                                             | Required |
| case\_id                                | Links the response action to the case that triggered it.                                                                                                         | Optional |
| suppress\_disconnected\_endpoint\_error | Suppress an error when trying to unisolate a disconnected endpoint. When set to false, an error is returned. Possible values are: true, false. Default is false. | Optional |
| interval\_in\_seconds                   | Interval in seconds between each poll.                                                                                                                           | Optional |
| timeout\_in\_seconds                    | Polling timeout in seconds.                                                                                                                                      | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.UnIsolation.endpoint\_id** _string_

The endpoint ID.

</details>

### endpointScan

***

Runs a scan on selected endpoints. To scan all endpoints, use the argument all=true. Scanning all endpoints may affect performance and cause latency.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                                                                                                                                              | Required |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| case\_id              | Links the response action to the case that triggered it.                                                                                                                                                                                 | Optional |
| endpoint\_ids         | A comma-separated list of endpoint IDs.                                                                                                                                                                                                  | Optional |
| dist\_name            | A comma-separated list of distribution names.                                                                                                                                                                                            | Optional |
| gte\_first\_seen      | Epoch timestamp in milliseconds.                                                                                                                                                                                                         | Optional |
| gte\_last\_seen       | Epoch timestamp in milliseconds.                                                                                                                                                                                                         | Optional |
| lte\_first\_seen      | Epoch timestamp in milliseconds.                                                                                                                                                                                                         | Optional |
| lte\_last\_seen       | Epoch timestamp in milliseconds.                                                                                                                                                                                                         | Optional |
| ip\_list              | A comma-separated list of IP addresses.                                                                                                                                                                                                  | Optional |
| group\_name           | A comma-separated list of endpoint group names.                                                                                                                                                                                          | Optional |
| platform              | Type of operating system. Possible values are: windows, linux, macos, android.                                                                                                                                                           | Optional |
| alias                 | A comma-separated list of endpoint alias names.                                                                                                                                                                                          | Optional |
| isolate               | Filters endpoints by their isolation status. Possible values are: isolated, unisolated.                                                                                                                                                  | Optional |
| hostname              | A comma-separated list of hosts.                                                                                                                                                                                                         | Optional |
| filter\_object        | A JSON string of a list of filter objects. Overrides individual filter arguments when provided. Each object must have field, operator, and value keys. Example: \[{"field":"endpoint\_id\_list","operator":"in","value":\["ep1","ep2"]}] | Optional |
| all                   | Whether to scan all of the endpoints or not. Default is false. Note that scanning all of the endpoints may cause performance issues and latency. Possible values are: true, false. Default is false.                                     | Optional |
| interval\_in\_seconds | Interval in seconds between each poll.                                                                                                                                                                                                   | Optional |
| timeout\_in\_seconds  | Polling timeout in seconds.                                                                                                                                                                                                              | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.endpointScan.actionId** _number_

The action ID of the abort scan request.

**Core.endpointScan.aborted** _boolean_

Was the scan canceled.

</details>

### abortEndpointScan

***

Cancels the scan on the selected endpoints. A scan can only be canceled if the selected endpoints are Pending or In Progress. To scan all endpoints, run the command with the argument all=true. Scanning all endpoints may impact performance and cause latency.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name      | Description                                                                                                                                                                                          | Required |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| incident\_id       | Links the response action to the incident that triggered it.                                                                                                                                         | Optional |
| endpoint\_id\_list | A comma-separated list of endpoint IDs.                                                                                                                                                              | Optional |
| dist\_name         | A comma-separated list of distribution names.                                                                                                                                                        | Optional |
| gte\_first\_seen   | Epoch timestamp in milliseconds.                                                                                                                                                                     | Optional |
| gte\_last\_seen    | Epoch timestamp in milliseconds.                                                                                                                                                                     | Optional |
| lte\_first\_seen   | Epoch timestamp in milliseconds.                                                                                                                                                                     | Optional |
| lte\_last\_seen    | Epoch timestamp in milliseconds.                                                                                                                                                                     | Optional |
| ip\_list           | A comma-separated list of IP addresses.                                                                                                                                                              | Optional |
| group\_name        | A comma-separated list of endpoint group names.                                                                                                                                                      | Optional |
| platform           | Type of operating system. Possible values are: windows, linux, macos, android.                                                                                                                       | Optional |
| alias              | A comma-separated list of endpoint alias names.                                                                                                                                                      | Optional |
| isolate            | Choose whether an endpoint has been isolated. Select "isolated" or "unisolated". Possible values are: isolated, unisolated.                                                                          | Optional |
| hostname           | A comma-separated list of hosts.                                                                                                                                                                     | Optional |
| all                | Whether to scan all of the endpoints or not. Default is false. Note that scanning all of the endpoints may cause performance issues and latency. Possible values are: true, false. Default is false. | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.endpointScan.actionId** _number_

The action ID of the abort scan request.

**Core.endpointScan.aborted** _boolean_

Was the scan canceled.

</details>

### getEndpointPolicy

***

Retrieves the name of the security policy currently assigned to a specific endpoint.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name | Description      | Required |
| ------------- | ---------------- | -------- |
| endpoint\_id  | The endpoint ID. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.Policy.endpoint\_id** _string_

The endpoint ID.

**Core.Policy.policy\_name** _string_

The policy name assigned to the endpoint.

</details>

### getEndpointPolicyConfig

***

Returns the full policy configuration applied to a specific endpoint, including calculated and applied profile details.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                            | Required |
| ------------- | ---------------------------------------------------------------------- | -------- |
| endpoint\_id  | The ID of the endpoint for which to retrieve the policy configuration. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.EndpointPolicy.endpoint\_id** _string_

The ID of the endpoint.

**Core.EndpointPolicy.calculated** _unknown_

The calculated (effective) policy profiles for the endpoint.

**Core.EndpointPolicy.applied** _unknown_

The applied policy modules for the endpoint.

</details>

### getEndpointUpdateVersion

***

Returns the agent update version distribution for the provided endpoint IDs.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name | Description                             | Required |
| ------------- | --------------------------------------- | -------- |
| endpoint\_ids | A comma-separated list of endpoint IDs. | Required |

</details>

<details>

<summary>Outputs</summary>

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

</details>

### getEndpointDeviceControlViolations

***

Gets a list of device control violations filtered by selected fields. Returns up to 100 violations. When no endpoint ID, hostname, type, or other filter is given, the command returns the most recent device control violations for the tenant.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name       | Description                                                                                                                                                                                                          | Required |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| endpoint\_ids       | A comma-separated list of endpoint IDs.                                                                                                                                                                              | Optional |
| types               | A comma-separated list of device types that triggered the violation. Possible values are: bluetooth, cd-rom, disk drive, floppy disk, windows portable devices, print job, sd card.                                  | Optional |
| timestamp\_gte      | Returns violations whose timestamp is greater than or equal to this value (epoch milliseconds). Supports milliseconds (e.g. 1579039377301), relative time (e.g. "3 days"), or ISO date (e.g. "2019-10-21T23:45:00"). | Optional |
| timestamp\_lte      | Returns violations whose timestamp is less than or equal to this value (epoch milliseconds). Supports milliseconds (e.g. 1579039377301), relative time (e.g. "3 days"), or ISO date (e.g. "2019-10-21T23:45:00").    | Optional |
| ip\_list            | A comma-separated list of IP addresses.                                                                                                                                                                              | Optional |
| vendors             | A comma-separated list of vendor names.                                                                                                                                                                              | Optional |
| vendor\_ids         | A comma-separated list of vendor IDs.                                                                                                                                                                                | Optional |
| products            | A comma-separated list of product names.                                                                                                                                                                             | Optional |
| product\_ids        | A comma-separated list of product IDs.                                                                                                                                                                               | Optional |
| serials             | A comma-separated list of serial numbers.                                                                                                                                                                            | Optional |
| hostnames           | A comma-separated list of hostnames.                                                                                                                                                                                 | Optional |
| violation\_id\_list | A comma-separated list of violation IDs.                                                                                                                                                                             | Optional |
| usernames           | A comma-separated list of usernames.                                                                                                                                                                                 | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.EndpointViolations.violation\_id** _number_

The unique ID of the device control violation.

**Core.EndpointViolations.endpoint\_id** _string_

The endpoint where the violation occurred.

**Core.EndpointViolations.hostname** _string_

The hostname of the endpoint.

**Core.EndpointViolations.type** _string_

The type of device that triggered the violation.

**Core.EndpointViolations.vendor** _string_

The vendor of the device.

**Core.EndpointViolations.vendor\_id** _string_

The USB vendor ID.

**Core.EndpointViolations.product** _string_

The product name of the device.

**Core.EndpointViolations.product\_id** _string_

The USB product ID.

**Core.EndpointViolations.serial** _string_

The serial number of the device.

**Core.EndpointViolations.ip** _string_

The IP address of the endpoint at the time of the violation.

**Core.EndpointViolations.os\_type** _string_

The operating system family of the endpoint.

**Core.EndpointViolations.username** _string_

The user logged in when the violation occurred.

**Core.EndpointViolations.timestamp** _number_

Time of the violation in epoch milliseconds.

**Core.EndpointViolations.date** _string_

Human-readable date derived from Timestamp.

</details>

### addEndpointTag

***

Add a tag to one or more endpoints. If no filters are provided, the tag will be added to all endpoints.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name      | Description                                                                                                                                                                    | Required |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| tag                | The tag name to assign to the endpoint(s).                                                                                                                                     | Required |
| endpoint\_id\_list | A comma-separated list of endpoint IDs by which to filter the results.                                                                                                         | Optional |
| dist\_name         | A comma-separated list of distribution package names or installation package names. Example: dist\_name1,dist\_name2.                                                          | Optional |
| ip\_list           | A comma-separated list of IP addresses. Example: 8.8.8.8,1.1.1.1.                                                                                                              | Optional |
| group\_name        | A comma-separated list of group name to which the agent belongs.                                                                                                               | Optional |
| platform           | The endpoint platform. Possible values are: windows, linux, macos, android.                                                                                                    | Optional |
| alias\_name        | A comma-separated list of alias names.                                                                                                                                         | Optional |
| isolate            | Specifies whether the endpoint was isolated or unisolated. Possible values are: isolated, unisolated.                                                                          | Optional |
| hostname           | A comma-separated list of hostnames.                                                                                                                                           | Optional |
| first\_seen\_gte   | All the agents that were first seen after the first\_seen\_gte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).  | Optional |
| first\_seen\_lte   | All the agents that were first seen before the first\_seen\_lte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date). | Optional |
| last\_seen\_gte    | All the agents that were last seen before the last\_seen\_gte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).   | Optional |
| last\_seen\_lte    | All the agents that were last seen before the last\_seen\_lte. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).   | Optional |
| status             | A comma-separated list of endpoint statuses to filter. Possible values are: connected, lost, disconnected, uninstalled.                                                        | Optional |

</details>

There are no outputs for this command.

### setEndpointAlias

***

Gets a list of endpoints according to the passed filters, and changes their alias name. If no filters are provided, the alias will be changed for all endpoints. Filtering by multiple fields will be concatenated using the AND condition (OR is not supported).

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name      | Description                                                                                                                                                                                      | Required |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| status             | A comma-separated list of endpoint statuses to use as a filter. Possible values are: connected, lost, disconnected, uninstalled.                                                                 | Optional |
| endpoint\_id\_list | A comma-separated list of endpoint IDs to use as a filter.                                                                                                                                       | Optional |
| dist\_name         | A comma-separated list of distribution package names or installation package names to use as a filter. Example: dist\_name1,dist\_name2.                                                         | Optional |
| ip\_list           | A comma-separated list of IP addresses to use as a filter. Example: 8.8.8.8,1.1.1.1.                                                                                                             | Optional |
| group\_name        | A comma-separated list of group names to which the agent belongs to use as a filter.                                                                                                             | Optional |
| platform           | The endpoint platform to use as a filter. Possible values are: windows, linux, macos, android.                                                                                                   | Optional |
| alias\_name        | A comma-separated list of alias names to use as a filter. Examples: alias\_name1,alias\_name2.                                                                                                   | Optional |
| isolate            | Specifies whether the endpoint was isolated or unisolated to use as a filter. Possible values are: isolated, unisolated.                                                                         | Optional |
| hostname           | A comma-separated list of hostnames to use as a filter.                                                                                                                                          | Optional |
| first\_seen\_gte   | All the agents that were first seen after {first\_seen\_gte} to use as a filter. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).   | Optional |
| first\_seen\_lte   | All the agents that were first seen before {first\_seen\_lte} to use as a filter. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).  | Optional |
| last\_seen\_gte    | All the agents that were last seen after {last\_seen\_gte} to use as a filter. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).     | Optional |
| last\_seen\_lte    | All the agents that were last seen before {last\_seen\_lte} to use as a filter. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).    | Optional |
| username           | A comma-separated list of usernames to use as a filter.                                                                                                                                          | Optional |
| new\_alias\_name   | The alias name to change to. Note: If you send an empty field, (e.g., new\_alias\_name="") the current alias name is deleted.                                                                    | Required |
| scan\_status       | A comma-separated list of scan statuses of the endpoint to use as a filter. Possible values are: none, pending, in\_progress, canceled, aborted, timeout, pending\_cancellation, success, error. | Optional |

</details>

There are no outputs for this command.

### setEndpointVersion

***

Updates the agent version on the specified endpoints, optionally within a scheduled day and time window.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                                                                                                                                           | Required |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| endpoint\_ids | A comma-separated list of endpoint IDs.                                                                                                                                               | Required |
| platform      | The platform of the endpoints. Possible values are: windows, linux, macos.                                                                                                            | Required |
| version       | The target version for updating the endpoints.                                                                                                                                        | Required |
| start\_time   | The start time for the update, in 24-hour format (HH:MM). Must be provided together with end\_time. Ensure that there are at least two hours between the start time and the end time. | Optional |
| end\_time     | The end time for the update, in 24-hour format (HH:MM). Must be provided together with start\_time.                                                                                   | Optional |
| days          | A comma-separated list of days of the week the update may run. Possible values are: Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday.                                   | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.EndpointUpdate.EndpointIDs** _string_

The endpoint IDs targeted by the update.

**Core.EndpointUpdate.ActionID** _string_

The resulting group action ID ('0' indicates failure).

</details>

### blockIPs

***

Blocks one or more malicious or suspicious IPv4 or IPv6 addresses on the specified endpoints.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                                              | Required |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| endpoint\_ids         | A comma-separated list of endpoint IDs that support the block-IP operation. Endpoint IDs can be obtained using the getEndpoints command. | Required |
| ip\_addresses         | A comma-separated list of IPv4 or IPv6 addresses to block.                                                                               | Required |
| duration              | Number of minutes to block the addresses (1 – 518,399). Defaults to 300.                                                                 | Optional |
| interval\_in\_seconds | Seconds to wait between polling cycles. Default is 10.                                                                                   | Optional |
| timeout\_in\_seconds  | Maximum polling duration in seconds. Default is 60.                                                                                      | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.ip\_block\_results.ip\_address** _string_

The IPv4 or IPv6 address that was processed.

**Core.ip\_block\_results.endpoint\_id** _string_

The endpoint on which the block-IP action was attempted.

**Core.ip\_block\_results.reason** _string_

'Success' on success, or ': ' describing the failure.

</details>

### removeEndpointTag

***

Remove a tag from one or more endpoints. If no filters are provided, the tag will be removed from all endpoints.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name      | Description                                                                                                                                                                  | Required |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| tag                | The tag name to remove from the endpoint(s).                                                                                                                                 | Required |
| endpoint\_id\_list | A comma-separated list of endpoint IDs to filter by them.                                                                                                                    | Optional |
| dist\_name         | A comma-separated list of distribution package names or installation package names. Example: dist\_name1,dist\_name2.                                                        | Optional |
| ip\_list           | A comma-separated list of IP addresses. Example: 8.8.8.8,1.1.1.1.                                                                                                            | Optional |
| group\_name        | A comma-separated list of group names to which the agent belongs. Example: group\_name1,group\_name2.                                                                        | Optional |
| platform           | The endpoint platform. Possible values are: windows, linux, macos, android.                                                                                                  | Optional |
| alias\_name        | A comma-separated list of alias names. Examples: alias\_name1,alias\_name2.                                                                                                  | Optional |
| isolate            | Specifies whether the endpoint was isolated or unisolated. Possible values are: isolated, unisolated.                                                                        | Optional |
| hostname           | A comma-separated list of hostnames. Example: hostname1,hostname2.                                                                                                           | Optional |
| first\_seen\_gte   | All the agents that were first seen after {first\_seen\_gte}. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).  | Optional |
| first\_seen\_lte   | All the agents that were first seen before {first\_seen\_lte}. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date). | Optional |
| last\_seen\_gte    | All the agents that were last seen before {last\_seen\_gte}. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).   | Optional |
| last\_seen\_lte    | All the agents that were last seen before {last\_seen\_lte}. Supported values: 1579039377301 (time in milliseconds) "3 days" (relative date) "2019-10-21T23:45:00" (date).   | Optional |
| status             | A comma-separated list of endpoint statuses to filter. Possible values are: connected, lost, disconnected, uninstalled.                                                      | Optional |

</details>

There are no outputs for this command.

### retrieveFiles

***

Retrieves files from the selected endpoints and uploads them for forensic analysis. Up to 20 files from no more than 10 endpoints can be retrieved per call.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                                                                                  | Required |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| endpoint\_ids         | A comma-separated list of endpoint IDs to retrieve files from. Endpoint IDs can be obtained using the getEndpoints command.                                                  | Required |
| windows\_file\_paths  | A comma-separated list of file paths on Windows endpoints.                                                                                                                   | Optional |
| linux\_file\_paths    | A comma-separated list of file paths on Linux endpoints.                                                                                                                     | Optional |
| mac\_file\_paths      | A comma-separated list of file paths on macOS endpoints.                                                                                                                     | Optional |
| generic\_file\_path   | A comma-separated list of file paths used in parallel with endpoint\_ids (the n-th file path is retrieved from the n-th endpoint). Use instead of the per-OS path arguments. | Optional |
| alert\_id             | Links the response action to the case that triggered it.                                                                                                                     | Optional |
| interval\_in\_seconds | Seconds to wait between polling cycles. Default is 10.                                                                                                                       | Optional |
| timeout\_in\_seconds  | Maximum polling duration in seconds. Default is 600.                                                                                                                         | Optional |

</details>

<details>

<summary>Outputs</summary>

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

</details>

### terminateCausality

***

Terminates a process tree on an agent by its causality ID.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                            | Required |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------- | -------- |
| agent\_id             | The agent (endpoint) ID on which to terminate the causality. Agent IDs can be obtained using the getEndpoints command. | Required |
| causality\_id         | A comma-separated list of causality IDs to terminate.                                                                  | Required |
| process\_name         | The name of the process being terminated. Used in the human-readable output.                                           | Optional |
| alert\_id             | Links the response action to the case that triggered it.                                                               | Optional |
| interval\_in\_seconds | Seconds to wait between polling cycles. Default is 10.                                                                 | Optional |
| timeout\_in\_seconds  | Maximum polling duration in seconds. Default is 600.                                                                   | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.TerminateCausality(val.action\_id && val.action\_id == obj.action\_id).action\_id** _number_

The group action ID returned for the terminate request.

**Core.GetActionStatus.action\_id** _number_

The specified action ID.

**Core.GetActionStatus.endpoint\_id** _string_

Endpoint ID.

**Core.GetActionStatus.status** _string_

The status of the specific endpoint ID.

**Core.GetActionStatus.error\_description** _string_

Description of the error if the action failed.

**Core.GetActionStatus.ErrorReasons.bucket** _string_

The bucket in which the error occurred.

**Core.GetActionStatus.ErrorReasons.file\_name** _string_

The name of the file that caused the error.

**Core.GetActionStatus.ErrorReasons.file\_path** _string_

The path of the file that caused the error.

**Core.GetActionStatus.ErrorReasons.file\_size** _number_

The size of the file that caused the error.

**Core.GetActionStatus.ErrorReasons.missing\_files** _unknown_

The missing files that caused the error.

**Core.GetActionStatus.ErrorReasons.errorData** _string_

The error reason data.

**Core.GetActionStatus.ErrorReasons.terminated\_by** _string_

The instance ID which terminated the action and caused the error.

**Core.GetActionStatus.ErrorReasons.errorDescription** _string_

The error reason description.

**Core.GetActionStatus.ErrorReasons.terminate\_result.path** _string_

The path of the file the terminate action targeted.

**Core.GetActionStatus.ErrorReasons.terminate\_result.status** _number_

The terminate result status code for the file.

</details>

### terminateProcess

***

Terminates a process on an agent by its instance ID.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                          | Required |
| --------------------- | -------------------------------------------------------------------------------------------------------------------- | -------- |
| agent\_id             | The agent (endpoint) ID on which to terminate the process. Agent IDs can be obtained using the getEndpoints command. | Required |
| instance\_id          | A comma-separated list of process instance IDs to terminate.                                                         | Required |
| process\_name         | The name of the process being terminated. Used in the human-readable output.                                         | Optional |
| alert\_id             | Links the response action to the case that triggered it.                                                             | Optional |
| interval\_in\_seconds | Seconds to wait between polling cycles. Default is 10.                                                               | Optional |
| timeout\_in\_seconds  | Maximum polling duration in seconds. Default is 600.                                                                 | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.TerminateProcess(val.action\_id && val.action\_id == obj.action\_id).action\_id** _number_

The group action ID returned for the terminate request.

**Core.GetActionStatus.action\_id** _number_

The specified action ID.

**Core.GetActionStatus.endpoint\_id** _string_

Endpoint ID.

**Core.GetActionStatus.status** _string_

The status of the specific endpoint ID.

**Core.GetActionStatus.error\_description** _string_

Description of the error if the action failed.

**Core.GetActionStatus.ErrorReasons.bucket** _string_

The bucket in which the error occurred.

**Core.GetActionStatus.ErrorReasons.file\_name** _string_

The name of the file that caused the error.

**Core.GetActionStatus.ErrorReasons.file\_path** _string_

The path of the file that caused the error.

**Core.GetActionStatus.ErrorReasons.file\_size** _number_

The size of the file that caused the error.

**Core.GetActionStatus.ErrorReasons.missing\_files** _unknown_

The missing files that caused the error.

**Core.GetActionStatus.ErrorReasons.errorData** _string_

The error reason data.

**Core.GetActionStatus.ErrorReasons.terminated\_by** _string_

The instance ID which terminated the action and caused the error.

**Core.GetActionStatus.ErrorReasons.errorDescription** _string_

The error reason description.

**Core.GetActionStatus.ErrorReasons.terminate\_result.path** _string_

The path of the file the terminate action targeted.

**Core.GetActionStatus.ErrorReasons.terminate\_result.status** _number_

The terminate result status code for the file.

</details>

### getYaraRules

***

Returns a list of YARA rules based on the provided filter criteria.

{% hint style="info" %}
### Note

This command has a Quick Action: List YARA Rules.
{% endhint %}

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name    | Description                                                                                                                                                                                                                                                                                                                                        | Required |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| filter\_field    | The field to filter rules by. Each field supports only a subset of the operators: id (EQUALS, NOT\_EQUALS); name, origin, author, created\_by (EQUALS, NOT\_EQUALS, CONTAINS, NOT\_CONTAINS); description (CONTAINS, NOT\_CONTAINS); first\_seen (GTE, LTE). Possible values are: id, name, origin, description, author, created\_by, first\_seen. | Optional |
| filter\_operator | The operator used to compare the filter field against the filter value. The supported operators depend on the selected filter\_field. Possible values are: EQUALS, NOT\_EQUALS, CONTAINS, NOT\_CONTAINS, GTE, LTE.                                                                                                                                 | Optional |
| filter\_value    | The value to match against the filter field. For the first\_seen date field, accepts relative (for example, "7 days ago") or absolute ISO (for example, "2023-01-01T00:00:00Z") forms.                                                                                                                                                             | Optional |
| filters\_json    | A JSON-encoded string representing a full filter array for multi-condition queries. Cannot be combined with filter\_field, filter\_operator, or filter\_value.                                                                                                                                                                                     | Optional |
| sort\_field      | The field to sort the results by. Possible values are: author, created\_by, first\_seen, name, origin.                                                                                                                                                                                                                                             | Optional |
| sort\_order      | The order in which to sort the results. Possible values are: asc, desc.                                                                                                                                                                                                                                                                            | Optional |
| limit            | The maximum number of results to return. Default is 50.                                                                                                                                                                                                                                                                                            | Optional |
| page\_size       | The number of results per page.                                                                                                                                                                                                                                                                                                                    | Optional |
| page             | The page number to retrieve.                                                                                                                                                                                                                                                                                                                       | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.YaraRule.TotalCount** _number_

Total rules in the tenant.

**Core.YaraRule.FilterCount** _number_

Rules matching the current filter.

**Core.YaraRule.Rules.ID** _string_

Platform UUID of the rule.

**Core.YaraRule.Rules.Name** _string_

Rule name.

**Core.YaraRule.Rules.Origin** _string_

Ingestion channel.

**Core.YaraRule.Rules.FirstSeen** _number_

Upload timestamp (epoch ms).

**Core.YaraRule.Rules.Description** _string_

Rule description.

**Core.YaraRule.Rules.Author** _string_

Rule author (from metadata).

**Core.YaraRule.Rules.CreatedBy** _string_

Uploader identity.

**Core.YaraRule.Rules.RuleContent** _string_

Raw text of the YARA rule.

</details>

### deleteYaraRules

***

Deletes the specified YARA rules by their platform-generated identifiers.

{% hint style="info" %}
### Note

This command has a Quick Action: Delete YARA Rule(s).
{% endhint %}

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                                         | Required |
| ------------- | ----------------------------------------------------------------------------------- | -------- |
| rule\_ids     | A comma-separated list of the platform-generated UUIDs of the YARA rules to delete. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.YaraRuleDelete.Status** _string_

The status of the bulk delete.

**Core.YaraRuleDelete.DeletedCount** _number_

Count of rules successfully deleted.

**Core.YaraRuleDelete.FailedDeletions** _string_

IDs that could not be deleted.

</details>

### addYaraRules

***

Adds one or more YARA rules. Rules that fail server-side validation are reported as dropped.

{% hint style="info" %}
### Note

This command has a Quick Action: Add YARA Rule(s).
{% endhint %}

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                                                  | Required |
| ------------- | -------------------------------------------------------------------------------------------- | -------- |
| rule\_content | The raw text of the YARA rule(s) to add.                                                     | Optional |
| rules\_json   | A JSON-encoded array of objects, each with a rule\_content field, for adding multiple rules. | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.YaraRuleAdd.AddedRules** _string_

Names of rules validated and added.

**Core.YaraRuleAdd.DroppedRules** _string_

Names of rules dropped during validation.

</details>

### startYaraScan

***

Starts a YARA scan on the selected endpoints and returns an action ID. Ineligible endpoints (non-Windows, agent version below 9.4, disconnected, or with an in-flight scan) are discarded by the platform.

{% hint style="info" %}
### Note

This command has a Quick Action: Run YARA scan.
{% endhint %}

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name  | Description                                                                                                          | Required |
| -------------- | -------------------------------------------------------------------------------------------------------------------- | -------- |
| rule\_ids      | A comma-separated list of the UUIDs of the YARA rules to run. A maximum of 500 rules per scan is allowed.            | Required |
| endpoint\_ids  | A comma-separated list of the endpoint IDs to scan.                                                                  | Required |
| scan\_name     | A name for the scan. A maximum of 100 characters is allowed.                                                         | Required |
| scope\_type    | Whether the scope\_content paths are included in or excluded from the scan. Possible values are: include, exclude.   | Optional |
| scope\_content | A comma-separated list of file or folder paths (wildcards allowed) that define the scan scope. Requires scope\_type. | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.YaraScan.ActionID** _number_

Action handle for the scan (use to track status or abort).

</details>

### abortYaraScan

***

Aborts a running YARA scan identified by its action ID.

{% hint style="info" %}
### Note

This command has a Quick Action: Abort YARA Scan.
{% endhint %}

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name | Description                         | Required |
| ------------- | ----------------------------------- | -------- |
| action\_id    | The ID of the scan action to abort. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.YaraScanAbort.ActionID** _number_

The ID of the created abort action.

</details>
