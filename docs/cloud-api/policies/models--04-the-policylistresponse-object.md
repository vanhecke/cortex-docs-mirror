# Models

Path: Cortex Cloud APIs > Policies > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/policies/models
Part: 4 of 4
## The PolicyListResponse object

```yaml
components:
  schemas:
    PolicyListResponse:
      properties:
        data:
          items:
            "$ref": "#/components/schemas/PolicyResponse"
          type: array
          title: Data
          default: []
        metadata:
          anyOf:
          - "$ref": "#/components/schemas/Metadata"
          - type: 'null'
      type: object
      title: ViewDataResponse
    PolicyResponse:
      properties:
        id:
          type: string
          format: uuid
          title: Id
        name:
          type: string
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
          "$ref": "#/components/schemas/RuleMatchingType-Output"
          description: method of selecting the applicable rules for this policy
        associated_rule_filter:
          anyOf:
          - "$ref": "#/components/schemas/AndPredicate-Output"
          - "$ref": "#/components/schemas/OrPredicate-Output"
          - type: 'null'
          title: Associated Rule Filter
          description: present if Rule Matching Type is `RULE_FILTER`
        associated_rule_ids:
          anyOf:
          - items:
              type: string
              format: uuid
            type: array
            uniqueItems: true
          - type: 'null'
          title: Associated Rule Ids
          description: present if Rule Matching Type is `RULES`
        asset_matching_type:
          "$ref": "#/components/schemas/AssetMatchingType-Output"
          description: method of selecting the assets in scope for this policy
        associated_asset_group_ids:
          anyOf:
          - items:
              type: integer
            type: array
            uniqueItems: true
          - type: 'null'
          title: Associated Asset Group Ids
          description: present if Asset Matching Type is `ASSET_GROUPS`
        associated_cloud_account_ids:
          anyOf:
          - items:
              type: string
            type: array
            uniqueItems: true
          - type: 'null'
          title: Associated Cloud Account Ids
          description: present if Asset Matching Type is `CLOUD_ACCOUNTS`
        enabled:
          type: boolean
          title: Enabled
        mode:
          "$ref": "#/components/schemas/PolicyMode"
          description: whether the policy is built-in (`DEFAULT`) or user-created (`CUSTOM`)
        creation_time:
          type: integer
          title: Creation Time
          description: in Unix epoch milliseconds
        created_by:
          type: string
          title: Created By
        modification_time:
          type: integer
          title: Modification Time
          description: in Unix epoch milliseconds
        modified_by:
          type: string
          title: Modified By
      type: object
      required:
      - id
      - name
      - rule_matching_type
      - asset_matching_type
      - enabled
      - mode
      - creation_time
      - created_by
      - modification_time
      - modified_by
      title: PolicyResponse
    RuleMatchingType-Output:
      type: string
      enum:
      - RULE_FILTER
      - RULES
      - ALL_RULES
      title: RuleMatchingType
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
    AssetMatchingType-Output:
      type: string
      enum:
      - ASSET_GROUPS
      - ALL_ASSETS
      - CLOUD_ACCOUNTS
      title: AssetMatchingType
    PolicyMode:
      type: string
      enum:
      - DEFAULT
      - CUSTOM
      title: PolicyMode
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

## The PublicAssetMatchingType object

```yaml
components:
  schemas:
    PublicAssetMatchingType:
      type: string
      enum:
      - ALL_ASSETS
      - ASSET_GROUPS
      - CLOUD_ACCOUNTS
      title: AssetMatchingType
```

## The PublicRuleMatchingType object

```yaml
components:
  schemas:
    PublicRuleMatchingType:
      type: string
      enum:
      - ALL_RULES
      - RULES
      - RULE_FILTER
      title: RuleMatchingType
```

## The InternalAssetMatchingType object

```yaml
components:
  schemas:
    InternalAssetMatchingType:
      type: string
      enum:
      - ASSET_GROUPS
      - ALL_ASSETS
      - CLOUD_ACCOUNTS
      title: AssetMatchingType
```

## The InternalRuleMatchingType object

```yaml
components:
  schemas:
    InternalRuleMatchingType:
      type: string
      enum:
      - RULE_FILTER
      - RULES
      - ALL_RULES
      title: RuleMatchingType
```
