# Roles
Applies to: XSIAM XDR CLOUD AGENTIX
src: xsiam-api/identity-and-access-management-iam/roles, xdr-api/identity-and-access-management-iam/roles, cortex-cloud-api/cortex-platform-identity-and-access-management-iam/roles, agentix-api/cortex-platform-iam/roles

Operations for managing roles including creation, editing, deletion, and listing roles.

## List all roles

[only XSIAM]

> This endpoint retrieves a list of roles and returns their attributes. This API does not list permissions for said roles. To receive that information, please leverage the existing \[Get-Roles]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/system-management#post-public\_api-v1-rbac-get\_roles) API. Note: 'role\_id' refers to the immutable role ID, while 'pretty\_name' refers to the display name.

[/only]

[only XDR]

> This endpoint retrieves a list of roles and returns their attributes. This API does not list permissions for said roles. To receive that information, please leverage the existing \[Get-Roles]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/system-management#post-public\_api-v1-rbac-get\_roles) API. Note: 'role\_id' refers to the immutable role ID, while 'pretty\_name' refers to the display name.

[/only]

[only CLOUD]

> This endpoint retrieves a list of roles and returns their attributes. This API does not list permissions for said roles. To receive that information, please leverage the existing \[Get-Roles]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/system-management#post-public\_api-v1-rbac-get\_roles) API. Note: 'role\_id' refers to the immutable role ID, while 'pretty\_name' refers to the display name.

[/only]

[only XSIAM XDR CLOUD]

[shared B0010]

[/only]

[only AGENTIX]

> This endpoint retrieves a list of roles and returns their attributes. This API does not list permissions for said roles. To receive that information, leverage the existing \[Get-Roles]\(https://app.gitbook.com/s/jP7n9HvCP3W3VmkFvzE2/cortex-agentix/system-management#post-public\_api-v1-rbac-get\_roles) API. Note: 'role\_id' refers to the immutable role ID, while 'pretty\_name' refers to the display name.

Server: `https://api-{{fqdn}}`

[/only]

Tag `Roles`

[only XSIAM XDR CLOUD]

**GET** `/platform/iam/v1/role` (listRoles)
Responses:
- 200: Successfully retrieved roles
  - `data` (array of `Role`, required)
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

Schemas:
- `Role` (object)
  - `created_by` (string, required): The user or system that created the role
  - `created_ts` (integer, required): The timestamp when the role was created
  - `description` (string, required): A description of the role's purpose and permissions
  - `is_custom` (boolean, required): Indicates if the role is a custom role (true) or a predefined system role (false)
  - `pretty_name` (string, required): The display name for the role
  - `role_id` (string, required): The unique identifier for the role
  - `updated_ts` (integer, required): The timestamp when the role was last updated
- `Metadata` (object): Metadata for the response
  - (object): Metadata for the response

[/only]

[only AGENTIX]

**GET** `/platform/iam/v1/role` (listRoles)
Responses:
- 200: Successfully retrieved roles
  - `metadata` (`Metadata`)
- 401: Unauthorized access
  - (object)
- 403: Unauthorized access due to lack of sufficient permissions. This includes Instance Administrator privilege escalation errors: non-admin API keys cannot assign, modify, or delete entities that have the Instance Administrator role.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string, required)
- 500: Internal server error. A unified status for API communication type errors.

[shared B0009]

[/only]

## Create a new role

> To identify all potential permissions that can be entered into the 'component\_permissions' field, please utilize the 'GET /platform/iam/v1/role/permission-config' endpoint and utilize the 'view\_name' and 'action\_name' properties. Note: if you input an 'action' permission, then the relevant 'view' permission will be added for you. There will also be checks done on sub-permissions, ensuring that the main 'action' permissions are present as well. The available datasets can also be found by utilizing the 'GET /platform/iam/v1/role/permission-config' endpoint. Any dataset related permissions are not permissible in the 'component\_permissions' field (an error will be thrown). The 'permissions' field in the entry for 'dataset\_permissions' refers to dataset names for said dataset category.It is important to note that the 'access\_all' field will only grant the role access to all datasets in said category that the API key has access to.

[only XSIAM XDR CLOUD]

[shared B0010]

[/only]

[only AGENTIX]

Server: `https://api-{{fqdn}}`

[/only]

Tag `Roles`

[only XSIAM XDR CLOUD]

**POST** `/platform/iam/v1/role` (createRole)
Request body (application/json, required): The configuration for the new role to be created:
- `RoleCreateRequest`
Responses:
- 201: Role created successfully
  - `data` (object, required)
    - `message` (string, required): Success message indicating the role was created
- 400: Bad request for role create call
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
- `RoleCreateRequest` (object): Request object for creating a new role
  - Request object for creating a new role
  - `request_data` (object, required): The data required to create a new role
    - `component_permissions` (array of string, required, minItems 1): List of component permissions for the role. Possible values can be found by using the permission configs API and referring to the `rbac_permissions` field.
    - `dataset_permissions` (array of object): Optional list of dataset permissions. This must be a list of JSONs. The layout for this JSON can be found under the 'DatasetPermission' schema . Note: possible dataset values can be found by using the permission configs API and referring to the `datasetGroups` field.
    - `description` (string): Optional description of the role
    - `pretty_name` (string, required, minLength 1): Name of the role

[/only]

[only AGENTIX]

**POST** `/platform/iam/v1/role` (createRole)
Request body (application/json, required):
- `RoleCreateRequest`
Responses:
- 201: Role created successfully
  - `data` (object, required)
    - `message` (string, required): Success message indicating the role was created
- 400: Bad request for role create call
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
- `RoleCreateRequest` (object)
  - `request_data` (object, required)
    - `component_permissions` (array of string, required, minItems 1): List of component permissions for the role. Possible values can be found by using the permission configs API and referring to the `rbac_permissions` field.
    - `dataset_permissions` (array of object): Optional list of dataset permissions. This must be a list of JSONs. The layout for this JSON can be found under the 'DatasetPermission' schema . Note: possible dataset values can be found by using the permission configs API and referring to the `datasetGroups` field.
    - `description` (string): Optional description of the role
    - `pretty_name` (string, required, minLength 1): Name of the role

[/only]

## Delete an existing role

> Delete an existing Role

[only XSIAM XDR CLOUD]

[shared B0010]

[/only]

[only AGENTIX]

Server: `https://api-{{fqdn}}`

[/only]

Tag `Roles`

[only XSIAM XDR CLOUD]

**DELETE** `/platform/iam/v1/role/{role_id}` (deleteRole)
Path parameters: `role_id` (string, required): Full role id of the custom role
Responses:
- 200: Role deleted successfully
  - `data` (object, required)
    - `message` (string, required): Success message indicating the role was deleted
- 400: Bad request for role delete call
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

[/only]

[only AGENTIX]

**DELETE** `/platform/iam/v1/role/{role_id}` (deleteRole)
Path parameters: `role_id` (string, required): Full role id of the custom role
Responses:
- 200: Role deleted successfully
  - `data` (object, required)
    - `message` (string, required): Success message indicating the role was deleted
- 400: Bad request for role delete call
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

[/only]

## List all permission configs

> Returns the current list of permissions available for the specified tenant. \
> Each permission includes:\
> \- \*\*name:\*\* Display name of the permission as shown in the UI.  \
> \- \*\*view\_name:\*\* Permission key for the "View" option, used in role creation APIs.  \
> \- \*\*action\_name:\*\* Permission key for the "View/Edit" option, used in role creation APIs.  \
> \
> \*\*Intended use:\*\*  Use this endpoint to identify the correct permission keys corresponding to the display names visible in the UI.  \
> Note - The response mirrors how permissions are organized and displayed in the UI (by category and subcategory).

[only XSIAM XDR CLOUD]

[shared B0010]

[/only]

[only AGENTIX]

Server: `https://api-{{fqdn}}`

[/only]

Tag `Roles`

[only XSIAM XDR CLOUD]

**GET** `/platform/iam/v1/role/permission-config` (listPermissionConfigs)
Responses:
- 200: Successfully retrieved permission configs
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

**GET** `/platform/iam/v1/role/permission-config` (listPermissionConfigs)
Responses:
- 200: Successfully retrieved permission configs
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

[shared B0009]
