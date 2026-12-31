# User
Applies to: XSIAM XDR CLOUD
Other versions: AGENTIX `../cortex-platform-iam/user.md`
src: xsiam-api/identity-and-access-management-iam/user, xdr-api/identity-and-access-management-iam/user, cortex-cloud-api/cortex-platform-identity-and-access-management-iam/user

Operations for managing users including listing users and editing user configurations.

## List all users

> This endpoint retrieves a list of all users and their respective properties.  Note: the 'role\_name' field refers to the 'pretty\_name' attribute from the Roles APIs and the direct role assigned to the user, not roles inherited through groups.

[shared B0010]

Tag `User`

**GET** `/platform/iam/v1/user` (listUsers)
Responses:
- 200: Successfully retrieved users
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

[shared B0009]

## Create an SSO user

> Creates an SSO (IdP) user on the current tenant. The user must be assigned a role, either directly via \`role\_id\` or through at least one group in \`user\_groups\` that has an assigned role. At least one of \`role\_id\` or \`user\_groups\` is required. The Account Admin role cannot be assigned through this API. \
> \
>  If the SSO user already exists on another tenant, only the membership in the current tenant is added. The email address is case-insensitive. The response lists only the groups you specified in \`user\_groups\`, not any parent groups the user belongs to through nesting. To see every group the user belongs to, use Get User (\`GET /platform/iam/v1/user/{user\_email}\`).

[shared B0010]

Tag `User`

**POST** `/public_api/v1/iam/user` (createSsoUser)
Creates an SSO (IdP) user on the current tenant. The user must be assigned a role, either directly via `role_id` or through at least one group in `user_groups` that has an assigned role. At least one of `role_id` or `user_groups` is required. The Account Admin role cannot be assigned through this API. If the SSO user already exists on another tenant, only the membership in the current tenant is added. The email address is case-insensitive. The response lists only the groups you specified in `user_groups`, not any parent groups the user belongs to through nesting. To see every group the user belongs to, use Get User (`GET /platform/iam/v1/user/{user_email}`).
Request body (application/json, required): The fields to create an SSO user:
- `SsoUserCreateRequest`
Responses:
- 200: The SSO user was created successfully.
  - `SsoUserCreateResponse`
- 400: Create bad request.
  - `ErrorResponse`
- 403: Forbidden.
  - `ErrorResponse`
- 409: Conflict.
  - `ErrorResponse`
- 422: Request body validation failed.
  - `ErrorResponse`
- 429: Too many requests.
  - `ErrorResponse`
- 500: Unexpected server error.
  - `ErrorResponse`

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
- `SsoUserCreateResponse` (object)
  - `reply` (object, required)
    - `user` (`SsoUser`, required)
- `ErrorResponse` (object)
  - `reply` (object, required)
    - `err_code` (integer, required): Error code; equals the HTTP status code.
    - `err_extra` (string): Additional details about the error.
    - `err_msg` (string, required): Error message.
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

## Delete an SSO user

> Deletes an SSO (IdP) user from the current tenant. A JSON request body is REQUIRED even though this is a DELETE request. Only SSO (IdP) users can be deleted through this API. The user is removed from the current tenant only; memberships in other tenants are not affected. \
> \
>  Account Admin users and the last admin user on the tenant cannot be deleted.

[shared B0010]

Tag `User`

**DELETE** `/public_api/v1/iam/user` (deleteSsoUser)
Deletes an SSO (IdP) user from the current tenant. A JSON request body is REQUIRED even though this is a DELETE request. Only SSO (IdP) users can be deleted through this API. The user is removed from the current tenant only; memberships in other tenants are not affected. Account Admin users and the last admin user on the tenant cannot be deleted.
Request body (application/json, required): The fields to delete an SSO user:
- `SsoUserDeleteRequest`
Responses:
- 200: The SSO user was deleted successfully.
  - `SsoUserDeleteResponse`
- 400: Bad request.
  - `ErrorResponse`
- 403: Forbidden.
  - `ErrorResponse`
- 404: The user does not exist on this tenant.
  - `ErrorResponse`
- 422: Request body validation failed.
  - `ErrorResponse`
- 429: Too many requests.
  - `ErrorResponse`
- 500: Unexpected server error.
  - `ErrorResponse`

Schemas:
- `SsoUserDeleteRequest` (object): Request body for deleting an SSO user.
  - Request body for deleting an SSO user.
  - `user_email` (string email, required, minLength 1, maxLength 256): Email address of the SSO user. Must be a valid email address. Case-insensitive.
- `SsoUserDeleteResponse` (object)
  - `reply` (object, required)
    - `message` (string, required): Success confirmation message.
- `ErrorResponse` (object)
  - `reply` (object, required)
    - `err_code` (integer, required): Error code; equals the HTTP status code.
    - `err_extra` (string): Additional details about the error.
    - `err_msg` (string, required): Error message.

## Get user

> This endpoint retrieves a user and its respective properties. Note: the 'role\_name' field refers to the 'pretty\_name' attribute from the Roles APIs, not the unique role identifier.

[shared B0010]

Tag `User`

**GET** `/platform/iam/v1/user/{user_email}` (getUserByEmail)
Path parameters: `user_email` (string, required): Full email of the user
Responses:
- 200: Successfully retrieved user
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

[shared B0009]

## Edit an existing user

> This endpoint allows updating various user details. Please note that you must pass an empty string for the 'role\_id' field if you are attempting to remove a role from a user. For the 'user\_groups' field, please pass an empty list to remove user group associations for the provided user.

[shared B0010]

Tag `User`

**PATCH** `/platform/iam/v1/user/{user_email}` (editUser)
Path parameters: `user_email` (string, required): Full email of the user
Request body (application/json, required): The fields to update for the specified user:
- `UserEditRequest`
Responses:
- 200: User edited successfully
  - `data` (object, required)
    - `message` (string, required): Success message indicating the user was edited
- 400: Bad request for user edit call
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
