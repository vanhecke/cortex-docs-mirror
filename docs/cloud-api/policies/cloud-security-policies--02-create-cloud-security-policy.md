# Cloud Security Policies

Path: Cortex Cloud APIs > Policies > Cloud Security Policies
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/policies/cloud-security-policies
Part: 2 of 4
## Create Cloud Security Policy

```yaml
paths:
  "/public_api/v1/policy":
    post:
      tags:
      - Cloud Security Policies
      summary: Create Cloud Security Policy
      description: Create a new cloud security policy.
      operationId: create_public_policy_public_api_v1_policy_post
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/PublicPolicyCreateRequest"
      responses:
        '201':
          description: Policy created successfully
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PolicyResponse"
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PolicyErrorResponse"
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
        '409':
          description: Conflict
          content:
            application/json: {}
        '422':
          description: Unprocessable Content
        '429':
          description: Too Many Requests
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PolicyErrorResponse"
        '502':
          description: Bad Gateway
        '503':
          description: Service Unavailable
components:
  schemas:
    PublicPolicyCreateRequest:
      properties:
        name:
          type: string
          title: Name
          description: Name of the policy
        description:
          type: string
          title: Description
          description: Description of the policy
        labels:
          anyOf:
          - items:
              type: string
            type: array
          - type: 'null'
          title: Labels
          description: Labels associated with the policy
        rule_matching_type:
          "$ref": "#/components/schemas/PublicRuleMatchingType"
          description: Type of rule matching for the policy
        associated_rule_filter:
          anyOf:
          - "$ref": "#/components/schemas/AndPredicate-Input"
          - "$ref": "#/components/schemas/OrPredicate-Input"
          - type: 'null'
          title: Associated Rule Filter
          description: Rule filter for the policy, required if rule_matching_type is RULE_FILTER
        associated_rule_ids:
          anyOf:
          - items:
              type: string
              format: uuid
            type: array
            maxItems: 500
          - type: 'null'
          title: Associated Rule Ids
          description: List of rule IDs, required if rule_matching_type is RULES
        asset_matching_type:
          "$ref": "#/components/schemas/PublicAssetMatchingType"
          description: Type of asset matching for the policy
        associated_asset_group_ids:
          anyOf:
          - items:
              type: integer
            type: array
            maxItems: 10
          - type: 'null'
          title: Associated Asset Group Ids
          description: List of asset group IDs, required if asset_matching_type is ASSET_GROUPS
        associated_cloud_account_ids:
          anyOf:
          - items:
              type: string
            type: array
          - type: 'null'
          title: Associated Cloud Account Ids
          description: List of cloud account IDs associated with the policy
        enabled:
          type: boolean
          title: Enabled
          description: Whether the policy is enabled or not
          default: true
      type: object
      required:
      - name
      - description
      - rule_matching_type
      - asset_matching_type
      title: PublicPolicyCreateRequest
    PublicRuleMatchingType:
      type: string
      enum:
      - ALL_RULES
      - RULES
      - RULE_FILTER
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
    PublicAssetMatchingType:
      type: string
      enum:
      - ALL_ASSETS
      - ASSET_GROUPS
      - CLOUD_ACCOUNTS
      title: AssetMatchingType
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
    PolicyErrorResponse:
      properties:
        err_msg:
          type: string
          title: Err Msg
        metadata:
          anyOf:
          - "$ref": "#/components/schemas/ErrorMetadata"
          - type: 'null'
      type: object
      required:
      - err_msg
      title: ErrorResponse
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

