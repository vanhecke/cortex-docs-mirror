# Models

Path: Cortex XSIAM APIs > Cortex Platform > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/models
Part: 8 of 10
## The update_group_id_body object

```yaml
components:
  schemas:
    update_group_id_body:
      type: object
      required:
      - request_data
      properties:
        request_data:
          type: object
          required:
          - asset_group
          properties:
            asset_group:
              "$ref": "#/components/schemas/AssetGroup"
    AssetGroup:
      type: object
      required:
      - group_name
      - group_type
      - membership_predicate
      properties:
        group_name:
          type: string
          description: Asset Group name. Must be unique.
        group_type:
          type: string
          enum:
          - Dynamic
          - Static
          description: |-
            The type of Asset Group. Valid values include:
            - `Dynamic`: Assets grouped using filters. Any asset that meets the defined criteria is included.
            - `Static`: Manually add individual assets to be included in a group. Specify the assets in `membership_predicate`, for example by filtering on `xdm.asset.id`.
        group_description:
          type: string
          description: 'Add an optional description to clarify the purpose of the Asset Group. Default: empty string.'
        membership_predicate:
          anyOf:
          - "$ref": "#/components/schemas/AndFilter"
          - "$ref": "#/components/schemas/OrFilter"
          description: Define the filter conditions for selecting which assets are included in the Asset Group. Required for both dynamic and static groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
    AndFilter:
      required:
      - AND
      type: object
      properties:
        AND:
          type: array
          description: A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterCondition"
            - "$ref": "#/components/schemas/AndFilter"
            - "$ref": "#/components/schemas/OrFilter"
    FilterCondition:
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      type: object
      properties:
        SEARCH_FIELD:
          type: string
          description: The field you want to filter. Field names are case-insensitive. Only fields marked as filterable by `GET /public_api/v1/assets/schema` are supported. Any other field returns an error.
        SEARCH_TYPE:
          type: string
          enum:
          - EQ
          - NEQ
          - GT
          - LT
          - GTE
          - LTE
          - IN
          - NIN
          - RLIKE
          - NRLIKE
          - WILDCARD
          - WILDCARD_NOT
          - CONTAINS
          - NCONTAINS
          - IP_MATCH
          - NIP_MATCH
          - ARRAY_CONTAINS
          - ARRAY_NOT_CONTAINS
          - IS_EMPTY
          - NIS_EMPTY
          - REGEX
          - REGEX_NOT
          - IPLIST_MATCH
          - NLISTIP_MATCH
          - INCIDR
          - NINCIDR
          - INCIDR6
          - NINCIDR6
          - RANGE
          - RELATIVE_TIMESTAMP
          - JSON_IS_NOT_EMPTY
          - IS
          - IS_NOT
          - LIKE_ANY
          - NOT_LIKE_ANY
          - JSON_SEARCH
          - CONTAINS_IN_LIST
          - NOT_CONTAINS_IN_LIST
          - ARRAY_LEN_EQ
          - ARRAY_LEN_NEQ
          - ARRAY_CONTAINS_NUMBERS
          - JSON_EQ
          - JSON_NEQ
          - JSON_WILDCARD
          - JSON_WILDCARD_NOT
          - JSON_GT
          - JSON_LT
          - JSON_GTE
          - JSON_LTE
          - JSON_CONTAINS
          - JSON_CONTAINS_NOT
          - JSON_ARRAY_CONTAINS
          - JSON_ARRAY_CONTAINS_NOT
          - JSON_ARRAY_NOT_CONTAINED_IN
          - JSON_IS_EMPTY
          description: The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
        SEARCH_VALUE:
          oneOf:
          - type: string
          - type: boolean
          - type: integer
          - type: object
          description: |-
            The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`.

            `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`.

            For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
    OrFilter:
      required:
      - OR
      type: object
      properties:
        OR:
          type: array
          description: A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterCondition"
            - "$ref": "#/components/schemas/AndFilter"
            - "$ref": "#/components/schemas/OrFilter"
```

## The GenericAssetGroupsResponse_reply_data object

```yaml
components:
  schemas:
    GenericAssetGroupsResponse_reply_data:
      type: object
      properties:
        success:
          type: boolean
```

## The GenericAssetGroupsResponse_reply object

```yaml
components:
  schemas:
    GenericAssetGroupsResponse_reply:
      type: object
      properties:
        data:
          "$ref": "#/components/schemas/GenericAssetGroupsResponse_reply_data"
    GenericAssetGroupsResponse_reply_data:
      type: object
      properties:
        success:
          type: boolean
```

## The CreateAssetGroupResponse_reply_data object

```yaml
components:
  schemas:
    CreateAssetGroupResponse_reply_data:
      type: object
      properties:
        success:
          type: boolean
          description: Whether the Asset Group creation was successful
        asset_group_id:
          type: integer
          description: ID of the new Asset Group
```

## The CreateAssetGroupResponse_reply object

```yaml
components:
  schemas:
    CreateAssetGroupResponse_reply:
      type: object
      properties:
        data:
          "$ref": "#/components/schemas/CreateAssetGroupResponse_reply_data"
    CreateAssetGroupResponse_reply_data:
      type: object
      properties:
        success:
          type: boolean
          description: Whether the Asset Group creation was successful
        asset_group_id:
          type: integer
          description: ID of the new Asset Group
```

## The GenericApiResponse_reply_metadata object

```yaml
components:
  schemas:
    GenericApiResponse_reply_metadata:
      type: object
      properties:
        filter_count:
          type: integer
        total_count:
          type: integer
```

## The GenericApiResponse_reply object

```yaml
components:
  schemas:
    GenericApiResponse_reply:
      type: object
      properties:
        data:
          type: array
          items:
            type: object
        metadata:
          "$ref": "#/components/schemas/GenericApiResponse_reply_metadata"
    GenericApiResponse_reply_metadata:
      type: object
      properties:
        filter_count:
          type: integer
        total_count:
          type: integer
```

## The GetSchemaResponse_reply object

```yaml
components:
  schemas:
    GetSchemaResponse_reply:
      type: object
      properties:
        data:
          type: array
          items:
            "$ref": "#/components/schemas/SchemaField"
    SchemaField:
      type: object
      properties:
        field_name:
          type: string
          description: Data model field name
        field_pretty_name:
          type: string
          description: Data model pretty field name
        data_type:
          type: string
          enum:
          - TEXT
          - ENUM
          - INT
          - JSON
          - BOOLEAN
          - TIMESTAMP
          - FLOAT
          description: Data type
```

## The EnumValuesResponse_reply object

```yaml
components:
  schemas:
    EnumValuesResponse_reply:
      type: object
      properties:
        data:
          type: array
          items:
            "$ref": "#/components/schemas/EnumField"
    EnumField:
      type: object
      properties:
        NAME:
          type: string
        PRETTY_NAME:
          type: string
```

## The GetLegacyExceptionDataRequest object

```yaml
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
```

## The AddLegacyExceptionDataRequest object

```yaml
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

## The EditLegacyExceptionDataRequest object

```yaml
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

