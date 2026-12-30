# Endpoint Management

Path: Cortex XSIAM APIs > Cortex Platform > Endpoint Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/endpoint-management
Part: 12 of 19
## Fetch Legacy Exception Rules

> Retrieves a paginated list of Legacy Exception rules for agents based on optional filters and sorting criteria.\
> \
> This endpoint allows you to:\
> - Retrieve all rules or filter by specific criteria\
> - Sort results by any field in ascending or descending order\
> - Paginate through large result sets\
> - Get total count and filtered count of rules

```yaml
paths:
  "/public_api/v1/legacy_exceptions/fetch":
    post:
      summary: Fetch Legacy Exception Rules
      operationId: get_legacy_exceptions
      tags:
      - Endpoint Management
      description: |
        Retrieves a paginated list of Legacy Exception rules for agents based on optional filters and sorting criteria.

        This endpoint allows you to:
        - Retrieve all rules or filter by specific criteria
        - Sort results by any field in ascending or descending order
        - Paginate through large result sets
        - Get total count and filtered count of rules
      parameters:
      - name: Authorization
        in: header
        required: true
        description: "{api_key}"
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        required: true
        description: "{api_key_id}"
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetLegacyExceptionDataRequest"
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetPublicLegacyExceptionResponse"
        '400':
          description: Bad Request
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
                        description: HTTP error code.
                      err_msg:
                        type: string
                        description: High-level error message
                      err_extra:
                        type: string
                        description: Detailed error information describing the specific validation failures.
components:
  schemas:
    GetLegacyExceptionDataRequest:
      type: object
      description: Request body containing pagination, sorting, and filtering parameters for fetching legacy exception rules.
      required:
      - request_data
      properties:
        request_data:
          type: object
          description: Request body containing pagination, sorting, and filtering parameters.
          properties:
            search_from:
              type: integer
              description: Starting index for pagination (zero-based). Defines the offset from which to begin returning results.
              default: 0
              minimum: 0
            search_to:
              type: integer
              description: Ending index for pagination (exclusive). Defines the maximum number of results to return (search_to - search_from).
              minimum: 1
              default: 100
            sort:
              type: object
              description: Defines sorting criteria for query results.
              required:
              - field
              - keyword
              properties:
                field:
                  type: string
                  description: Field name to sort by. For example, `id`, `rule_name`, `platform`, `modification_time`, `status`, and `user_email`.
                keyword:
                  type: string
                  description: Determines the sort order.
                  enum:
                  - asc
                  - desc
            filters:
              type: array
              description: List of filter conditions. Multiple filters are combined with AND logic.
              items:
                type: object
                required:
                - field
                - operator
                - value
                properties:
                  field:
                    type: string
                    description: The field name to filter on. For example, `id`, `rule_name`, `platform`, `status`, `created_by`, `user_email`, `module` and `profile_ids`.
                  operator:
                    type: string
                    description: The comparison operator. Most fields support `eq` operator. The `module` and `profile_ids` fields support `in` operator.
                  value:
                    description: |-
                      The value to compare against. Type should match the field type.
                      Can be a string or number depending on the operator.
                      **Examples:**
                      * If the `field` is `status`, the `value` can be `ENABLED` or `DISABLED`
                      * If the `field` is `platform`, the `value` can be a string such as `Windows`, `macOS`, or `Linux`
                    oneOf:
                    - type: string
                    - type: integer
    GetPublicLegacyExceptionResponse:
      type: object
      title: Get Legacy Exception Response
      description: A legacy exception record as returned by the fetch API.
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
                    type: string
                    description: Unique identifier of the legacy exception rule.
                  rule_name:
                    type: string
                    description: Name of the legacy exception rule.
                  platform:
                    type: string
                    description: Target platform for the exception rule.
                  conditions:
                    type: string
                    description: Human-readable string representation of the exception conditions. This is a display string only.
                  module:
                    type: integer
                    description: Numeric ID of the protection module this exception applies to.
                  module_name:
                    type: string
                    description: Name of the protection module.
                  description:
                    type: string
                    description: Optional description of the exception rule.
                  generating_alert_id:
                    description: ID of the alert that generated this exception, if applicable.
                    nullable: true
                  created_by:
                    type: string
                    description: 'Name of the user or API Key that created the legacy exception rule. **Note**: API-created exception rules show as "Public API - <key_id>".'
                  modification_time:
                    type: integer
                    description: Unix timestamp in milliseconds of the last modification.
                  user_email:
                    type: string
                    description: 'Email of the user who created the exception. **Note**: API-created exceptions show `n/a`.'
                  status:
                    type: string
                    description: Indicates the current status of the rule.
                  profile_ids:
                    type: array
                    description: List of prevention profile IDs this exception is scoped to. Empty array `[]` indicates a GLOBAL scope exception.
                    items:
                      type: integer
                  associated_targets:
                    type: array
                    description: Describes the endpoint targeting scope of the exception.
                    items:
                      type: string
                  is_in_user_scope:
                    type: boolean
                    description: Whether the exception is within the current user's RBAC scope.
            FILTER_COUNT:
              type: integer
              description: The number of rules returned in the current response after applying filters.
            TOTAL_COUNT:
              type: integer
              description: The total number of rules available that match the filter criteria, regardless of pagination.
```

## Add Legacy Exception Rule

> Create a new legacy exception rule.\
> \
> **Prerequisites:**\
> - Use Get Legacy Exceptions Modules API to discover available `module` IDs, supported `platforms`, and the required `conditions` structure.\
> - Use Get Profiles to discover existing profile IDs to pass as `profile_ids`.\
> - New profiles can be created via Add Prevention Profile.

```yaml
paths:
  "/public_api/v1/legacy_exceptions/add":
    post:
      summary: Add Legacy Exception Rule
      operationId: add_legacy_exception
      tags:
      - Endpoint Management
      description: |-
        Create a new legacy exception rule.

        **Prerequisites:**
        - Use [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) API to discover available `module` IDs, supported `platforms`, and the required `conditions` structure.
        - Use [Get Profiles](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-endpoints-get_profiles) to discover existing profile IDs to pass as `profile_ids`.
        - New profiles can be created via [Add Prevention Profile](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-profiles-prevention-add).
      parameters:
      - name: Authorization
        in: header
        required: true
        description: "{api_key}"
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        required: true
        description: "{api_key_id}"
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  "$ref": "#/components/schemas/AddLegacyExceptionDataRequest"
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: string
                    description: The ID of the newly created legacy exception rule.
components:
  schemas:
    AddLegacyExceptionDataRequest:
      type: object
      description: Request body for creating a legacy exception rule.
      required:
      - name
      - platform
      - module
      - profile_ids
      - status
      - scope
      - conditions
      properties:
        name:
          type: string
          description: Name for the legacy exception rule.
          minLength: 1
          maxLength: 128
        platform:
          type: string
          description: Target platform for the exception. Must be one of the platforms supported by the chosen module (see [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint response).
        module:
          type: integer
          description: Numeric ID of the protection module to create the exception for. Get valid module IDs from [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint.
          minimum: 1
        profile_ids:
          type: array
          description: |-
            List of prevention profile IDs this exception rule applies to. Use [Get Profiles](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-endpoints-get_profiles) endpoint to find existing profile IDs.
            - For `scope: PROFILE`: provide one or more profile IDs (e.g. `[29]`)
            - For `scope: GLOBAL`: must be an empty array `[]`
          items:
            type: integer
        status:
          type: string
          description: |-
            Status of the rule.
            Allowed values: `ENABLED` or `DISABLED`.
        scope:
          type: string
          description: |-
            Scope of the exception:
            - `PROFILE` — exception applies to specific prevention profiles listed in `profile_ids`
            - `GLOBAL` — exception applies globally; `profile_ids` must be `[]` and the module must be an **Exception**-type module
        description:
          type: string
          description: Optional description of the exception rule.
          nullable: true
        conditions:
          type: object
          description: The conditions structure depends on the chosen `module`. Use [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint to get the `conditions_definition` for each module.
```

## Edit Legacy Exception Rule

> Update an existing legacy exception rule.\
> \
> **Prerequisites:**\
> \
> To get the required fields:\
> - Use Get Legacy Exceptions to retrieve existing exception details.\
> - The `id` field in the fetch API response corresponds to `exception_id` in this request.\
> - The `rule_name` field in the fetch API response corresponds to `name` in this request.\
> - The `scope` field is not returned by the fetch API. Use `"PROFILE"` if `profile_ids` is non-empty in the fetch response; use `"GLOBAL"` if `profile_ids` is `[]`.

```yaml
paths:
  "/public_api/v1/legacy_exceptions/edit":
    post:
      summary: Edit Legacy Exception Rule
      operationId: edit_legacy_exception
      tags:
      - Endpoint Management
      description: |
        Update an existing legacy exception rule.

        **Prerequisites:**

        To get the required fields:
        - Use [Get Legacy Exceptions](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-fetch) to retrieve existing exception details.
        - The `id` field in the fetch API response corresponds to `exception_id` in this request.
        - The `rule_name` field in the fetch API response corresponds to `name` in this request.
        - The `scope` field is not returned by the fetch API. Use `"PROFILE"` if `profile_ids` is non-empty in the fetch response; use `"GLOBAL"` if `profile_ids` is `[]`.
      parameters:
      - name: Authorization
        in: header
        required: true
        description: "{api_key}"
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        required: true
        description: "{api_key_id}"
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  "$ref": "#/components/schemas/EditLegacyExceptionDataRequest"
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: string
                    description: The ID of the edited legacy exception rule.
components:
  schemas:
    EditLegacyExceptionDataRequest:
      type: object
      description: Request body for editing or updating an existing legacy exception rule.
      required:
      - exception_id
      - update_data
      properties:
        exception_id:
          type: string
          description: The ID of the legacy exception to edit. Corresponds to the `id` field returned by the fetch API.
        update_data:
          type: object
          required:
          - name
          - platform
          - module
          - profile_ids
          - status
          - scope
          - conditions
          properties:
            name:
              type: string
              description: Name for the legacy exception rule.
            platform:
              type: string
              description: Target platform for the exception. Must be one of the platforms supported by the chosen module (see [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint response).
            module:
              type: integer
              description: Numeric ID of the protection module to create the exception for. Get valid module IDs from [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint.
            profile_ids:
              type: array
              description: |-
                List of prevention profile IDs this exception rule applies to. Use [Get Profiles](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-endpoints-get_profiles) endpoint to find existing profile IDs.
                - For `scope: PROFILE`: provide one or more profile IDs (e.g. `[29]`)
                - For `scope: GLOBAL`: must be an empty array `[]`
              items:
                type: integer
            status:
              type: string
              description: |-
                Status of the rule.
                Allowed values: `ENABLED` or `DISABLED`.
            scope:
              type: string
              description: |-
                Scope of the exception:
                - `PROFILE` — exception applies to specific prevention profiles listed in `profile_ids`
                - `GLOBAL` — exception applies globally; `profile_ids` must be `[]` and the module must be an **Exception**-type module
            description:
              type: string
              description: Optional description of the exception rule.
            conditions:
              type: object
              description: The conditions structure depends on the chosen `module`. Use [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint to get the `conditions_definition` for each module.
```

