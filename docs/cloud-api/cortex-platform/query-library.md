# Query Library

Path: Cortex Cloud APIs > Cortex Platform > Query Library
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/query-library
Server: https://api-yourfqdn
API version: Cortex Cloud 2.3
APIs for managing XQL query libraries

## Get XQL Queries

> Retrieve a detailed list of XQL query libraries. You can filter by list of query names or by list of query tags.\
> \
> Requires the granular RBAC permission for this feature.

```yaml
paths:
  "/public_api/xql_library/get":
    post:
      tags:
      - Query Library
      summary: Get XQL Queries
      description: |-
        Retrieve a detailed list of XQL query libraries. You can filter by list of query names or by list of query tags.

        Requires the granular RBAC permission for this feature.
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      operationId: post-public_api-xql_library-get
      requestBody:
        content:
          application/json:
            schema:
              required:
              - request_data
              type: object
              properties:
                request_data:
                  type: object
                  properties:
                    extended_view:
                      type: boolean
                      description: Whether to retrieve the detailed information on each XQL query.
                      default: false
                    xql_query_names:
                      type: array
                      description: 'An array of XQL query names to search for. Note: If searching by `xql_query_names`, you cannot search by `xql_query_tags` in the same call.'
                      items:
                        type: string
                    xql_query_tags:
                      type: array
                      description: 'An array of XQL tag names to search for. Note: If searching by `xql_query_tags`, you cannot search by `xql_query_names` in the same call.'
                      items:
                        type: string
        required: false
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      queries_count:
                        type: integer
                      xql_queries:
                        type: array
                        items:
                          type: object
                          properties:
                            id:
                              type: integer
                            name:
                              type: string
                            description:
                              type: string
                            query_text:
                              type: string
                            created_at:
                              type: integer
                            created_by:
                              type: string
                            created_by_pretty:
                              type: string
                            query_metadata:
                              type: object
                              properties:
                                is_valid:
                                  type: boolean
                                query_calls:
                                  type: array
                                  items:
                                    type: object
                                    properties: {}
                                is_datamodel:
                                  type: boolean
                                query_tables:
                                  type: array
                                  items:
                                    type: string
                                query_presets:
                                  type: array
                                  items:
                                    type: object
                                    properties: {}
                            is_private:
                              type: boolean
                            labels:
                              type: array
                              items:
                                type: string
            Example 1: {}
            With extended view: {}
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

## Insert or update XQL queries

> Insert new XQL queries or update existing XQL queries.\
> \
> **Note:** You should use unique `xql_query_name` for each XQL query on a given tenant.\
> \
> Requires the granular RBAC permission for this feature.

```yaml
paths:
  "/public_api/xql_library/insert":
    post:
      tags:
      - Query Library
      summary: Insert or update XQL queries
      description: |-
        Insert new XQL queries or update existing XQL queries.

        **Note:** You should use unique `xql_query_name` for each XQL query on a given tenant.

        Requires the granular RBAC permission for this feature.
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      operationId: post-public_api-xql_library-insert
      requestBody:
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  type: object
                  required:
                  - xql_queries
                  properties:
                    xql_queries_override:
                      type: boolean
                      description: When the `xql_query_name` already exists on the tenant, this field defines whether or not to overwrite the existing XQL query with the new content. When `true`, the query will be overwritten. When `false`, the query will not be updated and an error will be returned.
                      default: false
                    xql_queries:
                      type: array
                      items:
                        type: object
                        required:
                        - xql_query
                        - xql_query_name
                        properties:
                          xql_query:
                            type: string
                          xql_query_name:
                            type: string
                            description: XQL query name should be unique.
                    xql_query_tags:
                      type: array
                      description: XQL query tags are optional
                      items:
                        type: string
        required: false
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      xql_queries_added:
                        type: array
                        description: List of XQL queries that were added.
                        items:
                          type: string
                      xql_queries_updated:
                        type: array
                        description: List of XQL queries that were updated.
                        items:
                          type: string
                      errors:
                        type: array
                        description: List of errors received from additions/updates.
                        items:
                          type: string
            Example 1: {}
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

## Delete XQL Queries

> Delete XQL queries. You can filter by list of query names or by list of query tags.\
> \
> Requires the granular RBAC permission for this feature.

```yaml
paths:
  "/public_api/xql_library/delete":
    post:
      tags:
      - Query Library
      summary: Delete XQL Queries
      description: |-
        Delete XQL queries. You can filter by list of query names or by list of query tags.

        Requires the granular RBAC permission for this feature.
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      operationId: post-public_api-xql_library-delete
      requestBody:
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  type: object
                  properties:
                    xql_query_names:
                      type: array
                      description: 'List of XQL query names to delete. Note: If searching by `xql_query_names`, you cannot search by `xql_query_tags` in the same call.'
                      items:
                        type: string
                    xql_query_tags:
                      type: array
                      description: 'List of XQL query tags. Note: If searching by `xql_query_tags`, you cannot search by `xql_query_names` in the same call.'
                      items:
                        type: string
        required: false
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      queries_count:
                        type: integer
                      xql_query_names:
                        type: array
                        items:
                          type: string
                      errors:
                        type: array
                        items:
                          type: object
                          properties: {}
            Example 1: {}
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
