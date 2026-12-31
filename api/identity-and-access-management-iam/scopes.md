# Scopes
Applies to: XSIAM XDR CLOUD AGENTIX
src: xsiam-api/identity-and-access-management-iam/scopes, xdr-api/identity-and-access-management-iam/scopes, cortex-cloud-api/cortex-platform-identity-and-access-management-iam/scopes, agentix-api/cortex-platform-iam/scopes

Operations for managing Scope-Based Access Control (SBAC) configurations for users, groups, and API keys.

## Retrieve an existing scope

> This API endpoint allows retrieving the scope details for a specific entity type and entity ID. For possible 'mode' and 'entity\_type' values, please refer to the enum documentation for 'ModeType' and 'EntityType'.

[only XSIAM XDR CLOUD]

[shared B0010]

[/only]

[only AGENTIX]

Server: `https://api-{{fqdn}}`

[/only]

Tag `Scopes`

[only XSIAM XDR CLOUD]

**GET** `/platform/iam/v1/scope/{entity_type}/{entity_id}` (getScope)
Path parameters: `entity_type` (`EntityType`, required): Full name of the entity's type; `entity_id` (string, required): Full id of the entity
Responses:
- 200: Successfully retrieved scope
  - `data` (object, required)
  - `metadata` (`Metadata`)
- 401: Unauthorized access
  - (object)
- 403: Unauthorized access due to lack of sufficient permissions. This includes Instance Administrator privilege escalation errors: non-admin API keys cannot assign, modify, or delete entities that have the Instance Administrator role.
  - `reply` (object, required)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string, required)
    - `metadata` (object, required)
- 500: Internal server error. A unified status for API communication type errors.

[/only]

[only AGENTIX]

**GET** `/platform/iam/v1/scope/{entity_type}/{entity_id}` (getScope)
Path parameters: `entity_type` (`EntityType`, required): Full name of the entity's type; `entity_id` (string, required): Full id of the entity
Responses:
- 200: Successfully retrieved scope
  - `metadata` (`Metadata`)
- 401: Unauthorized access
  - (object)
- 403: Unauthorized access due to lack of sufficient permissions. This includes Instance Administrator privilege escalation errors: non-admin API keys cannot assign, modify, or delete entities that have the Instance Administrator role.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string, required)
- 500: Internal server error. A unified status for API communication type errors.

[/only]

Schemas:
- `EntityType` (string, enum: user, user-group, api-key): The type of entity - Possible values: user (Signifies that the entity is a user), usergroup (Signifies that the entity is a custom or AD user group), apikey (Signifies that the entity is an API key)
  - (string, enum: user, user-group, api-key): The type of entity - Possible values: user (Signifies that the entity is a user), usergroup (Signifies that the entity is a custom or AD user group), apikey (Signifies that the entity is an API key)
- `Metadata` (object): Metadata for the response
  - (object): Metadata for the response

## Edit an existing scope

> This API endpoint allows editing the scope details for a specific entity type and entity ID. For possible 'mode' and 'entity\_type' values, please refer to the enum documentation for 'ModeType' and 'EntityType'. Please note that the 'datasets\_rows' field can only be passed in to the request body if the dataset scope configuration is enabled for the tenant. Dataset row-level scoping is available only on Cortex tenants where the feature has been activated — it is not configurable through the UI or a public API. Contact your Palo Alto Networks account team to enable this feature. When dataset scope is enabled, the 'datasets\_rows' field becomes mandatory in every scope edit request; omitting it returns a 400 error.

[only XSIAM XDR CLOUD]

[shared B0010]

[/only]

[only AGENTIX]

Server: `https://api-{{fqdn}}`

[/only]

Tag `Scopes`

[only XSIAM XDR CLOUD]

**PUT** `/platform/iam/v1/scope/{entity_type}/{entity_id}` (editScope)
Path parameters: `entity_type` (`EntityType`, required): Full name of the entity's type; `entity_id` (string, required): Full id of the entity
Request body (application/json, required): The scope configuration updates for the specified entity:
- `ScopeEditRequest`
Responses:
- 200: Scope edited successfully
  - `data` (object, required)
    - `message` (string, required): Success message indicating the scope was edited
- 400: Bad request for scope edit call
  - `data` (object, required)
    - `err_msg` (string, required): Error message describing the issue
    - `metadata` (object, required)
      - `err_code` (integer, required): HTTP error code
      - `err_extra` (string, required): Additional error details
- 401: Unauthorized access
  - (object)
- 403: Unauthorized access due to lack of sufficient permissions. This includes Instance Administrator privilege escalation errors: non-admin API keys cannot assign, modify, or delete entities that have the Instance Administrator role.
  - `reply` (object, required)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string, required)
    - `metadata` (object, required)
- 500: Internal server error. A unified status for API communication type errors.

Schemas:
- `EntityType` (string, enum: user, user-group, api-key): The type of entity - Possible values: user (Signifies that the entity is a user), usergroup (Signifies that the entity is a custom or AD user group), apikey (Signifies that the entity is an API key)
  - (string, enum: user, user-group, api-key): The type of entity - Possible values: user (Signifies that the entity is a user), usergroup (Signifies that the entity is a custom or AD user group), apikey (Signifies that the entity is an API key)
- `ScopeEditRequest` (object)
  - `request_data` (object, required): Scope configuration data to update
    - `assets` (`AssetsScopeRequest`)
    - `cases_issues` (`CasesIssuesScopeRequest`)
    - `datasets_rows` (`DatasetsRowsScope`)
    - `endpoints` (`EndpointsScopeRequest`)
- `AssetsScopeRequest` (object): Asset scope configuration for request payloads
  - Asset scope configuration for request payloads
  - `asset_group_ids` (array of integer): List of asset group IDs when configuring scope (used in PUT requests)
  - `mode` (string, enum: no_scope, see_all, scope): Access mode for assets. Use 'scope' to limit access to specific asset groups, 'see_all' for full access, or 'no_scope' for no access
- `CasesIssuesScopeRequest` (object): Cases and issues scope configuration for requests
  - Cases and issues scope configuration for requests
  - `include_cases_issues_empty_entities` (boolean): Whether to include cases and issues that have no associated entities/tags
  - `mode` (string, enum: no_scope, see_all, scope): Access mode for cases and issues
  - `names` (array of string): List of tag names when configuring scope
- `DatasetFilter` (object): Row-level filter for a specific dataset
  - Row-level filter for a specific dataset
  - `dataset` (string, required): Name of the dataset to apply the filter to
  - `filter` (string, required): Filter expression to limit data access (e.g., '_collector_name = collector_1')
- `DatasetsRowsScope` (object): Dataset rows scope configuration for row-level data access filtering. Only available on Cortex tenants with the dataset scope feature enabled. When the feature is enabled, this field is mandatory in scope edit requests.
  - Dataset rows scope configuration for row-level data access filtering. Only available on Cortex tenants with the dataset scope feature enabled. When the feature is enabled, this field is mandatory in scope edit requests.
  - `default_filter_mode` (string, enum: no_scope, see_all): Default behavior for datasets not explicitly listed in filters. 'no_scope' means no access to unlisted datasets, 'see_all' means full access to unlisted datasets
  - `filters` (array of `DatasetFilter`): List of dataset-specific filters to apply row-level access control
- `EndpointGroupsScopeRequest` (object): Endpoint groups scope configuration for requests
  - Endpoint groups scope configuration for requests
  - `mode` (string, enum: no_scope, see_all, scope, any): Access mode for endpoint groups
  - `names` (array of string): List of endpoint group names when configuring scope
- `EndpointTagsScopeRequest` (object): Endpoint tags scope configuration for requests
  - Endpoint tags scope configuration for requests
  - `mode` (string, enum: no_scope, see_all, scope, any): Access mode for endpoint tags
  - `names` (array of string): List of endpoint tag names when configuring scope
- `EndpointsScopeRequest` (object): Endpoint scope configuration for request payloads
  - Endpoint scope configuration for request payloads
  - `endpoint_groups` (`EndpointGroupsScopeRequest`)
  - `endpoint_tags` (`EndpointTagsScopeRequest`)

[/only]

[only AGENTIX]

**PUT** `/platform/iam/v1/scope/{entity_type}/{entity_id}` (editScope)
Path parameters: `entity_type` (`EntityType`, required): Full name of the entity's type; `entity_id` (string, required): Full id of the entity
Request body (application/json, required):
- `ScopeEditRequest`
Responses:
- 200: Scope edited successfully
  - `data` (object, required)
    - `message` (string, required): Success message indicating the scope was edited
- 400: Bad request for scope edit call
  - `data` (object, required)
    - `err_msg` (string, required): Error message describing the issue
    - `metadata` (object, required)
      - `err_code` (integer, required): HTTP error code
      - `err_extra` (string, required): Additional error details
- 401: Unauthorized access
  - (object)
- 403: Unauthorized access due to lack of sufficient permissions. This includes Instance Administrator privilege escalation errors: non-admin API keys cannot assign, modify, or delete entities that have the Instance Administrator role.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string, required)
- 500: Internal server error. A unified status for API communication type errors.

Schemas:
- `EntityType` (string, enum: user, user-group, api-key): The type of entity - Possible values: user (Signifies that the entity is a user), usergroup (Signifies that the entity is a custom or AD user group), apikey (Signifies that the entity is an API key)
  - (string, enum: user, user-group, api-key): The type of entity - Possible values: user (Signifies that the entity is a user), usergroup (Signifies that the entity is a custom or AD user group), apikey (Signifies that the entity is an API key)
- `ScopeEditRequest` (object)
  - `request_data` (object, required)
    - `tagless_scope` (object): Definition of tagless scope configuration
    - `tags_scope` (object): Definition of tags scope configuration

[/only]
