# API Keys
Applies to: AGENTIX
Other versions: AGENTIX `../cortex-platform-iam/api-keys.md`; CLOUD `../cortex-platform-identity-and-access-management-iam/api-keys.md`; XSIAM XDR CLOUD `../cortex-platform/api-keys.md`; XSIAM XDR `../identity-and-access-management-iam/api-keys.md`
src: agentix-api/cortex-agentix/api-keys

APIs for managing API keys

## Get existing API keys

> Get a list of API keys filtered by expiration date, role, or ID.\
> \
> Each request returns up to 100 API keys. To retrieve more, send a first request with \`search\_from\` set to 0 and read \`FILTER\_COUNT\` from the response. Then page through the results with \`search\_from\` and \`search\_to\` until you have retrieved \`FILTER\_COUNT\` keys.\
> \
> \*\*Required license:\*\* \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*.

Server: `https://api-yourfqdn`

Tag `API keys`

**POST** `/public_api/v1/api_keys/get_api_keys` (post-public_api-v1-api_keys-get_api_keys)
Headers: `authorization` (string, required): api_key; `x-xdr-auth-id` (string, required): api_key_id; `x-xdr-timestamp` (string, required): timestamp in milliseconds; `x-xdr-nonce` (string, required): 64 byte random string; `x-child-tenant-id` (string, required): child tenant ID
Request body (application/json):
- `request_data` (object, required)
  - `filters` (array of object): An array of filter fields.
    - `field` (string, enum: expiration, roles, id): Identifies the API key field the filter is matching. Filters are based on the following keywords: - `expiration`: Time the API key expires in epoch milliseconds. - `roles`: The role assigned to the API key at creation. - `id`: API key ID.
    - `operator` (string, enum: gte, lte, contains, in): Identifies the comparison operator you want to use for this filter. Valid keywords are: - `gte` / `lte` operator is used with `expiration` field (Integer in timestamp epoch milliseconds). - `contains` operator is used with `roles` field (Array of strings). - `in` operator is used with `id` field (Array of integers).
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the API key field that you specified for this filter: - `expiration`: Integer representing the number of milliseconds after the Unix epoch, UTC timezone. - `roles`: Array of strings representing the roles in the Cortex XSOAR system. - `id`: Array of integers representing the API key IDs.
      - oneOf:
        - (integer)
        - (array)
      - (): Value that this filter must match. The contents of this field will differ depending on the API key field that you specified for this filter: - `expiration`: Integer representing the number of milliseconds after the Unix epoch, UTC timezone. - `roles`: Array of strings representing the roles in the Cortex XSOAR system. - `id`: Array of integers representing the API key IDs.
  - `search_from` (integer, minimum 0, default `0`): Zero-based index of the first API key to return. Use with `search_to` to page through results.
  - `search_to` (integer, minimum 1, default `100`): Zero-based index where the page ends. The key at this index is not included, so `search_from: 0` and `search_to: 100` return the first 100 keys. The page size (`search_to` - `search_from`) must be greater than 0 and no more than 100.
  - `sort` (object): Sort order for results. If omitted, results are sorted by `expiration` in descending order.
    - `field` (string, required, enum: roles, expiration): API key field to sort by.
    - `keyword` (string, required, enum: asc, desc): Sort direction.
Responses:
- 200: OK
  - `reply` (object)
    - `DATA` (array of object)
      - `comment` ()
      - `created_by` (string)
      - `creation_time` (integer)
      - `expiration` (integer)
      - `id` (integer)
      - `roles` (array of string)
      - `security_level` (string)
      - `user_name` (string)
    - `FILTER_COUNT` (integer): Total number of API keys that match the applied filters, before pagination. This value is only accurate when `search_from` is 0. When `search_from` is greater than 0, the response returns -1.
    - `TOTAL_COUNT` (integer): Total number of API keys in the tenant, with no filters applied. Note: The `TOTAL_COUNT` value contains all API Keys, including ones that have expired.

## Generate an API key

> Generate a new API key and define the roles assigned to it and whether the security level is standard or advanced.\
> \
> \*\*Required license:\*\* \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*.

Server: `https://api-yourfqdn`

Tag `API keys`

**POST** `/public_api/v1/api_keys/generate` (post-public_api-v1-api_keys-generate)
Headers: `authorization` (string, required): api_key; `x-xdr-auth-id` (string, required): api_key_id; `x-xdr-timestamp` (string, required): timestamp in milliseconds; `x-xdr-nonce` (string, required): 64 byte random string; `x-child-tenant-id` (string, required): child tenant ID
Request body (application/json):
- `request_data` (object, required)
  - `comment` (string)
  - `expiration` (integer): Integer in timestamp epoch milliseconds. Default value is one week from the time of the API call. Maximum expiration date is six months from the time of the API call.
  - `roles` (array of string, required): A list of roles to be assigned to the API key.
  - `security_level` (string, required, enum: standard, advanced): The seurity level of the API key. API keys with advanced security are hashed with a nonce and timestamp, which is useful for proprietary scripts and are intended to prevent replay attacks. Standard security API keys can be used as-is and are suitable for curl.
Responses:
- 200: OK
  - `reply` (object)
    - `id` (integer)
    - `key` (string)

## Delete API keys

> Delete API keys by ID.\
> \
> \*\*Required license:\*\* \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*.

Server: `https://api-yourfqdn`

Tag `API keys`

**POST** `/public_api/v1/api_keys/delete` (post-public_api-v1-api_keys-delete)
Headers: `authorization` (string, required): api_key; `x-xdr-auth-id` (string, required): api_key_id; `x-xdr-timestamp` (string, required): timestamp in milliseconds; `x-xdr-nonce` (string, required): 64 byte random string; `x-child-tenant-id` (string, required): child tenant ID
Request body (application/json):
- `request_data` (object, required)
  - `filters` (array of object): An array of filter fields.
    - `field` (string, enum: id): Identifies the API key field the filter is matching. Filters are based on the following keyword: - `id`: The API key ID.
    - `operator` (string, enum: in): Identifies the comparison operator you want to use for this filter. Valid keyword is: `in` - `id`: Integer representing the API key ID.
    - `value` (array of integer): Array of API key IDs.
Responses:
- 200: OK
  - `reply` (object)
    - `update_count` (integer): The number of API keys deleted.
