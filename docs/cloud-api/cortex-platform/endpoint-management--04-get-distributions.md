# Endpoint Management

Path: Cortex Cloud APIs > Cortex Platform > Endpoint Management
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/endpoint-management
Part: 4 of 19
## Get Distributions

> Retrieves a paginated list of existing agent installations and metadata based on optional filters and sorting criteria.\
> \
> This endpoint allows you to:\
> \
> - Retrieve existing agent installations or filter by specific criteria\
> - Paginate through large result sets\
> - Sort results by any field in ascending or descending order\
> - Get total count and filtered count of agent installations\
> \
> **Required role**: Any role with the **Agent Installations** set to **View** (`agent_installations_view`).\
> \
> **Required License**: Cortex Cloud Runtime Security. In Cortex Cloud Posture Security, you need the Cortex Cloud Runtime Security add-on.

```yaml
paths:
  "/public_api/v1/distributions/get_distributions":
    post:
      summary: Get Distributions
      description: |-
        Retrieves a paginated list of existing agent installations and metadata based on optional filters and sorting criteria.

        This endpoint allows you to:

        - Retrieve existing agent installations or filter by specific criteria
        - Paginate through large result sets
        - Sort results by any field in ascending or descending order
        - Get total count and filtered count of agent installations

        **Required role**: Any role with the **Agent Installations** set to **View** (`agent_installations_view`).

        **Required License**: Cortex Cloud Runtime Security. In Cortex Cloud Posture Security, you need the Cortex Cloud Runtime Security add-on.
      operationId: get_distributions
      tags:
      - Endpoint Management
      requestBody:
        required: true
        description: Request body containing pagination, sorting, and filtering criteria for agent distributions
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  "$ref": "#/components/schemas/GetDataRequest"
      responses:
        '200':
          description: Successful response containing the list of distributions matching the criteria
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicGetDataResponse"
        '400':
          description: Bad Request - Invalid request parameters or malformed JSON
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
                        description: Numeric error code returned by the API.
                      err_msg:
                        type: string
                        description: Human-readable summary of the error.
                      err_extra:
                        type: string
                        description: Detailed description of the error, including the cause and how to resolve it when applicable.
        '500':
          description: Internal Server Error - An unexpected error occurred on the server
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
                        description: Numeric error code returned by the API.
                      err_msg:
                        type: string
                        description: Human-readable summary of the error.
                      err_extra:
                        type: string
                        description: Detailed description of the error, including the cause and how to resolve it when applicable.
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
        required: true
        name: x-xdr-auth-id
        description: "{api_key_id}"
components:
  schemas:
    GetDataRequest:
      type: object
      description: Request body containing pagination, sorting, and filtering parameters.
      additionalProperties: false
      properties:
        search_from:
          type: integer
          minimum: 0
          default: 0
          description: Starting index for pagination (zero-based). Defines the offset from which to begin returning results.
        search_to:
          type: integer
          minimum: 1
          maximum: 100
          default: 100
          description: Ending index for pagination (exclusive). Defines the maximum number of results to return (`search_to` - `search_from`). The maximum allowed value is <=100. Requests exceeding this limit will return a 400 error.
        sort:
          "$ref": "#/components/schemas/SortingRequest"
        filters:
          type: array
          description: Array of filter conditions to apply. Multiple filters are combined with either `AND` or `OR` logic.
          items:
            "$ref": "#/components/schemas/FilterRequest"
    SortingRequest:
      type: object
      description: Sorting criteria for query results.
      additionalProperties: false
      required:
      - field
      - keyword
      properties:
        field:
          type: string
          minLength: 1
          description: |-
            The field name to filter on. Available fields include:
            - `distribution_id`
            - `name`
            - `description`
            - `package_type`
            - `platform`
            - `agent_version`
            - `status`
        keyword:
          type: string
          enum:
          - asc
          - desc
          description: Determines the sort order.
    FilterRequest:
      type: object
      description: Filter condition to apply to the query
      additionalProperties: false
      required:
      - field
      - operator
      - value
      properties:
        field:
          type: string
          minLength: 1
          description: |
            The field name to filter on. Available fields include:
            - `distribution_id`
            - `name`
            - `description`
            - `package_type`
            - `platform`
            - `agent_version`
            - `status`
        operator:
          type: string
          minLength: 1
          description: |
            Comparison operator to use for filtering.
            **Note:** The `package_type`, `platform`, and `status` fields are **enum** types and therefore do not support the `contains` or `not_contains` filter operators.
          enum:
          - eq
          - neq
          - contains
          - not_contains
        value:
          description: "The value to compare against. Type should match the field type.\nCan be a string or number depending on the operator.\n**Examples:**\n* If the `field` is `status`, the `value` can be `completed`, `in_progress`, or `failed`\n* If the `field` is `platform`, the `value` can be a string such as `windows`, `macos`, `ios`, `serverless`, or `linux`\n* If the `field` is `package_type`, the `value` can be `standalone`, `kubernetes`, `upgrade`, or `helm` "
          oneOf:
          - type: string
            nullable: true
          - type: integer
            nullable: true
    PublicGetDataResponse:
      type: object
      description: Response object containing the list of distributions and metadata
      required:
      - reply
      properties:
        reply:
          type: object
          description: Container object for the response data
          properties:
            data:
              type: array
              description: Array of distribution objects matching the filter criteria
              items:
                "$ref": "#/components/schemas/Distribution"
            filter_count:
              type: integer
              description: Number of distributions returned in the current response after applying filters.
            total_count:
              type: integer
              description: Total number of distributions available in the system without filters.
    Distribution:
      type: object
      description: Represents an agent distribution package/installer
      properties:
        distribution_id:
          type: string
          description: Unique identifier for the distribution
        name:
          type: string
          description: Human-readable name of the distribution
        description:
          type: string
          description: Detailed description of the distribution, its features, or release notes
          nullable: true
        package_type:
          type: string
          description: Type of installation package. Returns `null` for package type with no mapping (for example, `caas_embedded`).
          enum:
          - standalone
          - upgrade
          - kubernetes
          - helm
          - ecs_fargate
          - serverless
          - tanzu
          -
          nullable: true
        platform:
          type: string
          description: Target operating system or platform
        agent_version:
          type: string
          description: Version number of the agent in semantic versioning format
        status:
          type: string
          description: Current lifecycle status of the distribution.
          enum:
          - completed
          - in_progress
          - failed
          -
          nullable: true
        tags:
          type: array
          description: Array of tags for categorization and filtering
          items:
            type: string
        eol_time:
          type: integer
          format: int64
          description: Unix timestamp in milliseconds (UTC) indicating the date and time when the resource reaches End-of-Life (EOL).
          nullable: true
        created_by:
          type: string
          description: Name of the user or API Key ID that created the distribution.
          nullable: true
        creation_time:
          type: integer
          description: Unix timestamp (milliseconds) when the distribution was created.
        modification_time:
          type: integer
          description: Unix timestamp (milliseconds) when the distribution was modified.
          nullable: true
        supported_packages:
          type: array
          description: List of package formats supported by this distribution
          items:
            type: string
        agent_type:
          type: string
          description: Specifies the type of agent package associated with the distribution. Defaults to `standard` if `agent_type` is omitted or set to `null` during distribution creation.
          enum:
          - standard
          - targeted
          - cloud_optimized
          -
          nullable: true
```

