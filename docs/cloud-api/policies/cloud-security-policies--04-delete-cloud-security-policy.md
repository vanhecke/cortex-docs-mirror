# Cloud Security Policies

Path: Cortex Cloud APIs > Policies > Cloud Security Policies
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/policies/cloud-security-policies
Part: 4 of 4
## Delete Cloud Security Policy

```yaml
paths:
  "/public_api/v1/policy/{policy_id}":
    delete:
      tags:
      - Cloud Security Policies
      summary: Delete Cloud Security Policy
      description: Delete an existing cloud security policy by ID.
      operationId: delete_public_policy_public_api_v1_policy__policy_id__delete
      parameters:
      - name: policy_id
        in: path
        required: true
        schema:
          type: string
          format: uuid
          title: Policy Id
      responses:
        '204':
          description: Successful Response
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
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PolicyErrorResponse"
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PolicyErrorResponse"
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

## Update Cloud Security Policy

```yaml
paths:
  "/public_api/v1/policy/{policy_id}":
    patch:
      tags:
      - Cloud Security Policies
      summary: Update Cloud Security Policy
      description: Modify an existing cloud security policy by ID.
      operationId: update_public_policy_public_api_v1_policy__policy_id__patch
      parameters:
      - name: policy_id
        in: path
        required: true
        schema:
          type: string
          format: uuid
          title: Policy Id
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/PolicyModifyRequest"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PolicyResponse"
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PolicyErrorResponse"
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PolicyErrorResponse"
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
