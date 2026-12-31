# Endpoint Management
Applies to: XSIAM
Other versions: CLOUD `endpoint-management~cloud.md`; XDR `endpoint-management~xdr.md`
src: xsiam-api/cortex-platform/endpoint-management

APIs for managing endpoints and global agent configuration settings, such as content management, auto-upgrades, agent status timeouts, analysis options, and duplicate endpoint cleanup.

## Get Distribution version

> Get a list of all the agent versions to use for creating a distribution list.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/distributions/get_versions` (postGetVersions)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- (object)
Responses:
- 200: Successful response
  - `reply` (object)
    - `linux` (array of string): List of Linux agent versions.
    - `macos` (array of string): List of Mac agent versions.
    - `windows` (array of string): List of Windows agent versions.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Get all Endpoints

> Gets a list of all of your endpoints. The response is concatenated using AND condition (OR is not supported).\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/endpoints/get_endpoints` (postGetEndpoints)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- (object)
Responses:
- 200: Successful response
  - `reply` (array of object)
    - `agent_id` (string)
    - `agent_status` (string)
    - `agent_type` (string)
    - `host_name` (string)
    - `ip` (array of string)
    - `last_seen` (integer)
    - `operational_status` (string)
    - `tags` (object)
      - `endpoint_tags` (array of object)
      - `server_tags` (array of object)
    - `users` (array of string)
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Get Policy

> Get the policy name for a specific endpoint.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/endpoints/get_policy` (postGetPolicy)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `endpoint_id` (string, required): Endpoint ID.
Responses:
- 200: Successful response
  - `reply` (object)
    - `policy_name` (string): Name of the policy allocated with the endpoint.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Delete Endpoints

> Delete selected endpoints. You can delete up to 1000 endpoints.\
> \
> Note: Endpoints are deleted from Cortex UI, however they still exist in the database.\
> \
> When filtering by multiple fields:\
> \- Response is concatenated using AND condition (OR is not supported).\
> \- Maximum result set size is 1000.\
> \- Offset is the zero-based number of cases from the start of the result set.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/endpoints/delete` (postDelete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `filters` (array of object): Array of filter fields.
    - `field` (string, required): String that identifies a list the filters match. Filters are based on the following keywords: - `endpoint_id_list`: List of endpoint IDs.
    - `operator` (string, required, enum: in): String that identifies the comparison operator you want to use for this filter. Valid keywords and values are: `in` - `endpoint_id_list`: List of strings
    - `value` (array of string, required): Value that this filter must match. Valid keywords: - `endpoint_id_list`: List of strings
Responses:
- 200: Successful response
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Create a distribution

> Create a new agent installation package. This is an async call that returns the distribution ID; it does not mean that the creation succeeded. To confirm the package has been created, check the status of the distribution by running the \*\*Get Distribution Status\*\* API.\
> \
> \*\*Required role\*\*: Any role with the \*\*Agent Installations\*\* set to \*\*View/Edit\*\* (\`agent\_installations\_action\`).\
> \
> \*\*Required License\*\*: XSIAM Premium, XSIAM Enterprise Plus, or XSIAM Enterprise. Not available with the XSIAM NG (SIEM-only) license.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/distributions/create` (createDistribution)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (required)
  - oneOf:
    - `CreateInstallerDistributionRequest`
    - `CreateDeploymentDistributionRequest`
Responses:
- 200: OK. Distribution creation started.
  - `reply` (object)
    - `distribution_id` (string): ID (32-char hex GUID) of the new distribution.
- 400: Bad Request
  - `reply`
- 401: Unauthorized. Missing or invalid API key.
  - `reply`
- 402: License error.
  - `reply`
- 403: Forbidden access. API key lacks the required permission.
  - `reply`
- 500: Internal Server Error
  - `reply`

Schemas:
- `CreateInstallerDistributionRequest` (object) Installer distribution.
  - `agent_type` (`AgentType`)
  - `agent_version` (string): Specifies the agent version to use for the distribution. - The minimum supported agent version for `targeted` and `cloud_optimized` agent types is 9.4.0. An explicit `agent_version` is required for these agent types; omitting the field or setting it to `latest` results in a 400 error. - Required for all platforms except `android` and `ios`. - For `ecs_fargate` and `caas_embedded` package type, the specified version must meet the tenant's minimum CaaS agent version requirement. - Use the `/public_api/v1/distributions/get_versions` endpoint to retrieve valid values.
  - `description` (string): Description for the distribution package.
  - `endpoint_tags` (`EndpointTags`)
  - `name` (`DistributionName`, required)
  - `package_type` (string, required, enum: standalone, ecs_fargate, serverless, caas_embedded, tanzu): Select the deployment method for your environment. Each JSON object must contain one of the following keywords: - `standalone`: Install the agent directly on Windows, Linux, macOS or mobile devices. When using this, you must include the platform field with one of the following values: `windows`, `linux`, `macos`, `android`, or `ios` - `ecs_fargate`: Deploy the agent on Amazon ECS clusters with EC2 launch types. - `serverless`: Create a serverless distribution. When using this, you must include the yaml_preferences field with the following properties: `runtime` (Node.js or python), `deployment_type` (embedded or layers), `cloud_provider` (aws), and `restrictions_profile` (Serverless restrictions profile ID). - `caas_embedded`: Deploy the agent in CaaS environments. When using this, you must specify the `config_file` (for example, dockerfile content) - `tanzu`: Deploy the agent on Tanzu TAS Diego Cells **Notes:** - When `agent_type` is `targeted`, only the `standalone` package type is supported. - When `agent_type` is `cloud_optimized`, the `standalone`, `kubernetes`, and `helm` package types are supported. - When `agent_type` is `standard`, all package types are supported.
  - `platform` (string, required, enum: windows, linux, macos, android, ios, caas, serverless): Case-insensitive. `serverless` is available only when serverless support is enabled on the tenant. **Note:** - The `targeted` agent type supports `windows`, `macos`, and `linux` platforms. - The `cloud_optimized` agent type supports only `linux` platform.
  - `preferences` (object): Package-specific preferences (for example, serverless: `cloud_provider`, `runtime`, `deployment_type`, `module_type`).
  - `yaml_preferences` (object): Required for `ecs_fargate` and `caas_embedded`; ignored otherwise.
    - `config_file` (string, required): Container task definition or config file content. Validated per package type.
    - `proxy` (array of `Proxy`)
- `CreateDeploymentDistributionRequest` (object) Deployment distribution.
  - `agent_type` ()
    - allOf:
      - `AgentType`
  - `agent_version` (string, required): Specifies the container agent version to use for the distribution. The minimum supported agent version for `targeted` and `cloud_optimized` agent types is 9.4.0. An explicit `agent_version` is required for these agent types; omitting the field or setting it to `latest` results in a 400 error. Use the `/public_api/v1/distributions/get_versions` endpoint to retrieve valid values.
  - `cluster_name` (string, maxLength 63, pattern `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$`)
  - `default_namespace` (string, required, minLength 2, maxLength 63, pattern `^[a-z][a-z0-9-]*[a-z]$`): Kubernetes namespace the agent is deployed to.
  - `deployment_platform` (string, required, enum: standard, openshift, gcos, bottlerocket, gke_autopilot): Specifies the deployment platform for the distribution. - **Limitations:** - For `kubernetes` and `helm` package types, `gke_autopilot` is not supported for non-standard agent types. For example, `cloud_optimized` with `gke_autopilot` results in error. - `openshift`, `gcos`, and `bottlerocket` are only supported for `cloud_optimized` agent type.
  - `description` (string, maxLength 255): Description for the distribution package.
  - `endpoint_tags` (`EndpointTags`)
  - `name` (`DistributionName`, required)
  - `node_selector` (object): Kubernetes node selector. Keys: `[prefix/]name` (max 317 chars); values: max 63 chars, alphanumeric with `-_.` inside.
    - (any key: string, maxLength 63, pattern `^([a-zA-Z0-9]([a-zA-Z0-9\-_.]*[a-zA-Z0-9]))?$`)
  - `package_type` (string, required, enum: kubernetes, helm): Select the deployment method for your environment.
  - `proxy` (array of `Proxy`)
  - `run_on_all_nodes` (boolean): Required for `kubernetes` unless `deployment_platform` is set to `gke_autopilot`. Must not be specified for the `helm` or `gke_autopilot`. Cannot be `true` when `run_on_master_node` is `false`.
  - `run_on_master_node` (boolean): Required for `kubernetes` unless `deployment_platform` is set to `gke_autopilot`. Must not be specified for the `helm` or `gke_autopilot`.
- `reply` (object): The query result upon error.
  - The query result upon error.
  - `err_code` (string): HTTP response code.
  - `err_extra` (string): Additional information describing the error.
  - `err_msg` (string): Error message.
- `AgentType` (string, enum: targeted, cloud_optimized, standard): Optional. When provided, returns only modules supported by that agent type. - `standard`: Returns the full-featured modules supported by the agent. - `targeted`: Returns the modules supported by the Targeted agent type - `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only). Note: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.
  - (string, enum: targeted, cloud_optimized, standard): Optional. When provided, returns only modules supported by that agent type. - `standard`: Returns the full-featured modules supported by the agent. - `targeted`: Returns the modules supported by the Targeted agent type - `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only). Note: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.
- `DistributionName` (string, minLength 1, maxLength 100): The name of the installation package.
  - (string, minLength 1, maxLength 100): The name of the installation package.
- `EndpointTags` (array of string, items minLength 1, items maxLength 64): List of endpoint tags to associate with the distribution package. Tags must already exist in the system. Items: Must not be empty, whitespace-only, or contain control characters.
  - (array of string, items minLength 1, items maxLength 64): List of endpoint tags to associate with the distribution package. Tags must already exist in the system. Items: Must not be empty, whitespace-only, or contain control characters.
- `Proxy` (string): Proxy address as `host:port`, `ipv4:port` or `[ipv6]:port`.
  - (string): Proxy address as `host:port`, `ipv4:port` or `[ipv6]:port`.

## Get Distributions

> Retrieves a paginated list of existing agent installations and metadata based on optional filters and sorting criteria.\
> \
> This endpoint allows you to:\
> \
> \- Retrieve existing agent installations or filter by specific criteria\
> \- Paginate through large result sets\
> \- Sort results by any field in ascending or descending order\
> \- Get total count and filtered count of agent installations\
> \
> \*\*Required role\*\*: Any role with the \*\*Agent Installations\*\* set to \*\*View\*\* (\`agent\_installations\_view\`).\
> \
> \*\*Required License\*\*: XSIAM Premium, XSIAM Enterprise Plus, or XSIAM Enterprise. Not available with the XSIAM NG (SIEM-only) license.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/distributions/get_distributions` (get_distributions)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Request body containing pagination, sorting, and filtering criteria for agent distributions:
- `request_data` (`GetDataRequest`)
Responses:
- 200: Successful response containing the list of distributions matching the criteria
  - `PublicGetDataResponse`
- 400: Bad Request - Invalid request parameters or malformed JSON
  - `reply` (object)
    - `err_code` (integer): Numeric error code returned by the API.
    - `err_extra` (string): Detailed description of the error, including the cause and how to resolve it when applicable.
    - `err_msg` (string): Human-readable summary of the error.
- 500: Internal Server Error - An unexpected error occurred on the server
  - `reply` (object)
    - `err_code` (integer): Numeric error code returned by the API.
    - `err_extra` (string): Detailed description of the error, including the cause and how to resolve it when applicable.
    - `err_msg` (string): Human-readable summary of the error.

Schemas:
- `GetDataRequest` (object): Request body containing pagination, sorting, and filtering parameters.
  - Request body containing pagination, sorting, and filtering parameters.
  - `filters` (array of `FilterRequest`): Array of filter conditions to apply. Multiple filters are combined with either `AND` or `OR` logic.
  - `search_from` (integer, minimum 0, default `0`): Starting index for pagination (zero-based). Defines the offset from which to begin returning results.
  - `search_to` (integer, minimum 1, maximum 100, default `100`): Ending index for pagination (exclusive). Defines the maximum number of results to return (`search_to` - `search_from`). The maximum allowed value is <=100. Requests exceeding this limit will return a 400 error.
  - `sort` (`SortingRequest`)
- `PublicGetDataResponse` (object): Response object containing the list of distributions and metadata
  - Response object containing the list of distributions and metadata
  - `reply` (object, required): Container object for the response data
    - `data` (array of `Distribution`): Array of distribution objects matching the filter criteria
    - `filter_count` (integer): Number of distributions returned in the current response after applying filters.
    - `total_count` (integer): Total number of distributions available in the system without filters.
- `Distribution` (object): Represents an agent distribution package/installer
  - Represents an agent distribution package/installer
  - `agent_type` (string, enum: standard, targeted, cloud_optimized, ): Specifies the type of agent package associated with the distribution. Defaults to `standard` if `agent_type` is omitted or set to `null` during distribution creation.
  - `agent_version` (string): Version number of the agent in semantic versioning format
  - `created_by` (string): Name of the user or API Key ID that created the distribution.
  - `creation_time` (integer): Unix timestamp (milliseconds) when the distribution was created.
  - `description` (string): Detailed description of the distribution, its features, or release notes
  - `distribution_id` (string): Unique identifier for the distribution
  - `eol_time` (integer int64): Unix timestamp in milliseconds (UTC) indicating the date and time when the resource reaches End-of-Life (EOL).
  - `modification_time` (integer): Unix timestamp (milliseconds) when the distribution was modified.
  - `name` (string): Human-readable name of the distribution
  - `package_type` (string, enum: standalone, upgrade, kubernetes, helm, ecs_fargate, serverless, tanzu, ): Type of installation package. Returns `null` for package type with no mapping (for example, `caas_embedded`).
  - `platform` (string): Target operating system or platform
  - `status` (string, enum: completed, in_progress, failed, ): Current lifecycle status of the distribution.
  - `supported_packages` (array of string): List of package formats supported by this distribution
  - `tags` (array of string): Array of tags for categorization and filtering
- `FilterRequest` (object): Filter condition to apply to the query
  - Filter condition to apply to the query
  - `field` (string, required, minLength 1): The field name to filter on. Available fields include: - `distribution_id` - `name` - `description` - `package_type` - `platform` - `agent_version` - `status`
  - `operator` (string, required, minLength 1, enum: eq, neq, contains, not_contains): Comparison operator to use for filtering. **Note:** The `package_type`, `platform`, and `status` fields are **enum** types and therefore do not support the `contains` or `not_contains` filter operators.
  - `value` (required): The value to compare against. Type should match the field type. Can be a string or number depending on the operator. **Examples:** * If the `field` is `status`, the `value` can be `completed`, `in_progress`, or `failed` * If the `field` is `platform`, the `value` can be a string such as `windows`, `macos`, `ios`, `serverless`, or `linux` * If the `field` is `package_type`, the `value` can be `standalone`, `kubernetes`, `upgrade`, or `helm`
    - oneOf:
      - (string)
      - (integer)
    - (): The value to compare against. Type should match the field type. Can be a string or number depending on the operator. **Examples:** * If the `field` is `status`, the `value` can be `completed`, `in_progress`, or `failed` * If the `field` is `platform`, the `value` can be a string such as `windows`, `macos`, `ios`, `serverless`, or `linux` * If the `field` is `package_type`, the `value` can be `standalone`, `kubernetes`, `upgrade`, or `helm`
- `SortingRequest` (object): Sorting criteria for query results.
  - Sorting criteria for query results.
  - `field` (string, required, minLength 1): The field name to filter on. Available fields include: - `distribution_id` - `name` - `description` - `package_type` - `platform` - `agent_version` - `status`
  - `keyword` (string, required, enum: asc, desc): Determines the sort order.

## Get Violations

> Gets a list of device control violations filtered by selected fields. You can retrieve up to 100 violations.\
> \
> When filtering by multiple fields:\
> \- Response is concatenated using AND condition (OR is not supported).\
> \- Maximum result set size is 100.\
> \- Offset is the zero-based number of cases from the start of the result set.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/device_control/get_violations` (postGetViolations)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json): You can send a request to retrieve either *all* or *filtered* results.:
- `request_data` (object): An empty object returns all results.
  - `filters` (array of object): Provides an array of filter fields.
    - `field` (string, required, enum: endpoint_id_list, type, timestamp, ip_list, vendor, vendor_id, product, product_id, serial, hostname, violation_id_list, username): String that identifies the violation field the filter is matching. Filters are based on the following keywords: - `endpoint_id_list`: List of endpoint IDs. - `type`: Type of violation. - `timestamp`: Timestamp of the violation. - `ip_list`: List of IP addresses. - `vendor`: Name of vendor. - `vendor_id`: Vendor ID. - `product`: Name of product. - `product_id`: Product ID. - `serial`: Serial number. - `hostname`: Hostname. - `violation_id_list`: List of violation IDs. - `username`: Username.
    - `operator` (string, required, enum: in, gte, lte): String that identifies the comparison operator you want to use for this filter. Valid keywords are: `in` — Permitted for all fields except `timestamp`. `gte` / `lte` — Permitted only for `timestamp`.
    - `value` (required): Value that this filter must match. The contents of this field will differ depending on the violation field that you specified for this filter: - `timestamp`: Integer, in UTC timezone epoch milliseconds - `violation_id_list`: List of integers - `ip_list`: Must contain an IP string - `type`: Must be either `cd-rom`, `disk drive`, `floppy disk`, `portable device` - All other fields need to be list of strings.
      - oneOf:
        - oneOf:
          - (integer)
          - (string)
        - (integer)
        - (string)
      - (): Value that this filter must match. The contents of this field will differ depending on the violation field that you specified for this filter: - `timestamp`: Integer, in UTC timezone epoch milliseconds - `violation_id_list`: List of integers - `ip_list`: Must contain an IP string - `type`: Must be either `cd-rom`, `disk drive`, `floppy disk`, `portable device` - All other fields need to be list of strings.
  - `search_from` (integer): Integer representing the starting offset within the query result set from which you want violations returned. Violations are returned as a zero-based list. Any violation indexed less than this value is not returned in the final result set and defaults to zero.
  - `search_to` (integer): An integer representing the end of offset within the result set after which you do not want violations returned. Violations in the violation list that are indexed higher than this value are not returned in the final results set. Defaults to zero, which returns all alerts to the end of the list.
  - `sort` (object): Identifies the sort order for the result set.
    - `field` (string, required, enum: endpoint_id_list, type, timestamp, ip_list, vendor, vendor_id, product, product_id, serial, hostname, violation_id_list, username): The field you want to sort by.
    - `value` (string, required, default `desc`, enum: asc, desc): Can be either `asc` (ascending) or `desc` (descending).
Responses:
- 200: Successful response
  - `reply` (object)
    - `result_count` (integer): Number of alerts actually returned as a result.
    - `total_count` (integer): Number of total results of this filter without paging.
    - `violations` (array of `violation`)
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

Schemas:
- `violation` (object)
  - `endpoint_id` (string)
  - `hostname` (string)
  - `ip` (string)
  - `product` (string)
  - `product_id` (string)
  - `serial` (string)
  - `timestamp` (integer)
  - `type` (string)
  - `username` (string)
  - `vendor` (string)
  - `vendor_id` (string)
  - `violation_id` (integer)
- `reply` (object): The query result upon error.
  - The query result upon error.
  - `err_code` (string): HTTP response code.
  - `err_extra` (string): Additional information describing the error.
  - `err_msg` (string): Error message.

## Get Distribution status

> Check the status of the installation package.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/distributions/get_status` (postGetStatus)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `distribution_id` (string, required): The installation package ID.
Responses:
- 200: Successful response
  - `reply` (object)
    - `status` (string): The status of the installation package.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Get Distribution URL

> Get the distribution URL for downloading the installation package.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/distributions/get_dist_url` (postGetDistUrl)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `distribution_id` (string, required): Installation package ID.
  - `package_type` (string, required): A string representing the type of installation package. Select *one* of the following valid keywords and values: - `upgrade` Package type should match the distribution type or platform: - `sh`: x86_64 Linux SH installer - `rpm`: x86_64 Linux RPM installer - `deb`: x86_64 Linux DEB installer - `aarch64_sh`: aarch64 Linux SH installer - `aarch64_rpm`: aarch64 Linux RPM installer - `aarch64_deb`: aarch64 Linux DEB installer - `pkg`: Mac - `x86`: Windows - `x64`: Windows - `arm`: Windows ARM64
Responses:
- 200: Successful response
  - `reply` (object)
    - `distribution_url` (string): URL for downloading the installation package.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Set an Endpoint Alias

> Set or modify an Alias field for your endpoints.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/endpoints/update_agent_name` (postUpdateAgentName)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `alias` (string): The alias name you want to set or modify. Note: If you send an empty field, the current alias name is deleted.
  - `filters` (array of object): An array of filter fields.
    - `field` (string, required, enum: endpoint_id_list, endpoint_status, dist_name, ip_list, group_name, platform, alias, isolate, hostname, cloud_provider, cloud_region, cloud_provider_account_id, cloud_instance_id, cloud_id): String that identifies the field the filter is matching. Filters are based on the following keywords: - `endpoint_id_list`: List of endpoint IDs. - `endpoint_status`: Status of the endpoint ID. - `dist_name`: Distribution / Installation Package name. - `ip_list`: List of IP addresses. - `group_name`: Group name the agent belongs to. - `platform`: Platform name. - `alias`: Alias name. - `isolate`: If the endpoint was isolated. - `hostname`: Hostname. - `cloud_provider`: Cloud provider (for example, AWS, GCP, Azure). - `cloud_region`: Cloud region where the endpoint is deployed. - `cloud_provider_account_id`: Cloud provider account ID. - `cloud_instance_id`: Cloud instance ID of the endpoint. - `cloud_id`: Cloud ID of the endpoint.
    - `operator` (string, required, enum: in, gte, lte): String that identifies the comparison operator you want to use for this filter. Valid keywords and values are: `in` - `endpoint_id_list`, `dist_name`, `group_name`, `alias`, `hostname`, `username`: List of strings. - `endpoint_status`: Permitted values are `connected` or `disconnected` - `ip_list`: List of strings, for example 192.168.5.12. - `platform`: Permitted values are `windows`, `linux`, `macos`, or `android` - `isolate`: Permitted values are `isolated` or `unisolated`. - `scan_status`: Permitted values are `none`, `pending`, `in_progress`, `canceled`, `aborted`, `pending_cancellation`, `success`, or `error`. `gte` / `lte` - `first_seen` and `last_seen`: Integer in timestamp epoch milliseconds. - `cloud_provider`, `cloud_region`, `cloud_provider_account_id`, `cloud_instance_id`, `cloud_id`: List of strings.
    - `value` (required): Value that this filter must match. The contents of this field will differ depending on the endpoint field that you specified for this filter: - `endpoint_id_list`, `dist_name`, `hostname`, `alias`, `group_name`: List of strings. - `endpoint_status`: Must contain only the following valid values: `connected` or `disconnected` - `ip_list`: String list of IP addresses. - `platform`: Must contain only the following valid values: `windows`, `linux`, `macos`, or `android`. - `isolate`: Must contain only the following valid values: `isolated` or `unisolated`. - `cloud_provider`, `cloud_region`, `cloud_provider_account_id`, `cloud_instance_id`, `cloud_id`: List of strings.
      - oneOf:
        - (array of string)
        - (string)
      - (): Value that this filter must match. The contents of this field will differ depending on the endpoint field that you specified for this filter: - `endpoint_id_list`, `dist_name`, `hostname`, `alias`, `group_name`: List of strings. - `endpoint_status`: Must contain only the following valid values: `connected` or `disconnected` - `ip_list`: String list of IP addresses. - `platform`: Must contain only the following valid values: `windows`, `linux`, `macos`, or `android`. - `isolate`: Must contain only the following valid values: `isolated` or `unisolated`. - `cloud_provider`, `cloud_region`, `cloud_provider_account_id`, `cloud_instance_id`, `cloud_id`: List of strings.
Responses:
- 200: Successful response
  - (boolean): true=The alias name was set or modified successfully.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Create Tag

> Create a new agent tag in the \`endpoint\_tags\` family.\
> \
> The tag name must be a string of no more than 64 characters and must not contain wildcard characters (for example, \`\*\`). If a tag with the same name already exists, the request fails with a 409 error.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/tags/agents/create` (postCreateTag)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `tag` (string, required, maxLength 64): The name of the tag to create. Maximum 64 characters. Wildcard characters (for example, `*`) are not allowed.
Responses:
- 200: Successful response
  - (string): Confirmation message, for example: "Successfully created a new tag - my-tag".
- 400: Bad Request. The tag is missing, not a string, exceeds 64 characters, or contains invalid characters.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 409: Conflict. A tag with the same name already exists.
  - `reply`

[shared B0008]

## Assign Tags

> Assign one or more tags to one or more endpoints.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/tags/agents/assign` (postAssign)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `filters` (array of object): An array of filter fields.
    - `field` (string, required, enum: endpoint_id, endpoint_id_list, last_seen, first_seen, dist_name, ip_list, platform, alias, hostname, isolate, username, scan_status, group_name, endpoint_status, operational_status, public_ip_list, cloud_provider, cloud_region, cloud_provider_account_id, cloud_instance_id, cloud_id): String that identifies the field the filter is matching. Filters are based on the following keywords: - `endpoint_id_list`: List of endpoint IDs. - `last_seen`: When an endpoint was last seen. - `first_seen`: When an endpoint was first seen. - `dist_name`: Distribution / Installation Package name. - `ip_list`: List of IP addresses. - `platform`: Platform name. - `alias`: Alias name. - `hostname`: Hostname. - `isolate`: If the endpoint was isolated. - `username`: Name of user. - `scan_status`: Status of the scan. - `group_name`: Group name the agent belongs to. - `endpoint_status`: Status of the endpoint ID. - `operational_status`: Operational status. - `public_ip_list`: List of public IP addresses. - `cloud_provider`: Cloud provider (for example, AWS, GCP, Azure). - `cloud_region`: Cloud region where the endpoint is deployed. - `cloud_provider_account_id`: Cloud provider account ID. - `cloud_instance_id`: Cloud instance ID of the endpoint. - `cloud_id`: Cloud ID of the endpoint.
    - `operator` (string, required, enum: in, gte, lte): String that identifies the comparison operator you want to use for this filter. Valid keywords and values are: `in` - `endpoint_id_list`, `dist_name`, `group_name`, `alias`, `hostname`, `username`, `operational_status`: List of strings. - `endpoint_status`: Permitted values are `connected`, `lost`, `disconnected`, `uninstalled`. - `ip_list`, `public_ip_list`: List of strings, for example "192.168.5.12". - `platform`: Permitted values are `windows`, `linux`, `macos`, `android`, `ios`. - `isolate`: Permitted values are `isolated` or `unisolated`. - `scan_status`: Permitted values are `none`, `pending`, `in_progress`, `canceled`, `aborted`, `pending_cancellation`, `success`, or `error`. - `operational_status`: Permitted values are `protected`, `partially_protected`, `unprotected`. `gte` / `lte` - `first_seen` and `last_seen`: Integer in timestamp epoch milliseconds. - `cloud_provider`, `cloud_region`, `cloud_provider_account_id`, `cloud_instance_id`, `cloud_id`: List of strings.
    - `value` (required): Value that this filter must match. The contents of this field will differ depending on the endpoint field that you specified for this filter: - `endpoint_id_list`, `dist_name`, `group_name`, `alias`, `hostname`, `username`, `operational_status`: List of strings. - `endpoint_status`: Must contain only the following valid values: `connected`, `disconnected`, `lost`, or `uninstalled`. - `operational_status`: Must contain only the following valid values: `protected`, `partially_protected`, `unprotected`. - `ip_list`, `public_ip_list`: String list of IP addresses. - `platform`: Must contain only the following valid values: `windows`, `linux`, `macos`, `android`, or `ios`. - `isolate`: Must contain only the following valid values: `isolated` or `unisolated`. - `scan_status`: Must contain only the following valid values: `none`, `pending`, `in_progress`, `canceled`, `aborted`, `pending_cancellation`, `success`, or `error`. - `first_seen` and `last_seen`: Integer in timestamp epoch milliseconds. - `cloud_provider`, `cloud_region`, `cloud_provider_account_id`, `cloud_instance_id`, `cloud_id`: List of strings.
      - oneOf:
        - (array of string)
        - (string)
        - (integer)
      - (): Value that this filter must match. The contents of this field will differ depending on the endpoint field that you specified for this filter: - `endpoint_id_list`, `dist_name`, `group_name`, `alias`, `hostname`, `username`, `operational_status`: List of strings. - `endpoint_status`: Must contain only the following valid values: `connected`, `disconnected`, `lost`, or `uninstalled`. - `operational_status`: Must contain only the following valid values: `protected`, `partially_protected`, `unprotected`. - `ip_list`, `public_ip_list`: String list of IP addresses. - `platform`: Must contain only the following valid values: `windows`, `linux`, `macos`, `android`, or `ios`. - `isolate`: Must contain only the following valid values: `isolated` or `unisolated`. - `scan_status`: Must contain only the following valid values: `none`, `pending`, `in_progress`, `canceled`, `aborted`, `pending_cancellation`, `success`, or `error`. - `first_seen` and `last_seen`: Integer in timestamp epoch milliseconds. - `cloud_provider`, `cloud_region`, `cloud_provider_account_id`, `cloud_instance_id`, `cloud_id`: List of strings.
  - `tag` (string): The tag you want to assign.
Responses:
- 200: Successful response
  - (boolean): true=The tag name was assigned successfully.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: x Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Remove Tags

> Remove one or more tags from one or more endpoints.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/tags/agents/remove` (postRemove)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object): A dictionary containing the following API request fields.
  - `filters` (array of object): Array of filter fields.
    - `field` (string, required, enum: endpoint_id_list, endpoint_status, dist_name, ip_list, group_name, platform, alias, isolate, hostname, cloud_provider, cloud_region, cloud_provider_account_id, cloud_instance_id, cloud_id): String that identifies the field the filter is matching. Filters are based on the following keywords: - `endpoint_id_list`: List of endpoint IDs. - `endpoint_status`: Status of the endpoint ID. - `dist_name`: Distribution / Installation Package name. - `ip_list`: List of IP addresses. - `group_name`: Group name the agent belongs to. - `platform`: Platform name. - `alias`: Alias name. - `isolate`: If the endpoint was isolated. - `hostname`: Hostname. - `cloud_provider`: Cloud provider (for example, AWS, GCP, Azure). - `cloud_region`: Cloud region where the endpoint is deployed. - `cloud_provider_account_id`: Cloud provider account ID. - `cloud_instance_id`: Cloud instance ID of the endpoint. - `cloud_id`: Cloud ID of the endpoint.
    - `operator` (string, required, enum: in, gte, lte): String that identifies the comparison operator you want to use for this filter. Valid keywords and values are: `in` - `endpoint_id_list`, `dist_name`, `group_name`, `alias`, `hostname`, `username`: List of strings. - `endpoint_status`: Permitted values are `connected` or `disconnected`. - `ip_list`: List of strings, for example 192.168.5.12. - `platform`: Permitted values are `windows`, `linux`, `macos`, or `android`. - `isolate`: Permitted values are `isolated` or `unisolated`. - `scan_status`: Permitted values are `none`, `pending`, `in_progress`, `canceled`, `aborted`, `pending_cancellation`, `success`, or `error`. `gte` / `lte` - `first_seen` and `last_seen`: Integer in timestamp epoch milliseconds. - `cloud_provider`, `cloud_region`, `cloud_provider_account_id`, `cloud_instance_id`, `cloud_id`: List of strings.
    - `value` (required): Value that this filter must match. The contents of this field will differ depending on the endpoint field that you specified for this filter: - `endpoint_id_list`, `distribution_name`, `hostname`, `alias`, `group_name`: List of strings. - `endpoint_status`: Must contain only the following valid values: `connected` or `disconnected` - `ip_list`: String list of IP addresses. - `platform`: Must contain only the following valid values: `windows`, `linux`, `macos`, or `android`. - `isolate`: Must contain only the following valid values: `isolated` or `unisolated`. - `cloud_provider`, `cloud_region`, `cloud_provider_account_id`, `cloud_instance_id`, `cloud_id`: List of strings.
      - oneOf:
        - (array of string)
        - (string)
        - (integer)
      - (): Value that this filter must match. The contents of this field will differ depending on the endpoint field that you specified for this filter: - `endpoint_id_list`, `distribution_name`, `hostname`, `alias`, `group_name`: List of strings. - `endpoint_status`: Must contain only the following valid values: `connected` or `disconnected` - `ip_list`: String list of IP addresses. - `platform`: Must contain only the following valid values: `windows`, `linux`, `macos`, or `android`. - `isolate`: Must contain only the following valid values: `isolated` or `unisolated`. - `cloud_provider`, `cloud_region`, `cloud_provider_account_id`, `cloud_instance_id`, `cloud_id`: List of strings.
  - `tag` (string): The tag you want to remove.
Responses:
- 200: Successful response
  - (boolean): true=tag name removed successfully.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Get Endpoint

> Gets a list of filtered endpoints.\
> \- The response is concatenated using AND condition (OR is not supported).\
> \- The maximum result set size is 100.\
> \- Offset is the zero-based number of endpoints from the start of the result set.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/endpoints/get_endpoint` (post-public_api-v1-endpoints-get_endpoint)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json): You can send a request to retrieve either all or filtered results.:
- `request_data` (object): A dictionary containing the API request fields. An empty dictionary returns all results.
  - `filters` (array of object): Array of filter fields.
    - `field` (string, required, enum: endpoint_id_list, endpoint_status, dist_name, first_seen, last_seen, ip_list, group_name, platform, alias, isolate, hostname, public_ip_list, cloud_provider, cloud_region, cloud_provider_account_id, cloud_instance_id, cloud_id): Identifies the field the filter is matching. Filters are based on the following keywords: - `endpoint_id_list`: List of endpoint IDs. - `endpoint_status`: Status of the endpoint ID. - `dist_name`: Distribution / Installation Package name. - `first_seen`: When the agent was first seen. - `last_seen`: When the agent was last seen. - `ip_list`: List of IP addresses. - `group_name`: Group name the agent belongs to. - `platform`: Platform name. - `alias`: Alias name. - `isolate`: If the endpoint was isolated. - `hostname`: Host name. - `public_ip_list`: Public IP addresses that correlate to the last IPv4 address from which the XDR agent connected (know as `Last Origin IP`). - `cloud_provider`: Cloud provider (for example, AWS, GCP, Azure). - `cloud_region`: Cloud region where the endpoint is deployed. - `cloud_provider_account_id`: Cloud provider account ID. - `cloud_instance_id`: Cloud instance ID of the endpoint. - `cloud_id`: Cloud ID of the endpoint.
    - `operator` (string, required, enum: in, gte, lte): Identifies the comparison operator you want to use for this filter. Valid keywords and values are: `in` - `endpoint_id_list`, `dist_name`, `group_name`, `alias`, `hostname`, `username`, `public_ip_list`: List of strings. - `endpoint_status`: Permitted values are: `connected`, `disconnected`, `lost`, or `uninstalled` - `ip_list`: List of strings. For example: "192.168.5.12". - `platform`: Permitted values are: `windows`, `linux`, `macos`, `android`. - `isolate`: Permitted values are: `isolated` or `unisolated`. - `scan_status`: Permitted values are: `none`, `pending`, `in_progress`, `canceled`, `aborted`, `pending_cancellation`, `success`, or `error`. `gte` / `lte` - `first_seen` and `last_seen`: Timestamp epoch milliseconds. - `cloud_provider`, `cloud_region`, `cloud_provider_account_id`, `cloud_instance_id`, `cloud_id`: List of strings.
    - `value` (required): Value that this filter must match. Valid keywords: - `endpoint_id_list`, `dist_name`, `group_name`, `alias`, `hostname`, `username`, `public_ip_list`: List of strings. - `endpoint_status`: String. Permitted values are: `connected`, `disconnected`, `lost`, or `uninstalled` - `ip_list`: List of strings. - `platform`: String. Permitted values are: `windows`, `linux`, `macos`, `android`. - `isolate`: String. Permitted values are: `isolated` or `unisolated`. - `scan_status`: String. Permitted values are: `none`, `pending`, `in_progress`, `canceled`, `aborted`, `pending_cancellation`, `success`, or `error`. - `first_seen` and `last_seen`: Integer. Timestamp epoch milliseconds. - `cloud_provider`, `cloud_region`, `cloud_provider_account_id`, `cloud_instance_id`, `cloud_id`: List of strings.
      - oneOf:
        - (string)
        - (integer)
        - (array of string)
      - (): Value that this filter must match. Valid keywords: - `endpoint_id_list`, `dist_name`, `group_name`, `alias`, `hostname`, `username`, `public_ip_list`: List of strings. - `endpoint_status`: String. Permitted values are: `connected`, `disconnected`, `lost`, or `uninstalled` - `ip_list`: List of strings. - `platform`: String. Permitted values are: `windows`, `linux`, `macos`, `android`. - `isolate`: String. Permitted values are: `isolated` or `unisolated`. - `scan_status`: String. Permitted values are: `none`, `pending`, `in_progress`, `canceled`, `aborted`, `pending_cancellation`, `success`, or `error`. - `first_seen` and `last_seen`: Integer. Timestamp epoch milliseconds. - `cloud_provider`, `cloud_region`, `cloud_provider_account_id`, `cloud_instance_id`, `cloud_id`: List of strings.
  - `search_from` (integer): Represents the start offset within the query result set from which you want endpoints returned. Endpoints are returned as a zero-based list. Any endpoint indexed less than this value is not returned in the final result set and defaults to zero.
  - `search_to` (integer): Represents the end offset within the result set after which you do not want endpoints returned. Endpoint in the endpoint list that is indexed higher than this value is not returned in the final results set. Defaults to 100, which returns all endpoints to the end of the list.
  - `sort` (object): Identifies the sort order for the result set.
    - `field` (string, required, default `first_seen`, enum: endpoint_id, first_seen, last_seen): Identifies the field you want to sort by. Case-sensitive.
    - `keyword` (string, required, default `DESC`, enum: ASC, DESC): Whether you want to sort in ascending (`ASC`) or descending (`DESC`) order. Case-sensitive.
Responses:
- 200: OK
  - `reply` (object): JSON object containing the query result.
    - `endpoints` (array of object): A list of endpoints.
      - `active_directory` (string)
      - `alias` (string)
      - `assigned_extensions_policy` (string)
      - `assigned_prevention_policy` (string)
      - `cloud_id` (string): Cloud ID of the endpoint. Returns an empty string if the endpoint is not a cloud agent.
      - `cloud_instance_id` (string): Cloud instance ID of the endpoint. Returns an empty string if the endpoint is not a cloud agent.
      - `cloud_provider` (string): Cloud provider of the endpoint (for example, AWS, GCP, Azure). Returns an empty string if the endpoint is not a cloud agent.
      - `cloud_provider_account_id` (string): Cloud provider account ID associated with the endpoint. Returns an empty string if the endpoint is not a cloud agent.
      - `cloud_region` (string): Cloud region where the endpoint is deployed. Returns an empty string if the endpoint is not a cloud agent.
      - `content_release_timestamp` (integer)
      - `content_status` (string)
      - `content_version` (string)
      - `domain` (string)
      - `endpointTags` (string)
      - `endpoint_id` (string)
      - `endpoint_name` (string)
      - `endpoint_status` (string)
      - `endpoint_type` (string)
      - `endpoint_version` (string)
      - `first_seen` (integer)
      - `group_name` (array of string)
      - `install_date` (integer)
      - `installation_package` (string)
      - `ip` (array of string)
      - `ipv6` (array of object)
      - `is_isolated` (string)
      - `isolated_date` (string)
      - `last_content_update_time` (integer)
      - `last_seen` (integer)
      - `mac_address` (array of string)
      - `operating_system` (string)
      - `operational_status` (string)
      - `operational_status_description` (string)
      - `operational_status_details` (array of object)
        - `reason` (string)
        - `title` (string)
      - `os_type` (string)
      - `os_version` (string)
      - `public_ip` (string)
      - `scan_status` (string)
      - `users` (array of string)
    - `result_count` (integer): Number of endpoints actually returned as result.
    - `total_count` (integer): Number of total results of this filter without paging.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Initiate Forensics Triage

> Initiate forensics triage for the specified agents.\
> \- Maximum of 10 concurrent triage actions at a time.\
> \- Specified agents must have Forensics License enabled.\
> \- Specified agents must be the same OS, Windows or macOS, but not a mixture of both.\
> \- Specified configuration must have type "Online = True".\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/triage_endpoint` (post-public_api-v1-triage_endpoint)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `agent_ids` (array of string, required): List of agents to run forensics triage on.
  - `collector_uuid` (string): UUID of the triage configuration. If none is specified, the default configuration is used for this action.
Responses:
- 200: OK
  - `reply` (object)
    - `group_action_id` (integer): Unique ID for triage action.
    - `successful_agent_ids` (array of string): List of agent IDs that successfully received the triage action.
    - `unsuccessful_agent_ids` (array of object): List of agent IDs that did not successfully receive the triage action.
- 400: Bad Request
- 401: Unauthorized
- 402: Payment Required
- 403: Forbidden
- 500: Internal Server Error

## Delete agent installation packages

> Delete an agent installation package. The distribution ID is required and can be found in the \[Create distributions]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public\_api-v1-distributions-create) API response or in the \*\*Agent Installations\*\* screen in the Cortex Console.\
> \
> \*\*Note: \*\* Once you delete an installation package, it prevents new agents using the package, including VDI, from registering. \
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/distributions/delete` (post-public_api-v1-distributions-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `distribution_id` (string): Installation package distribution ID.
Responses:
- 200: OK
  - `reply` (boolean): Whether the deletion was successful.

## Delete Tags Permanently

> Permanently delete one or more endpoint tags from the system. Tags that are currently assigned to endpoints cannot be deleted. A maximum of 10 tags can be deleted per API call.\
> \
> \*\*Required role:\*\* Admin\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium, or any Cortex XSIAM product with the Cloud Runtime Security or Cloud Posture Security add-ons.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/tags/agents/delete_permanently` (postDeletePermanently)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `reason` (string, minLength 20, maxLength 200): Reason for deleting the tags.
  - `tags` (array of string, required, maxItems 10): List of tag names to permanently delete from the system.
Responses:
- 200: Successful response — tags were permanently deleted from the system.
  - `reply` (object)
    - `message` (string): Success message confirming the tags were deleted.
- 400: Bad Request. The request failed validation or the specified tags could not be deleted.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (string): Additional error context.
    - `err_msg` (string): Error message describing why the tags could not be deleted.
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. Missing required license.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error.
  - `reply`

[shared B0008]

## Downgrade Agents

> Creates a downgrade action that rolls the Cortex XSIAM agent on the specified endpoints back to an earlier version.\
> \
> The target version is defined by an existing distribution, supplied per operating system in \`target\_distribution\_ids\`. You can only downgrade to a version that already exists as a distribution on your tenant. Each endpoint keeps its original endpoint ID, so its history, group membership, and policy assignments are preserved after the downgrade completes.\
> \
> A single request can target up to 2,000 endpoints. On success, the response returns a confirmation message that contains the ID of the created action. Use this action ID to track progress in the Action Center or the Endpoints table.\
> \
> \{% hint style="info" %\}\
> A downgrade always requires a host restart to complete. The earlier agent version is only fully installed after the host reboots. Use \`reboot\_method\` to control whether the restart is triggered automatically or left to the logged-on user.\
> \{% endhint %\}\
> \
> \*\*Supported endpoints\*\*\
> \
> Agent downgrade supports Windows endpoints only. \`target\_distribution\_ids\` accepts the \`windows\` key; a request that names macOS or Linux is rejected with an unsupported OS key error.\
> \
> Both the currently installed agent and the target distribution must be version 9.3.0 or later.\
> \
> \{% hint style="warning" %\}\
> Every endpoint in the request must pass all eligibility checks. If even one endpoint is ineligible, the entire request fails with a 400 error and no endpoint is downgraded. The error states the reason for the failure and identifies the endpoint IDs that did not pass.\
> \{% endhint %\}\
> \
> An endpoint is not eligible for downgrade when any of the following apply:\
> \
> \- The endpoint does not run Windows.\
> \- The endpoint status is not Connected or Disconnected.\
> \- The installed agent or the target version is earlier than 9.3.0.\
> \- The installed agent version is not higher than the target version.\
> \- An upgrade is already in progress on the endpoint.\
> \- A downgrade is already pending or in progress on the endpoint.\
> \- Auto-upgrade is enabled on the agent. Downgrading would trigger an immediate re-upgrade, so disable auto-upgrade in the applicable policy first.\
> \- The agent does not use a standard installation. All VDI installation types are excluded.\
> \- The target version is not available for the endpoint's operating system.\
> \- A content freeze is in place with a content version that is not valid for the downgrade sequence.\
> \- The request crosses release tracks. A Critical Environment (CE) agent can only be downgraded to a CE version, and a regular agent can only be downgraded to a regular version.\
> \- The endpoint ID does not exist on the tenant.\
> \
> \*\*Target distribution requirements\*\*\
> \
> Each distribution referenced in \`target\_distribution\_ids\` must exist on the tenant and match the operating system key that it is mapped to. The distribution must also be a standalone installer that is enabled, not deleted, in a completed status, and not past end of life.\
> \
> \*\*Availability\*\*\
> \
> The API is not available on Cortex XSIAM high availability secondary tenants.\
> \
> \*\*Required permissions:\*\* Agent Management action permission.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/endpoints/downgrade` (postDowngradeAgents)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Downgrade request containing the target endpoint IDs, the distribution to downgrade into per operating system, the reboot method, and an optional maintenance window.:
- `request_data` (object, required): A dictionary containing the API request fields.
  - `endpoint_ids` (array of string, required, minItems 1, maxItems 2000): List of endpoint IDs to downgrade. A single action can target up to 2,000 endpoints.
  - `reboot_method` (string, required, enum: automatic, manual): How the host restarts once the downgrade is ready to complete. Use `manual` to let the logged-on user restart the host at their convenience, or `automatic` to prompt the user and reboot after a short countdown.
  - `target_distribution_ids` (object, required): Dictionary mapping an operating system to the GUID of the distribution to downgrade into. The distribution defines the exact agent version that is installed, and it must match the operating system key that it is mapped to. Only the `windows` key is supported.
    - (any key: string): GUID of the target distribution.
  - `timeframe_window` (object): Optional maintenance window that limits when the downgrade may run. When omitted, the downgrade may run at any time. If you provide either `start_time` or `end_time`, you must provide both, and the two times must be at least two hours apart.
    - `days` (array of string): Days of the week on which the downgrade may run (for example, `Monday`, `Wednesday`).
    - `end_time` (string, pattern `^([01]\d|2[0-3]):([0-5]\d)$`): End of the maintenance window, in 24-hour `HH:MM` format. Required when `start_time` is provided. The window must be at least two hours long.
    - `start_time` (string, pattern `^([01]\d|2[0-3]):([0-5]\d)$`): Start of the maintenance window, in 24-hour `HH:MM` format. Required when `end_time` is provided. The window must be at least two hours long.
Responses:
- 200: The downgrade action was created. The response is a confirmation message that contains the ID of the created action.
  - `reply` (string): Confirmation message that contains the numeric ID of the created downgrade action. Use this action ID to track the action in the Action Center or the Endpoints table.
- 400: Bad Request. The request contains an unknown field, names an unsupported OS key, references an endpoint ID or distribution ID that does not exist, references a distribution that does not match its OS key or is not a valid downgrade target, or includes at least one endpoint that fails an eligibility check. A single ineligible endpoint fails the whole request, and no endpoint is downgraded. The error states the reason for the failure and identifies the endpoint IDs that did not pass.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API, or the agent downgrade feature is not enabled on the tenant.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Upgrade Agents

> Creates an upgrade action for the specified endpoints to upgrade their agents to the target versions.\
> \
> You can specify target versions per operating system and optionally define a timeframe window for the upgrade.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium, or any Cortex XSIAM product with the Cloud Runtime Security or Cloud Posture Security add-ons.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/endpoints/upgrade` (postUpgradeAgents)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json): Upgrade request containing endpoint IDs, target versions per OS, and an optional upgrade timeframe window.:
- `request_data` (object, required): A dictionary containing the API request fields.
  - `endpoint_ids` (array of string, required, minItems 1): List of endpoint IDs to upgrade.
  - `target_versions` (object, required): Dictionary mapping OS types to target agent versions. Valid keys: `windows`, `linux`, `macos`.
    - (any key: string)
  - `upgrade_timeframe_window` (object): Optional timeframe window to schedule the upgrade.
    - `upgrade_timeframe_days` (array of string): Days of the week for the upgrade timeframe (for example, `Monday`, `Wednesday`).
    - `upgrade_timeframe_end_time` (string, pattern `^([01]\d|2[0-3]):([0-5]\d)$`): End time in 24-hour `HH:MM` format.
    - `upgrade_timeframe_start_time` (string, pattern `^([01]\d|2[0-3]):([0-5]\d)$`): Start time in 24-hour `HH:MM` format.
Responses:
- 200: Successful response
  - `reply` (object): JSON object containing the upgrade action result.
    - `details` (array of string): Detailed eligibility or error messages per OS type.
    - `summary` (string): A summary message of the operation result.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Get endpoint security profiles

> Returns a list of endpoint security profiles of the requested type.\
> Optionally filters by a list of profile IDs.\
> \
> \*\*Required permission:\*\* \`profiles\_view\`\
> \
> \
> \*\*Notes\*\*: \
> \- File-Integrity-Monitoring (FIM) extension profiles are omitted when FIM is disabled for the profile's OS type.\
> \- \`is\_in\_user\_scope\` and \`at\_risk\` are removed from every profile object before the response is returned.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/endpoints/get_profiles` (getProfiles)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (`GetProfilesRequestData`, required)
Responses:
- 200: OK. Profiles retrieved successfully
  - `GetProfilesResponse`
- 400: Bad request. Possible causes: - `type` field is missing (`TypeIsMandatory`) - `type` value is not `prevention` or `extension` (`TypeNotSupported`) - `profile_ids` is provided but is not a list (`ProfileIDsMustBeAList`) - Any internal error during profile retrieval (`GeneralError`)
  - `reply` (object)
    - `err_code` (integer): HTTP-equivalent error code
    - `err_extra` (string): Human-readable detail explaining the specific error
    - `err_msg` (string): Short error category string
- 401: Unauthorized – missing or invalid API-key headers
  - `reply` (object)
    - `err_code` (integer): HTTP-equivalent error code
    - `err_extra` (string): Human-readable detail explaining the specific error
    - `err_msg` (string): Short error category string
- 403: Forbidden. Possible causes: - The API Key does not have the `profiles_view` permission - The feature flag `ALPHAFEATURES_PUBLIC_API_GET_POLICIES` is disabled - The tenant is a secondary HA replica
  - `reply` (object)
    - `err_code` (integer): HTTP-equivalent error code
    - `err_extra` (string): Human-readable detail explaining the specific error
    - `err_msg` (string): Short error category string
- 500: Internal Server Error

Schemas:
- `GetProfilesRequestData` (object): Parameters for the `get_profiles` call
  - Parameters for the `get_profiles` call
  - `profile_ids` (array of integer int64): Optional list of profile IDs to filter by. When omitted or `null`, all profiles of the requested type are returned. When provided, only profiles whose `id` is in this list are returned. Must be a JSON array; passing a non-array value yields HTTP 400.
  - `type` (string, required, enum: prevention, extension): The category of profiles to retrieve. - `prevention` – standard endpoint prevention profiles managed by `ProfilesService` (malware, exploit, restrictions, agent-settings, exceptions, etc.) - `extension` – device-control and host-firewall profiles managed by `DeviceControlProfilesService`
- `GetProfilesResponse` (object): Successful response envelope
  - Successful response envelope
  - `reply` (array of `ProfileObject`): List of matching profile objects.
- `ProfileObject` (object): A single endpoint security profile. **Note**: The fields `is_in_user_scope` and `at_risk` exist in the internal data model but are **always stripped** before the API response is returned and will never appear in the output.
  - A single endpoint security profile. **Note**: The fields `is_in_user_scope` and `at_risk` exist in the internal data model but are **always stripped** before the API response is returned and will never appear in the output.
  - `associated_targets` (array of string): Human-readable list of policy rule targets (endpoint groups, tags, and so on.) that reference this profile, rendered as UI-friendly strings. `null` when the profile is not referenced by any policy rule.
  - `created_by` (string): Internal identifier (email or system name) of the creator
  - `created_by_pretty` (string): Display name of the creator
  - `creation_time` (integer int64): Profile creation timestamp in Unix epoch milliseconds
  - `description` (string): Optional free-text description of the profile
  - `id` (integer int64): Internal numeric profile ID
  - `is_default` (boolean): Whether this is the system-managed default profile for its type and OS
  - `is_disabled` (boolean): Whether this profile is currently disabled
  - `is_global` (boolean): Whether this profile is a global (cross-tenant) profile
  - `modification_time` (integer int64): Last modification timestamp in Unix epoch milliseconds
  - `modified_by` (string): Internal identifier of the last modifier
  - `modified_by_pretty` (string): Display name of the last modifier
  - `modules` (object): JSON object containing the profile's security module configuration. The schema varies by `type` and `platform`. Common top-level keys are module names (for example, `malware`, `exploit`, `agent_settings`), each containing mode and sub-option settings.
  - `name` (string): Human-readable profile name.
  - `type` (string, enum: AGENT_OS_WINDOWS, AGENT_OS_MAC, AGENT_OS_LINUX, AGENT_OS_ANDROID, AGENT_OS_IOS, AGENT_OS_CAAS_LINUX, AGENT_OS_SERVERLESS): Target operating system
  - `usage_count` (integer int32): Number of policy rules that reference this profile
  - `uuid` (string): Globally unique profile identifier (UUID v4)

## Get Legacy Exceptions Modules

> Get a list of supported legacy exception modules available in the tenant. Each module entry includes its \`module\_id\`, supported \`platforms\`, and the \`conditions\_definition\` schema that must be used when creating or editing a legacy exception rule for that module.\
> \
> \*\*Note\*\*: No request body required. Send an empty body.\
>

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/legacy_exceptions/get_modules` (get_legacy_exceptions_modules)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- (object)
Responses:
- 200: OK
  - `reply` (array of object)
    - `conditions_definition` (object): Schema definition for the `conditions` object required when creating or editing a legacy exception rule for this module. Each key is a condition field name, and its value describes the expected schema and a human-readable description.
      - `remoteIpsWhitelist` (object)
        - `description` (string): Human-readable description of the condition field.
        - `schema` (object)
          - `items` (object)
            - `type` (string)
          - `minItems` (integer)
          - `type` (string)
    - `label` (string): Label describing what the exception allow-lists (for example, "Files / Folders in Allow List").
    - `module_id` (integer): Unique numeric identifier for the module. Use as the `module` field in add/edit requests.
    - `platforms` (array of string): List of platforms this module supports. Only use these platforms in add/edit requests for this module.
    - `pretty_name` (string): Full display name including profile type category
    - `profile_type` (string): Category of the protection profile this module belongs to.
    - `title` (string): Short title of the module.
- 400: Bad Request. Invalid Input.
- 401: Unauthorized access. User does not have the required license type to run this API.
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
- 500: Internal Server Error.

## Fetch Legacy Exception Rules

> Retrieves a paginated list of Legacy Exception rules for agents based on optional filters and sorting criteria.\
> \
> This endpoint allows you to:\
> \- Retrieve all rules or filter by specific criteria\
> \- Sort results by any field in ascending or descending order\
> \- Paginate through large result sets\
> \- Get total count and filtered count of rules

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/legacy_exceptions/fetch` (get_legacy_exceptions)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `GetLegacyExceptionDataRequest`
Responses:
- 200: OK
  - `GetPublicLegacyExceptionResponse`
- 400: Bad Request
  - `reply` (object)
    - `err_code` (integer): HTTP error code.
    - `err_extra` (string): Detailed error information describing the specific validation failures.
    - `err_msg` (string): High-level error message

Schemas:
- `GetLegacyExceptionDataRequest` (object): Request body containing pagination, sorting, and filtering parameters for fetching legacy exception rules.
  - Request body containing pagination, sorting, and filtering parameters for fetching legacy exception rules.
  - `request_data` (object, required): Request body containing pagination, sorting, and filtering parameters.
    - `filters` (array of object): List of filter conditions. Multiple filters are combined with AND logic.
      - `field` (string, required): The field name to filter on. For example, `id`, `rule_name`, `platform`, `status`, `created_by`, `user_email`, `module` and `profile_ids`.
      - `operator` (string, required): The comparison operator. Most fields support `eq` operator. The `module` and `profile_ids` fields support `in` operator.
      - `value` (required): The value to compare against. Type should match the field type. Can be a string or number depending on the operator. **Examples:** * If the `field` is `status`, the `value` can be `ENABLED` or `DISABLED` * If the `field` is `platform`, the `value` can be a string such as `Windows`, `macOS`, or `Linux`
        - oneOf:
          - (string)
          - (integer)
        - (): The value to compare against. Type should match the field type. Can be a string or number depending on the operator. **Examples:** * If the `field` is `status`, the `value` can be `ENABLED` or `DISABLED` * If the `field` is `platform`, the `value` can be a string such as `Windows`, `macOS`, or `Linux`
    - `search_from` (integer, minimum 0, default `0`): Starting index for pagination (zero-based). Defines the offset from which to begin returning results.
    - `search_to` (integer, minimum 1, default `100`): Ending index for pagination (exclusive). Defines the maximum number of results to return (search_to - search_from).
    - `sort` (object): Defines sorting criteria for query results.
      - `field` (string, required): Field name to sort by. For example, `id`, `rule_name`, `platform`, `modification_time`, `status`, and `user_email`.
      - `keyword` (string, required, enum: asc, desc): Determines the sort order.
- `GetPublicLegacyExceptionResponse` (object) Get Legacy Exception Response.: A legacy exception record as returned by the fetch API.
  - A legacy exception record as returned by the fetch API.
  - `reply` (object)
    - `DATA` (array of object)
      - `associated_targets` (array of string): Describes the endpoint targeting scope of the exception.
      - `conditions` (string): Human-readable string representation of the exception conditions. This is a display string only.
      - `created_by` (string): Name of the user or API Key that created the legacy exception rule. **Note**: API-created exception rules show as "Public API - <key_id>".
      - `description` (string): Optional description of the exception rule.
      - `generating_alert_id` (): ID of the alert that generated this exception, if applicable.
      - `id` (string): Unique identifier of the legacy exception rule.
      - `is_in_user_scope` (boolean): Whether the exception is within the current user's RBAC scope.
      - `modification_time` (integer): Unix timestamp in milliseconds of the last modification.
      - `module` (integer): Numeric ID of the protection module this exception applies to.
      - `module_name` (string): Name of the protection module.
      - `platform` (string): Target platform for the exception rule.
      - `profile_ids` (array of integer): List of prevention profile IDs this exception is scoped to. Empty array `[]` indicates a GLOBAL scope exception.
      - `rule_name` (string): Name of the legacy exception rule.
      - `status` (string): Indicates the current status of the rule.
      - `user_email` (string): Email of the user who created the exception. **Note**: API-created exceptions show `n/a`.
    - `FILTER_COUNT` (integer): The number of rules returned in the current response after applying filters.
    - `TOTAL_COUNT` (integer): The total number of rules available that match the filter criteria, regardless of pagination.

## Add Legacy Exception Rule

> Create a new legacy exception rule.\
> \
> \*\*Prerequisites:\*\*\
> \- Use \[Get Legacy Exceptions Modules]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public\_api-v1-legacy\_exceptions-get\_modules) API to discover available \`module\` IDs, supported \`platforms\`, and the required \`conditions\` structure.\
> \- Use \[Get Profiles]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public\_api-v1-endpoints-get\_profiles) to discover existing profile IDs to pass as \`profile\_ids\`.\
> \- New profiles can be created via \[Add Prevention Profile]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public\_api-v1-profiles-prevention-add).

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/legacy_exceptions/add` (add_legacy_exception)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (`AddLegacyExceptionDataRequest`, required)
Responses:
- 200: OK
  - `reply` (string): The ID of the newly created legacy exception rule.

Schemas:
- `AddLegacyExceptionDataRequest` (object): Request body for creating a legacy exception rule.
  - Request body for creating a legacy exception rule.
  - `conditions` (object, required): The conditions structure depends on the chosen `module`. Use [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint to get the `conditions_definition` for each module.
  - `description` (string): Optional description of the exception rule.
  - `module` (integer, required, minimum 1): Numeric ID of the protection module to create the exception for. Get valid module IDs from [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint.
  - `name` (string, required, minLength 1, maxLength 128): Name for the legacy exception rule.
  - `platform` (string, required): Target platform for the exception. Must be one of the platforms supported by the chosen module (see [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint response).
  - `profile_ids` (array of integer, required): List of prevention profile IDs this exception rule applies to. Use [Get Profiles](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-endpoints-get_profiles) endpoint to find existing profile IDs. - For `scope: PROFILE`: provide one or more profile IDs (e.g. `[29]`) - For `scope: GLOBAL`: must be an empty array `[]`
  - `scope` (string, required): Scope of the exception: - `PROFILE` — exception applies to specific prevention profiles listed in `profile_ids` - `GLOBAL` — exception applies globally; `profile_ids` must be `[]` and the module must be an **Exception**-type module
  - `status` (string, required): Status of the rule. Allowed values: `ENABLED` or `DISABLED`.

## Edit Legacy Exception Rule

> Update an existing legacy exception rule.\
> \
> \*\*Prerequisites:\*\*\
> \
> To get the required fields:\
> \- Use \[Get Legacy Exceptions]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public\_api-v1-legacy\_exceptions-fetch) to retrieve existing exception details.\
> \- The \`id\` field in the fetch API response corresponds to \`exception\_id\` in this request.\
> \- The \`rule\_name\` field in the fetch API response corresponds to \`name\` in this request.\
> \- The \`scope\` field is not returned by the fetch API. Use \`"PROFILE"\` if \`profile\_ids\` is non-empty in the fetch response; use \`"GLOBAL"\` if \`profile\_ids\` is \`\[]\`.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/legacy_exceptions/edit` (edit_legacy_exception)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (`EditLegacyExceptionDataRequest`, required)
Responses:
- 200: OK
  - `reply` (string): The ID of the edited legacy exception rule.

Schemas:
- `EditLegacyExceptionDataRequest` (object): Request body for editing or updating an existing legacy exception rule.
  - Request body for editing or updating an existing legacy exception rule.
  - `exception_id` (string, required): The ID of the legacy exception to edit. Corresponds to the `id` field returned by the fetch API.
  - `update_data` (object, required)
    - `conditions` (object, required): The conditions structure depends on the chosen `module`. Use [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint to get the `conditions_definition` for each module.
    - `description` (string): Optional description of the exception rule.
    - `module` (integer, required): Numeric ID of the protection module to create the exception for. Get valid module IDs from [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint.
    - `name` (string, required): Name for the legacy exception rule.
    - `platform` (string, required): Target platform for the exception. Must be one of the platforms supported by the chosen module (see [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint response).
    - `profile_ids` (array of integer, required): List of prevention profile IDs this exception rule applies to. Use [Get Profiles](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-endpoints-get_profiles) endpoint to find existing profile IDs. - For `scope: PROFILE`: provide one or more profile IDs (e.g. `[29]`) - For `scope: GLOBAL`: must be an empty array `[]`
    - `scope` (string, required): Scope of the exception: - `PROFILE` — exception applies to specific prevention profiles listed in `profile_ids` - `GLOBAL` — exception applies globally; `profile_ids` must be `[]` and the module must be an **Exception**-type module
    - `status` (string, required): Status of the rule. Allowed values: `ENABLED` or `DISABLED`.

## Delete Legacy Exception Rules

> Deletes one or more legacy exception rules by their IDs.\
> \
> Use \[Get Legacy Exceptions]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public\_api-v1-legacy\_exceptions-fetch) endpoint to retrieve the \`id\` values of the exceptions you want to delete.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/legacy_exceptions/delete` (delete_legacy_exceptions)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `exception_ids` (array of string, required, minItems 1): List of legacy exception IDs to delete. Corresponds to the `id` field returned by the fetch API.
Responses:
- 200: OK
  - `reply` (integer): The number of successfully deleted legacy exception rules.

## Get Prevention Profile Modules

> Retrieve a list of modules supported for a specific prevention profile type and platform.\
> \
> Use this endpoint to identify the available modules for the specified platform and prevention profile type. Review the returned module schemas to understand their properties, constraints, and configuration requirements. Use the module \`id\` and schemas to build valid request payloads for the \*\*Add Prevention Profile\*\* (\`/public\_api/v1/profiles/prevention/add/\`) and \*\*Edit Prevention Profile\*\* (\`/public\_api/v1/profiles/prevention/edit\`) endpoints.\
> \
> \*\*Required role\*\*: Any role with the Agent Profiles set to \*\*View\*\* (\`profiles\_view\`).\
> \
> \*\*Required License\*\*: XSIAM Premium, XSIAM Enterprise Plus, or XSIAM Enterprise. Not available with the XSIAM NG (SIEM-only) license.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/profiles/prevention/get_modules` (get_prevention_modules)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (`GetModulesRequest`, required)
Responses:
- 200: The modules available for the requested profile type, platform and agent type.
  - `reply` (array of `PublicModule`)
- 400: Bad Request. Invalid Input.
  - `ErrorReply`
- 401: Unauthorized access.
  - `ErrorReply`
- 402: License error
  - `reply` (object): Contains the license error response details returned by the API.
    - `err_code` (integer): The error code identifying the specific error.
    - `err_msg` (string): Human-readable message describing the error.

Schemas:
- `GetModulesRequest` (object)
  - `agent_type` (`AgentType`)
  - `platform` (`Platform`, required)
  - `profile_type` (`ProfileType`, required)
- `PublicModule` (object)
  - `agent_type` (string, enum: standard, targeted, cloud_optimized): The agent type this module entry belongs to. `standard` when no `agent_type` was sent in the request.
  - `id` (string): Module ID, used as the key in the module maps on add / edit.
  - `platform` (string): The platform this module is available on.
  - `pretty_name` (string): Human-readable display name for the module.
  - `profile_type` (string): The profile type this module belongs to.
  - `schema` (object): JSON schema that the module's settings must match. Defines properties, constraints, and requirements.
- `ErrorReply` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (string): The specific reason.
    - `err_msg` (string): Additional context or specific reason for the error.
- `AgentType` (string, enum: targeted, cloud_optimized, standard): Optional. When provided, returns only modules supported by that agent type. - `standard`: Returns the full-featured modules supported by the agent. - `targeted`: Returns the modules supported by the Targeted agent type - `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only). Note: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.
  - (string, enum: targeted, cloud_optimized, standard): Optional. When provided, returns only modules supported by that agent type. - `standard`: Returns the full-featured modules supported by the agent. - `targeted`: Returns the modules supported by the Targeted agent type - `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only). Note: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.
- `Platform` (string, enum: windows, linux, macos, android, ios, caas): The operating system platform to which the profile applies.
  - (string, enum: windows, linux, macos, android, ios, caas): The operating system platform to which the profile applies.
- `ProfileType` (string, enum: Exploit, Malware, Restrictions, Agent Settings): The profile type.
  - (string, enum: Exploit, Malware, Restrictions, Agent Settings): The profile type.

## Add Prevention Profile

> Create a new prevention profile with specified configuration.\
> \
> \*\*Request rules\*\*:\
> \
> \- At least one of \`modules\`, \`targeted\_modules\`, \`cloud\_optimized\_modules\` is required.\
> \- Each module map provided must include all modules available for that map, as returned by the \`/public\_api/v1/profiles/prevention/get\_modules\` API. If any modules are missing, the request fails, and the error response identifies the missing modules.\
> \- A module the agent type does not support fails the request.\
> \- Do not provide an empty map ({}). Omit the field if it is not needed.\
> \- If an agent type is not specified, the profile is created using the tenant's default configuration for that agent type.\
> \
> \*\*Required role\*\*: Any role with the Agent Profiles set to \*\*View\*\*/ \*\*Edit\*\* (\`profiles\_action\`).\
> \
> \*\*Required License\*\*: XSIAM Premium, XSIAM Enterprise Plus, or XSIAM Enterprise. Not available with the XSIAM NG (SIEM-only) license.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/profiles/prevention/add` (add_prevention_profile)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (`AddProfileRequest`, required)
Responses:
- 200: The ID of the new profile.
  - `reply` (integer): ID of the new profile.
- 400: Bad Request. Invalid Input.
  - `ErrorReply`
- 401: Unauthorized access.
  - `ErrorReply`
- 402: License errors
  - `reply` (object): Contains the license error response details returned by the API. For example, `<license name>` license is required for this API
    - `err_code` (integer): The error code identifying the specific error.
    - `err_msg` (string): Human-readable message describing the error.

Schemas:
- `AddProfileRequest` (object)
  - `cloud_optimized_modules` (): Cloud-Optimized module settings. Must be complete when sent.
    - allOf:
      - `ModuleMap`
    - (): Cloud-Optimized module settings. Must be complete when sent.
  - `description` (string): Optional profile description.
  - `modules` (): Optional. Standard module settings. Must be complete when sent. If omitted, the tenant's default standard settings are used.
    - allOf:
      - `ModuleMap`
    - (): Optional. Standard module settings. Must be complete when sent. If omitted, the tenant's default standard settings are used.
  - `name` (string, required, minLength 1, maxLength 600): Profile name. Must be unique for the platform and profile type.
  - `platform` (`Platform`, required)
  - `profile_type` (`ProfileType`, required)
  - `targeted_modules` (): Targeted module settings. Must be complete when sent.
    - allOf:
      - `ModuleMap`
    - (): Targeted module settings. Must be complete when sent.
- `ErrorReply` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (string): The specific reason.
    - `err_msg` (string): Additional context or specific reason for the error.
- `ModuleMap` (object): Module settings keyed by module ID. Each value must match that module's `schema` from `get_modules`.
  - (any key: object)
  - (object): Module settings keyed by module ID. Each value must match that module's `schema` from `get_modules`.
- `Platform` (string, enum: windows, linux, macos, android, ios, caas): The operating system platform to which the profile applies.
  - (string, enum: windows, linux, macos, android, ios, caas): The operating system platform to which the profile applies.
- `ProfileType` (string, enum: Exploit, Malware, Restrictions, Agent Settings): The profile type.
  - (string, enum: Exploit, Malware, Restrictions, Agent Settings): The profile type.

## Add Signer CN to Allowlist

> Add one or more signer common names to the allowlist of a specific Windows malware prevention profile. This endpoint only works on Windows Malware profiles.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/profiles/add_signer_cn_to_allowlist` (add_signer_cn_to_allowlist)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (object)
  - `profile_name` (string, required, maxLength 600): The name of the Windows malware prevention profile. Cannot be 'Default'.
  - `signers` (required): A single signer CN string or a list of signer CN strings to add. Total signers cap is 1000.
    - oneOf:
      - (string, maxLength 600)
      - (array of string, maxItems 1000, items maxLength 600)
    - (): A single signer CN string or a list of signer CN strings to add. Total signers cap is 1000.
Responses:
- 200: Successful response
  - `reply` (object)
- 400: Bad Request. Invalid Input.
- 401: Unauthorized access. User does not have the required license type to run this API.
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
- 500: Internal Server Error.

## Edit Prevention Profile

> Updates the configuration of an existing prevention profile.\
> \
> \*\*Note:\*\* Default profiles cannot be edited.\
> \
> \*\*Required rules:\*\*\
> \- At least one field in \`update\_data\` must be provided: \`name\`, \`description\`, \`modules\`, \`targeted\_modules\`, or \`cloud\_optimized\_modules\`\
> \- If modules is provided, it must include all modules available for the profile, as returned by the \`/public\_api/v1/profiles/prevention/get\_modules\` API. If any modules are missing, the request fails, and the error response identifies the missing modules.\
> \- Any field omitted from \`update\_data\` retains its existing value in the profile.\
> \- Do not provide an empty map ({}) for modules. Omit the field if no module configuration changes are required.\
> \
> \*\*Required role\*\*: Any role with the \*\*Agent Profiles\*\* set to \*\*View/ Edit\*\* (\`profiles\_action\`).\
> \
> \*\*Required License\*\*: XSIAM Premium, XSIAM Enterprise Plus, or XSIAM Enterprise. Not available with the XSIAM NG (SIEM-only) license.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/profiles/prevention/edit` (edit_prevention_profile)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (`EditProfileRequest`, required)
Responses:
- 200: The profile was updated.
  - `reply` (boolean)
- 400: Bad Request. Invalid Input.
  - `ErrorReply`
- 401: Unauthorized access.
  - `ErrorReply`
- 402: License error
  - `reply` (object): Contains the license error response details returned by the API. For example, `<license name>` license is required for this API
    - `err_code` (integer): The error code identifying the specific error.
    - `err_msg` (string): Human-readable message describing the error.

Schemas:
- `EditProfileRequest` (object)
  - `profile_id` (integer, required): The unique identifier of the profile to update.
  - `update_data` (object, required): At least one field must be provided.
    - `cloud_optimized_modules` (): Cloud-Optimized module settings. Must be complete when sent.
      - allOf:
        - `ModuleMap`
      - (): Cloud-Optimized module settings. Must be complete when sent.
    - `description` (string): Profile description.
    - `modules` (): Standard module settings. Must be complete when sent.
      - allOf:
        - `ModuleMap`
      - (): Standard module settings. Must be complete when sent.
    - `name` (string, minLength 1, maxLength 600): Profile name.
    - `targeted_modules` (): Targeted module settings. Must be complete when sent.
      - allOf:
        - `ModuleMap`
      - (): Targeted module settings. Must be complete when sent.
- `ErrorReply` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (string): The specific reason.
    - `err_msg` (string): Additional context or specific reason for the error.
- `ModuleMap` (object): Module settings keyed by module ID. Each value must match that module's `schema` from `get_modules`.
  - (any key: object)
  - (object): Module settings keyed by module ID. Each value must match that module's `schema` from `get_modules`.

## Edit prevention policy rules

> Updates one or more prevention policy rules. Each item in \`edit\_requests\` specifies a rule by its 32-character hexadecimal UUID and includes the fields to modify. Only explicitly provided (non-null) fields are updated; all others remain unchanged.\
> \
> \*\*Constraints\*\*\
> \- The default (catch-all) rule (\`is\_any = true\`) cannot be modified for \`name\`, \`description\`, or \`target\_filter\`.\
> \- Profile IDs must exist, correspond to the correct profile type (exploit, malware, restrictions, agent\_settings, or exceptions), and match the OS platform of the target rule.\
> \- Updates are applied atomically. If the policy has been modified since it was last retrieved, the request fails with a \`409 Conflict\` error due to stale data.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/policies/prevention/edit` (editPreventionPolicy)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `EditPreventionPolicyRequest`
Responses:
- 200: All requested edits were applied successfully.
  - `SuccessResponse`
- 400: Bad request. Possible causes include: - Missing required parameters (for example, `edit_requests` or `id`). - Invalid field values (for example, incorrect type or empty string). - Invalid `target_filter` structure. - Unsupported filter field. - Invalid operator for the specified filter field. - Invalid value for the specified filter field. - Attempt to modify metadata or `target_filter` of the default (catch-all) rule. - Profile type does not match the expected type for the slot. - Profile OS does not match the rule's platform.
  - `ErrorResponse`
- 404: A referenced rule ID or profile ID was not found.
  - `ErrorResponse`
- 409: Stale data conflict. The policy was modified by another actor since it was last read. Retry the operation.
  - `ErrorResponse`
- 500: Internal server error. The policy update failed for an unexpected reason, or the saved policy failed internal validation.
  - `ErrorResponse`

Schemas:
- `EditPreventionPolicyRequest` (object)
  - `request_data` (`EditPreventionPolicyRequestData`, required)
- `SuccessResponse` (object)
  - `reply` (boolean): Always `true` on success.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.
- `EditPreventionPolicyRequestData` (object)
  - `edit_requests` (array of `PreventionPolicyEditParameters`, required, minItems 1): List of policy rule edits to apply. All edits are validated before any change is persisted.
- `PolicyAndFilter` (object)
  - `AND` (array of `SearchCondition`, required, minItems 1): List of search condition objects (all must match).
- `PolicyOrFilter` (object)
  - `OR` (array of `PolicyAndFilter`, required, minItems 2): List of AND-groups (at least two). The rule matches if any group matches.
- `PreventionPolicyEditParameters` (object)
  - `agent_settings_id` (integer): ID of the **Agent Settings** profile to assign to this rule. The profile must exist, be of type `AGENT_SETTINGS`, and match the rule's OS platform.
  - `description` (string): New description for the rule. Must be a string (may be empty only if the field is omitted entirely; an explicit empty string is rejected). Cannot be set on the default rule.
  - `exceptions_id` (integer): ID of the **Exceptions** profile to assign to this rule. The profile must exist, be of type `EXCEPTIONS`, and match the rule's OS platform.
  - `exploit_id` (integer): ID of the **Exploit** profile to assign to this rule. The profile must exist, be of type `EXPLOIT`, and match the rule's OS platform.
  - `id` (string, required, minLength 32, maxLength 32, pattern `^[0-9a-fA-F]{32}$`): 32-character hexadecimal UUID of the prevention policy rule to edit. Must be an existing rule ID.
  - `malware_id` (integer): ID of the **Malware** profile to assign to this rule. The profile must exist, be of type `MALWARE`, and match the rule's OS platform.
  - `name` (string, minLength 1): New display name for the rule. Must be a non-empty string. Cannot be set on the default (catch-all) rule.
  - `restrictions_id` (integer): ID of the **Restrictions** profile to assign to this rule. The profile must exist, be of type `RESTRICTIONS`, and match the rule's OS platform.
  - `target_filter` (object): Replaces the rule's target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.
    - allOf:
      - `TargetFilter`
    - (object): Replaces the rule's target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.
- `SearchCondition` (object)
  - `field` (string, required): The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.
  - `operator` (string, required): Comparison operator. Valid operators depend on the field: - `agent_type`: `EQ`, `NEQ` - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`) - `tags`: string or list operators
  - `value` (required): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
- `TargetFilter` (object): Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/cortex-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/cortex-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - `filterData` (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.
    - oneOf:
      - `PolicyAndFilter`
      - `PolicyOrFilter`
    - (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.

## Retrieve content management settings

> Returns the current content management settings configured for agents in your organization, including bandwidth control allocation and minor content version update settings. Use this endpoint to view the bandwidth limits configured for content distribution and determine whether minor content updates are enabled for enhanced threat protection.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/content_management` (getContentManagement)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Successful response containing the current content management configuration.
  - `ContentManagementResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `ContentManagementResponse` (object): Current content management configuration settings.
  - Current content management configuration settings.
  - `reply` (object)
    - `bandwidth_in_mbps` (integer): The current maximum bandwidth in Mbps allocated for content downloads.
    - `enable_bandwidth_control` (boolean): Indicates whether bandwidth control is currently enabled for agent network consumption during content updates and package downloads.
    - `enable_minor_content_version_updates` (boolean): Indicates whether automatic minor content updates between major content releases are enabled.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Update content management settings

> Updates the content management settings for agents in your organization, including bandwidth control allocation and minor content version update settings. Configure the maximum bandwidth allocated for content distribution between 20 and 10000 Mbps to control agent network consumption. You can also enable or disable minor content version updates to control how frequently agents receive incremental threat protection updates between major content releases.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/content_management/set` (setContentManagement)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Content management configuration settings to update.:
- `SetContentManagementRequest`
Responses:
- 200: Successful response indicating the configuration was updated.
  - `BaseResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid, or the API key has a restricted scope. This operation requires access to all endpoints.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `SetContentManagementRequest` (object): Request payload for updating agent content management settings.
  - Request payload for updating agent content management settings.
  - `request_data` (object)
    - `bandwidth_in_mbps` (integer, required, minimum 20, maximum 10000): Defines the maximum bandwidth allocated for agent content downloads in megabits per second (Mbps). Must be between 20 and 10000 Mbps.
    - `enable_bandwidth_control` (boolean, required): Enables bandwidth control for the agent network consumption during content updates and package downloads.
    - `enable_minor_content_version_updates` (boolean, required): Enables delivery of minor content updates between major content releases. When `true`, the agents receive more frequent content updates to improve their ability to protect against emerging threats. When `false`, agents receive updates only during major content releases.
- `BaseResponse` (object): Response returned when a configuration update succeeds. A `200` status indicates success.
  - Response returned when a configuration update succeeds. A `200` status indicates success.
  - `reply` (object): Always `null` for configuration update operations.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Retrieve agent status configurations

> Returns the current agent status configurations for the tenant such as license revocation and deletion settings. This configuration applies to standard endpoints only and does not impact the VDI or Temporary Session agents.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/agent_status` (getAgentStatus)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Successful response containing the current agent status configuration.
  - `AgentStatusResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `AgentStatusResponse` (object): Current agent status timeout configuration.
  - Current agent status timeout configuration.
  - `reply` (object)
    - `agent_deletion_retention` (integer): Indicates the number of days to retain agent data before deletion from the Cortex database after loss of connection.
    - `license_revocation_after_lost_connection` (integer): Indicates the current number of days after which the license is revoked when an agent loses connection to Cortex.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Update the Agent license revocation and deletion period.

> Updates the agent status configuration for the tenant such as license revocation and deletion settings. This configuration applies to standard endpoints only and does not affect the VDI or Temporary Session agents.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/agent_status/set` (setAgentStatus)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Agent status timeout configuration settings to update.:
- `SetAgentStatusRequest`
Responses:
- 200: Successful response indicating the configuration was updated.
  - `BaseResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid, or the API key has a restricted scope. This operation requires access to all endpoints.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `SetAgentStatusRequest` (object): Request payload for updating agent status timeout configuration.
  - Request payload for updating agent status timeout configuration.
  - `request_data` (object)
    - `agent_deletion_retention` (integer, required, minimum 3, maximum 360, default `180`): Number of days to retain agent data before deletion from the Cortex database after loss of connection. Ensure that this value is greater than the `license_revocation_after_lost_connection` period. Day one is counted as the first 24 hours with no connection.
    - `license_revocation_after_lost_connection` (integer, required, minimum 2, maximum 60, default `30`): Number of days after which the license is revoked when an agent loses connection to Cortex. Day one is counted as the first 24 hours with no connection.
- `BaseResponse` (object): Response returned when a configuration update succeeds. A `200` status indicates success.
  - Response returned when a configuration update succeeds. A `200` status indicates success.
  - `reply` (object): Always `null` for configuration update operations.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Retrieve agent auto-upgrade settings

> Returns the current agent auto upgrade configuration for the tenant, including the number of parallel upgrades allowed. During the first week of a new agent release rollout, only a single batch of agents is upgraded. After that, auto-upgrades continue to be deployed across your network with the number of parallel upgrades as configured.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/auto_upgrade` (getAgentAutoUpgrade)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Successful response containing the current auto-upgrade configuration.
  - `AgentAutoUpgradeResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `AgentAutoUpgradeResponse` (object): Current agent auto-upgrade configuration.
  - Current agent auto-upgrade configuration.
  - `reply` (object)
    - `amount_of_parallel_upgrades` (integer): The current maximum number of agents that can be upgraded simultaneously.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Update agent auto-upgrade settings

> Updates the agent auto upgrade configuration for the tenant. Changes to parallel upgrade limits take effect immediately. During the first week of a new agent release rollout, only a single batch of agents is upgraded. After that, auto-upgrades continue to be deployed across your network with the number of parallel upgrades as configured.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/auto_upgrade/set` (setAgentAutoUpgrade)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Agent auto upgrade configuration settings to update.:
- `SetAgentAutoUpgradeRequest`
Responses:
- 200: Successful response indicating the configuration was updated.
  - `BaseResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `SetAgentAutoUpgradeRequest` (object): Request payload for updating agent auto-upgrade configuration.
  - Request payload for updating agent auto-upgrade configuration.
  - `request_data` (object)
    - `amount_of_parallel_upgrades` (integer, required, minimum 1, maximum 2000): Specify the desired maximum number of agents to upgrade simultaneously.
- `BaseResponse` (object): Response returned when a configuration update succeeds. A `200` status indicates success.
  - Response returned when a configuration update succeeds. A `200` status indicates success.
  - `reply` (object): Always `null` for configuration update operations.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Retrieve WildFire analysis settings

> Returns the current WildFire analysis configuration for the tenant, including whether analysis scoring is enabled for files that received a Benign verdict.\
> \
> The WildFire analysis score for Benign-verdict files indicates WildFire's confidence level in that verdict. For example, files signed by a trusted signer receive a high-confidence Benign score, while files that showed no suspicious behavior at test time receive a lower-confidence score. When this setting is enabled, Cortex applies additional verification to Benign Low Confidence files using the active Malware Security profile settings.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/wildfire_analysis` (getWildfireAnalysis)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Successful response containing the current WildFire analysis configuration.
  - `WildfireAnalysisResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `WildfireAnalysisResponse` (object): Current WildFire analysis configuration.
  - Current WildFire analysis configuration.
  - `reply` (object)
    - `enable_wildfire_analysis_scoring_for_benign_verdicts` (boolean): Indicates whether WildFire analysis scoring is currently applied to files that received a benign verdict.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Update WildFire analysis settings

> Updates the WildFire analysis configuration for the tenant. When enabled, Cortex applies additional verification to files that received a Benign Low Confidence verdict from WildFire, enforcing the active Malware Security profile settings (local analysis, Allow, or Block).\
> \
> \*\*Note:\*\* Disabling this setting takes immediate effect on new file hashes, fresh agent installations, and existing security policies. However, it may take up to one week to take effect on existing agents due to agent-side caching.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/wildfire_analysis/set` (setWildfireAnalysis)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): WildFire analysis configuration settings to update.:
- `SetWildfireAnalysisRequest`
Responses:
- 200: Successful response indicating the configuration was updated.
  - `BaseResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid, or the API key has a restricted scope. This operation requires access to all endpoints.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `SetWildfireAnalysisRequest` (object): Request payload for updating WildFire analysis configuration.
  - Request payload for updating WildFire analysis configuration.
  - `request_data` (object)
    - `enable_wildfire_analysis_scoring_for_benign_verdicts` (boolean, required): Set to `true` to enable WildFire analysis scoring for files that received a benign verdict.
- `BaseResponse` (object): Response returned when a configuration update succeeds. A `200` status indicates success.
  - Response returned when a configuration update succeeds. A `200` status indicates success.
  - `reply` (object): Always `null` for configuration update operations.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Retrieve informative BTP issues settings

> Returns the current configuration for displaying informative Behavioral Threat Protection (BTP) alert names and descriptions.\
> \
> When enabled, BTP alerts are shown with unique, descriptive names and descriptions that provide immediate clarity into the detected behavior without requiring drill-down into each alert. This setting only affects new alerts, existing alerts are not retroactively updated.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/informative_btp_issues` (getInformativeBTPIssues)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Successful response containing the current BTP issues configuration.
  - `InformativeBTPIssuesResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `InformativeBTPIssuesResponse` (object): Current informative BTP issues display configuration.
  - Current informative BTP issues display configuration.
  - `reply` (object)
    - `display_unique_and_informative_btp_rules` (boolean): Indicates whether unique and informative Behavioral Threat Protection (BTP) rules are currently displayed in the console.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Update informative BTP issues settings

> Updates the configuration for displaying informative Behavioral Threat Protection (BTP) alert names and descriptions. When enabled, new BTP alerts include unique, descriptive names and descriptions for immediate clarity. Existing alerts are not retroactively updated.\
> \
> \*\*Important:\*\* Update any existing filters, starring policies, exclusion policies, scoring rules, log forwarding queries, or XSOAR/third-party SIEM automation rules to support the changes before enabling this setting.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/informative_btp_issues/set` (setInformativeBTPIssues)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Informative BTP issues display configuration to update.:
- `SetInformativeBTPIssuesRequest`
Responses:
- 200: Successful response indicating the configuration was updated.
  - `BaseResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid, or the API key has a restricted scope. This operation requires access to all endpoints.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `SetInformativeBTPIssuesRequest` (object): Request payload for updating informative BTP issues display configuration.
  - Request payload for updating informative BTP issues display configuration.
  - `request_data` (object)
    - `display_unique_and_informative_btp_rules` (boolean, required): Set to `true` to display unique and informative Behavioral Threat Protection (BTP) rules in the console.
- `BaseResponse` (object): Response returned when a configuration update succeeds. A `200` status indicates success.
  - Response returned when a configuration update succeeds. A `200` status indicates success.
  - `reply` (object): Always `null` for configuration update operations.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Retrieve log collection settings

> Returns the current Cortex XDR log collection configuration for the tenant.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/cortex_xdr_log_collection` (getCortexXDRLogCollection)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Successful response containing the current log collection configuration.
  - `LogCollectionResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `LogCollectionResponse` (object): Current Cortex XDR log collection configuration.
  - Current Cortex XDR log collection configuration.
  - `reply` (object)
    - `allow_logs_collection` (boolean): Indicates whether agents are currently allowed to collect and send diagnostic logs.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Update log collection settings

> Updates the Cortex XDR log collection configuration for the tenant.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/cortex_xdr_log_collection/set` (setCortexXDRLogCollection)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Cortex XDR log collection configuration settings to update.:
- `SetLogCollectionRequest`
Responses:
- 200: Successful response indicating the configuration was updated.
  - `BaseResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `SetLogCollectionRequest` (object): Request payload for updating Cortex XDR log collection configuration.
  - Request payload for updating Cortex XDR log collection configuration.
  - `request_data` (object)
    - `allow_logs_collection` (boolean, required): Set to `true` to allow agents to collect and send diagnostic logs.
- `BaseResponse` (object): Response returned when a configuration update succeeds. A `200` status indicates success.
  - Response returned when a configuration update succeeds. A `200` status indicates success.
  - `reply` (object): Always `null` for configuration update operations.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Retrieve action center expiration settings

> Returns the current action center expiration settings, in days, for each action type. Only action types available under the tenant's licenses and enabled features are returned.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/action_center_expiration` (getActionCenterExpiration)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Successful response containing the current action center expiration settings.
  - `ActionCenterExpirationResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `ActionCenterExpirationResponse` (object): Current action center expiration settings. Keys represent action types and values represent the current expiration in days.
  - Current action center expiration settings. Keys represent action types and values represent the current expiration in days.
  - `reply` (object)
    - (any key: integer): The current expiration in days for the action type.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Update action center expiration settings

> Updates the action center expiration settings for one or more action types. Specify each action type as a key and its expiration in days as the value. Values must be between 1 and 30. You must specify at least one action type, and only action types that support configurable expiration are accepted.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/action_center_expiration/set` (setActionCenterExpiration)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Action center expiration settings to update.:
- `SetActionCenterExpirationRequest`
Responses:
- 200: Successful response indicating the configuration was updated.
  - `BaseResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `SetActionCenterExpirationRequest` (object): Request payload for updating action center expiration settings. Specify action types as keys and the expiration in days as values.
  - Request payload for updating action center expiration settings. Specify action types as keys and the expiration in days as values.
  - `request_data` (object, minProperties 1)
    - (any key: integer, minimum 1, maximum 30): The expiration in days for the action type. Must be between 1 and 30.
- `BaseResponse` (object): Response returned when a configuration update succeeds. A `200` status indicates success.
  - Response returned when a configuration update succeeds. A `200` status indicates success.
  - `reply` (object): Always `null` for configuration update operations.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Retrieve critical environment versions settings

> Returns the current configuration for critical environment version monitoring.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/critical_environment_versions` (getCriticalEnvironmentVersions)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Successful response containing the current critical environment versions configuration.
  - `CriticalEnvironmentVersionsResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `CriticalEnvironmentVersionsResponse` (object): Current critical environment versions configuration.
  - Current critical environment versions configuration.
  - `reply` (object)
    - `enabled_critical_environment_versions` (boolean): Indicates whether version enforcement is currently enabled for agents in critical environments.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Update critical environment versions settings

> Updates the configuration for critical environment version monitoring.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/critical_environment_versions/set` (setCriticalEnvironmentVersions)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Critical environment versions configuration to update.:
- `SetCriticalEnvironmentVersionsRequest`
Responses:
- 200: Successful response indicating the configuration was updated.
  - `BaseResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `SetCriticalEnvironmentVersionsRequest` (object): Request payload for updating critical environment versions configuration.
  - Request payload for updating critical environment versions configuration.
  - `request_data` (object)
    - `enabled_critical_environment_versions` (boolean, required): Set to `true` to enable version enforcement for agents in critical environments.
- `BaseResponse` (object): Response returned when a configuration update succeeds. A `200` status indicates success.
  - Response returned when a configuration update succeeds. A `200` status indicates success.
  - `reply` (object): Always `null` for configuration update operations.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Retrieve advanced analysis settings

> Returns the current advanced analysis configuration for the tenant, including automatic file upload and exception application settings.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/advanced_analysis` (getAdvancedAnalysis)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Successful response containing the current advanced analysis configuration.
  - `AdvancedAnalysisResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `AdvancedAnalysisResponse` (object): Current advanced analysis configuration.
  - Current advanced analysis configuration.
  - `reply` (object)
    - `automatically_apply_advanced_analysis_exceptions` (boolean): Indicates whether advanced analysis exceptions are currently applied automatically.
    - `automatically_upload_defined_issue_data_files` (boolean): Indicates whether defined issue data files are currently uploaded automatically for analysis.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Update advanced analysis settings

> Updates the advanced analysis configuration for the tenant. Changes to file upload and exception settings take effect immediately.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/advanced_analysis/set` (setAdvancedAnalysis)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Advanced analysis configuration settings to update.:
- `SetAdvancedAnalysisRequest`
Responses:
- 200: Successful response indicating the configuration was updated.
  - `BaseResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid, or the API key has a restricted scope. This operation requires access to all endpoints.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `SetAdvancedAnalysisRequest` (object): Request payload for updating advanced analysis configuration.
  - Request payload for updating advanced analysis configuration.
  - `request_data` (object)
    - `automatically_apply_advanced_analysis_exceptions` (boolean, required): Set to `true` to automatically apply advanced analysis exceptions.
    - `automatically_upload_defined_issue_data_files` (boolean, required): Set to `true` to automatically upload defined issue data files for analysis.
- `BaseResponse` (object): Response returned when a configuration update succeeds. A `200` status indicates success.
  - Response returned when a configuration update succeeds. A `200` status indicates success.
  - `reply` (object): Always `null` for configuration update operations.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Retrieve endpoint administration cleanup settings

> Returns the current endpoint administration cleanup configuration, including whether periodic duplicate cleanup is enabled, the matching criteria used to identify duplicates (hostname, IP address, MAC address), and the cleanup frequency. Periodic duplicate cleanup removes redundant endpoint entries from the endpoint administration table, retaining only the most recent record for each endpoint. This is useful when endpoints re-register after hardware changes, preventing stale or conflicting records in the management console.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/endpoint_administration_cleanup` (getEndpointAdministrationCleanup)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Successful response containing the current cleanup configuration.
  - `EndpointAdministrationCleanupResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `EndpointAdministrationCleanupResponse` (object): Current endpoint administration cleanup configuration.
  - Current endpoint administration cleanup configuration.
  - `reply` (object)
    - `host_name` (boolean): Indicates whether hostname is currently used as a criterion for identifying duplicate endpoints. Null if cleanup has never been configured.
    - `ip` (boolean): Indicates whether IP address is currently used as a criterion for identifying duplicate endpoints. Null if cleanup has never been configured.
    - `mac` (boolean): Indicates whether MAC address is currently used as a criterion for identifying duplicate endpoints. Null if cleanup has never been configured.
    - `periodic_duplicate_cleanup` (boolean): Indicates whether periodic cleanup of duplicate endpoints is currently enabled.
    - `time_interval_hours` (integer, enum: 6, 12, 24, 168): The current time interval in hours between cleanup runs. Null if cleanup has never been configured. Valid values: `6` (every 6 hours), `12` (every 12 hours), `24` (daily), `168` (weekly).
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

## Update endpoint administration cleanup settings

> Updates the endpoint administration cleanup configuration for the tenant. When periodic duplicate cleanup is enabled, the system will remove duplicate endpoint entries from the administration table at the configured frequency, retaining only the most recent record.\
> \
> When \`periodic\_duplicate\_cleanup\` is \`true\`, at least one of \`host\_name\`, \`ip\`, or \`mac\` must be \`true\`, and \`time\_interval\_hours\` is required.\
> \
> \*\*Note:\*\* Data for a deleted endpoint is retained for 90 days from its last connection. If a deleted endpoint reconnects, its existing data is recovered.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

Server: `https://api-yourfqdn`

Tag `Endpoint Management`

**POST** `/public_api/v1/configurations/agent/endpoint_administration_cleanup/set` (setEndpointAdministrationCleanup)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Endpoint administration cleanup configuration to update.:
- `SetEndpointAdministrationCleanupRequest`
Responses:
- 200: Successful response indicating the configuration was updated.
  - `BaseResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `SetEndpointAdministrationCleanupRequest` (object): Request payload for updating endpoint administration cleanup configuration. When `periodic_duplicate_cleanup` is `true`, at least one of `host_name`, `ip`, or `mac` must be `true`, and `time_interval_hours` is required.
  - Request payload for updating endpoint administration cleanup configuration. When `periodic_duplicate_cleanup` is `true`, at least one of `host_name`, `ip`, or `mac` must be `true`, and `time_interval_hours` is required.
  - `request_data` (object)
    - `host_name` (boolean): Set to `true` to use hostname as a criterion for identifying duplicate endpoints. Set to null to ignore this criterion.
    - `ip` (boolean): Set to `true` to use IP address as a criterion for identifying duplicate endpoints. Set to null to ignore this criterion.
    - `mac` (boolean): Set to `true` to use MAC address as a criterion for identifying duplicate endpoints. Set to null to ignore this criterion.
    - `periodic_duplicate_cleanup` (boolean, required): Set to `true` to enable periodic cleanup of duplicate endpoints.
    - `time_interval_hours` (integer, enum: 6, 12, 24, 168): Specify the time interval in hours between cleanup runs. Required when `periodic_duplicate_cleanup` is `true`. Valid values: `6` (every 6 hours), `12` (every 12 hours), `24` (daily), `168` (weekly).
- `BaseResponse` (object): Response returned when a configuration update succeeds. A `200` status indicates success.
  - Response returned when a configuration update succeeds. A `200` status indicates success.
  - `reply` (object): Always `null` for configuration update operations.
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.
