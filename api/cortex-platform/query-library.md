# Query Library
Applies to: XSIAM XDR CLOUD AGENTIX
src: xsiam-api/cortex-platform/query-library, xdr-api/cortex-platform/query-library, cortex-cloud-api/cortex-platform/query-library, agentix-api/cortex-agentix/query-library

APIs for managing XQL query libraries

## Get XQL Queries

> Retrieve a detailed list of XQL query libraries. You can filter by list of query names or by list of query tags.\
> \
> Requires the granular RBAC permission for this feature.

Server: `https://api-yourfqdn`

Tag `Query Library`

**POST** `/public_api/xql_library/get` (post-public_api-xql_library-get)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `extended_view` (boolean, default `false`): Whether to retrieve the detailed information on each XQL query.
  - `xql_query_names` (array of string): An array of XQL query names to search for. Note: If searching by `xql_query_names`, you cannot search by `xql_query_tags` in the same call.
  - `xql_query_tags` (array of string): An array of XQL tag names to search for. Note: If searching by `xql_query_tags`, you cannot search by `xql_query_names` in the same call.
Responses:
- 200: OK
  - `reply` (object)
    - `queries_count` (integer)
    - `xql_queries` (array of object)
      - `created_at` (integer)
      - `created_by` (string)
      - `created_by_pretty` (string)
      - `description` (string)
      - `id` (integer)
      - `is_private` (boolean)
      - `labels` (array of string)
      - `name` (string)
      - `query_metadata` (object)
        - `is_datamodel` (boolean)
        - `is_valid` (boolean)
        - `query_calls` (array of object)
        - `query_presets` (array of object)
        - `query_tables` (array of string)
      - `query_text` (string)
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Insert or update XQL queries

> Insert new XQL queries or update existing XQL queries.\
> \
> \*\*Note:\*\* You should use unique \`xql\_query\_name\` for each XQL query on a given tenant.\
> \
> Requires the granular RBAC permission for this feature.

Server: `https://api-yourfqdn`

Tag `Query Library`

**POST** `/public_api/xql_library/insert` (post-public_api-xql_library-insert)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `xql_queries` (array of object, required)
    - `xql_query` (string, required)
    - `xql_query_name` (string, required): XQL query name should be unique.
  - `xql_queries_override` (boolean, default `false`): When the `xql_query_name` already exists on the tenant, this field defines whether or not to overwrite the existing XQL query with the new content. When `true`, the query will be overwritten. When `false`, the query will not be updated and an error will be returned.
  - `xql_query_tags` (array of string): XQL query tags are optional
Responses:
- 200: OK
  - `reply` (object)
    - `errors` (array of string): List of errors received from additions/updates.
    - `xql_queries_added` (array of string): List of XQL queries that were added.
    - `xql_queries_updated` (array of string): List of XQL queries that were updated.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Delete XQL Queries

> Delete XQL queries. You can filter by list of query names or by list of query tags.\
> \
> Requires the granular RBAC permission for this feature.

Server: `https://api-yourfqdn`

Tag `Query Library`

**POST** `/public_api/xql_library/delete` (post-public_api-xql_library-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `xql_query_names` (array of string): List of XQL query names to delete. Note: If searching by `xql_query_names`, you cannot search by `xql_query_tags` in the same call.
  - `xql_query_tags` (array of string): List of XQL query tags. Note: If searching by `xql_query_tags`, you cannot search by `xql_query_names` in the same call.
Responses:
- 200: OK
  - `reply` (object)
    - `errors` (array of object)
    - `queries_count` (integer)
    - `xql_query_names` (array of string)
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]
