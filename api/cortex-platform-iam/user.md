# User
Applies to: AGENTIX
Other versions: XSIAM XDR CLOUD `../identity-and-access-management-iam/user.md`
src: agentix-api/cortex-platform-iam/user

Operations for managing users including listing users and editing user configurations.

## List all users

> This endpoint retrieves a list of all users and their respective properties.  Note: the 'role\_name' field refers to the 'pretty\_name' attribute from the Roles APIs and the direct role assigned to the user, not roles inherited through groups.

Server: `https://api-{{fqdn}}`

Tag `User`

**GET** `/platform/iam/v1/user` (listUsers)
Responses:
- 200: Successfully retrieved users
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

## Get user

> This endpoint retrieves a user and its respective properties. Note: the 'role\_name' field refers to the 'pretty\_name' attribute from the Roles APIs, not the unique role identifier.

Server: `https://api-{{fqdn}}`

Tag `User`

**GET** `/platform/iam/v1/user/{user_email}` (getUserByEmail)
Path parameters: `user_email` (string, required): Full email of the user
Responses:
- 200: Successfully retrieved user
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

## Edit an existing user

> This endpoint allows updating various user details. Please note that you must pass an empty string for the 'role\_id' field if you are attempting to remove a role from a user. For the 'user\_groups' field, please pass an empty list to remove user group associations for the provided user.

Server: `https://api-{{fqdn}}`

Tag `User`

**PATCH** `/platform/iam/v1/user/{user_email}` (editUser)
Path parameters: `user_email` (string, required): Full email of the user
Request body (application/json, required):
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
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string, required)
- 500: Internal server error. A unified status for API communication type errors.

Schemas:
- `UserEditRequest` (object)
  - `request_data` (object, required)
    - `is_hidden` (boolean): User's hidden status
    - `phone_number` (string): User's phone number
    - `role_id` (string): User's assigned role. Note: this refers to the 'role_id' attribute from the Role APIs (the unique role identifier)
    - `status` (string): User's status
    - `user_first_name` (string): User's first name
    - `user_groups` (array of string): User's assigned groups
    - `user_last_name` (string): User's last name
