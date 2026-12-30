# Models

Path: Cortex Cloud APIs > Policies > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/policies/models
Part: 2 of 4
## The AndPredicate-Output object

```yaml
components:
  schemas:
    AndPredicate-Output:
      properties:
        AND:
          items:
            anyOf:
            - "$ref": "#/components/schemas/AndPredicate-Output"
            - "$ref": "#/components/schemas/OrPredicate-Output"
            - "$ref": "#/components/schemas/Filter"
          type: array
          title: And
      type: object
      required:
      - AND
      title: AndPredicate
    OrPredicate-Output:
      properties:
        OR:
          items:
            anyOf:
            - "$ref": "#/components/schemas/AndPredicate-Output"
            - "$ref": "#/components/schemas/OrPredicate-Output"
            - "$ref": "#/components/schemas/Filter"
          type: array
          title: Or
      type: object
      required:
      - OR
      title: OrPredicate
    Filter:
      properties:
        SEARCH_FIELD:
          type: string
          title: Search Field
        SEARCH_TYPE:
          "$ref": "#/components/schemas/SearchType"
        SEARCH_VALUE:
          anyOf:
          - type: string
          - type: boolean
          - type: integer
          - items:
              type: string
            type: array
          - "$ref": "#/components/schemas/Range"
          - "$ref": "#/components/schemas/KeyValue"
          title: Search Value
      type: object
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      title: Filter
    SearchType:
      type: string
      enum:
      - CONTAINS
      - NCONTAINS
      - CONTAINS_IN_LIST
      - NOT_CONTAINS_IN_LIST
      - WILDCARD
      - WILDCARD_NOT
      - EQ
      - NEQ
      - IS_EMPTY
      - NIS_EMPTY
      - RANGE
      - IN
      - NIN
      - RELATIVE_TIMESTAMP
      - JSON_WILDCARD
      - JSON_WILDCARD_NOT
      - ARRAY_CONTAINS
      - ARRAY_NOT_CONTAINS
      title: SearchType
    Range:
      properties:
        from:
          type: integer
          title: From
        to:
          type: integer
          title: To
      type: object
      required:
      - from
      - to
      title: Range
    KeyValue:
      properties:
        key:
          type: string
          title: Key
        value:
          type: string
          title: Value
      type: object
      required:
      - key
      - value
      title: KeyValue
```

## The AssetMatchingType-Output object

```yaml
components:
  schemas:
    AssetMatchingType-Output:
      type: string
      enum:
      - ASSET_GROUPS
      - ALL_ASSETS
      - CLOUD_ACCOUNTS
      title: AssetMatchingType
```

## The ErrorExtra object

```yaml
components:
  schemas:
    ErrorExtra:
      properties:
        field:
          type: string
          title: Field
        message:
          type: string
          title: Message
      type: object
      required:
      - field
      - message
      title: ErrorExtra
```

## The ErrorMetadata object

```yaml
components:
  schemas:
    ErrorMetadata:
      properties:
        err_extra:
          anyOf:
          - items:
              "$ref": "#/components/schemas/ErrorExtra"
            type: array
          - type: 'null'
          title: Err Extra
      type: object
      title: ErrorMetadata
    ErrorExtra:
      properties:
        field:
          type: string
          title: Field
        message:
          type: string
          title: Message
      type: object
      required:
      - field
      - message
      title: ErrorExtra
```

## The Filter object

```yaml
components:
  schemas:
    Filter:
      properties:
        SEARCH_FIELD:
          type: string
          title: Search Field
        SEARCH_TYPE:
          "$ref": "#/components/schemas/SearchType"
        SEARCH_VALUE:
          anyOf:
          - type: string
          - type: boolean
          - type: integer
          - items:
              type: string
            type: array
          - "$ref": "#/components/schemas/Range"
          - "$ref": "#/components/schemas/KeyValue"
          title: Search Value
      type: object
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      title: Filter
    SearchType:
      type: string
      enum:
      - CONTAINS
      - NCONTAINS
      - CONTAINS_IN_LIST
      - NOT_CONTAINS_IN_LIST
      - WILDCARD
      - WILDCARD_NOT
      - EQ
      - NEQ
      - IS_EMPTY
      - NIS_EMPTY
      - RANGE
      - IN
      - NIN
      - RELATIVE_TIMESTAMP
      - JSON_WILDCARD
      - JSON_WILDCARD_NOT
      - ARRAY_CONTAINS
      - ARRAY_NOT_CONTAINS
      title: SearchType
    Range:
      properties:
        from:
          type: integer
          title: From
        to:
          type: integer
          title: To
      type: object
      required:
      - from
      - to
      title: Range
    KeyValue:
      properties:
        key:
          type: string
          title: Key
        value:
          type: string
          title: Value
      type: object
      required:
      - key
      - value
      title: KeyValue
```

## The KeyValue object

```yaml
components:
  schemas:
    KeyValue:
      properties:
        key:
          type: string
          title: Key
        value:
          type: string
          title: Value
      type: object
      required:
      - key
      - value
      title: KeyValue
```

## The Metadata object

```yaml
components:
  schemas:
    Metadata:
      properties:
        total_count:
          type: integer
          minimum: 0
          title: Total Count
        filter_count:
          type: integer
          minimum: 0
          title: Filter Count
      type: object
      required:
      - total_count
      - filter_count
      title: Metadata
```

## The OrPredicate-Input object

```yaml
components:
  schemas:
    OrPredicate-Input:
      properties:
        OR:
          items:
            anyOf:
            - "$ref": "#/components/schemas/AndPredicate-Input"
            - "$ref": "#/components/schemas/OrPredicate-Input"
            - "$ref": "#/components/schemas/Filter"
          type: array
          title: Or
      type: object
      required:
      - OR
      title: OrPredicate
    AndPredicate-Input:
      properties:
        AND:
          items:
            anyOf:
            - "$ref": "#/components/schemas/AndPredicate-Input"
            - "$ref": "#/components/schemas/OrPredicate-Input"
            - "$ref": "#/components/schemas/Filter"
          type: array
          title: And
      type: object
      required:
      - AND
      title: AndPredicate
    Filter:
      properties:
        SEARCH_FIELD:
          type: string
          title: Search Field
        SEARCH_TYPE:
          "$ref": "#/components/schemas/SearchType"
        SEARCH_VALUE:
          anyOf:
          - type: string
          - type: boolean
          - type: integer
          - items:
              type: string
            type: array
          - "$ref": "#/components/schemas/Range"
          - "$ref": "#/components/schemas/KeyValue"
          title: Search Value
      type: object
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      title: Filter
    SearchType:
      type: string
      enum:
      - CONTAINS
      - NCONTAINS
      - CONTAINS_IN_LIST
      - NOT_CONTAINS_IN_LIST
      - WILDCARD
      - WILDCARD_NOT
      - EQ
      - NEQ
      - IS_EMPTY
      - NIS_EMPTY
      - RANGE
      - IN
      - NIN
      - RELATIVE_TIMESTAMP
      - JSON_WILDCARD
      - JSON_WILDCARD_NOT
      - ARRAY_CONTAINS
      - ARRAY_NOT_CONTAINS
      title: SearchType
    Range:
      properties:
        from:
          type: integer
          title: From
        to:
          type: integer
          title: To
      type: object
      required:
      - from
      - to
      title: Range
    KeyValue:
      properties:
        key:
          type: string
          title: Key
        value:
          type: string
          title: Value
      type: object
      required:
      - key
      - value
      title: KeyValue
```

## The OrPredicate-Output object

```yaml
components:
  schemas:
    OrPredicate-Output:
      properties:
        OR:
          items:
            anyOf:
            - "$ref": "#/components/schemas/AndPredicate-Output"
            - "$ref": "#/components/schemas/OrPredicate-Output"
            - "$ref": "#/components/schemas/Filter"
          type: array
          title: Or
      type: object
      required:
      - OR
      title: OrPredicate
    AndPredicate-Output:
      properties:
        AND:
          items:
            anyOf:
            - "$ref": "#/components/schemas/AndPredicate-Output"
            - "$ref": "#/components/schemas/OrPredicate-Output"
            - "$ref": "#/components/schemas/Filter"
          type: array
          title: And
      type: object
      required:
      - AND
      title: AndPredicate
    Filter:
      properties:
        SEARCH_FIELD:
          type: string
          title: Search Field
        SEARCH_TYPE:
          "$ref": "#/components/schemas/SearchType"
        SEARCH_VALUE:
          anyOf:
          - type: string
          - type: boolean
          - type: integer
          - items:
              type: string
            type: array
          - "$ref": "#/components/schemas/Range"
          - "$ref": "#/components/schemas/KeyValue"
          title: Search Value
      type: object
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      title: Filter
    SearchType:
      type: string
      enum:
      - CONTAINS
      - NCONTAINS
      - CONTAINS_IN_LIST
      - NOT_CONTAINS_IN_LIST
      - WILDCARD
      - WILDCARD_NOT
      - EQ
      - NEQ
      - IS_EMPTY
      - NIS_EMPTY
      - RANGE
      - IN
      - NIN
      - RELATIVE_TIMESTAMP
      - JSON_WILDCARD
      - JSON_WILDCARD_NOT
      - ARRAY_CONTAINS
      - ARRAY_NOT_CONTAINS
      title: SearchType
    Range:
      properties:
        from:
          type: integer
          title: From
        to:
          type: integer
          title: To
      type: object
      required:
      - from
      - to
      title: Range
    KeyValue:
      properties:
        key:
          type: string
          title: Key
        value:
          type: string
          title: Value
      type: object
      required:
      - key
      - value
      title: KeyValue
```

## The Order object

```yaml
components:
  schemas:
    Order:
      type: string
      enum:
      - ASC
      - DESC
      title: Order
```

## The PolicyListRequest object

```yaml
components:
  schemas:
    PolicyListRequest:
      properties:
        filter:
          anyOf:
          - "$ref": "#/components/schemas/AndPredicate-Input"
          - "$ref": "#/components/schemas/OrPredicate-Input"
          - type: 'null'
          title: Filter
          description: Filter for policies
        search_from:
          type: integer
          title: Search From
          description: Start index for pagination
          default: 0
        search_to:
          type: integer
          title: Search To
          description: End index for pagination
          default: 50
        sort:
          items:
            "$ref": "#/components/schemas/Sort"
          type: array
          title: Sort
      type: object
      title: PolicyListRequest
    AndPredicate-Input:
      properties:
        AND:
          items:
            anyOf:
            - "$ref": "#/components/schemas/AndPredicate-Input"
            - "$ref": "#/components/schemas/OrPredicate-Input"
            - "$ref": "#/components/schemas/Filter"
          type: array
          title: And
      type: object
      required:
      - AND
      title: AndPredicate
    OrPredicate-Input:
      properties:
        OR:
          items:
            anyOf:
            - "$ref": "#/components/schemas/AndPredicate-Input"
            - "$ref": "#/components/schemas/OrPredicate-Input"
            - "$ref": "#/components/schemas/Filter"
          type: array
          title: Or
      type: object
      required:
      - OR
      title: OrPredicate
    Filter:
      properties:
        SEARCH_FIELD:
          type: string
          title: Search Field
        SEARCH_TYPE:
          "$ref": "#/components/schemas/SearchType"
        SEARCH_VALUE:
          anyOf:
          - type: string
          - type: boolean
          - type: integer
          - items:
              type: string
            type: array
          - "$ref": "#/components/schemas/Range"
          - "$ref": "#/components/schemas/KeyValue"
          title: Search Value
      type: object
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      title: Filter
    SearchType:
      type: string
      enum:
      - CONTAINS
      - NCONTAINS
      - CONTAINS_IN_LIST
      - NOT_CONTAINS_IN_LIST
      - WILDCARD
      - WILDCARD_NOT
      - EQ
      - NEQ
      - IS_EMPTY
      - NIS_EMPTY
      - RANGE
      - IN
      - NIN
      - RELATIVE_TIMESTAMP
      - JSON_WILDCARD
      - JSON_WILDCARD_NOT
      - ARRAY_CONTAINS
      - ARRAY_NOT_CONTAINS
      title: SearchType
    Range:
      properties:
        from:
          type: integer
          title: From
        to:
          type: integer
          title: To
      type: object
      required:
      - from
      - to
      title: Range
    KeyValue:
      properties:
        key:
          type: string
          title: Key
        value:
          type: string
          title: Value
      type: object
      required:
      - key
      - value
      title: KeyValue
    Sort:
      properties:
        FIELD:
          type: string
          title: Field
        ORDER:
          "$ref": "#/components/schemas/Order"
      type: object
      required:
      - FIELD
      - ORDER
      title: Sort
    Order:
      type: string
      enum:
      - ASC
      - DESC
      title: Order
```

## The PolicyMode object

```yaml
components:
  schemas:
    PolicyMode:
      type: string
      enum:
      - DEFAULT
      - CUSTOM
      title: PolicyMode
```

## The PolicyModifyRequest object

```yaml
components:
  schemas:
    PolicyModifyRequest:
      properties:
        name:
          anyOf:
          - type: string
          - type: 'null'
          title: Name
        description:
          anyOf:
          - type: string
          - type: 'null'
          title: Description
        labels:
          anyOf:
          - items:
              type: string
            type: array
            uniqueItems: true
          - type: 'null'
          title: Labels
        rule_matching_type:
          anyOf:
          - "$ref": "#/components/schemas/InternalRuleMatchingType"
          - type: 'null'
          description: method of selecting the applicable rules for this policy
        associated_rule_filter:
          anyOf:
          - "$ref": "#/components/schemas/AndPredicate-Input"
          - "$ref": "#/components/schemas/OrPredicate-Input"
          - type: 'null'
          title: Associated Rule Filter
          description: required if Rule Matching Type is `RULE_FILTER`
        associated_rule_ids:
          anyOf:
          - items:
              type: string
              format: uuid
            type: array
            maxItems: 500
            uniqueItems: true
          - type: 'null'
          title: Associated Rule Ids
          description: required if Rule Matching Type is `RULES`
        asset_matching_type:
          anyOf:
          - "$ref": "#/components/schemas/InternalAssetMatchingType"
          - type: 'null'
          description: method of selecting the assets in scope for this policy
        associated_asset_group_ids:
          anyOf:
          - items:
              type: integer
            type: array
            maxItems: 10
            uniqueItems: true
          - type: 'null'
          title: Associated Asset Group Ids
          description: required if Asset Matching Type is `ASSET_GROUPS`
        associated_cloud_account_ids:
          anyOf:
          - items:
              type: string
            type: array
            uniqueItems: true
          - type: 'null'
          title: Associated Cloud Account Ids
          description: required if Asset Matching Type is `CLOUD_ACCOUNTS`
        enabled:
          anyOf:
          - type: boolean
          - type: 'null'
          title: Enabled
      additionalProperties: false
      type: object
      title: PolicyModifyRequest
    InternalRuleMatchingType:
      type: string
      enum:
      - RULE_FILTER
      - RULES
      - ALL_RULES
      title: RuleMatchingType
    AndPredicate-Input:
      properties:
        AND:
          items:
            anyOf:
            - "$ref": "#/components/schemas/AndPredicate-Input"
            - "$ref": "#/components/schemas/OrPredicate-Input"
            - "$ref": "#/components/schemas/Filter"
          type: array
          title: And
      type: object
      required:
      - AND
      title: AndPredicate
    OrPredicate-Input:
      properties:
        OR:
          items:
            anyOf:
            - "$ref": "#/components/schemas/AndPredicate-Input"
            - "$ref": "#/components/schemas/OrPredicate-Input"
            - "$ref": "#/components/schemas/Filter"
          type: array
          title: Or
      type: object
      required:
      - OR
      title: OrPredicate
    Filter:
      properties:
        SEARCH_FIELD:
          type: string
          title: Search Field
        SEARCH_TYPE:
          "$ref": "#/components/schemas/SearchType"
        SEARCH_VALUE:
          anyOf:
          - type: string
          - type: boolean
          - type: integer
          - items:
              type: string
            type: array
          - "$ref": "#/components/schemas/Range"
          - "$ref": "#/components/schemas/KeyValue"
          title: Search Value
      type: object
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      title: Filter
    SearchType:
      type: string
      enum:
      - CONTAINS
      - NCONTAINS
      - CONTAINS_IN_LIST
      - NOT_CONTAINS_IN_LIST
      - WILDCARD
      - WILDCARD_NOT
      - EQ
      - NEQ
      - IS_EMPTY
      - NIS_EMPTY
      - RANGE
      - IN
      - NIN
      - RELATIVE_TIMESTAMP
      - JSON_WILDCARD
      - JSON_WILDCARD_NOT
      - ARRAY_CONTAINS
      - ARRAY_NOT_CONTAINS
      title: SearchType
    Range:
      properties:
        from:
          type: integer
          title: From
        to:
          type: integer
          title: To
      type: object
      required:
      - from
      - to
      title: Range
    KeyValue:
      properties:
        key:
          type: string
          title: Key
        value:
          type: string
          title: Value
      type: object
      required:
      - key
      - value
      title: KeyValue
    InternalAssetMatchingType:
      type: string
      enum:
      - ASSET_GROUPS
      - ALL_ASSETS
      - CLOUD_ACCOUNTS
      title: AssetMatchingType
```

