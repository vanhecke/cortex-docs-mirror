# Detection Rules
Applies to: XDR CLOUD
src: xdr-api/detection-rules-management/detection-rules, cortex-cloud-api/detection-rules-management/detection-rules

API for managing detection rules including CRUD operations for security policies, compliance metadata, and rule configurations.

## Create Detection Rule

> Creates a new detection rule with the specified configuration including name, severity, query, and compliance metadata. The rule will be validated and persisted if all required fields are provided correctly.

[shared B0003]

Tag `Detection Rules`

**POST** `/public_api/v1/rule` (createDetectionRule)
Headers: `x-xdr-auth-id` (string, required): api_key_id authentication identifier
Request body (application/json, required): Request body for creating a detection rule:
- `CreateRuleRequest`
Responses:
- 201: Rule successfully created
  - `RuleResponse`
- 400: Bad Request - Invalid parameters
  - `ValidationErrorResponse`
- 401: Unauthorized
- 403: Forbidden
- 409: Conflict - Rule with same name already exists
  - `ValidationErrorResponse`
- 429: Too Many Requests
- 500: Internal Server Error
  - `ValidationErrorResponse`
- 502: Bad Gateway
- 503: Service Unavailable

Schemas:
- `CreateRuleRequest` (object): Request body for creating a detection rule
  - Request body for creating a detection rule
  - `asset_types` (array of string, required, minItems 1, maxItems 1, items pattern `\S`): Array with single asset type identifier (exactly one required)
  - `class` (string, pattern `\S`): Rule class - Must be 'config' (CSPM)
  - `compliance_metadata` (array of `ComplianceMetadataRequest`, maxItems 100): List of compliance metadata with control IDs
  - `description` (string, maxLength 2000): Detailed rule description
  - `enabled` (boolean): Rule enabled status (default: true)
  - `labels` (array of string, maxItems 50, items maxLength 100): Custom labels (max 50, each max 100 chars)
  - `metadata` (): Metadata containing issue information
    - allOf:
      - `MetadataRequest`
    - (): Metadata containing issue information
  - `name` (string, required, maxLength 255, pattern `\S`): Unique rule name
  - `query` (required): Query object containing XQL
    - allOf:
      - `QueryRequest`
    - (): Query object containing XQL
  - `severity` (string, required, pattern `\S`): Rule severity (low, medium, high, critical, informational)
  - `type` (string): Rule type - Must be 'DETECTION' (can be inferred if not provided)
- `RuleResponse` (object): Response for rule operations
  - Response for rule operations
  - `asset_types` (array of string): Array of asset type identifiers
  - `compliance_metadata` (array of `ComplianceMetadata1`): Array of compliance metadata objects with full standard and control information
  - `created_by` (string): Creator identifier
  - `created_on` (integer int64): Creation timestamp (epoch milliseconds)
  - `deleted` (boolean): Deletion status
  - `deleted_at` (integer int64): Deletion timestamp (epoch milliseconds)
  - `deleted_by` (string): User who deleted the rule
  - `description` (string): Rule description
  - `enabled` (boolean): Rule enabled status
  - `id` (string): Unique rule identifier
  - `labels` (array of string): Custom labels
  - `last_modified_by` (string): Last modifier
  - `last_modified_on` (integer int64): Last modification timestamp (epoch milliseconds)
  - `metadata` (): Metadata containing issue information
    - allOf:
      - `MetadataResponse`
    - (): Metadata containing issue information
  - `name` (string): Rule name
  - `providers` (array of string): Cloud providers (derived from asset_types)
  - `query` (): Query object
    - allOf:
      - `QueryResponse`
    - (): Query object
  - `rule_class` (string): Rule class
  - `severity` (string): Rule severity
  - `system_default` (boolean): System default rule indicator
  - `type` (string): Rule type
- `ValidationErrorResponse` (object)
  - `err_msg` (string)
  - `metadata` (`Metadata1`)
- `ComplianceMetadata1` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string): Compliance control identifier
  - `control_name` (string): Full name of the compliance control
  - `standard_name` (string): Full name of the compliance standard
- `ComplianceMetadataRequest` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string, required, pattern `\S`): Compliance control identifier
- `ErrorDetail` (object)
  - `field` (string)
  - `message` (string)
- `IssueRequest` (object): Issue information
  - Issue information
  - `recommendation` (string, maxLength 5000): Remediation steps
- `IssueResponse` (object): Issue information
  - Issue information
  - `recommendation` (string): Remediation steps
- `Metadata1` (object)
  - `err_extra` (array of `ErrorDetail`)
- `MetadataRequest` (object): Metadata object
  - Metadata object
  - `issue` (): Issue information
    - allOf:
      - `IssueRequest`
    - (): Issue information
- `MetadataResponse` (object): Metadata object
  - Metadata object
  - `issue` (): Issue information
    - allOf:
      - `IssueResponse`
    - (): Issue information
- `QueryRequest` (object): Query object
  - Query object
  - `xql` (string, required, pattern `\S`): Valid XQL query string
- `QueryResponse` (object): Query object
  - Query object
  - `xql` (string): XQL query string

## Get Detection Rules

> Searches for detection rules based on filter criteria with support for pagination and sorting. Returns a list of rules matching the specified filters.

[shared B0003]

Tag `Detection Rules`

**POST** `/public_api/v1/rule/search` (searchDetectionRules)
Headers: `x-xdr-auth-id` (string, required): api_key_id authentication identifier
Request body (application/json, required): Request body for filtering and sorting detection rules:
- `RulesPublicDataRequest`
Responses:
- 200: OK
  - `PublicRulesResponse`
- 400: Bad Request
  - `ValidationErrorResponse`
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
  - `ValidationErrorResponse`
- 429: Too many requests
- 500: Internal Server Error
  - `ValidationErrorResponse`
- 502: Bad Gateway
- 503: Service Unavailable

[only XDR]

Schemas:
- `RulesPublicDataRequest` (object): Request body for querying detection rules
  - Request body for querying detection rules
  - `filter` (): Filter criteria for searching rules
    - allOf:
      - `FilterCriteria`
    - (): Filter criteria for searching rules
  - `search_from` (integer int32): Offset index for pagination
  - `search_to` (integer int32): Ending index for pagination. The default is 100, and it can be up to 1000.For example, when `search_from` is `10` and `search_to` is `100`, the API retrieves results from index `10` through `100`
  - `sort` (array of `SortCriteria`): Sort criteria
- `PublicRulesResponse` (object): Response containing a list of detection rules with metadata
  - Response containing a list of detection rules with metadata
  - `data` (array of `RuleData`, required): List of detection rules matching the filter criteria
  - `metadata` (required): Metadata about the response including counts
    - allOf:
      - `Metadata`
    - (): Metadata about the response including counts
- `ValidationErrorResponse` (object)
  - `err_msg` (string)
  - `metadata` (`Metadata1`)
- `ComplianceMetadata` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string): Compliance control identifier
  - `control_name` (string): Full name of the compliance control
  - `standard_name` (string): Full name of the compliance standard
- `ErrorDetail` (object)
  - `field` (string)
  - `message` (string)
- `FilterCriteria` (object): Filter criteria supporting AND/OR logical operations and direct field searches
  - Filter criteria supporting AND/OR logical operations and direct field searches
  - `AND` (array of `FilterCriteria`): Array of filter criteria to be combined with AND logic
  - `OR` (array of `FilterCriteria`): Array of filter criteria to be combined with OR logic
  - `SEARCH_FIELD` (string): Field name to search on
  - `SEARCH_TYPE` (string): Search operation type (EQ, NEQ, CONTAINS, NCONTAINS)
  - `SEARCH_VALUE` (string): Value to search for
- `Metadata` (object): Metadata containing count information
  - Metadata containing count information
  - `filter_count` (integer int64, required): Number of rules matching the filter criteria
  - `total_count` (integer int64, required): Total number of rules available
- `Metadata1` (object)
  - `err_extra` (array of `ErrorDetail`)
- `RuleData` (object): Detection rule data
  - Detection rule data
  - `asset_types` (array of string): Array of asset type identifiers
  - `class` (string, required): Rule class
  - `compliance_metadata` (array of `ComplianceMetadata`): Array of compliance metadata objects with full standard and control information
  - `compliance_standards` (array of string): List of compliance standards associated with the rule
  - `created_by` (string, required): User who created the rule
  - `created_on` (integer int64, required): Timestamp when the rule was created (milliseconds since epoch)
  - `description` (string, required): Detailed description of the rule
  - `enabled` (boolean, required): Whether the rule is enabled
  - `id` (string, required): Unique identifier of the rule
  - `labels` (array of string): Custom labels associated with the rule
  - `last_modified_by` (string, required): User who last modified the rule
  - `last_modified_on` (integer int64, required): Timestamp when the rule was last modified (milliseconds since epoch)
  - `module` (string, required): Module the rule belongs to
  - `name` (string, required): Name of the rule
  - `provider` (string, required): Cloud provider
  - `severity` (string, required, enum: low, medium, high, critical, informational): Severity level of the rule
  - `system_default` (boolean, required): Whether this is a system default rule
  - `type` (string, required, enum: config, network, audit_event, anomaly, data): Type of the rule
- `SortCriteria` (object)
  - `FIELD` (string, required, pattern `\S`): Field name to sort by
  - `ORDER` (string): Sort order (ASC or DESC)

[/only]

[only CLOUD]

Schemas:
- `RulesPublicDataRequest` (object): Request body for querying detection rules
  - Request body for querying detection rules
  - `filter` (): Filter criteria for searching rules
    - allOf:
      - `FilterCriteria`
    - (): Filter criteria for searching rules
  - `search_from` (integer int32): Offset index for pagination
  - `search_to` (integer int32, maximum 1000, default `100`): Ending index for pagination. The default is 100, and it can be up to 1000. For example, when `search_from` is `10` and `search_to` is `100`, the API retrieves results from index `10` through `100`.
  - `sort` (array of `SortCriteria`): Sort criteria
- `PublicRulesResponse` (object): Response containing a list of detection rules with metadata
  - Response containing a list of detection rules with metadata
  - `data` (array of `RuleData`, required): List of detection rules matching the filter criteria
  - `metadata` (required): Metadata about the response including counts
    - allOf:
      - `Metadata`
    - (): Metadata about the response including counts
- `ValidationErrorResponse` (object)
  - `err_msg` (string)
  - `metadata` (`Metadata1`)
- `ComplianceMetadata` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string): Compliance control identifier
  - `control_name` (string): Full name of the compliance control
  - `standard_name` (string): Full name of the compliance standard
- `ErrorDetail` (object)
  - `field` (string)
  - `message` (string)
- `FilterCriteria` (object): Filter criteria supporting AND/OR logical operations and direct field searches
  - Filter criteria supporting AND/OR logical operations and direct field searches
  - `AND` (array of `FilterCriteria`): Array of filter criteria to be combined with AND logic
  - `OR` (array of `FilterCriteria`): Array of filter criteria to be combined with OR logic
  - `SEARCH_FIELD` (string): Field name to search on
  - `SEARCH_TYPE` (string): Search operation type (EQ, NEQ, CONTAINS, NCONTAINS)
  - `SEARCH_VALUE` (string): Value to search for
- `Metadata` (object): Metadata containing count information
  - Metadata containing count information
  - `filter_count` (integer int64, required): Number of rules matching the filter criteria
  - `total_count` (integer int64, required): Total number of rules available
- `Metadata1` (object)
  - `err_extra` (array of `ErrorDetail`)
- `RuleData` (object): Detection rule data
  - Detection rule data
  - `asset_types` (array of string): Array of asset type identifiers
  - `class` (string, required): Rule class
  - `compliance_metadata` (array of `ComplianceMetadata`): Array of compliance metadata objects with full standard and control information
  - `compliance_standards` (array of string): List of compliance standards associated with the rule
  - `created_by` (string, required): User who created the rule
  - `created_on` (integer int64, required): Timestamp when the rule was created (milliseconds since epoch)
  - `description` (string, required): Detailed description of the rule
  - `enabled` (boolean, required): Whether the rule is enabled
  - `id` (string, required): Unique identifier of the rule
  - `labels` (array of string): Custom labels associated with the rule
  - `last_modified_by` (string, required): User who last modified the rule
  - `last_modified_on` (integer int64, required): Timestamp when the rule was last modified (milliseconds since epoch)
  - `module` (string, required): Module the rule belongs to
  - `name` (string, required): Name of the rule
  - `provider` (string, required): Cloud provider
  - `severity` (string, required, enum: low, medium, high, critical, informational): Severity level of the rule
  - `system_default` (boolean, required): Whether this is a system default rule
  - `type` (string, required, enum: config, network, audit_event, anomaly, data): Type of the rule
- `SortCriteria` (object)
  - `FIELD` (string, required, pattern `\S`): Field name to sort by
  - `ORDER` (string): Sort order (ASC or DESC)

[/only]

## Get Rule By Id

> Retrieves a specific detection rule by its unique identifier. Returns the complete rule configuration including query, compliance metadata, and labels.

[shared B0003]

Tag `Detection Rules`

**GET** `/public_api/v1/rule/{id}` (getDetectionRuleById)
Headers: `x-xdr-auth-id` (string, required): api_key_id authentication identifier
Path parameters: `id` (string, required): Unique identifier of the detection rule to retrieve
Responses:
- 200: Rule successfully retrieved
  - `RuleResponse`
- 400: Bad Request - Invalid ID format
  - `ValidationErrorResponse`
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found - Rule does not exist
  - `ValidationErrorResponse`
- 429: Too Many Requests
- 500: Internal Server Error
  - `ValidationErrorResponse`
- 502: Bad Gateway
- 503: Service Unavailable

Schemas:
- `RuleResponse` (object): Response for rule operations
  - Response for rule operations
  - `asset_types` (array of string): Array of asset type identifiers
  - `compliance_metadata` (array of `ComplianceMetadata1`): Array of compliance metadata objects with full standard and control information
  - `created_by` (string): Creator identifier
  - `created_on` (integer int64): Creation timestamp (epoch milliseconds)
  - `deleted` (boolean): Deletion status
  - `deleted_at` (integer int64): Deletion timestamp (epoch milliseconds)
  - `deleted_by` (string): User who deleted the rule
  - `description` (string): Rule description
  - `enabled` (boolean): Rule enabled status
  - `id` (string): Unique rule identifier
  - `labels` (array of string): Custom labels
  - `last_modified_by` (string): Last modifier
  - `last_modified_on` (integer int64): Last modification timestamp (epoch milliseconds)
  - `metadata` (): Metadata containing issue information
    - allOf:
      - `MetadataResponse`
    - (): Metadata containing issue information
  - `name` (string): Rule name
  - `providers` (array of string): Cloud providers (derived from asset_types)
  - `query` (): Query object
    - allOf:
      - `QueryResponse`
    - (): Query object
  - `rule_class` (string): Rule class
  - `severity` (string): Rule severity
  - `system_default` (boolean): System default rule indicator
  - `type` (string): Rule type
- `ValidationErrorResponse` (object)
  - `err_msg` (string)
  - `metadata` (`Metadata1`)
- `ComplianceMetadata1` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string): Compliance control identifier
  - `control_name` (string): Full name of the compliance control
  - `standard_name` (string): Full name of the compliance standard
- `ErrorDetail` (object)
  - `field` (string)
  - `message` (string)
- `IssueResponse` (object): Issue information
  - Issue information
  - `recommendation` (string): Remediation steps
- `Metadata1` (object)
  - `err_extra` (array of `ErrorDetail`)
- `MetadataResponse` (object): Metadata object
  - Metadata object
  - `issue` (): Issue information
    - allOf:
      - `IssueResponse`
    - (): Issue information
- `QueryResponse` (object): Query object
  - Query object
  - `xql` (string): XQL query string

## Delete Detection Rule

> Permanently deletes a detection rule by its unique identifier. This action cannot be undone. Only custom rules can be deleted; system default rules cannot be removed.

[shared B0003]

Tag `Detection Rules`

**DELETE** `/public_api/v1/rule/{id}` (deleteDetectionRule)
Headers: `x-xdr-auth-id` (string, required): api_key_id authentication identifier
Path parameters: `id` (string, required): Unique identifier of the detection rule to delete
Responses:
- 204: Rule successfully deleted (no content)
- 400: Bad Request - Invalid ID format
  - `ValidationErrorResponse`
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found - Rule does not exist
  - `ValidationErrorResponse`
- 429: Too Many Requests
- 500: Internal Server Error
  - `ValidationErrorResponse`
- 502: Bad Gateway
- 503: Service Unavailable

Schemas:
- `ValidationErrorResponse` (object)
  - `err_msg` (string)
  - `metadata` (`Metadata1`)
- `ErrorDetail` (object)
  - `field` (string)
  - `message` (string)
- `Metadata1` (object)
  - `err_extra` (array of `ErrorDetail`)

## Update Detection Rule

> Updates an existing detection rule with the provided fields. Only the fields included in the request body will be updated. The rule\_class field is required for validation.

[shared B0003]

Tag `Detection Rules`

**PATCH** `/public_api/v1/rule/{id}` (updateDetectionRule)
Headers: `x-xdr-auth-id` (string, required): api_key_id authentication identifier
Path parameters: `id` (string, required): Unique identifier of the detection rule to update
Request body (application/json, required): Request body for updating a detection rule:
- `UpdateRuleRequest`
Responses:
- 200: Rule successfully updated
  - `RuleResponse`
- 400: Bad Request - Invalid parameters
  - `ValidationErrorResponse`
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found - Rule does not exist
  - `ValidationErrorResponse`
- 409: Conflict - Name already exists
  - `ValidationErrorResponse`
- 429: Too Many Requests
- 500: Internal Server Error
  - `ValidationErrorResponse`
- 502: Bad Gateway
- 503: Service Unavailable

Schemas:
- `UpdateRuleRequest` (object): Request body for updating a detection rule
  - Request body for updating a detection rule
  - `asset_types` (array of string, minItems 1, maxItems 1): Array with single asset type identifier (exactly one if provided)
  - `compliance_metadata` (array of `ComplianceMetadataRequest1`, maxItems 100): List of compliance metadata with control IDs
  - `description` (string, maxLength 2000): Rule description
  - `enabled` (boolean): Rule enabled status
  - `labels` (array of string, maxItems 50, items maxLength 100): Custom labels (max 50, each max 100 chars)
  - `metadata` (): Metadata containing issue information
    - allOf:
      - `MetadataRequest1`
    - (): Metadata containing issue information
  - `name` (string, maxLength 255): Rule name (must be unique if changed)
  - `query` (): Query object containing XQL (only editable for custom config rules with XQL)
    - allOf:
      - `QueryRequest1`
    - (): Query object containing XQL (only editable for custom config rules with XQL)
  - `rule_class` (string, required): Rule class - Must be 'config' (CSPM)
  - `severity` (string): Rule severity (low, medium, high, critical, informational)
  - `type` (string): Rule type - Must be 'DETECTION'
- `RuleResponse` (object): Response for rule operations
  - Response for rule operations
  - `asset_types` (array of string): Array of asset type identifiers
  - `compliance_metadata` (array of `ComplianceMetadata1`): Array of compliance metadata objects with full standard and control information
  - `created_by` (string): Creator identifier
  - `created_on` (integer int64): Creation timestamp (epoch milliseconds)
  - `deleted` (boolean): Deletion status
  - `deleted_at` (integer int64): Deletion timestamp (epoch milliseconds)
  - `deleted_by` (string): User who deleted the rule
  - `description` (string): Rule description
  - `enabled` (boolean): Rule enabled status
  - `id` (string): Unique rule identifier
  - `labels` (array of string): Custom labels
  - `last_modified_by` (string): Last modifier
  - `last_modified_on` (integer int64): Last modification timestamp (epoch milliseconds)
  - `metadata` (): Metadata containing issue information
    - allOf:
      - `MetadataResponse`
    - (): Metadata containing issue information
  - `name` (string): Rule name
  - `providers` (array of string): Cloud providers (derived from asset_types)
  - `query` (): Query object
    - allOf:
      - `QueryResponse`
    - (): Query object
  - `rule_class` (string): Rule class
  - `severity` (string): Rule severity
  - `system_default` (boolean): System default rule indicator
  - `type` (string): Rule type
- `ValidationErrorResponse` (object)
  - `err_msg` (string)
  - `metadata` (`Metadata1`)
- `ComplianceMetadata1` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string): Compliance control identifier
  - `control_name` (string): Full name of the compliance control
  - `standard_name` (string): Full name of the compliance standard
- `ComplianceMetadataRequest1` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string): Compliance control identifier
- `ErrorDetail` (object)
  - `field` (string)
  - `message` (string)
- `IssueRequest1` (object): Issue information
  - Issue information
  - `recommendation` (string, maxLength 5000): Remediation steps
- `IssueResponse` (object): Issue information
  - Issue information
  - `recommendation` (string): Remediation steps
- `Metadata1` (object)
  - `err_extra` (array of `ErrorDetail`)
- `MetadataRequest1` (object): Metadata object
  - Metadata object
  - `issue` (): Issue information
    - allOf:
      - `IssueRequest1`
    - (): Issue information
- `MetadataResponse` (object): Metadata object
  - Metadata object
  - `issue` (): Issue information
    - allOf:
      - `IssueResponse`
    - (): Issue information
- `QueryRequest1` (object): Query object
  - Query object
  - `xql` (string): XQL query string (only editable for custom config rules with XQL)
- `QueryResponse` (object): Query object
  - Query object
  - `xql` (string): XQL query string
