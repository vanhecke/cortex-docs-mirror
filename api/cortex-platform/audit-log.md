# Audit Log
Applies to: XSIAM XDR CLOUD
Other versions: AGENTIX `../cortex-agentix/audit-log.md`
src: xsiam-api/cortex-platform/audit-log, xdr-api/cortex-platform/audit-log, cortex-cloud-api/cortex-platform/audit-log

APIs for audit logs

## Get Audit Management Log

[only XSIAM]

> Get audit management logs.\
> \- Response is concatenated using AND condition (OR is not supported).\
> \- Maximum result set size is 100.\
> \- Offset is the zero-based number of cases from the start of the result set.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Get audit management logs.\
> \- Response is concatenated using AND condition (OR is not supported).\
> \- Maximum result set size is 100.\
> \- Offset is the zero-based number of cases from the start of the result set.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Get audit management logs.\
> \- Response is concatenated using AND condition (OR is not supported).\
> \- Maximum result set size is 100.\
> \- Offset is the zero-based number of cases from the start of the result set.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Audit log`

**POST** `/public_api/v1/audits/management_logs` (postManagementLogs)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json): To retrieve all of the results, you need to iterate over the `total_count` in increments of 100 using `search_from` and `search_to` fields in the request.:
- `request_data` (object): A dictionary containing the API request fields. An empty dictionary returns all results.
  - `filters` (array of object): Array of filter fields.
    - `field` (string, required, enum: email, type, sub_type, result, timestamp): Filter is based on the following keywords: - `email`: User's email address. - `type`: Type of audit log. - `sub_type`: Subtype of audit log. - `result`: Result type. - `timestamp`: Log timestamp.
    - `operator` (string, required, enum: in, gte, lte): Identifies the comparison operator you want to use for this filter. Valid keywords and values are: `in` - `email`, `type`, `sub_type`, `result`: List of strings `gte` / `lte` - `timestamp`: Integer in timestamp epoch milliseconds
    - `value` (required): Value that this filter must match. - `timestamp`: Integer representing the number of milliseconds after the Unix epoch, UTC timezone. - All other fields require a string value. In the case of `in` operator, the value is an array.
      - oneOf:
        - (string)
        - (array of string)
        - (integer)
      - (): Value that this filter must match. - `timestamp`: Integer representing the number of milliseconds after the Unix epoch, UTC timezone. - All other fields require a string value. In the case of `in` operator, the value is an array.
  - `search_from` (integer): An integer representing the starting offset within the query result set from which you want management logs returned. Management logs are returned as a zero-based list. Any log indexed less than this value is not returned in the final result set and defaults to zero.
  - `search_to` (integer, default `100`): An integer representing the end offset within the result set after which you do not want management logs returned. Logs in the management log list that are indexed higher than this value are not returned in the final results set. Defaults to 100, which returns all logs to the end of the list.
  - `sort` (object): Identifies the sort order for the result set. By default the sort is defined as creation-time and desc.
    - `field` (string, required, enum: type, sub-type, result): The field you want to sort by.
    - `keyword` (string, required, default `desc`, enum: asc, desc): Whether to sort in ascending or descending order.
Responses:
- 200: Successful response
  - `reply` (object): JSON object containing the query result.
    - `data` (array of object): List of audit items.
      - `AUDIT_ADDITIONAL_INFORMATION` (object)
        - `endpoint_count` (integer)
        - `endpoint_names` (array of string)
      - `AUDIT_ASSET_JSON` (string)
      - `AUDIT_ASSET_NAMES` (string)
      - `AUDIT_CASE_ID` (integer)
      - `AUDIT_DESCRIPTION` (string)
      - `AUDIT_ENTITY` (string, enum: LIVE_TERMINAL, RULES, RULES_EXCEPTIONS, AUTH, RESPONSE, INCIDENT_MANAGEMENT, ALERT_MANAGEMENT, INCIDENT_TIMELINE_EVENT, ENDPOINT_MANAGEMENT, ENDPOINT_GROUPS, ALERT_WHITELIST, PUBLIC_API, DISTRIBUTIONS, STARRED_INCIDENTS, POLICY_PROFILES, DEVICE_CONTROL_PROFILES, DEVICE_CONTROL_POLICY, PROTECTION_PROFILES, DEVICE_CONTROL_PROFILE, HOST_FIREWALL_PROFILE, HOST_DISK_ENCRYPTION_PROFILE, POLICY_RULES, PROTECTION_POLICY, DEVICE_CONTROL_TEMP_EXCEPTIONS, DEVICE_CONTROL_GLOBAL_EXCEPTIONS, DEVICE_CONTROL_CUSTOM_DEVICE, GLOBAL_EXCEPTIONS, MSSP, REPORTING, DASHBOARD, BROKER_API, BROKER_VM, MTH, MDR, ALERT_NOTIFICATIONS, INTEGRATIONS, QUERY, SCRIPT_EXECUTION, ALERT_RULES, COLLECTION, API_KEY, EDL, VA_RESCAN_ENDPOINT, HI_RESCAN_ENDPOINT, REMEDIATION, INGEST_DATA, LICENSING, AGENT_CONFIGURATION, PERMISSIONS, SCORING_RULES, LAYOUT_RULES, PLAYBOOK_TRIGGERS, FEATURED_ALERT_FIELDS, SYSTEM, TENANT_TAKEOVER, SCOUTER_POLICY, SCOUTER_PROFILE, SCOUTER_GROUPS, ALLOWED_DOMAINS, QUERY_LIBRARY, TENANT_CONFIGURATION, SCOUTER_CONFIGURATION, HOST_FIREWALL, XIF, XDM, ACTION_CENTER, XCLOUD_INTEGRATION, DATASETS, XSOAR, SECURITY_SETTINGS, ALERT_EXCLUSION, INDICATOR_RULES, EVENT_FORWARDING, ASSET_INVENTORY, SERVER_SETTINGS, ASSET_ROLES, CUSTOM_FIELDS, AUTOMATION_RULES, AGENT_EXCEPTION_RULES, REMEDIATION_PATH_RULES)
      - `AUDIT_ENTITY_SUBTYPE` (string)
      - `AUDIT_HOSTNAME` (string)
      - `AUDIT_ID` (integer)
      - `AUDIT_INSERT_TIME` (integer)
      - `AUDIT_LINK` (string)
      - `AUDIT_OBJECT_ID` (string)
      - `AUDIT_OWNER_EMAIL` (string)
      - `AUDIT_OWNER_NAME` (string)
      - `AUDIT_REASON` (string)
      - `AUDIT_RESULT` (string)
      - `AUDIT_SESSION_ID` (integer)
      - `AUDIT_SEVERITY` (string)
      - `AUDIT_SOURCE_IP` (string)
      - `AUDIT_USER_AGENT` (string)
      - `AUDIT_USER_ROLES` (array of string)
    - `result_count` (integer): Number of returned items.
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
  - (object)

[shared B0008]

## Get Audit Agent Report

[only XSIAM]

> Get agent event reports.\
> \- Response is concatenated using AND condition (OR is not supported).\
> \- Maximum result set size is 100.\
> \- Offset is the zero-based number of cases from the start of the result set.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

[/only]

[only XDR]

> Get agent event reports.\
> \- Response is concatenated using AND condition (OR is not supported).\
> \- Maximum result set size is 100.\
> \- Offset is the zero-based number of cases from the start of the result set.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Get agent event reports.\
> \- Response is concatenated using AND condition (OR is not supported).\
> \- Maximum result set size is 100.\
> \- Offset is the zero-based number of cases from the start of the result set.\
>

[/only]

Server: `https://api-yourfqdn`

Tag `Audit log`

**POST** `/public_api/v1/audits/agents_reports` (post-public_api-v1-audits-agents_reports)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json): You can send a request to retrieve either all or filtered results.:
- `request_data` (object): A dictionary containing the API request fields. An empty dictionary returns all results.
  - `filters` (array of object): An array of filter fields.
    - `field` (string, required, enum: endpoint_id, endpoint_name, type, sub_type, result, timestamp, domain, xdr_version, category, trapsversion): Identifies a list. Filters are based on the following keywords: - `endpoint_id`: The endpoint ID. - `endpoint_name`: The endpoint name. - `type`: Type of report. - `sub_type`: Subtype of report. - `result`: Result type. - `timestamp`: Report timestamp. - `domain`: Domain of the agent. - `xdr_version`: Cortex version. - `category`: Type of event category. - `timestamp`: Integer in timestamp epoch milliseconds
    - `operator` (string, required, enum: in, gte, lte): Identifies the comparison operator you want to use for this filter. Valid keywords and values are: `in` - `endpoint_id`, `endpoint_name`, `type`, `sub_type`, `result`, `domain`, `xdr_version`, `category`: List of strings `gte` / `lte` - `timestamp`
    - `value` (required): Value that this filter must match: - `timestamp`: Integer representing the number of milliseconds after the Unix epoch, UTC timezone. - All other fields require a string value. In the case of `in` operator, the value is a list of possible values enclosed in square brackets. - `category`: Permitted values are: `status`, `monitoring`, or `audit`.
      - oneOf:
        - (array of string)
        - (integer)
      - (): Value that this filter must match: - `timestamp`: Integer representing the number of milliseconds after the Unix epoch, UTC timezone. - All other fields require a string value. In the case of `in` operator, the value is a list of possible values enclosed in square brackets. - `category`: Permitted values are: `status`, `monitoring`, or `audit`.
  - `search_from` (integer): An integer representing the starting offset within the query result set from which you want agent reports returned. Reports are returned as a zero-based list. Any report indexed less than this value is not returned in the final result set and defaults to zero.
  - `search_to` (integer, default `100`): An integer representing the end offset within the result set after which you do not want agent reports returned. Reports in the agent report list that are indexed higher than this value are not returned in the final results set. Defaults to 100, which returns all reports to the end of the list.
  - `sort` (object): Identifies the sort order for the result set.
    - `field` (string, required, enum: type, category, trapsversion, timestamp, domain): The field you want to sort by.
    - `keyword` (string, required, default `desc`, enum: asc, desc): Whether to sort in ascending or descending order.
Responses:
- 200: OK
  - `reply` (object): JSON object containing the query result.
    - `data` (array of object): List of audit items.
      - `CATEGORY` (string)
      - `DESCRIPTION` (string)
      - `DOMAIN` (string)
      - `ENDPOINTID` (string)
      - `ENDPOINTNAME` (string)
      - `REASON` (string)
      - `RECEIVEDTIME` (number): Epoch time in milliseconds, UTC timezone.
      - `RESULT` (string)
      - `SUBTYPE` (string)
      - `TIMESTAMP` (number float): Epoch time in milliseconds, UTC timezone.
      - `TRAPSVERSION` (string)
      - `TYPE` (string)
    - `result_count` (integer): Number of returned items.
    - `total_count` (integer): Number of total results of this filter without paging.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, ID, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]
