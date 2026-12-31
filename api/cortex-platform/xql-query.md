# XQL Query
Applies to: XSIAM XDR CLOUD AGENTIX
src: xsiam-api/cortex-platform/xql-query, xdr-api/cortex-platform/xql-query, cortex-cloud-api/cortex-platform/xql-query, agentix-api/cortex-agentix/xql-query

Run XQL queries on your data sources using a series of APIs.

## Start an XQL query

[only XSIAM]

> Execute an XQL query.\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\
> \>\
> \> \*\*MSSP:\*\* The \`sort\` stage is not supported when you query child tenants. If the query includes child tenants, the results might not be returned in the order specified by \`sort\`.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Execute an XQL query.\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\
> \>\
> \> \*\*MSSP:\*\* The \`sort\` stage is not supported when you query child tenants. If the query includes child tenants, the results might not be returned in the order specified by \`sort\`.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Execute an XQL query.\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Execute an XQL query.\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/jP7n9HvCP3W3VmkFvzE2/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex AgentiX allows you to run up to four API queries in parallel.\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `XQL query`

[only XSIAM XDR]

**POST** `/public_api/v1/xql/start_xql_query` (postStartXqlQuery)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `query` (string, required): String of the XQL query.
  - `tenants` (array of string): Note: This is only used when querying tenants managed by Managed Security Services Providers (MSSP). List of strings used for running APIs on local and Managed Security tenants. Valid values: - For single tenant (local tenant) query, enter a single-item list with your tenant_id. Additional valid values are, empty list ([]) or null (default). - For multi-tenant investigations (Managed Security parent who investigate children and/or local), enter multi-item list with the required tenant_id. List of IDs can contain the parent, children, or both parent and children. The `sort` stage is not supported when you query child tenants. If the query includes child tenants, the results might not be returned in the order specified by `sort`.
  - `timeframe` (object): Integer in timestamp epoch milliseconds. Valid values include: - Absolute Unix timestamp representing a date period: {"from" : 1598907600000, "to" : 1599080399000} = date period: 31/08/20 09:00:00 PM UTC - 02/09/20 8:59:59 PM UTC - Relative Unix timestamp representing the last 24 hours: {"relativeTime": 86400000} = (24 * 60 * 60 * 1000 = 86400000).
    - `from` (integer): Use for an absolute timeframe in Unix timestamp.
    - `relativeTime` (integer): Use for a relative Unix timestamp.
    - `to` (integer): Use for an absolute timeframe in Unix timestamp.
Responses:
- 200: Successful response
  - `reply` (string)
- 400: Bad Request. Invalid JSON.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (object)
      - `err_msg` (string)
      - `query_cost` (integer)
      - `remaining_quota` (integer)
      - `total_daily_concurrent_rejected_queries` (integer): The number of daily queries rejected due to too many concurrent XQL queries being run through the API.
      - `total_daily_running_queries` (integer): The number of daily active queries.
    - `err_msg` (string)
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (object)
      - `err_msg` (string)
      - `query_cost` (integer)
      - `remaining_quota` (integer)
      - `total_daily_concurrent_rejected_queries` (integer): The number of daily queries rejected due to too many concurrent XQL queries being run through the API.
      - `total_daily_running_queries` (integer): The number of daily active queries.
    - `err_msg` (string)
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (object)
      - `err_msg` (string)
      - `query_cost` (integer)
      - `remaining_quota` (integer)
      - `total_daily_concurrent_rejected_queries` (integer): The number of daily queries rejected due to too many concurrent XQL queries being run through the API.
      - `total_daily_running_queries` (integer): The number of daily active queries.
    - `err_msg` (string)
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (object)
      - `err_msg` (string)
      - `query_cost` (integer)
      - `remaining_quota` (integer)
      - `total_daily_concurrent_rejected_queries` (integer): The number of daily queries rejected due to too many concurrent XQL queries being run through the API.
      - `total_daily_running_queries` (integer): The number of daily active queries.
    - `err_msg` (string)
- 500: Internal server error. A unified status for API communication type errors.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (object)
      - `err_msg` (string)
      - `query_cost` (integer)
      - `remaining_quota` (integer)
      - `total_daily_concurrent_rejected_queries` (integer): The number of daily queries rejected due to too many concurrent XQL queries being run through the API.
      - `total_daily_running_queries` (integer): The number of daily active queries.
    - `err_msg` (string)

[/only]

[only CLOUD AGENTIX]

**POST** `/public_api/v1/xql/start_xql_query` (postStartXqlQuery)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `query` (string, required): String of the XQL query.
  - `tenants` (array of string): Note: This is only used when querying tenants managed by Managed Security Services Providers (MSSP). List of strings used for running APIs on local and Managed Security tenants. Valid values: - For single tenant (local tenant) query, enter a single-item list with your tenant_id. Additional valid values are, empty list ([]) or null (default). - For multi-tenant investigations (Managed Security parent who investigate children and/or local), enter multi-item list with the required tenant_id. List of IDs can contain the parent, children, or both parent and children.
  - `timeframe` (object): Integer in timestamp epoch milliseconds. Valid values include: - Absolute Unix timestamp representing a date period: {"from" : 1598907600000, "to" : 1599080399000} = date period: 31/08/20 09:00:00 PM UTC - 02/09/20 8:59:59 PM UTC - Relative Unix timestamp representing the last 24 hours: {"relativeTime": 86400000} = (24 * 60 * 60 * 1000 = 86400000).
    - `from` (integer): Use for an absolute timeframe in Unix timestamp.
    - `relativeTime` (integer): Use for a relative Unix timestamp.
    - `to` (integer): Use for an absolute timeframe in Unix timestamp.
Responses:
- 200: Successful response
  - `reply` (string)
- 400: Bad Request. Invalid JSON.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (object)
      - `err_msg` (string)
      - `query_cost` (integer)
      - `remaining_quota` (integer)
      - `total_daily_concurrent_rejected_queries` (integer): The number of daily queries rejected due to too many concurrent XQL queries being run through the API.
      - `total_daily_running_queries` (integer): The number of daily active queries.
    - `err_msg` (string)
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (object)
      - `err_msg` (string)
      - `query_cost` (integer)
      - `remaining_quota` (integer)
      - `total_daily_concurrent_rejected_queries` (integer): The number of daily queries rejected due to too many concurrent XQL queries being run through the API.
      - `total_daily_running_queries` (integer): The number of daily active queries.
    - `err_msg` (string)
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (object)
      - `err_msg` (string)
      - `query_cost` (integer)
      - `remaining_quota` (integer)
      - `total_daily_concurrent_rejected_queries` (integer): The number of daily queries rejected due to too many concurrent XQL queries being run through the API.
      - `total_daily_running_queries` (integer): The number of daily active queries.
    - `err_msg` (string)
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (object)
      - `err_msg` (string)
      - `query_cost` (integer)
      - `remaining_quota` (integer)
      - `total_daily_concurrent_rejected_queries` (integer): The number of daily queries rejected due to too many concurrent XQL queries being run through the API.
      - `total_daily_running_queries` (integer): The number of daily active queries.
    - `err_msg` (string)
- 500: Internal server error. A unified status for API communication type errors.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (object)
      - `err_msg` (string)
      - `query_cost` (integer)
      - `remaining_quota` (integer)
      - `total_daily_concurrent_rejected_queries` (integer): The number of daily queries rejected due to too many concurrent XQL queries being run through the API.
      - `total_daily_running_queries` (integer): The number of daily active queries.
    - `err_msg` (string)

[/only]

## Get XQL query results

[only XSIAM]

> Retrieve results of an executed XQL query API. \
> \
> Note: This endpoint only works on XQL queries initiated by \`/public\_api/v1/xql/start\_xql\_query/\`.\
> \
> Maximum result set size is 1000. The API does not support pagination, therefore, you can set values to determine the result size limitation and how to wait for the results. To view response with greater than 1000 results you must call \[Get XQL query results Stream]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/xql-query#post-public\_api-v1-xql-get\_query\_results\_stream).\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Retrieve results of an executed XQL query API. \
> \
> Note: This endpoint only works on XQL queries initiated by \`/public\_api/v1/xql/start\_xql\_query/\`.\
> \
> Maximum result set size is 1000. The API does not support pagination, therefore, you can set values to determine the result size limitation and how to wait for the results. To view response with greater than 1000 results you must call \[Get XQL query results Stream]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/xql-query#post-public\_api-v1-xql-get\_query\_results\_stream).\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Retrieve results of an executed XQL query API. \
> \
> Note: This endpoint only works on XQL queries initiated by \`/public\_api/v1/xql/start\_xql\_query/\`.\
> \
> Maximum result set size is 1000. The API does not support pagination, therefore, you can set values to determine the result size limitation and how to wait for the results. To view response with greater than 1000 results you must call \*\*Get XQL query results Stream\*\*.\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Retrieve results of an executed XQL query API. \
> \
> Note: This endpoint only works on XQL queries initiated by \`/public\_api/v1/xql/start\_xql\_query/\`.\
> \
> Maximum result set size is 1000. The API does not support pagination, therefore, you can set values to determine the result size limitation and how to wait for the results. To view response with greater than 1000 results you must call \[Get XQL query results Stream]\(https://app.gitbook.com/s/jP7n9HvCP3W3VmkFvzE2/cortex-agentix/xql-query#post-public\_api-v1-xql-get\_query\_results\_stream).\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/jP7n9HvCP3W3VmkFvzE2/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex AgentiX allows you to run up to four API queries in parallel.\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `XQL query`

**POST** `/public_api/v1/xql/get_query_results` (postGetQueryResults)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `format` (string, enum: json, csv): The type of response output.
  - `limit` (integer): Integer representing the maximum number of results to return. If the 'limit' is not specified or if 'limit' is greater than 1000 and the query yields more than 1000 valid results, a `stream id` will be generated for use in the *Get XQL query results Stream** API. In the context of multi-tenant investigations, when you specify the parameter value (x), it will return x results across all tenants combined, rather than x results for each individual tenant. For example, if there are y tenants participating in the investigation, the maximum number of results returned can be x*y (up to the limit of 1,000,000).
  - `pending_flag` (boolean): Boolean flag indicating whether the API call should operate in synchronous/blocking mode, or in asynchronous/non-blocking mode. Valid Values: - True (default): The call returns immediately with one of the following options: 1) PENDING status indicating query hasn't yet completed or results are not yet ready to be returned. Need to execute the API call again. 2) SUCCESS/FAIL status - False: The API will block until query completes and results are ready to be returned.
  - `query_id` (string, required): String representing the unique execution ID generated by the response to [Start an XQL query](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/xql-query#post-public_api-v1-xql-start_xql_query) API. You can also enter the execution ID of a query generated in Cortex and listed in the Query Center table.
Responses:
- 200: Successful response
  - `reply` (object)
    - `number_of_results` (integer)
    - `query_cost` (object)
      - (any key: number)
    - `remaining_quota` (number)
    - `results` (object)
      - `data` (array of object)
        - `_product` (string)
        - `_time` (integer)
        - `_vendor` (string)
        - `agent_os_type` (string)
        - `agent_version` (string)
        - `event_id` (string)
        - `event_sub_type` (string)
        - `event_type` (string)
        - `insert_timestamp` (integer)
    - `status` (string)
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

## Get XQL query Quota

[only XSIAM]

> Retrieve the amount of query quota available and used. \
> \
> Note: This endpoint only works on XQL queries initiated by \`/public\_api/v1/xql/start\_xql\_query/\`.\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Retrieve the amount of query quota available and used. \
> \
> Note: This endpoint only works on XQL queries initiated by \`/public\_api/v1/xql/start\_xql\_query/\`.\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Retrieve the amount of query quota available and used. \
> \
> Note: This endpoint only works on XQL queries initiated by \`/public\_api/v1/xql/start\_xql\_query/\`.\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Retrieve the amount of query quota available and used. \
> \
> Note: This endpoint only works on XQL queries initiated by \`/public\_api/v1/xql/start\_xql\_query/\`.\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/jP7n9HvCP3W3VmkFvzE2/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex AgentiX allows you to run up to four API queries in parallel.\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `XQL query`

[only XSIAM XDR CLOUD]

**POST** `/public_api/v1/xql/get_quota` (postGetQuota)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- (object)
Responses:
- 200: Successful response
  - `reply` (object)
    - `additional_purchased_quota` (integer)
    - `current_concurrent_active_queries` (object): Currently running XQL queries with their current duration.
      - (any key: string)
    - `current_concurrent_active_queries_count` (integer): The number of active queries currently running.
    - `eval_quota` (integer)
    - `license_quota` (integer)
    - `max_daily_concurrent_active_query_count` (integer): The maximum number of queries that ran concurrently today on this tenant. This value is reset nightly.
    - `total_daily_concurrent_rejected_queries` (integer): The number of daily queries rejected due to too many concurrent XQL queries being run through the API. This value is reset nightly.
    - `total_daily_running_queries` (integer): The number of daily active queries. This value is reset nightly.
    - `used_quota` (number)
- 400: Bad Request. Got an invalid JSON.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (object)
      - `err_msg` (string)
      - `query_cost` (integer)
      - `remaining_quota` (integer)
      - `total_daily_concurrent_rejected_queries` (integer)
      - `total_daily_running_queries` (integer)
    - `err_msg` (string)
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[only AGENTIX]

**POST** `/public_api/v1/xql/get_quota` (postGetQuota)
Request body (application/json):
- (object)
Responses:
- 200: Successful response
  - `reply` (object)
    - `additional_purchased_quota` (integer)
    - `current_concurrent_active_queries` (object): Currently running XQL queries with their current duration.
      - (any key: string)
    - `current_concurrent_active_queries_count` (integer): The number of active queries currently running.
    - `eval_quota` (integer)
    - `license_quota` (integer)
    - `max_daily_concurrent_active_query_count` (integer): The maximum number of queries that ran concurrently today on this tenant. This value is reset nightly.
    - `total_daily_concurrent_rejected_queries` (integer): The number of daily queries rejected due to too many concurrent XQL queries being run through the API. This value is reset nightly.
    - `total_daily_running_queries` (integer): The number of daily active queries. This value is reset nightly.
    - `used_quota` (number)
- 400: Bad Request. Got an invalid JSON.
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (object)
      - `err_msg` (string)
      - `query_cost` (integer)
      - `remaining_quota` (integer)
      - `total_daily_concurrent_rejected_queries` (integer)
      - `total_daily_running_queries` (integer)
    - `err_msg` (string)
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[shared B0008]

## Get XQL query results Stream

[only XSIAM]

> Retrieve XQL query results with more than 1000 results. \
> \
> Note: This endpoint only works on XQL queries initiated by \`/public\_api/v1/xql/start\_xql\_query/\`.\
> \
> Response is returned as chunked (Transfer-Encoding: chunked). To retrieve a compressed gzipped response (Content-Encoding: gzip), in your header add Accept-Encoding: gzip.\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Retrieve XQL query results with more than 1000 results. \
> \
> Note: This endpoint only works on XQL queries initiated by \`/public\_api/v1/xql/start\_xql\_query/\`.\
> \
> Response is returned as chunked (Transfer-Encoding: chunked). To retrieve a compressed gzipped response (Content-Encoding: gzip), in your header add Accept-Encoding: gzip.\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Retrieve XQL query results with more than 1000 results. \
> \
> Note: This endpoint only works on XQL queries initiated by \`/public\_api/v1/xql/start\_xql\_query/\`.\
> \
> Response is returned as chunked (Transfer-Encoding: chunked). To retrieve a compressed gzipped response (Content-Encoding: gzip), in your header add Accept-Encoding: gzip.\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Retrieve XQL query results with more than 1000 results. \
> \
> Note: This endpoint only works on XQL queries initiated by \`/public\_api/v1/xql/start\_xql\_query/\`.\
> \
> Response is returned as chunked (Transfer-Encoding: chunked). To retrieve a compressed gzipped response (Content-Encoding: gzip), in your header add Accept-Encoding: gzip.\
> \
> For more information on how to run XQL queries, see \[Run XQL Query APIs]\(https://app.gitbook.com/s/jP7n9HvCP3W3VmkFvzE2/run-xql-query-apis).\
> \
> \<!-- theme: info -->\
> \
> \> #### Note\
> \>\
> \> To ensure you don't surpass your quota, Cortex AgentiX allows you to run up to four API queries in parallel.\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `XQL query`

**POST** `/public_api/v1/xql/get_query_results_stream` (postGetQueryResultsStream)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}; `Accept-Encoding` (string, default `gzip`): For retrieving a compressed gzipped response
Request body (application/json):
- `request_data` (object, required)
  - `is_gzip_compressed` (boolean): A boolean flag.
  - `stream_id` (string, required): String representing the unique ID generate by the response to [Get XQL query results](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/xql-query#post-public_api-v1-xql-get_query_results) API.
Responses:
- 200: Successful response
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
