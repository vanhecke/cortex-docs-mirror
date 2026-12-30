# Models

Path: Cortex Cloud APIs > Cortex Platform > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/models
Part: 5 of 11
## The AndFilter object

```yaml
components:
  schemas:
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

## The OrFilter object

```yaml
components:
  schemas:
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
```

## The Sort object

```yaml
components:
  schemas:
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

## The SortForGroups object

```yaml
components:
  schemas:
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

## The SortObjectForGroups object

```yaml
components:
  schemas:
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

## The SortObject object

```yaml
components:
  schemas:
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

## The FilterCondition object

```yaml
components:
  schemas:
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
```

## The FilterConditionForGroups object

```yaml
components:
  schemas:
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
```

## The AssetGroup object

```yaml
components:
  schemas:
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

## The GenericErrorResponse object

```yaml
components:
  schemas:
    GenericErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
```

## The NotFoundErrorResponse object

```yaml
components:
  schemas:
    NotFoundErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
```

## The UnauthorizedErrorResponse object

```yaml
components:
  schemas:
    UnauthorizedErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
```

