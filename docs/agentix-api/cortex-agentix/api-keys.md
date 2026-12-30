# API Keys

Path: Cortex AgentiX APIs > Cortex Agentix > API Keys
Source: https://cortex-docs.paloaltonetworks.com/agentix-api/cortex-agentix/api-keys
Server: https://api-yourfqdn
API version: Cortex AgentiX
APIs for managing API keys

## Get existing API keys

> Get a list of API keys filtered by expiration date, role, or ID.\
> \
> Each request returns up to 100 API keys. To retrieve more, send a first request with `search_from` set to 0 and read `FILTER_COUNT` from the response. Then page through the results with `search_from` and `search_to` until you have retrieved `FILTER_COUNT` keys.\
> \
> **Required license:** **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**.

```yaml
paths:
  "/public_api/v1/api_keys/get_api_keys":
    post:
      tags:
      - API keys
      summary: Get existing API keys
      description: |-
        Get a list of API keys filtered by expiration date, role, or ID.

        Each request returns up to 100 API keys. To retrieve more, send a first request with `search_from` set to 0 and read `FILTER_COUNT` from the response. Then page through the results with `search_from` and `search_to` until you have retrieved `FILTER_COUNT` keys.

        **Required license:** **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**.
      operationId: post-public_api-v1-api_keys-get_api_keys
      parameters:
      - name: authorization
        in: header
        description: api_key
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: api_key_id
        required: true
        schema:
          type: string
      - name: x-xdr-timestamp
        in: header
        description: timestamp in milliseconds
        required: true
        schema:
          type: string
      - name: x-xdr-nonce
        in: header
        description: 64 byte random string
        required: true
        schema:
          type: string
      - name: x-child-tenant-id
        in: header
        description: child tenant ID
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  properties:
                    filters:
                      type: array
                      description: An array of filter fields.
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - expiration
                            - roles
                            - id
                            description: "Identifies the API key field the filter is matching. Filters are based on the following keywords:\r\n- `expiration`: Time the API key expires in epoch milliseconds.\r\n- `roles`: The role assigned to the API key at creation.\r\n- `id`: API key ID."
                          operator:
                            type: string
                            enum:
                            - gte
                            - lte
                            - contains
                            - in
                            description: "Identifies the comparison operator you want to use for this filter. Valid keywords are:\r\n\r\n- `gte` / `lte` operator is used with `expiration` field (Integer in timestamp epoch milliseconds).\r\n\r\n- `contains` operator is used with `roles` field (Array of strings).\r\n\r\n- `in` operator is used with `id` field (Array of integers)."
                          value:
                            description: "Value that this filter must match. The contents of this field will differ depending on the API key field that you specified for this filter:\r\n- `expiration`: Integer representing the number of milliseconds after the Unix epoch, UTC timezone.\r\n- `roles`: Array of strings representing the roles in the Cortex XSOAR system.\r\n- `id`: Array of integers representing the API key IDs."
                            oneOf:
                            - type: integer
                            - type: array
                    sort:
                      type: object
                      description: Sort order for results. If omitted, results are sorted by `expiration` in descending order.
                      required:
                      - field
                      - keyword
                      properties:
                        field:
                          type: string
                          enum:
                          - roles
                          - expiration
                          description: API key field to sort by.
                        keyword:
                          type: string
                          enum:
                          - asc
                          - desc
                          description: Sort direction.
                    search_from:
                      type: integer
                      description: Zero-based index of the first API key to return. Use with `search_to` to page through results.
                      default: 0
                      minimum: 0
                    search_to:
                      type: integer
                      description: 'Zero-based index where the page ends. The key at this index is not included, so `search_from: 0` and `search_to: 100` return the first 100 keys. The page size (`search_to` - `search_from`) must be greater than 0 and no more than 100.'
                      default: 100
                      minimum: 1
              required:
              - request_data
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
                      DATA:
                        type: array
                        items:
                          type: object
                          properties:
                            id:
                              type: integer
                            creation_time:
                              type: integer
                            created_by:
                              type: string
                            user_name:
                              type: string
                            roles:
                              type: array
                              items:
                                type: string
                            security_level:
                              type: string
                            comment:
                              nullable: true
                            expiration:
                              type: integer
                      FILTER_COUNT:
                        type: integer
                        description: Total number of API keys that match the applied filters, before pagination. This value is only accurate when `search_from` is 0. When `search_from` is greater than 0, the response returns -1.
                      TOTAL_COUNT:
                        type: integer
                        description: |-
                          Total number of API keys in the tenant, with no filters applied.
                          Note: The `TOTAL_COUNT` value contains all API Keys, including ones that have expired.
```

## Generate an API key

> Generate a new API key and define the roles assigned to it and whether the security level is standard or advanced.\
> \
> **Required license:** **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**.

```yaml
paths:
  "/public_api/v1/api_keys/generate":
    post:
      tags:
      - API keys
      summary: Generate an API key
      description: |-
        Generate a new API key and define the roles assigned to it and whether the security level is standard or advanced.

        **Required license:** **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**.
      operationId: post-public_api-v1-api_keys-generate
      parameters:
      - name: authorization
        in: header
        description: api_key
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: api_key_id
        required: true
        schema:
          type: string
      - name: x-xdr-timestamp
        in: header
        description: timestamp in milliseconds
        required: true
        schema:
          type: string
      - name: x-xdr-nonce
        in: header
        description: 64 byte random string
        required: true
        schema:
          type: string
      - name: x-child-tenant-id
        in: header
        description: child tenant ID
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  properties:
                    roles:
                      type: array
                      description: A list of roles to be assigned to the API key.
                      items:
                        type: string
                    security_level:
                      type: string
                      enum:
                      - standard
                      - advanced
                      description: The seurity level of the API key. API keys with advanced security are hashed with a nonce and timestamp, which is useful for proprietary scripts and are intended to prevent replay attacks. Standard security API keys can be used as-is and are suitable for curl.
                    expiration:
                      type: integer
                      description: Integer in timestamp epoch milliseconds. Default value is one week from the time of the API call. Maximum expiration date is six months from the time of the API call.
                    comment:
                      type: string
                  required:
                  - roles
                  - security_level
              required:
              - request_data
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
                      id:
                        type: integer
                      key:
                        type: string
```

## Delete API keys

> Delete API keys by ID.\
> \
> **Required license:** **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**.

```yaml
paths:
  "/public_api/v1/api_keys/delete":
    post:
      tags:
      - API keys
      summary: Delete API keys
      description: |-
        Delete API keys by ID.

        **Required license:** **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**.
      operationId: post-public_api-v1-api_keys-delete
      parameters:
      - name: authorization
        in: header
        description: api_key
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: api_key_id
        required: true
        schema:
          type: string
      - name: x-xdr-timestamp
        in: header
        description: timestamp in milliseconds
        required: true
        schema:
          type: string
      - name: x-xdr-nonce
        in: header
        description: 64 byte random string
        required: true
        schema:
          type: string
      - name: x-child-tenant-id
        in: header
        description: child tenant ID
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  properties:
                    filters:
                      type: array
                      description: An array of filter fields.
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - id
                            description: "Identifies the API key field the filter is matching. Filters are based on the following keyword:\r\n- `id`: The API key ID.\r\n"
                          operator:
                            type: string
                            enum:
                            - in
                            description: "Identifies the comparison operator you want to use for this filter. Valid keyword is:\r\n`in`\r\n- `id`: Integer representing the API key ID.\r\n"
                          value:
                            type: array
                            description: Array of API key IDs.
                            items:
                              type: integer
              required:
              - request_data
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
                      update_count:
                        type: integer
                        description: The number of API keys deleted.
```
