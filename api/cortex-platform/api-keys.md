# API Keys
Applies to: XSIAM XDR CLOUD
Other versions: AGENTIX `../cortex-agentix/api-keys.md`; AGENTIX `../cortex-platform-iam/api-keys.md`; CLOUD `../cortex-platform-identity-and-access-management-iam/api-keys.md`; XSIAM XDR `../identity-and-access-management-iam/api-keys.md`
src: xsiam-api/cortex-platform/api-keys, xdr-api/cortex-platform/api-keys, cortex-cloud-api/cortex-platform/api-keys

APIs for managing API Keys

## Get existing API Keys

[only XSIAM]

> Get a list of API Keys filtered by expiration date, role, or ID.\
> \
> Each request returns up to 100 API keys. To retrieve more, send a first request with \`search\_from\` set to 0 and read \`FILTER\_COUNT\` from the response. Then page through the results with \`search\_from\` and \`search\_to\` until you have retrieved \`FILTER\_COUNT\` keys.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get a list of API Keys filtered by expiration date, role, or ID.\
> \
> Each request returns up to 100 API keys. To retrieve more, send a first request with \`search\_from\` set to 0 and read \`FILTER\_COUNT\` from the response. Then page through the results with \`search\_from\` and \`search\_to\` until you have retrieved \`FILTER\_COUNT\` keys.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Get a list of API Keys filtered by expiration date, role, or ID.\
> \
> Each request returns up to 100 API keys. To retrieve more, send a first request with \`search\_from\` set to 0 and read \`FILTER\_COUNT\` from the response. Then page through the results with \`search\_from\` and \`search\_to\` until you have retrieved \`FILTER\_COUNT\` keys.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `API Keys`

**POST** `/public_api/v1/api_keys/get_api_keys` (post-public_api-v1-api_keys-get_api_keys)
Headers: `authorization` (string, required): api_key; `x-xdr-auth-id` (string, required): api_key_id; `x-xdr-timestamp` (string): timestamp in milliseconds; `x-xdr-nonce` (string): 64 byte random string; `x-child-tenant-id` (string): child tenant ID
Request body (application/json):
- `request_data` (object, required): Parameters for filtering, sorting, and paginating API key results.
  - `filters` (array of object, required): An array of filter fields. You can combine multiple filters with `AND` logic. The `filters` field is required (can be an empty list `[]` to return all keys).
    - `field` (required, enum: expiration, roles, id): Identifies the API Key field the filter is matching. Filters are based on the following keywords: - `expiration`: Time the API Key expires in epoch milliseconds. - `roles`: The role assigned to the API Key at creation. - `id`: API Key ID.
    - `operator` (required, enum: gte, lte, contains, in): Identifies the comparison operator you want to use for this filter. Valid keywords are: - `gte` / `lte` operator is used with `expiration` field (Integer in timestamp epoch milliseconds). - `contains` operator is used with `roles` field (Array of strings). - `in` operator is used with `id` field (Array of integers).
    - `value` (required): Value that this filter must match. The contents of this field will differ depending on the API Key field that you specified for this filter: - `expiration`: Integer representing the number of milliseconds after the Unix epoch, UTC timezone. - `roles`: Array of strings representing the roles in the Cortex environment. - `id`: Array of integers representing the API Key IDs.
      - oneOf:
        - (array of integer): Array of API key IDs (for `id` field with `in` operator)
        - (array of string): Array of role names (for `roles` field with `contains` operator)
        - (integer): Epoch timestamp in milliseconds (for `expiration` field)
      - (): Value that this filter must match. The contents of this field will differ depending on the API Key field that you specified for this filter: - `expiration`: Integer representing the number of milliseconds after the Unix epoch, UTC timezone. - `roles`: Array of strings representing the roles in the Cortex environment. - `id`: Array of integers representing the API Key IDs.
  - `search_from` (integer, minimum 0, default `0`): Zero-based index of the first API key to return. Use with `search_to` to page through results.
  - `search_to` (integer, minimum 1, default `100`): Zero-based index where the page ends. The key at this index is not included, so `search_from: 0` and `search_to: 100` return the first 100 keys. The page size (`search_to` - `search_from`) must be greater than 0 and no more than 100.
  - `sort` (object): Sort order for results. If omitted, results are sorted by `expiration` descending (default).
    - `field` (required, enum: roles, expiration): Identifies the API Key field to sort by.
    - `keyword` (required, enum: asc, desc): Sort direction.
Responses:
- 200: OK
  - `reply` (object): The payload of a successful response.
    - `DATA` (array of object)
      - `comment` (string): Comment describing the purpose of the API key.
      - `created_by` (string): Email address the user who created the API key.
      - `creation_time` (integer): Timestamp when the API key was created, in epoch milliseconds (UTC).
      - `expiration` (integer): Expiration timestamp of the API key in epoch milliseconds (UTC). A `null` value indicates the key does not expire.
      - `id` (integer): Unique identifier of the API key.
      - `roles` (array of string): List of RBAC roles assigned to this API key. Only roles that exist in the tenant's role registry are included.
      - `security_level` (enum: standard, advanced): Security level of the API key.
      - `user_name` (string): User name of the creator of API Keys.
    - `FILTER_COUNT` (integer): Total number of API keys that match the applied filters, before pagination. This value is only accurate when `search_from` is 0. When `search_from` is greater than 0, the response returns -1.
    - `TOTAL_COUNT` (integer): Total number of API keys in the tenant (no filters applied). Note: The `TOTAL_COUNT` value contains all API Keys, including ones that have expired.

## Generate an API Key

[only XSIAM]

> Generate a new API Key and define the roles assigned to it and whether the security level is standard or advanced.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Generate a new API Key and define the roles assigned to it and whether the security level is standard or advanced.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Generate a new API Key and define the roles assigned to it and whether the security level is standard or advanced.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `API Keys`

**POST** `/public_api/v1/api_keys/generate` (post-public_api-v1-api_keys-generate)
Headers: `authorization` (string, required): api_key; `x-xdr-auth-id` (string, required): api_key_id; `x-xdr-timestamp` (string): timestamp in milliseconds; `x-xdr-nonce` (string): 64 byte random string; `x-child-tenant-id` (string): child tenant ID
Request body (application/json):
- `request_data` (object, required)
  - `comment` (string): Comment describing the purpose of the API key.
  - `expiration` (integer): Integer in timestamp epoch milliseconds. Default value is one week from the time of the API call. Maximum expiration date is six months from the time of the API call.
  - `roles` (array of string, required): A list of roles to be assigned to the API Key.
  - `security_level` (required, enum: standard, advanced): The security level of the API Key. API Keys with advanced security are hashed with a nonce and timestamp, which is useful for proprietary scripts and are intended to prevent replay attacks. Standard security API Keys can be used as-is and are suitable for curl.
Responses:
- 200: OK
  - `reply` (object)
    - `id` (integer): API key ID
    - `key` (string): API authorization key
- 400: Bad Request. Invalid Input.
- 401: Unauthorized access. User does not have the required license type to run this API.
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
- 500: Internal Server Error.

## Delete API Keys

[only XSIAM]

> Delete API Keys by ID.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Delete API Keys by ID.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Delete API Keys by ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `API Keys`

**POST** `/public_api/v1/api_keys/delete` (post-public_api-v1-api_keys-delete)
Headers: `authorization` (string, required): api_key; `x-xdr-auth-id` (string, required): api_key_id; `x-xdr-timestamp` (string): timestamp in milliseconds; `x-xdr-nonce` (string): 64 byte random string; `x-child-tenant-id` (string): child tenant ID
Request body (application/json):
- `request_data` (object, required)
  - `filters` (array of object): An array of filter fields.
    - `field` (enum: id): Identifies the API Key field the filter is matching. Filters are based on the following keyword: - `id`: The API Key ID.
    - `operator` (enum: in): Identifies the comparison operator you want to use for this filter. Valid keyword is: `in` - `id`: Integer representing the API Key ID.
    - `value` (array of integer): Array of API Key IDs.
Responses:
- 200: OK
  - `reply` (object)
    - `update_count` (integer): The number of API Keys deleted.
- 400: Bad Request. Invalid Input.
- 401: Unauthorized access. User does not have the required license type to run this API.
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
- 500: Internal Server Error.
