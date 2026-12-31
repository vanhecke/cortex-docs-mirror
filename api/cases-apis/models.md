# Models
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cases-apis/models, xdr-api/cases-apis/models, cortex-cloud-api/cases-apis/models

## The reply object

Schemas:
- `reply` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP response code.
    - `err_extra` (string): Additional information describing the error.
    - `err_msg` (string): Error message.

## The UpdateCase object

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

## The Case object

Schemas:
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

## The Asset object

Schemas:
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

## The CaseArtifact object

Schemas:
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
- `CaseArtifact` (object)
  - `case_id` (integer): Case ID for which the artifacts are fetched
  - `file_artifacts` (object)
    - `DATA` (array of `Artifact`)
    - `TOTAL_COUNT` (integer)
  - `network_artifacts` (object)
    - `DATA` (array of `Artifact`)
    - `TOTAL_COUNT` (integer)

## The Artifact object

Schemas:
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

## The CaseSchemaField object

Schemas:
- `CaseSchemaField` (object): Describes a single field in the cases schema
  - Describes a single field in the cases schema
  - `data_type` (string): Data type of the field value (e.g. TEXT, INT, TIMESTAMP, BOOLEAN, ARRAY, JSON)
  - `field_name` (string): Internal field name used to identify the case field
  - `field_pretty_name` (string): Human-readable display name for the field
