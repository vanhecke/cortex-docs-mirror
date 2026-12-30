# Attack Surface Management

Path: Cortex XSIAM APIs > Cortex Platform > Attack Surface Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/attack-surface-management
Part: 10 of 10
## Get attributed organizations

> Get a list of the attributed organizations in your tenant, with filtering, sorting, and pagination. Use the returned IDs or names in the `attributed_organizations` field of the Upload assets to the inventory endpoint.\
> \
> Results are sorted by `attributed_organization_name` in ascending order by default. Each request returns up to 5,000 results.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

```yaml
paths:
  "/public_api/v1/asm_management/get_attributed_organizations":
    post:
      summary: Get attributed organizations
      description: |-
        Get a list of the attributed organizations in your tenant, with filtering, sorting, and pagination. Use the returned IDs or names in the `attributed_organizations` field of the Upload assets to the inventory endpoint.

        Results are sorted by `attributed_organization_name` in ascending order by default. Each request returns up to 5,000 results.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.
      operationId: post-public_api-v1-asm_management-get_attributed_organizations
      tags:
      - Attack surface management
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
      requestBody:
        description: You can send a request to retrieve either all or filtered results.
        required: true
        content:
          application/json:
            schema:
              type: object
              additionalProperties: false
              properties:
                request_data:
                  type: object
                  additionalProperties: false
                  description: Filtering, sorting, and pagination options. An empty object returns all attributed organizations, up to the page size.
                  properties:
                    filters:
                      type: array
                      description: A list of filter criteria. All filters are combined with AND.
                      items:
                        type: object
                        additionalProperties: false
                        required:
                        - field
                        - operator
                        - value
                        properties:
                          field:
                            type: string
                            enum:
                            - attributed_organization_id
                            - attributed_organization_name
                            - parent_id
                            description: The field to filter by.
                          operator:
                            type: string
                            enum:
                            - in
                            - contains
                            - eq
                            - neq
                            - not_contains
                            description: The comparison operator. All operators can be used with all filter fields.
                          value:
                            description: The value to compare. Use an array of strings with `in`, and a string with all other operators.
                            oneOf:
                            - type: string
                            - type: array
                              items:
                                type: string
                    sort:
                      type: object
                      additionalProperties: false
                      required:
                      - field
                      - keyword
                      properties:
                        field:
                          type: string
                          enum:
                          - attributed_organization_name
                          description: The field to sort by.
                        keyword:
                          type: string
                          enum:
                          - asc
                          - desc
                          description: The sort direction.
                    search_from:
                      type: integer
                      minimum: 0
                      default: 0
                      description: The zero-based index of the first result to return.
                    search_to:
                      type: integer
                      minimum: 1
                      default: 5000
                      description: The index after the last result to return. `search_to` minus `search_from` must be between 1 and 5000.
                    use_page_token:
                      type: boolean
                      description: Set to `true` in the first request to paginate the results with a page token.
                    next_page_token:
                      type: string
                      description: The page token returned by the previous request. Pass it to get the next page of results.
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
                      attributed_organizations:
                        type: array
                        description: The attributed organizations that match the request.
                        items:
                          type: object
                          required:
                          - attributed_organization_name
                          properties:
                            attributed_organization_id:
                              type: string
                              nullable: true
                              description: The unique ID of the attributed organization.
                            attributed_organization_name:
                              type: string
                              description: The name of the attributed organization.
                            parent_id:
                              type: string
                              nullable: true
                              description: The ID of the parent attributed organization, if any.
                      total_count:
                        type: integer
                        minimum: 0
                        description: The total number of attributed organizations that match the filters.
                      result_count:
                        type: integer
                        minimum: 0
                        description: The number of attributed organizations returned in this response.
                      next_page_token:
                        type: string
                        nullable: true
                        description: The page token to pass in the next request when `use_page_token` is `true`.
        '400':
          description: Bad Request. Invalid filter, sort, or pagination parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '401':
          description: Unauthorized. An issue occurred during authentication.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '403':
          description: Forbidden access. The provided API key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '500':
          description: Internal Server Error.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
components:
  schemas:
    DefaultApiErrorResponse:
      type: object
      properties:
        reply:
          description: The query results upon error.
          allOf:
          - "$ref": "#/components/schemas/GenericReply"
      required:
      - reply
    GenericReply:
      type: object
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
