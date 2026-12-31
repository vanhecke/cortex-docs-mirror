# API Keys
Applies to: AGENTIX
Other versions: AGENTIX `../cortex-agentix/api-keys.md`; CLOUD `../cortex-platform-identity-and-access-management-iam/api-keys.md`; XSIAM XDR CLOUD `../cortex-platform/api-keys.md`; XSIAM XDR `../identity-and-access-management-iam/api-keys.md`
src: agentix-api/cortex-platform-iam/api-keys

Operations for managing API keys including retrieving and editing API key configurations.

## Get API Key

> This endpoint retrieves an API key and its respective properties. Note: the 'roles' field refers to the 'pretty\_name' attributes from the Roles APIs, not the unique role identifiers. For possible 'security\_level' values, please refer to the enum documentation for 'SecurityLevel'.

Server: `https://api-{{fqdn}}`

Tag `API Keys`

**GET** `/platform/iam/v1/api-key/{api_key_id}` (getApiKeyById)
Path parameters: `api_key_id` (integer, required): Full API key ID
Responses:
- 200: Successfully retrieved API key
  - `metadata` (`Metadata`)
- 400: Bad request for api key get call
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

[shared B0009]

## Edit an API key

> This endpoint allows for the editing of an existing API key. For possible 'security\_level' values, please refer to the enum documentation for 'SecurityLevel'.

Server: `https://api-{{fqdn}}`

Tag `API Keys`

**PUT** `/platform/iam/v1/api-key/{api_key_id}` (editAPIKey)
Path parameters: `api_key_id` (integer, required): Full API key ID
Request body (application/json, required):
- `ApiKeyEditRequest`
Responses:
- 200: API key edited successfully
  - `data` (object, required)
    - `message` (string, required): Success message indicating the API key was edited
- 400: Bad request for api key edit call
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
- `ApiKeyEditRequest` (object)
  - `request_data` (object, required)
    - `comment` (string): API Key's comment
    - `roles` (array of string, required): API Key's assigned roles. Note: this refers to the 'role_id' attributes from the Role APIs (the unique role identifiers)
    - `security_level` (string, required): API Key's security level
