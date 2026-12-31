# Scheduled Queries
Applies to: XSIAM XDR CLOUD AGENTIX
src: xsiam-api/cortex-platform/scheduled-queries, xdr-api/cortex-platform/scheduled-queries, cortex-cloud-api/cortex-platform/scheduled-queries, agentix-api/cortex-agentix/scheduled-queries

APIs for managing scheduled queries

## Get scheduled queries

> Return a list of scheduled queries. You can return all scheduled queries or filter results. You can also return extended results with all details included.\
> \
> \*\*Required permission:\*\* Search > Scheduled Queries > View

Server: `https://api-yourfqdn`

Tag `Scheduled Queries`

**POST** `/public_api/v1/scheduled_queries/list` (post-public_api-v1-scheduled_queries-list)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `extended_view` (boolean, default `false`): Display the extended view of the queries, which includes additional fields. If this is `false`, the response does not include `total_count ` or `result_count`. Extended fields may change in future versions.
  - `filters` (array of object): An array of filter fields.
    - `field` (string, enum: query_def_id, timestamp): Identifies the query field the filter is matching. Filters are based on the following keywords: - `query_def_id` - `timestamp`
    - `operator` (string, enum: EQ, NEQ)
    - `value` (string)
  - `list_ids` (array of string): List of scheduled query IDs to retrieve.
Responses:
- 200: OK
  - `reply` (object)
    - `data` (array of object)
      - `enable` (boolean)
      - `query_def_id` (string)
      - `query_definition_name` (string)
      - `schedule` (object)
        - `run_date` (integer)
        - `trigger_type` (string)
      - `tenants` (object)
      - `timeframe` (object)
        - `relativeTime` (string)
      - `xql` (string)
    - `filter_count` (integer)
    - `total_count` (integer)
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

## Insert or update scheduled queries

> Insert new scheduled queries or update existing scheduled queries.\
> \
> \*\*Required permission:\*\* Search > Scheduled Queries > View/Edit

Server: `https://api-yourfqdn`

Tag `Scheduled Queries`

**POST** `/public_api/v1/scheduled_queries/insert` (post-public_api-v1-scheduled_queries-insert)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (array of object, required)
  - `query_definition_name` (string, required): **Note:** You should use a unique `query_definition_name` for each scheduled query on each tenant.
  - `schedule` (object, required)
    - `run_date` (integer)
    - `trigger_type` (string, required)
  - `timeframe` (object, required)
    - `relativeTime` (integer)
  - `xql` (string, required)
Responses:
- 200: OK
  - `reply` (object): Upon successful insert or update, the reply returns each individual query_id with the query definitions. If the insert or update failed, the reply will include the scheduled query name and the error message.
    - `<query_id>` (object): The query_id of the scheduled query that was inserted or updated.
      - `query_definition_name` (string)
      - `schedule` (object)
        - `run_date` (integer)
        - `trigger_type` (string)
      - `timeframe` (object)
        - `relativeTime` (integer)
      - `xql` (string)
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

## Delete a scheduled query

> Delete scheduled queries.\
> \
> \*\*Required permission:\*\* Search > Scheduled Queries > View/Edit

Server: `https://api-yourfqdn`

Tag `Scheduled Queries`

**POST** `/public_api/v1/scheduled_queries/delete` (post-public_api-v1-scheduled_queries-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (array of string, required)
Responses:
- 200: OK
  - `reply` (array of object)
    - `scheduled_query_id` (string): Each JSON pair in the response is the scheduled query ID and the results of the deletion request.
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
