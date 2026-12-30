# Models

Path: Cortex Cloud APIs > Cortex Platform > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/models
Part: 6 of 11
## The GenericAssetGroupsResponse object

```yaml
components:
  schemas:
    GenericAssetGroupsResponse:
      type: object
      properties:
        reply:
          "$ref": "#/components/schemas/GenericAssetGroupsResponse_reply"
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

## The CreateAssetGroupResponse object

```yaml
components:
  schemas:
    CreateAssetGroupResponse:
      type: object
      properties:
        reply:
          "$ref": "#/components/schemas/CreateAssetGroupResponse_reply"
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

## The GenericApiResponse object

```yaml
components:
  schemas:
    GenericApiResponse:
      type: object
      properties:
        reply:
          "$ref": "#/components/schemas/GenericApiResponse_reply"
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

## The SchemaField object

```yaml
components:
  schemas:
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

## The EnumField object

```yaml
components:
  schemas:
    EnumField:
      type: object
      properties:
        NAME:
          type: string
        PRETTY_NAME:
          type: string
```

## The GetSchemaResponse object

```yaml
components:
  schemas:
    GetSchemaResponse:
      type: object
      properties:
        reply:
          "$ref": "#/components/schemas/GetSchemaResponse_reply"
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

## The EnumValuesResponse object

```yaml
components:
  schemas:
    EnumValuesResponse:
      type: object
      properties:
        reply:
          "$ref": "#/components/schemas/EnumValuesResponse_reply"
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

## The assets_body object

```yaml
components:
  schemas:
    assets_body:
      type: object
      properties:
        request_data:
          type: object
          properties:
            filters:
              anyOf:
              - "$ref": "#/components/schemas/AndFilter"
              - "$ref": "#/components/schemas/OrFilter"
              description: Filter the assets. Use an `AND` or `OR` object. Groups can be nested to any depth.
            on_demand_fields:
              type: array
              items:
                type: string
              description: A list of additional fields to return. Must be a list. If omitted, the normalized asset fields are returned. If you send a list, include `xdm.asset.owners` to get the owners.
            sort:
              "$ref": "#/components/schemas/Sort"
            search_from:
              type: integer
              description: 'An integer representing the starting offset within the query result set from which you want assets returned. Default: `0`.'
            search_to:
              type: integer
              description: An integer representing the end offset within the result set after which you do not want assets returned. <br />Assets in the asset inventory that are indexed higher than this value are not returned in the final results set. <br />`search_to` minus `search_from` cannot exceed 1,000. If omitted, defaults to `search_from` + 1,000.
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
    Sort:
      type: array
      items:
        "$ref": "#/components/schemas/SortObject"
    SortObject:
      required:
      - FIELD
      type: object
      properties:
        FIELD:
          type: string
          description: The field according to which you want the results to be sorted. Must be a sortable field.
        ORDER:
          type: string
          enum:
          - DESC
          - ASC
          description: |-
            Sort order. Valid values include:
            - `ASC` (ascending order)
            - `DESC` (descending order)

            Default: `DESC`.
```

## The assetgroups_body object

```yaml
components:
  schemas:
    assetgroups_body:
      type: object
      properties:
        request_data:
          type: object
          properties:
            filters:
              oneOf:
              - "$ref": "#/components/schemas/AndFilterForGroups"
              - "$ref": "#/components/schemas/OrFilterForGroups"
              description: Filter the Asset Groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
            sort:
              "$ref": "#/components/schemas/SortForGroups"
            search_from:
              type: integer
              description: 'The starting offset within the result set. Default: `0`.'
            search_to:
              type: integer
              description: The end offset within the result set. `search_to` minus `search_from` cannot exceed 1,000. If omitted, defaults to `search_from` + 1,000.
    AndFilterForGroups:
      required:
      - AND
      type: object
      properties:
        AND:
          type: array
          description: A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterConditionForGroups"
            - "$ref": "#/components/schemas/AndFilterForGroups"
            - "$ref": "#/components/schemas/OrFilterForGroups"
    FilterConditionForGroups:
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      type: object
      properties:
        SEARCH_FIELD:
          type: string
          description: The Asset Group field you want to filter. Field names are case-insensitive.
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
          description: The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. `SEARCH_VALUE` is required in every condition, including for `IS_EMPTY` and `NIS_EMPTY`.
    OrFilterForGroups:
      required:
      - OR
      type: object
      properties:
        OR:
          type: array
          description: A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterConditionForGroups"
            - "$ref": "#/components/schemas/AndFilterForGroups"
            - "$ref": "#/components/schemas/OrFilterForGroups"
    SortForGroups:
      type: array
      items:
        "$ref": "#/components/schemas/SortObjectForGroups"
    SortObjectForGroups:
      required:
      - FIELD
      type: object
      properties:
        FIELD:
          type: string
        ORDER:
          type: string
          enum:
          - DESC
          - ASC
          description: 'Sort order. Default: `DESC`.'
```

## The assetgroups_create_body object

```yaml
components:
  schemas:
    assetgroups_create_body:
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

