# XQL Query

Path: Cortex XSIAM APIs > Cortex Platform > XQL Query
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/xql-query
Part: 3 of 3
## Get XQL query Quota

> Retrieve the amount of query quota available and used. \
> \
> Note: This endpoint only works on XQL queries initiated by `/public_api/v1/xql/start_xql_query/`.\
> \
> For more information on how to run XQL queries, see Run XQL Query APIs.\
> \
> <!-- theme: info -->\
> \
> > #### Note\
> >\
> > To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/xql/get_quota":
    post:
      tags:
      - XQL query
      summary: Get XQL query Quota
      description: "Retrieve the amount of query quota available and used. \n\nNote: This endpoint only works on XQL queries initiated by `/public_api/v1/xql/start_xql_query/`.\n\nFor more information on how to run XQL queries, see [Run XQL Query APIs](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/run-xql-query-apis).\n\n<!-- theme: info -->\n\n> #### Note\n>\n> To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\n\nRequired license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**"
      operationId: postGetQuota
      requestBody:
        content:
          application/json:
            schema:
              type: object
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      license_quota:
                        type: integer
                      additional_purchased_quota:
                        type: integer
                      used_quota:
                        type: number
                      eval_quota:
                        type: integer
                      total_daily_running_queries:
                        type: integer
                        description: The number of daily active queries. This value is reset nightly.
                      total_daily_concurrent_rejected_queries:
                        type: integer
                        description: The number of daily queries rejected due to too many concurrent XQL queries being run through the API.  This value is reset nightly.
                      current_concurrent_active_queries:
                        type: object
                        description: Currently running XQL queries with their current duration.
                        additionalProperties:
                          type: string
                      current_concurrent_active_queries_count:
                        type: integer
                        description: The number of active queries currently running.
                      max_daily_concurrent_active_query_count:
                        type: integer
                        description: The maximum number of queries that ran concurrently today on this tenant.  This value is reset nightly.
        '400':
          description: Bad Request. Got an invalid JSON.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      err_code:
                        type: integer
                      err_msg:
                        type: string
                      err_extra:
                        type: object
                        properties:
                          err_msg:
                            type: string
                          query_cost:
                            type: integer
                          remaining_quota:
                            type: integer
                          total_daily_running_queries:
                            type: integer
                          total_daily_concurrent_rejected_queries:
                            type: integer
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal server error. A unified status for API communication type errors.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```

## Get XQL query results Stream

> Retrieve XQL query results with more than 1000 results. \
> \
> Note: This endpoint only works on XQL queries initiated by `/public_api/v1/xql/start_xql_query/`.\
> \
> Response is returned as chunked (Transfer-Encoding: chunked). To retrieve a compressed gzipped response (Content-Encoding: gzip), in your header add Accept-Encoding: gzip.\
> \
> For more information on how to run XQL queries, see Run XQL Query APIs.\
> \
> <!-- theme: info -->\
> \
> > #### Note\
> >\
> > To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/xql/get_query_results_stream":
    post:
      tags:
      - XQL query
      summary: Get XQL query results Stream
      description: "Retrieve XQL query results with more than 1000 results. \n\nNote: This endpoint only works on XQL queries initiated by `/public_api/v1/xql/start_xql_query/`.\n\nResponse is returned as chunked (Transfer-Encoding: chunked). To retrieve a compressed gzipped response (Content-Encoding: gzip), in your header add Accept-Encoding: gzip.\n\nFor more information on how to run XQL queries, see [Run XQL Query APIs](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/run-xql-query-apis).\n\n<!-- theme: info -->\n\n> #### Note\n>\n> To ensure you don't surpass your quota, Cortex allows you to run up to four API queries in parallel.\n\nRequired license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**"
      operationId: postGetQueryResultsStream
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      - name: Accept-Encoding
        in: header
        description: For retrieving a compressed gzipped response
        schema:
          type: string
          default: gzip
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  properties:
                    stream_id:
                      type: string
                      description: String representing the unique ID generate by the response to [Get XQL query results](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/xql-query#post-public_api-v1-xql-get_query_results) API.
                    is_gzip_compressed:
                      type: boolean
                      description: A boolean flag.
                  required:
                  - stream_id
              required:
              - request_data
      responses:
        '200':
          description: Successful response
          content:
            application/json: {}
        '400':
          description: Bad Request. Got an invalid JSON.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal server error. A unified status for API communication type errors.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```
