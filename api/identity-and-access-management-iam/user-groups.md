# User Groups
Applies to: XSIAM XDR CLOUD AGENTIX
src: xsiam-api/identity-and-access-management-iam/user-groups, xdr-api/identity-and-access-management-iam/user-groups, cortex-cloud-api/cortex-platform-identity-and-access-management-iam/user-groups, agentix-api/cortex-platform-iam/user-groups

Operations for managing user groups including creation, editing, deletion, and listing user groups.

## List all user groups

> This endpoint retrieves a list of user groups and returns their attributes. For possible 'group\_type' values, please refer to the enum documentation for 'GroupType'. Also, 'nested\_groups' refers to the list of direct child groups of the given user group. Child groups inherit the role of every parent group above them: if group B is nested in group A, users in group B receive group A's role in addition to group B's role, but users in group A do not receive group B's role. A user who belongs to multiple groups has the combined permissions of all roles assigned directly and through inheritance. Similarly, 'idp\_groups' refers to the identifiers of associated identity provider groups to the given user group.

[only XSIAM XDR CLOUD]

[shared B0010]

[/only]

[only AGENTIX]

Server: `https://api-{{fqdn}}`

[/only]

Tag `User Groups`

[only XSIAM XDR CLOUD]

**GET** `/platform/iam/v1/user-group` (listUserGroups)
Responses:
- 200: Successfully retrieved user groups
  - `data` (array of object, required)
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

**GET** `/platform/iam/v1/user-group` (listUserGroups)
Responses:
- 200: Successfully retrieved user groups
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

## Create a new user group

> This endpoint creates a new user group with the specified configuration. You can assign a role, add users, configure nested groups, and link identity provider groups. Groups that you nest in this group inherit its role. All fields except 'group\_name' are optional.

[only XSIAM XDR CLOUD]

[shared B0010]

[/only]

[only AGENTIX]

Server: `https://api-{{fqdn}}`

[/only]

Tag `User Groups`

[only XSIAM XDR CLOUD]

**POST** `/platform/iam/v1/user-group` (createUserGroup)
Request body (application/json, required): The configuration for the new user group to be created:
- `UserGroupCreateRequest`
Responses:
- 201: User Group created successfully
  - `data` (object, required)
    - `message` (string, required): Success message indicating the user group was created
- 400: Bad request for user group create call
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
- `UserGroupCreateRequest` (object): Request object for creating a new user group
  - Request object for creating a new user group
  - `request_data` (object, required): The data required to create a new user group
    - `description` (string): A brief description of the user group's purpose
    - `group_name` (string, required, minLength 1): The unique name for the user group
    - `idp_groups` (array of string): A list of identity provider (IdP) group names to associate with this group
    - `nested_group_ids` (array of string): A list of unique identifiers of child groups to nest in this group. Child groups and their users inherit this group's role. This group does not inherit the roles of its child groups.
    - `role_id` (string): The unique identifier of the role to assign to this group
    - `users` (array of string): A list of user email addresses to add to the group

[/only]

[only AGENTIX]

**POST** `/platform/iam/v1/user-group` (createUserGroup)
Request body (application/json, required):
- `UserGroupCreateRequest`
Responses:
- 201: User Group created successfully
  - `data` (object, required)
    - `message` (string, required): Success message indicating the user group was created
- 400: Bad request for user group create call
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
- `UserGroupCreateRequest` (object)
  - `request_data` (object, required)
    - `description` (string): Optional description of the user group
    - `group_name` (string, required, minLength 1): Name of the user group
    - `idp_groups` (array of string): List of idp groups
    - `nested_group_ids` (array of string): A list of unique identifiers of child groups to nest in this group. Child groups and their users inherit this group's role. This group does not inherit the roles of its child groups.
    - `role_id` (string): Unique identifier of the role
    - `users` (array of string): List of users for the user group

[/only]

## Delete an existing user group

> Delete an existing user group. Note: upon deletion of a user group, its nested groups are not deleted; the relationships are simply removed.

[only XSIAM XDR CLOUD]

[shared B0010]

[/only]

[only AGENTIX]

Server: `https://api-{{fqdn}}`

[/only]

Tag `User Groups`

[only XSIAM XDR CLOUD]

**DELETE** `/platform/iam/v1/user-group/{group_id}` (deleteUserGroup)
Path parameters: `group_id` (string, required): Full user group id
Responses:
- 200: User Group deleted successfully
  - `data` (object, required)
    - `message` (string, required): Success message indicating the user group was deleted
- 400: Bad request for user group delete call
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

**DELETE** `/platform/iam/v1/user-group/{group_id}` (deleteUserGroup)
Path parameters: `group_id` (string, required): Full user group id
Responses:
- 200: User Group deleted successfully
  - `data` (object, required)
    - `message` (string, required): Success message indicating the user group was deleted
- 400: Bad request for user group delete call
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

## Edit an existing user group

> This endpoint allows modification of an existing user group by providing the group\_id in the path and the update details in the request body. Only specified fields will be updated. Please note that to remove attributes, you must provide either an empty string or empty list as the value of the respective field in the request body.

[only XSIAM XDR CLOUD]

[shared B0010]

[/only]

[only AGENTIX]

Server: `https://api-{{fqdn}}`

[/only]

Tag `User Groups`

[only XSIAM XDR CLOUD]

**PATCH** `/platform/iam/v1/user-group/{group_id}` (editUserGroup)
Path parameters: `group_id` (string, required): Full user group id
Request body (application/json, required): The fields to update for the specified user group:
- `UserGroupEditRequest`
Responses:
- 200: User Group edited successfully
  - `data` (object, required)
    - `message` (string, required): Success message indicating the user group was edited
- 400: Bad request for user group edit call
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
- `UserGroupEditRequest` (object): Request object for editing an existing user group
  - Request object for editing an existing user group
  - `request_data` (object, required): The data fields to update for the user group
    - `description` (string): The updated description for the user group
    - `group_name` (string): The new name for the user group
    - `idp_groups` (array of string): The updated list of associated identity provider (IdP) group names
    - `nested_group_ids` (array of string): The updated list of unique identifiers of child groups nested in this group. Child groups and their users inherit this group's role. This group does not inherit the roles of its child groups.
    - `role_id` (string): The unique identifier of the new role to assign to this group
    - `users` (array of string): The updated list of user email addresses for the group

[/only]

[only AGENTIX]

**PATCH** `/platform/iam/v1/user-group/{group_id}` (editUserGroup)
Path parameters: `group_id` (string, required): Full user group id
Request body (application/json, required):
- `UserGroupEditRequest`
Responses:
- 200: User Group edited successfully
  - `data` (object, required)
    - `message` (string, required): Success message indicating the user group was edited
- 400: Bad request for user group edit call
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
- `UserGroupEditRequest` (object)
  - `request_data` (object, required)
    - `description` (string): Optional description of the user group
    - `group_name` (string): Name of the user group
    - `idp_groups` (array of string): List of idp groups
    - `nested_group_ids` (array of string): The updated list of unique identifiers of child groups nested in this group. Child groups and their users inherit this group's role. This group does not inherit the roles of its child groups.
    - `role_id` (string): Unique identifier of the role
    - `users` (array of string): List of users for the user group

[/only]
