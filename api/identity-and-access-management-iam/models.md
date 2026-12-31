# Models
Applies to: XSIAM XDR
src: xsiam-api/identity-and-access-management-iam/models, xdr-api/identity-and-access-management-iam/models

## The SsoUserCreateRequest object

Schemas:
- `SsoUserCreateRequest` (object): Request body for creating an SSO user. At least one of `role_id` or `user_groups` is required.
  - anyOf:
    - `role_id` (string, required)
  - Request body for creating an SSO user. At least one of `role_id` or `user_groups` is required.
  - `role_id` (string, minLength 1, maxLength 256): ID of the role to assign to the user directly, as returned in the `role_id` field of GET /platform/iam/v1/role (for example `investigation`). This is the role ID, not the display name (`pretty_name`, for example `Investigator`). The Account Admin role is not allowed.
  - `user_email` (string email, required, minLength 1, maxLength 256): Email address of the SSO user. Must be a valid email address. Case-insensitive.
  - `user_first_name` (string, required, minLength 1, maxLength 256): First name of the user. The following characters are not allowed: < > & " ` ; { } [ ] \
  - `user_groups` (array of string, minItems 1, items minLength 1): IDs of the user groups to add the user to (as returned by GET /platform/iam/v1/user-group). If `role_id` is not provided, at least one of these groups must have an assigned role.
  - `user_last_name` (string, required, minLength 1, maxLength 256): Last name of the user. The following characters are not allowed: < > & " ` ; { } [ ] \

## The SsoUserDeleteRequest object

Schemas:
- `SsoUserDeleteRequest` (object): Request body for deleting an SSO user.
  - Request body for deleting an SSO user.
  - `user_email` (string email, required, minLength 1, maxLength 256): Email address of the SSO user. Must be a valid email address. Case-insensitive.

## The SsoUserGroup object

Schemas:
- `SsoUserGroup` (object)
  - `group_id` (string): Unique identifier of the user group.
  - `group_name` (string): Name of the user group.

## The SsoUser object

Schemas:
- `SsoUser` (object)
  - `groups` (array of `SsoUserGroup`): Lists only the groups you specified in `user_groups`, not any parent groups the user belongs to through nesting. To see every group the user belongs to, use Get User (`GET /platform/iam/v1/user/{user_email}`).
  - `role_id` (string): ID of the role assigned directly to the user (as sent in the request), or null if the role is inherited only from user groups.
  - `user_email` (string email): Email address of the user (lowercase).
  - `user_first_name` (string): First name of the user.
  - `user_last_name` (string): Last name of the user.
  - `user_type` (string): Type of the user.
- `SsoUserGroup` (object)
  - `group_id` (string): Unique identifier of the user group.
  - `group_name` (string): Name of the user group.

## The SsoUserCreateResponse object

Schemas:
- `SsoUser` (object)
  - `groups` (array of `SsoUserGroup`): Lists only the groups you specified in `user_groups`, not any parent groups the user belongs to through nesting. To see every group the user belongs to, use Get User (`GET /platform/iam/v1/user/{user_email}`).
  - `role_id` (string): ID of the role assigned directly to the user (as sent in the request), or null if the role is inherited only from user groups.
  - `user_email` (string email): Email address of the user (lowercase).
  - `user_first_name` (string): First name of the user.
  - `user_last_name` (string): Last name of the user.
  - `user_type` (string): Type of the user.
- `SsoUserCreateResponse` (object)
  - `reply` (object, required)
    - `user` (`SsoUser`, required)
- `SsoUserGroup` (object)
  - `group_id` (string): Unique identifier of the user group.
  - `group_name` (string): Name of the user group.

## The SsoUserDeleteResponse object

Schemas:
- `SsoUserDeleteResponse` (object)
  - `reply` (object, required)
    - `message` (string, required): Success confirmation message.

## The ErrorResponse object

Schemas:
- `ErrorResponse` (object)
  - `reply` (object, required)
    - `err_code` (integer, required): Error code; equals the HTTP status code.
    - `err_extra` (string): Additional details about the error.
    - `err_msg` (string, required): Error message.

## The Role object

Schemas:
- `Role` (object)
  - `created_by` (string, required): The user or system that created the role
  - `created_ts` (integer, required): The timestamp when the role was created
  - `description` (string, required): A description of the role's purpose and permissions
  - `is_custom` (boolean, required): Indicates if the role is a custom role (true) or a predefined system role (false)
  - `pretty_name` (string, required): The display name for the role
  - `role_id` (string, required): The unique identifier for the role
  - `updated_ts` (integer, required): The timestamp when the role was last updated

## The RoleCreateRequest object

Schemas:
- `RoleCreateRequest` (object): Request object for creating a new role
  - Request object for creating a new role
  - `request_data` (object, required): The data required to create a new role
    - `component_permissions` (array of string, required, minItems 1): List of component permissions for the role. Possible values can be found by using the permission configs API and referring to the `rbac_permissions` field.
    - `dataset_permissions` (array of object): Optional list of dataset permissions. This must be a list of JSONs. The layout for this JSON can be found under the 'DatasetPermission' schema . Note: possible dataset values can be found by using the permission configs API and referring to the `datasetGroups` field.
    - `description` (string): Optional description of the role
    - `pretty_name` (string, required, minLength 1): Name of the role

## The UserGroupCreateRequest object

Schemas:
- `UserGroupCreateRequest` (object): Request object for creating a new user group
  - Request object for creating a new user group
  - `request_data` (object, required): The data required to create a new user group
    - `description` (string): A brief description of the user group's purpose
    - `group_name` (string, required, minLength 1): The unique name for the user group
    - `idp_groups` (array of string): A list of identity provider (IdP) group names to associate with this group
    - `nested_group_ids` (array of string): A list of unique identifiers of child groups to nest in this group. Child groups and their users inherit this group's role. This group does not inherit the roles of its child groups.
    - `role_id` (string): The unique identifier of the role to assign to this group
    - `users` (array of string): A list of user email addresses to add to the group

## The UserGroupEditRequest object

Schemas:
- `UserGroupEditRequest` (object): Request object for editing an existing user group
  - Request object for editing an existing user group
  - `request_data` (object, required): The data fields to update for the user group
    - `description` (string): The updated description for the user group
    - `group_name` (string): The new name for the user group
    - `idp_groups` (array of string): The updated list of associated identity provider (IdP) group names
    - `nested_group_ids` (array of string): The updated list of unique identifiers of child groups nested in this group. Child groups and their users inherit this group's role. This group does not inherit the roles of its child groups.
    - `role_id` (string): The unique identifier of the new role to assign to this group
    - `users` (array of string): The updated list of user email addresses for the group

## The ScopeEditRequest object

Schemas:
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
- `ScopeEditRequest` (object)
  - `request_data` (object, required): Scope configuration data to update
    - `assets` (`AssetsScopeRequest`)
    - `cases_issues` (`CasesIssuesScopeRequest`)
    - `datasets_rows` (`DatasetsRowsScope`)
    - `endpoints` (`EndpointsScopeRequest`)

## The AssetsScope object

Schemas:
- `AssetGroup` (object): Asset group information
  - Asset group information
  - `asset_group_id` (integer): Unique identifier of the asset group
  - `asset_group_name` (string): Display name of the asset group
- `AssetsScope` (object): Asset scope configuration defining access to asset groups
  - Asset scope configuration defining access to asset groups
  - `asset_groups` (array of `AssetGroup`): List of asset groups when mode is 'scope'
  - `mode` (string, enum: no_scope, see_all, scope): Access mode for assets. Use 'scope' to limit access to specific asset groups, 'see_all' for full access, or 'no_scope' for no access

## The AssetGroup object

Schemas:
- `AssetGroup` (object): Asset group information
  - Asset group information
  - `asset_group_id` (integer): Unique identifier of the asset group
  - `asset_group_name` (string): Display name of the asset group

## The AssetsScopeRequest object

Schemas:
- `AssetsScopeRequest` (object): Asset scope configuration for request payloads
  - Asset scope configuration for request payloads
  - `asset_group_ids` (array of integer): List of asset group IDs when configuring scope (used in PUT requests)
  - `mode` (string, enum: no_scope, see_all, scope): Access mode for assets. Use 'scope' to limit access to specific asset groups, 'see_all' for full access, or 'no_scope' for no access

## The DatasetsRowsScope object

Schemas:
- `DatasetFilter` (object): Row-level filter for a specific dataset
  - Row-level filter for a specific dataset
  - `dataset` (string, required): Name of the dataset to apply the filter to
  - `filter` (string, required): Filter expression to limit data access (e.g., '_collector_name = collector_1')
- `DatasetsRowsScope` (object): Dataset rows scope configuration for row-level data access filtering. Only available on Cortex tenants with the dataset scope feature enabled. When the feature is enabled, this field is mandatory in scope edit requests.
  - Dataset rows scope configuration for row-level data access filtering. Only available on Cortex tenants with the dataset scope feature enabled. When the feature is enabled, this field is mandatory in scope edit requests.
  - `default_filter_mode` (string, enum: no_scope, see_all): Default behavior for datasets not explicitly listed in filters. 'no_scope' means no access to unlisted datasets, 'see_all' means full access to unlisted datasets
  - `filters` (array of `DatasetFilter`): List of dataset-specific filters to apply row-level access control

## The DatasetFilter object

Schemas:
- `DatasetFilter` (object): Row-level filter for a specific dataset
  - Row-level filter for a specific dataset
  - `dataset` (string, required): Name of the dataset to apply the filter to
  - `filter` (string, required): Filter expression to limit data access (e.g., '_collector_name = collector_1')

## The EndpointsScope object

Schemas:
- `EndpointGroupsScope` (object): Endpoint groups scope configuration
  - Endpoint groups scope configuration
  - `mode` (string, enum: no_scope, see_all, scope, any): Access mode for endpoint groups. 'scope' limits access to specified groups, 'see_all' grants full access, 'no_scope' denies access, 'any' grants access to any tagged endpoints
  - `names` (array of string): List of endpoint group names when configuring scope (used in requests)
  - `tags` (array of `Tag`): List of endpoint group tags when mode is 'scope'
- `EndpointTagsScope` (object): Endpoint tags scope configuration
  - Endpoint tags scope configuration
  - `mode` (string, enum: no_scope, see_all, scope, any): Access mode for endpoint tags. 'scope' limits access to specified tags, 'see_all' grants full access, 'no_scope' denies access, 'any' grants access to any tagged endpoints
  - `names` (array of string): List of endpoint tag names when configuring scope (used in requests)
  - `tags` (array of `Tag`): List of endpoint tags when mode is 'scope'
- `EndpointsScope` (object): Endpoint scope configuration for endpoint access control
  - Endpoint scope configuration for endpoint access control
  - `endpoint_groups` (`EndpointGroupsScope`)
  - `endpoint_tags` (`EndpointTagsScope`)
- `Tag` (object): Tag information for scope configuration
  - Tag information for scope configuration
  - `tag_id` (string): Unique identifier of the tag (null for special tags like 'Any')
  - `tag_name` (string): Display name of the tag

## The EndpointGroupsScope object

Schemas:
- `EndpointGroupsScope` (object): Endpoint groups scope configuration
  - Endpoint groups scope configuration
  - `mode` (string, enum: no_scope, see_all, scope, any): Access mode for endpoint groups. 'scope' limits access to specified groups, 'see_all' grants full access, 'no_scope' denies access, 'any' grants access to any tagged endpoints
  - `names` (array of string): List of endpoint group names when configuring scope (used in requests)
  - `tags` (array of `Tag`): List of endpoint group tags when mode is 'scope'
- `Tag` (object): Tag information for scope configuration
  - Tag information for scope configuration
  - `tag_id` (string): Unique identifier of the tag (null for special tags like 'Any')
  - `tag_name` (string): Display name of the tag

## The EndpointTagsScope object

Schemas:
- `EndpointTagsScope` (object): Endpoint tags scope configuration
  - Endpoint tags scope configuration
  - `mode` (string, enum: no_scope, see_all, scope, any): Access mode for endpoint tags. 'scope' limits access to specified tags, 'see_all' grants full access, 'no_scope' denies access, 'any' grants access to any tagged endpoints
  - `names` (array of string): List of endpoint tag names when configuring scope (used in requests)
  - `tags` (array of `Tag`): List of endpoint tags when mode is 'scope'
- `Tag` (object): Tag information for scope configuration
  - Tag information for scope configuration
  - `tag_id` (string): Unique identifier of the tag (null for special tags like 'Any')
  - `tag_name` (string): Display name of the tag

## The CasesIssuesScope object

Schemas:
- `CasesIssuesScope` (object): Cases and issues scope configuration
  - Cases and issues scope configuration
  - `include_cases_issues_empty_entities` (boolean): Whether to include cases and issues that have no associated entities/tags
  - `mode` (string, enum: no_scope, see_all, scope): Access mode for cases and issues. 'scope' limits access to specified tags, 'see_all' grants full access, 'no_scope' denies access
  - `names` (array of string): List of tag names when configuring scope (used in requests)
  - `tags` (array of `Tag`): List of case/issue tags when mode is 'scope'
- `Tag` (object): Tag information for scope configuration
  - Tag information for scope configuration
  - `tag_id` (string): Unique identifier of the tag (null for special tags like 'Any')
  - `tag_name` (string): Display name of the tag

## The EndpointsScopeRequest object

Schemas:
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

## The EndpointGroupsScopeRequest object

Schemas:
- `EndpointGroupsScopeRequest` (object): Endpoint groups scope configuration for requests
  - Endpoint groups scope configuration for requests
  - `mode` (string, enum: no_scope, see_all, scope, any): Access mode for endpoint groups
  - `names` (array of string): List of endpoint group names when configuring scope

## The EndpointTagsScopeRequest object

Schemas:
- `EndpointTagsScopeRequest` (object): Endpoint tags scope configuration for requests
  - Endpoint tags scope configuration for requests
  - `mode` (string, enum: no_scope, see_all, scope, any): Access mode for endpoint tags
  - `names` (array of string): List of endpoint tag names when configuring scope

## The CasesIssuesScopeRequest object

Schemas:
- `CasesIssuesScopeRequest` (object): Cases and issues scope configuration for requests
  - Cases and issues scope configuration for requests
  - `include_cases_issues_empty_entities` (boolean): Whether to include cases and issues that have no associated entities/tags
  - `mode` (string, enum: no_scope, see_all, scope): Access mode for cases and issues
  - `names` (array of string): List of tag names when configuring scope

## The Tag object

Schemas:
- `Tag` (object): Tag information for scope configuration
  - Tag information for scope configuration
  - `tag_id` (string): Unique identifier of the tag (null for special tags like 'Any')
  - `tag_name` (string): Display name of the tag

## The UserEditRequest object

Schemas:
- `UserEditRequest` (object): Request object for editing an existing user
  - Request object for editing an existing user
  - `request_data` (object, required): The data fields to update for the user
    - `is_hidden` (boolean): Whether the user should be hidden from certain UI views
    - `phone_number` (string): The user's contact phone number
    - `role_id` (string): The unique identifier of the role to assign to the user. Use an empty string to remove the role.
    - `status` (string): The user's account status (e.g., 'Active', 'Disabled')
    - `user_first_name` (string): The user's first name
    - `user_groups` (array of string): A list of unique identifiers for the groups the user belongs to. Use an empty list to remove all group associations.
    - `user_last_name` (string): The user's last name

## The ApiKeyEditRequest object

Schemas:
- `ApiKeyEditRequest` (object): Request object for editing an existing API key
  - Request object for editing an existing API key
  - `request_data` (object, required): The data fields to update for the API key
    - `comment` (string): An optional comment or description for the API key
    - `roles` (array of string, required): A list of unique role identifiers to assign to the API key
    - `security_level` (string, required, enum: standard, advanced): The security level for the API key (e.g., 'standard', 'advanced')

## The DatasetPermission object

Schemas:
- `DatasetPermission` (object)
  - `access_all` (boolean): If this flag is enabled, it grants access to all datasets associated with the specified category.
  - `category` (string, required): The dataset category name. Possible values can be found in the permission configs response.
  - `permissions` (array of string): This field should contain specific names of datasets under this category that the role will have access to.

## The GroupType object

Schemas:
- `GroupType` (string, enum: custom, ad_type): The type of group - Possible values: custom (Refers to a user group that is created directly on the UI), ad_type (Refers to a user group that is imported and synchronized from Azure Active Directory)
  - (string, enum: custom, ad_type): The type of group - Possible values: custom (Refers to a user group that is created directly on the UI), ad_type (Refers to a user group that is imported and synchronized from Azure Active Directory)

## The SecurityLevel object

Schemas:
- `SecurityLevel` (string, enum: standard, advanced): The chosen security level - Possible values: standard (Refers to 'standard' security level that is offered from the UI when creating an API key), Advanced (Refers to 'advanced' security level that is offered from the UI when creating an API key)
  - (string, enum: standard, advanced): The chosen security level - Possible values: standard (Refers to 'standard' security level that is offered from the UI when creating an API key), Advanced (Refers to 'advanced' security level that is offered from the UI when creating an API key)

## The EntityType object

Schemas:
- `EntityType` (string, enum: user, user-group, api-key): The type of entity - Possible values: user (Signifies that the entity is a user), usergroup (Signifies that the entity is a custom or AD user group), apikey (Signifies that the entity is an API key)
  - (string, enum: user, user-group, api-key): The type of entity - Possible values: user (Signifies that the entity is a user), usergroup (Signifies that the entity is a custom or AD user group), apikey (Signifies that the entity is an API key)

## The ModeType object

Schemas:
- `ModeType` (string, enum: no_scope, see_all, scope, any): The type of mode - Possible values: no_scope (Signifies no access to resources under a domain), see_all (Signifies full access to resources under a domain), scope (Signifies access only to the resources provided under the 'names' field for a domain), any (Signifies full access to resources with any tags for a domain. It is only allowed for 'endpoint_groups' and 'endpoint_tags'). Note: Datasets can only take 'no_scope' or 'see_all' values for the 'default_mode' attribute. For datasets, 'default_mode' signifies the default behavior for the datasets not present in the dataset filter list.
  - (string, enum: no_scope, see_all, scope, any): The type of mode - Possible values: no_scope (Signifies no access to resources under a domain), see_all (Signifies full access to resources under a domain), scope (Signifies access only to the resources provided under the 'names' field for a domain), any (Signifies full access to resources with any tags for a domain. It is only allowed for 'endpoint_groups' and 'endpoint_tags'). Note: Datasets can only take 'no_scope' or 'see_all' values for the 'default_mode' attribute. For datasets, 'default_mode' signifies the default behavior for the datasets not present in the dataset filter list.

## The Metadata object

[shared B0009]

## The AclObjectGetAccessRequest object

Schemas:
- `AclObjectGetAccessRequest` (object): Request body for getting the access settings of an object.
  - Request body for getting the access settings of an object.
  - `object_id` (string, required, minLength 1): Unique identifier of the object, as a string. For example, `"60"` for a dashboard. - Report templates: You can display the template ID by adding the ID column to the report templates table in the UI. - Playbooks and scripts: Use the `id` field of the playbook or script.
  - `object_type` (string, required, enum: dashboards, report_templates, scripts, playbooks, xql_library): Type of the object. The value is case-insensitive. - `dashboards`: Dashboards. - `report_templates`: Report templates. - `scripts`: Automation scripts. - `playbooks`: Playbooks. - `xql_library`: Saved queries in the Query Library.

## The AclObjectAccessEntry object

Schemas:
- `AclObjectAccessEntry` (object): The role of a single principal on the object.
  - The role of a single principal on the object.
  - `principal_id` (string, required): Identifier of the principal. The format depends on `principal_type`: - `User`: The user's email address, as returned in `user_email` by **List all users**. - `User Group`: The user group ID, as returned in `group_id` by **List all user groups**. - `API Key`: The numeric ID of the API key principal, as a string, as returned in `id` by [Get existing API Keys](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/api-keys) in the Cortex Platform APIs. This is the API key that has access to the object, not the calling API key.
  - `principal_type` (string, required, enum: User, User Group, API Key): Type of the principal. `API Key` refers to an API key principal, an API key that has access to the object. It does not refer to the calling API key.
  - `role` (string, required, enum: Viewer, Editor, Owner): Role of the principal on the object. - `Owner`: Full control, including deleting the object and managing its access. - `Editor`: Can view and edit the object. - `Viewer`: Can view the object.

## The AclObjectGetAccessResponse object

Schemas:
- `AclObjectAccessEntry` (object): The role of a single principal on the object.
  - The role of a single principal on the object.
  - `principal_id` (string, required): Identifier of the principal. The format depends on `principal_type`: - `User`: The user's email address, as returned in `user_email` by **List all users**. - `User Group`: The user group ID, as returned in `group_id` by **List all user groups**. - `API Key`: The numeric ID of the API key principal, as a string, as returned in `id` by [Get existing API Keys](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/api-keys) in the Cortex Platform APIs. This is the API key that has access to the object, not the calling API key.
  - `principal_type` (string, required, enum: User, User Group, API Key): Type of the principal. `API Key` refers to an API key principal, an API key that has access to the object. It does not refer to the calling API key.
  - `role` (string, required, enum: Viewer, Editor, Owner): Role of the principal on the object. - `Owner`: Full control, including deleting the object and managing its access. - `Editor`: Can view and edit the object. - `Viewer`: Can view the object.
- `AclObjectGetAccessResponse` (object): Access settings of the object.
  - Access settings of the object.
  - `reply` (object): Access settings of the object.
    - `access_entries` (array of `AclObjectAccessEntry`, required): Every principal with access to the object and its role, including the owner.
    - `general_access` (string, required, enum: Restricted, Public): General access of the object. `Public` lets every user whose role grants access to this type of object view it. `Restricted` limits access to the principals in the object's access entries, including the owner.

## The AclObjectSetGeneralAccessRequest object

Schemas:
- `AclObjectSetGeneralAccessRequest` (object): Request body for setting the general access of an object.
  - Request body for setting the general access of an object.
  - `general_access` (string, required, enum: Restricted, Public): General access of the object. `Public` lets every user whose role grants access to this type of object view it. `Restricted` limits access to the principals in the object's access entries, including the owner.
  - `object_id` (string, required, minLength 1): Unique identifier of the object, as a string. For example, `"60"` for a dashboard. - Report templates: You can display the template ID by adding the ID column to the report templates table in the UI. - Playbooks and scripts: Use the `id` field of the playbook or script.
  - `object_type` (string, required, enum: dashboards, report_templates, scripts, playbooks, xql_library): Type of the object. The value is case-insensitive. - `dashboards`: Dashboards. - `report_templates`: Report templates. - `scripts`: Automation scripts. - `playbooks`: Playbooks. - `xql_library`: Saved queries in the Query Library.

## The AclObjectAccessEntryUpdate object

Schemas:
- `AclObjectAccessEntryUpdate` (object): A role change for a single principal.
  - A role change for a single principal.
  - `principal_id` (string, required, minLength 1): Identifier of the principal. The format depends on `principal_type`: - `User`: The user's email address, as returned in `user_email` by **List all users**. - `User Group`: The user group ID, as returned in `group_id` by **List all user groups**. - `API Key`: The numeric ID of the API key principal, as a string, as returned in `id` by [Get existing API Keys](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/api-keys) in the Cortex Platform APIs. This is the API key that has access to the object, not the calling API key.
  - `principal_type` (string, required, enum: User, User Group, API Key): Type of the principal. `API Key` refers to an API key principal, an API key that has access to the object. It does not refer to the calling API key.
  - `role` (string, required, enum: Viewer, Editor, None): Role to assign. Use `None` to revoke the principal's access. `Owner` is not allowed; use **Change the owner of an object** to transfer ownership.

## The AclObjectUpdateAccessEntriesRequest object

Schemas:
- `AclObjectAccessEntryUpdate` (object): A role change for a single principal.
  - A role change for a single principal.
  - `principal_id` (string, required, minLength 1): Identifier of the principal. The format depends on `principal_type`: - `User`: The user's email address, as returned in `user_email` by **List all users**. - `User Group`: The user group ID, as returned in `group_id` by **List all user groups**. - `API Key`: The numeric ID of the API key principal, as a string, as returned in `id` by [Get existing API Keys](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/api-keys) in the Cortex Platform APIs. This is the API key that has access to the object, not the calling API key.
  - `principal_type` (string, required, enum: User, User Group, API Key): Type of the principal. `API Key` refers to an API key principal, an API key that has access to the object. It does not refer to the calling API key.
  - `role` (string, required, enum: Viewer, Editor, None): Role to assign. Use `None` to revoke the principal's access. `Owner` is not allowed; use **Change the owner of an object** to transfer ownership.
- `AclObjectUpdateAccessEntriesRequest` (object): Request body for changing the access entries of an object.
  - Request body for changing the access entries of an object.
  - `access_entries` (array of `AclObjectAccessEntryUpdate`, required, minItems 1): Role changes to apply. Principals that are not listed keep their current role.
  - `object_id` (string, required, minLength 1): Unique identifier of the object, as a string. For example, `"60"` for a dashboard. - Report templates: You can display the template ID by adding the ID column to the report templates table in the UI. - Playbooks and scripts: Use the `id` field of the playbook or script.
  - `object_type` (string, required, enum: dashboards, report_templates, scripts, playbooks, xql_library): Type of the object. The value is case-insensitive. - `dashboards`: Dashboards. - `report_templates`: Report templates. - `scripts`: Automation scripts. - `playbooks`: Playbooks. - `xql_library`: Saved queries in the Query Library.

## The AclObjectChangeOwnershipRequest object

Schemas:
- `AclObjectChangeOwnershipRequest` (object): Request body for changing the owner of an object.
  - Request body for changing the owner of an object.
  - `object_id` (string, required, minLength 1): Unique identifier of the object, as a string. For example, `"60"` for a dashboard. - Report templates: You can display the template ID by adding the ID column to the report templates table in the UI. - Playbooks and scripts: Use the `id` field of the playbook or script.
  - `object_type` (string, required, enum: dashboards, report_templates, scripts, playbooks, xql_library): Type of the object. The value is case-insensitive. - `dashboards`: Dashboards. - `report_templates`: Report templates. - `scripts`: Automation scripts. - `playbooks`: Playbooks. - `xql_library`: Saved queries in the Query Library.
  - `user_id` (string, required, minLength 1): Email address of the user who becomes the owner.

## The AclObjectStatusResponse object

Schemas:
- `AclObjectStatusResponse` (object): Result of the operation.
  - Result of the operation.
  - `reply` (object): Result of the operation.
    - `status` (string, required, enum: Success): Always `Success` when the request succeeds.

## The AclObjectErrorResponse object

Schemas:
- `AclObjectErrorResponse` (object): Error returned by the object access control APIs.
  - Error returned by the object access control APIs.
  - `reply` (object): Error details.
    - `err_code` (string): Error code. Codes specific to these APIs: | Code | HTTP status | Meaning | |---|---|---| | `ACL_PAPI_001` | 404 | The object was not found. | | `ACL_PAPI_002` | 403 | The calling API key does not have permission to perform this action on the object, or a principal is not eligible to access the object type. | | `ACL_PAPI_003` | 500 | The change could not be applied. | | `ACL_PAPI_004` | 403 | Ownership of system objects cannot be transferred. | | `ACL_PAPI_005` | 400 | The owner's access cannot be changed with **Grant, change, or revoke access to an object**. | | `ACL_PAPI_006` | 400 | The specified user cannot own the object. | | `ACL_PAPI_007` | 403 | The object is a system object whose access is managed by the system. |
    - `err_extra` (string): Additional information about the error, if any.
    - `err_msg` (string): Error message.
