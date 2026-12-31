# API Keys
Applies to: XSIAM XDR
Other versions: AGENTIX `../cortex-agentix/api-keys.md`; AGENTIX `../cortex-platform-iam/api-keys.md`; CLOUD `../cortex-platform-identity-and-access-management-iam/api-keys.md`; XSIAM XDR CLOUD `../cortex-platform/api-keys.md`
src: xsiam-api/identity-and-access-management-iam/api-keys, xdr-api/identity-and-access-management-iam/api-keys

Operations for managing API keys including retrieving and editing API key configurations.

## Get API Key

> This endpoint retrieves an API key and its respective properties. Note: the 'roles' field refers to the 'pretty\_name' attributes from the Roles APIs, not the unique role identifiers. For possible 'security\_level' values, please refer to the enum documentation for 'SecurityLevel'.

[shared B0010]

Tag `API Keys`

**GET** `/platform/iam/v1/api-key/{api_key_id}` (getApiKeyById)
Path parameters: `api_key_id` (integer, required): Full API key ID
Responses:
- 200: Successfully retrieved API key
  - `data` (object, required)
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
  - `reply` (object, required)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string, required)
    - `metadata` (object, required)
- 500: Internal server error. A unified status for API communication type errors.

[shared B0009]

## Edit an API key

> This endpoint allows for the editing of an existing API key. For possible 'security\_level' values, please refer to the enum documentation for 'SecurityLevel'.

[shared B0010]

Tag `API Keys`

**PUT** `/platform/iam/v1/api-key/{api_key_id}` (editAPIKey)
Path parameters: `api_key_id` (integer, required): Full API key ID
Request body (application/json, required): The fields to update for the specified API key:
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
  - `reply` (object, required)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string, required)
    - `metadata` (object, required)
- 500: Internal server error. A unified status for API communication type errors.

Schemas:
- `ApiKeyEditRequest` (object): Request object for editing an existing API key
  - Request object for editing an existing API key
  - `request_data` (object, required): The data fields to update for the API key
    - `comment` (string): An optional comment or description for the API key
    - `roles` (array of string, required): A list of unique role identifiers to assign to the API key
    - `security_level` (string, required, enum: standard, advanced): The security level for the API key (e.g., 'standard', 'advanced')
