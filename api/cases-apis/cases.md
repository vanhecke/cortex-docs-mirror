# Cases
Applies to: XSIAM XDR CLOUD
Other versions: AGENTIX `../cortex-agentix/cases.md`
src: xsiam-api/cases-apis/cases, xdr-api/cases-apis/cases, cortex-cloud-api/cases-apis/cases

Cases APIs to search and update cases, retrieve case artifacts, manage War Room entries, retrieve timeline records, and add manual timeline records to cases.

## Retrieve cases based on filters

[only XSIAM]

> This endpoint retrieves a list of cases that match the specified filter criteria. It supports filtering, sorting, and pagination.\
> \
> \### Supported Filter Fields & Operators\
> \
> See the \[Supported Filter Fields & Operators]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cases-apis/cases-papi-tables#supported-filter-fields-operators) for more details.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> This endpoint retrieves a list of cases that match the specified filter criteria. It supports filtering, sorting, and pagination.\
> \
> \### Supported Filter Fields & Operators\
> \
> See the \[Supported Filter Fields & Operators]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cases-apis/cases-papi-tables#supported-filter-fields-and-operators) for more details.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> This endpoint retrieves a list of cases that match the specified filter criteria. It supports filtering, sorting, and pagination.\
> \
> \### Supported Filter Fields & Operators\
> \
> See the \[Supported Filter Fields & Operators]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cases-apis/cases-papi-tables#supported-filter-fields-and-operators) for more details.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

Server: `https://api-yourfqdn`

Tag `Cases`

**POST** `/public_api/v1/case/search` (getCases)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (object)
  - `filters` (array of object)
    - `field` (string, enum: case_id, starred, case_domain, severity, creation_time, last_update_time, modification_time, status_progress, assigned_user, assigned_user_pretty, asset_ids, asset_names, asset_classes, asset_group_ids, asset_categories, asset_regions, asset_providers, asset_accounts, asset_types, asset_cloud_account_names, asset_external_provider_ids, asset_group_names, asset_tags, resolution_timer, resolution_sla): Specifies the field to filter cases by. See the endpoint description for supported operators per field. Note: last_update_time is still accepted for backward compatibility but is deprecated and not recommended for use. Use modification_time instead. Note: `resolution_timer` and `resolution_sla` are only available when the Resolution SLA/Timer feature is enabled for the tenant.
    - `operator` (string, enum: in, nin, gte, lte, eq, contains, not_contains, neq, json_eq, json_neq, gt, lt): Comparison operator. Allowed operators depend on the field: - `in`, `nin`: For `case_id`, `case_domain`, `severity`, `status_progress`, `assigned_user`, `assigned_user_pretty`. - `gte`, `lte`, `eq`, `neq`: For time fields (`creation_time`, `modification_time`, `last_update_time`). Note: `last_update_time` is deprecated; use `modification_time` instead. - `contains`, `not_contains`: For asset fields (`asset_ids`, `asset_names`, `asset_classes`, `asset_group_ids`, `asset_categories`, `asset_regions`, `asset_providers`, `asset_accounts`, `asset_types`, `asset_cloud_account_names`, `asset_external_provider_ids`, `asset_group_names`). - `json_eq`, `json_neq`: For `asset_tags` (use an object value with `key` and `value` properties). - `gt`, `lt`: For resolution SLA/Timer fields (`resolution_timer`, `resolution_sla`). The value is a human-readable duration string such as '1d 23h 1m'.
    - `value` (): Value(s) for filtering the cases. For asset_tags filtering with json_eq/json_neq, use an object with key and value properties. For resolution_timer and resolution_sla, provide a duration string such as '1d 23h 1m' and use the gt or lt operator.
      - oneOf:
        - (array of integer)
        - (array of string)
        - (integer)
        - (string)
        - (boolean)
        - Key-value pair for asset_tags filtering. Both 'key' and 'value' are required.
        - `key` (string, required): Tag key to match (for json_eq/json_neq on asset_tags)
        - `value` (string, required): Tag value to match (for json_eq/json_neq on asset_tags)
      - (): Value(s) for filtering the cases. For asset_tags filtering with json_eq/json_neq, use an object with key and value properties. For resolution_timer and resolution_sla, provide a duration string such as '1d 23h 1m' and use the gt or lt operator.
  - `search_from` (integer, default `0`): Starting index for pagination.
  - `search_to` (integer, default `100`): Ending index for pagination.
  - `sort` (object)
    - `field` (string, enum: case_id, severity, creation_time, modification_time, resolution_timer, resolution_sla)
    - `keyword` (string, enum: asc, desc): Sort order (ascending or descending).
Responses:
- 200: Successful response with cases
  - `reply` (object)
    - `DATA` (array of `Case`)
    - `FILTER_COUNT` (integer)
    - `TOTAL_COUNT` (integer)
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `Case` (object)
  - `access_mode` (string, enum: CASE_SCOPE, TEAM_ONLY): Access mode for the case. CASE_SCOPE: standard SBAC. TEAM_ONLY: restrict to case_team members.
  - `aggregated_score` (integer): Combined/aggregated score assigned to the case
  - `asset_group_ids` (array of string): List of asset group IDs associated with the case
  - `asset_group_names` (array of string): List of asset group names associated with the case
  - `asset_ids` (array of string): List of asset IDs associated with the case
  - `assets` (array of `Asset`): List of asset objects associated with the case
  - `assigned_user_mail` (string): Email address of the assigned user. Null if no user is assigned.
  - `assigned_user_pretty_name` (string): Display name of the assigned user. Null if no user is assigned.
  - `case_domain` (string): Domain associated with the case
  - `case_id` (integer): Unique identifier for the case
  - `case_name` (string): Name of the case
  - `case_team` (array of object): Team members assigned to the case.
    - `id` (string): Identifier of the team member (user email or group id).
    - `member_type` (string, enum: USER, GROUP): Type of the team member.
    - `team_role` (string, enum: OWNER, MEMBER): Role of the team member.
  - `creation_time` (integer int64): Timestamp of case creation in epoch milliseconds
  - `critical_severity_issue_count` (integer): Number of critical severity issues
  - `custom_fields` (object): Custom fields for additional metadata
  - `description` (string): Detailed description of the case. May be null if no description is set.
  - `file_artifact_ids` (object): File artifact IDs associated with the case
    - `DATA` (array of string): List of file artifact hash IDs
    - `TOTAL_COUNT` (integer): Total count of file artifacts
  - `high_severity_issue_count` (integer): Number of high severity issues
  - `host_count` (integer): Number of hosts associated with the case
  - `hosts` (array of string): List of hosts associated with the case in format 'hostname:endpoint_id'
  - `is_blocked` (boolean): Indicates if the case is blocked due to RBAC restrictions
  - `issue_categories` (array of string): List of issue categories in the case
  - `issue_count` (integer): Total number of issues in the case
  - `issue_ids` (array of integer): List of issue IDs associated with the case
  - `low_severity_issue_count` (integer): Number of low severity issues
  - `med_severity_issue_count` (integer): Number of medium severity issues
  - `mitre_tactics_ids_and_names` (array of string): List of MITRE ATT&CK tactics IDs and names
  - `mitre_techniques_ids_and_names` (array of string): List of MITRE ATT&CK techniques IDs and names
  - `modification_time` (integer int64): Timestamp of last modification in epoch milliseconds
  - `network_artifact_ids` (object): Network artifact IDs associated with the case
    - `DATA` (array of string): List of network artifact IDs
    - `TOTAL_COUNT` (integer): Total count of network artifacts
  - `notes` (string): Free-text notes associated with the case. Null if not set.
  - `resolution_sla` (object): Resolution SLA information for the case
  - `resolution_timer` (object): Resolution timer tracking how long the case has been open
  - `resolve_comment` (string): Free-text comment provided when resolving the case. Null when the case is not resolved or no comment was provided.
  - `resolve_reason` (string): Resolution reason when the case is resolved. Null when the case is not resolved. Built-in values include 'Resolved - Known Issue', 'Resolved - Duplicate Case', 'Resolved - False Positive', 'Resolved - Other', 'Resolved - True Positive', 'Resolved - Security Testing'. Additional values such as 'Resolved - Dismissed', 'Resolved - Fixed', and 'Resolved - Risk Accepted' may be available depending on tenant licensing. Custom resolution reasons may also be configured per tenant and case domain.
  - `resolved_timestamp` (integer int64): Timestamp when the case was resolved in epoch milliseconds
  - `severity` (string, enum: info, low, medium, high, critical): Severity level of the case (lowercase)
  - `starred` (boolean): Indicates if the case is starred
  - `status_progress` (string): Current status of the case. Built-in values are 'New', 'In Progress', and 'Resolved'. Additional custom statuses may be configured per tenant and case domain.
  - `tags` (array of string): List of tags associated with the case
  - `user_count` (integer): Number of users associated with the case
  - `user_severity` (string, enum: low, medium, high, critical): User-defined severity override (lowercase). Null if not set. Allowed values: 'low', 'medium', 'high', 'critical'.
  - `users` (array of string): List of users associated with the case
  - `wildfire_hits` (integer): Number of WildFire hits
  - `xdr_url` (string): URL to view the case in the Cortex console
- `Asset` (object): Asset object associated with a case
  - Asset object associated with a case
  - `asset_account` (string): Cloud account identifier
  - `asset_category` (string): Category of the asset
  - `asset_cloud_account_name` (string): Cloud account name
  - `asset_external_provider_id` (string): External provider ID for the asset
  - `asset_group_ids` (array of integer): List of asset group IDs
  - `asset_group_names` (array of string): Names of the asset groups this asset belongs to
  - `asset_id` (string): Unique identifier for the asset
  - `asset_name` (string): Name of the asset
  - `asset_provider` (string): Cloud provider
  - `asset_region` (string): Cloud region where the asset is located
  - `asset_tags` (object): Key-value tags associated with the asset
    - (any key: string)
  - `asset_type` (string): Type of the asset

## Update existing case

[only XSIAM]

> Update an existing case in the system. \*\*Users can only update one case at a time.\*\*\
> \
> At least one valid update field must be provided in \`update\_data\`. An empty \`update\_data\` object will return a 400 error. All field values must be non-null.\
> \
> \### Update Fields\
> \
> See the \[Update Fields]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cases-apis/cases-papi-tables#update-fields) for more details.\
> \
> Setting or clearing \`user\_severity\` requires the \*\*Change Severity\*\* RBAC permission (\`change\_case\_issue\_severity\`). If the caller lacks it, the API returns \`403 Forbidden\` for any request that includes \`user\_severity\`, including an empty string.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Update an existing case in the system. \*\*Users can only update one case at a time.\*\*\
> \
> At least one valid update field must be provided in \`update\_data\`. An empty \`update\_data\` object will return a 400 error. All field values must be non-null.\
> \
> \### Update Fields\
> \
> See the \[Update Fields]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cases-apis/cases-papi-tables#update-fields) for more details.\
> \
> Setting or clearing \`user\_severity\` requires the \*\*Change Severity\*\* RBAC permission (\`change\_case\_issue\_severity\`). If the caller lacks it, the API returns \`403 Forbidden\` for any request that includes \`user\_severity\`, including an empty string.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Update an existing case in the system. \*\*Users can only update one case at a time.\*\*\
> \
> At least one valid update field must be provided in \`update\_data\`. An empty \`update\_data\` object will return a 400 error. All field values must be non-null.\
> \
> \### Update Fields\
> \
> See the \[Update Fields]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cases-apis/cases-papi-tables#update-fields) for more details.\
> \
> Setting or clearing \`user\_severity\` requires the \*\*Change Severity\*\* RBAC permission (\`change\_case\_issue\_severity\`). If the caller lacks it, the API returns \`403 Forbidden\` for any request that includes \`user\_severity\`, including an empty string.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

Server: `https://api-yourfqdn`

Tag `Cases`

**POST** `/public_api/v1/case/update/{case-id}` (updateCase)
Path parameters: `case-id` (integer, required): Numeric ID of the case to update
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (object)
  - `update_data` (`UpdateCase`)
Responses:
- 204: Case updated successfully
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 403: Forbidden. The caller lacks the required permission or scope for this action.
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `UpdateCase` (object)
  - (any key: ): Custom field values. Use the custom field name as the property key.
  - `access_mode` (string, enum: CASE_SCOPE, TEAM_ONLY): Access mode for the case. CASE_SCOPE: standard SBAC. TEAM_ONLY: restrict to case_team members.
  - `assigned_user` (string): Email address of the user to assign the case to. Must be a valid Cortex user email.
  - `case_team` (array of object): Team members assigned to the case.
    - `id` (string): Identifier of the team member (user email or group id).
    - `member_type` (string, enum: USER, GROUP): Type of the team member.
    - `team_role` (string, enum: OWNER, MEMBER): Role of the team member.
  - `notes` (string): Free-text notes associated with the case. Can be set independently of status changes.
  - `resolve_comment` (string): Free-text comment to add when resolving the case. Only applicable when status_progress is set to 'Resolved'.
  - `resolve_reason` (string, enum: Resolved - Known Issue, Resolved - Duplicate Case, Resolved - False Positive, Resolved - Other, Resolved - True Positive, Resolved - Security Testing): Resolution reason when status_progress is set to 'Resolved'. Required when resolving a case. The built-in values listed below may vary per tenant and case domain; additional custom resolution reasons may also be available. If an invalid value is provided, the API will return an error listing the valid options for that specific case.
  - `status_progress` (string): Status to set on the case. Built-in values: 'New', 'In Progress', 'Resolved'. Values are case-insensitive. Additional custom statuses may be configured per tenant and case domain. If an invalid status is provided, the API will return an error listing the valid options.
  - `user_severity` (string, enum: low, medium, high, critical): User-defined severity override (lowercase). Use an empty string to clear the severity. Allowed values: 'low', 'medium', 'high', 'critical'. Requires the Change Severity (change_case_issue_severity) RBAC permission; otherwise the API returns 403.

## Retrieve case artifacts

[only XSIAM]

> This endpoint retrieves the artifacts for a given case\_id.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> This endpoint retrieves the artifacts for a given case\_id.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> This endpoint retrieves the artifacts for a given case\_id.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

Server: `https://api-yourfqdn`

Tag `Cases`

**GET** `/public_api/v1/case/artifacts/{case-id}/` (getCaseArtifacts)
Path parameters: `case-id` (integer, required): Numeric ID of the case
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Successful response with case artifacts
  - (array of `CaseArtifact`)
- 400: Bad request
  - `error` (string)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `CaseArtifact` (object)
  - `case_id` (integer): Case ID for which the artifacts are fetched
  - `file_artifacts` (object)
    - `DATA` (array of `Artifact`)
    - `TOTAL_COUNT` (integer)
  - `network_artifacts` (object)
    - `DATA` (array of `Artifact`)
    - `TOTAL_COUNT` (integer)
- `Artifact` (object)
  - `artifact_id` (string): Unique identifier for the artifact
  - `file_name` (string): File name for the artifact
  - `file_sha256` (string): File sha256 for the artifact
  - `file_signature_status` (string): File signature for the artifact
  - `file_wildfire_verdict` (string): File wildfire verdict for the artifact
  - `is_malicious` (boolean): Indicates if the artifact is malicious
  - `is_manual` (boolean): Indicates if the artifact is manual
  - `is_process` (boolean): Indicates if the artifact is related to a process
  - `low_confidence` (boolean): Indicates the artifact confidence
  - `type` (string): Type of the artifact

## Get cases schema

[only XSIAM]

> Returns the schema of all available case fields, including core fields and tenant-specific custom fields. Each entry includes the field name, a human-readable display name, and the data type.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Returns the schema of all available case fields, including core fields and tenant-specific custom fields. Each entry includes the field name, a human-readable display name, and the data type.\
> \
> The schema reflects the current tenant configuration, so custom fields added after a previous call appear on the next request.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Returns the schema of all available case fields, including core fields and tenant-specific custom fields. Each entry includes the field name, a human-readable display name, and the data type.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

Server: `https://api-yourfqdn`

Tag `Cases`

**GET** `/public_api/v1/case/schema` (getCasesSchema)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Successful response with cases schema
  - `reply` (array of `CaseSchemaField`)
- 401: Unauthorized access
  - `error` (string)
- 500: Internal server error
  - `error` (string)

Schemas:
- `CaseSchemaField` (object): Describes a single field in the cases schema
  - Describes a single field in the cases schema
  - `data_type` (string): Data type of the field value (e.g. TEXT, INT, TIMESTAMP, BOOLEAN, ARRAY, JSON)
  - `field_name` (string): Internal field name used to identify the case field
  - `field_pretty_name` (string): Human-readable display name for the field

## Retrieve case timeline records

[only XSIAM]

> Retrieve the timeline records for a specific case. Supports filtering, sorting, and pagination. Returns flat timeline records (no clustering).\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Retrieve the timeline records for a specific case. Supports filtering, sorting, and pagination. Returns flat timeline records (no clustering).\
> \
> \*\*Required license:\*\* Cortex XDR

[/only]

[only CLOUD]

> Retrieve the timeline records for a specific case. Supports filtering, sorting, and pagination. Returns flat timeline records (no clustering).\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security.

[/only]

Server: `https://api-yourfqdn`

Tag `Cases`

**POST** `/public_api/v1/case/timeline/{case-id}/` (getCaseTimeline)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `case-id` (string, required): Numeric ID of the case
Request body (application/json, required):
- `request_data` (object): Request parameters used to filter, sort, and paginate case timeline records.
  - `filters` (array of object): Filter conditions to limit the timeline records returned in the response. You can specify one or more filters.
    - `field` (string, enum: record_type, record_subtype, record_name, source, source_id, record_id, occurred_at, creation_time, is_evidence, evidence_comment, evidence_flag_time, evidence_flag_by, tags, timelines): Specifies the timeline record field to filter. See the [Case timeline record filter fields and operators](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cases-apis/cases-papi-tables#case-timeline-record-filter-fields-and-operators) section for details on the available fields and their supported operators.
    - `operator` (string, enum: in, nin, eq, neq, gte, lte, contains, not_contains): comparison operator to apply to the selected field. The available operators depend on the field type.
    - `value` (): value to use when applying the filter condition. The API accepts single values or arrays of values depending on the selected field and operator.
      - oneOf:
        - (array of string)
        - (integer)
        - (string)
        - (boolean)
      - (): value to use when applying the filter condition. The API accepts single values or arrays of values depending on the selected field and operator.
  - `search_from` (integer, default `0`): Zero-based index of the first record to return. This is a record offset, not a page number. For example, set `search_from` = 100 to start returning records from the 101st record.
  - `search_to` (integer, default `100`): Zero-based index where the result set ends (exclusive). This is a record offset, not a page number. For example, set `search_to` = 200 to return records up to, but not including, the 201st record.
  - `sort` (object): Sorting options for the returned timeline records.
    - `field` (string, enum: occurred_at, creation_time, record_type, record_subtype, record_name, source, source_id, is_evidence, evidence_comment, evidence_flag_time, evidence_flag_by): Timeline record field to use for sorting
    - `keyword` (string, enum: asc, dsc): Sort direction for the selected field. (ascending or descending). Defaults to `desc`.
Responses:
- 200: OK. Request Successful.
  - `reply` (object): Timeline query response data and metadata.
    - `DATA` (array of object): List of timeline records matching the specified filters, sorting, and pagination parameters.
      - `attachments` (array of object): Files or attachments associated with the timeline record.
        - `filename` (string): Name of the attached file.
      - `creation_time` (integer): Timestamp when the record was created, in epoch milliseconds.
      - `description` (string): Description of the record.
      - `evidence_comment` (string): Comment associated with the evidence.
      - `evidence_flag_by` (string): User or entity that marked the record as evidence.
      - `evidence_flag_time` (integer): Timestamp when the record was marked as evidence, in epoch milliseconds.
      - `evidence_title` (string): Title assigned to the evidence record, if applicable.
      - `is_evidence` (boolean): Indicates whether the record is marked as evidence.
      - `occurred_at` (integer): Timestamp when the event occurred, in epoch milliseconds.
      - `query_execution_id` (string): Associated XQL query execution id, if any
      - `record_id` (string): Unique identifier of the timeline record.
      - `record_name` (string): Display name / title of the record
      - `record_subtype` (string): Specific event type within the record category.
      - `record_type` (string): High-level category of the timeline record. Possible values include `Detection`, `Response`, `Case activity`, `Automation`, and `System update`.
      - `source` (string): Origin of the record
      - `source_id` (string): Identifier of the entity that generated the record.
      - `tags` (array of string): Tags associated with the timeline record.
      - `timelines` (array of string): Timeline labels associated with the record.
    - `FILTER_COUNT` (integer): Number of timeline records returned in the current response after applying filters and pagination.
    - `TOTAL_COUNT` (integer): Total number of timeline records matching the applied filters before pagination is applied.
- 400: Bad Request
  - `reply`
- 401: Unauthorized.
  - `reply`

Schemas:
- `reply` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP response code.
    - `err_extra` (string): Additional information describing the error.
    - `err_msg` (string): Error message.

## Add a case timeline record

[only XSIAM]

> Adds a manual timeline record to the specified case. The API automatically sets the \`source\` field to \`API Key\` and the \`source\_id\` field to the ID of the API key used for the request.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Adds a manual timeline record to the specified case. The API automatically sets the \`source\` field to \`API Key\` and the \`source\_id\` field to the ID of the API key used for the request.\
> \
> \*\*Required license:\*\* Cortex XDR

[/only]

[only CLOUD]

> Adds a manual timeline record to the specified case. The API automatically sets the \`source\` field to \`API Key\` and the \`source\_id\` field to the ID of the API key used for the request.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security.

[/only]

Server: `https://api-yourfqdn`

Tag `Cases`

**POST** `/public_api/v1/case/timeline/{case-id}/add_record/` (addCaseTimelineRecord)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `case-id` (string, required): Numeric ID of the case
Request body (application/json, required):
- `request_data` (object)
  - `description` (string): Description of the timeline record.
  - `evidence_comment` (string): Comment to associate with the evidence record. Use this field when `is_evidence` is set to `true`.
  - `is_evidence` (boolean): Specifies whether to mark the timeline record as evidence.
  - `occurred_at` (integer int64, required): Timestamp when the timeline event occurred, in epoch milliseconds.
  - `record_name` (string, required): Name of the timeline record.
  - `record_type` (string, required, enum: Case activity, Detection, Response): High-level category of the timeline record.
  - `tags` (array of string): Tags to associate with the timeline record.
  - `timelines` (array of string): Timelines to associate with the timeline record.
Responses:
- 200: OK. The timeline record was created successfully.
  - `reply` (object)
    - `case_id` (integer): Identifier of the case to which the timeline record was added.
    - `record_id` (string): Unique identifier of the created timeline record.
- 400: Bad Request
  - `reply`

Schemas:
- `reply` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP response code.
    - `err_extra` (string): Additional information describing the error.
    - `err_msg` (string): Error message.

## Get War Room entries

[only XSIAM]

> Get the War Room entries for a specific case or alert. You can filter by timestamp, ID, and tags. You can also choose which type of entries you want to retrieve (notes, chat, attachments...).\
> The response depends on what type of entry you choose to retrieve.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get the War Room entries for a specific case or alert. You can filter by timestamp, ID, and tags. You can also choose which type of entries you want to retrieve (notes, chat, attachments...).\
> The response depends on what type of entry you choose to retrieve.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Get the War Room entries for a specific case or alert. You can filter by timestamp, ID, and tags. You can also choose which type of entries you want to retrieve (notes, chat, attachments...).\
> The response depends on what type of entry you choose to retrieve.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

Server: `https://api-yourfqdn`

Tag `Cases`

**POST** `/public_api/v1/entries/get` (post-public_api-v1-entries-get)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `filter` (object)
  - `categories` (array of string, items enum: tags, chats, notes, attachments, incidentInfo, commandAndResults, playbookTaskResult, playbookTaskStartAndDone, playbookErrors): The categories you want to filter and the results you want to receive: - `tags`: Tags added to the investigation. - `chats`: Communication between team members in the form of chat messages. - `notes`: Any entries marked as notes. - `attachments`: Any files uploaded to the War Room in a playbook, script, or by the analyst. - `incidentInfo`: The case history. - `commandAndResults`: Command and return the result of the command. - `playbookTaskResult`: Return the task result. - `playbookTaskStartAndDone`: Task and return the task result. - `playbookErrors`: When there are no playbook errors, the response returned is `0`.
  - `firstID` (string): Return results starting from the investigation ID in `firstID` until the last investigation ID.
  - `fromTime` (string): RFC3339 timestamp. Filter results from the time the entry is created until the latest entry.
  - `lastID` (string): Return results starting from the first investigation ID until the investigation ID in `lastID`.
  - `pagesize` (integer): Filter the results by the number of entries you want returned. `"pagesize": 0` returns all the results.
  - `tags` (array of string): If using the filter category of `tags`, include the tags you want to filter by.
- `id` (string): The unique identifier of the case or alert for which the War Room entry is created. - Case IDs must be prefixed with `INCIDENT-` (for example, `INCIDENT-3`). - Alert IDs should be provided without any prefix (for example, `3`).
Responses:
- 200: OK
  - `data` (array of object)
    - `category` (string)
    - `contents` (string)
    - `created` (string)
    - `format` (string)
    - `id` (string)
    - `investigationId` (string)
    - `isTodo` (boolean)
    - `modified` (string)
    - `parentContent` (string)
    - `tags` (array of string)
    - `user` (string)
  - `total` (integer)
- 400: Bad Request
  - `reply`
- 401: Unauthorized
  - `reply`
- 402: Payment Required
  - `reply`
- 403: Forbidden
  - `reply`
- 500: Internal Server Error
  - `reply`

Schemas:
- `reply` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP response code.
    - `err_extra` (string): Additional information describing the error.
    - `err_msg` (string): Error message.

## Add War Room entries

[only XSIAM]

> Add an entry to the cases or alert War Room, including data.\
> Note: This endpoint only adds entries to existing War Rooms; it does not create them. Ensure that the War Room already exists before making this request.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Add an entry to the cases or alert War Room, including data.\
> Note: This endpoint only adds entries to existing War Rooms; it does not create them. Ensure that the War Room already exists before making this request.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Add an entry to the cases or alert War Room, including data.\
> Note: This endpoint only adds entries to existing War Rooms; it does not create them. Ensure that the War Room already exists before making this request.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

Server: `https://api-yourfqdn`

Tag `Cases`

**POST** `/public_api/v1/entries/insert` (post-public_api-v1-entries-insert)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `data` (string): The data you want to add or the command you want to run in the War Room.
- `id` (string): The unique identifier of the case/issue or alert for which the War Room entry is created. - Case or issue IDs must be prefixed with `INCIDENT-` (for example, `INCIDENT-3`). - Alert IDs should be provided without any prefix (for example, `3`).
Responses:
- 200: OK
  - `IndicatorTimeline` (integer)
  - `InstanceID` (string)
  - `Relationships` (string)
  - `brand` (string)
  - `cacheVersn` (integer)
  - `category` (string)
  - `contents` (string)
  - `contentsSize` (integer)
  - `created` (string)
  - `cronView` (boolean)
  - `endingDate` (string)
  - `entryTask` (object)
  - `errorSource` (string)
  - `file` (string)
  - `fileID` (string)
  - `fileMetadata` (object)
  - `format` (string)
  - `id` (string)
  - `incidentCreationTime` (string)
  - `investigationCreationTime` (string)
  - `investigationId` (string)
  - `isTodo` (boolean)
  - `mirrored` (boolean)
  - `modified` (string)
  - `note` (boolean)
  - `parentContent` (object)
  - `parentEntryTruncated` (boolean)
  - `parentId` (string)
  - `pinned` (boolean)
  - `playbookId` (string)
  - `recurrent` (boolean)
  - `reputationSize` (integer)
  - `reputations` (object)
  - `retryTime` (string)
  - `scheduled` (boolean)
  - `scheduledEntryGuid` (string)
  - `sizeInBytes` (integer)
  - `startDate` (string)
  - `system` (string)
  - `tags` (string)
  - `tagsRaw` (string)
  - `taskId` (string)
  - `times` (integer)
  - `timezoneOffset` (integer)
  - `type` (integer)
  - `user` (string)
  - `version` (integer)
- 400: Bad Request
  - `reply`
- 401: Unauthorized
  - `reply`
- 402: Payment Required
  - `reply`
- 403: Forbidden
  - `reply`
- 500: Internal Server Error
  - `reply`

Schemas:
- `reply` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP response code.
    - `err_extra` (string): Additional information describing the error.
    - `err_msg` (string): Error message.
