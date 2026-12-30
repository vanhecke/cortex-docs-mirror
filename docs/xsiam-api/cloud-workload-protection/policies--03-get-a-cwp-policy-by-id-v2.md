# Policies

Path: Cortex XSIAM APIs > Cloud Workload Protection > Policies
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-workload-protection/policies
Part: 3 of 5
## Get a CWP Policy by ID (v2)

> Fetches the detailed configuration of a single CWP policy identified by its unique ID. This includes associated rules, evaluation stages, and asset scope. Use disableVerbose to exclude platform-specific asset group metadata.\
> \
> **Required license:** Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v2/cwp/policies/{id}":
    get:
      tags:
      - Policies
      operationId: getv2CwpPoliciesbyId
      summary: Get a CWP Policy by ID (v2)
      description: |-
        Fetches the detailed configuration of a single CWP policy identified by its unique ID. This includes associated rules, evaluation stages, and asset scope. Use disableVerbose to exclude platform-specific asset group metadata.

        **Required license:** Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.
      parameters:
      - name: id
        in: path
        required: true
        schema:
          type: string
      - in: query
        name: disableVerbose
        schema:
          type: boolean
          default: false
          nullable: true
        description: Flag to bypass calling platform for asset groups data when fetching policies. Note that this means asset groups will not be updated upon fetching policies.
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      responses:
        '200':
          description: Success
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/PolicyGetResponseDataV2"
        '404':
          description: Policy ID not found
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/PublicAPIErrorResponse"
        '500':
          description: Service had unexpected internal error
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/PublicAPIErrorResponse"
components:
  schemas:
    PolicyGetResponseDataV2:
      type: object
      description: The schema of a returned policy
      required:
      - id
      - revision
      - createdAt
      - modifiedAt
      - type
      - createdBy
      - disabled
      - name
      - description
      - evaluationModes
      - evaluationStage
      - policyRules
      - condition
      - exception
      - assetScope
      - assetGroupsIDs
      - assetGroups
      - action
      - severity
      - remediationGuidance
      - usingSystemAssetGroups
      - gracePeriod
      properties:
        id:
          type: string
        revision:
          type: integer
        createdAt:
          type: string
          format: date-time
        modifiedAt:
          type: string
          format: date-time
        type:
          "$ref": "#/components/schemas/PolicyType"
        createdBy:
          type: string
        disabled:
          type: boolean
        name:
          type: string
        description:
          type: string
        evaluationModes:
          type: array
          items:
            "$ref": "#/components/schemas/EvaluationMode"
        evaluationStage:
          "$ref": "#/components/schemas/EvaluationStage"
        policyRules:
          type: array
          description: Array of policy_rule objects related to the policy
          items:
            "$ref": "#/components/schemas/PolicyRuleGetResponseData"
        condition:
          type: string
          format: byte
        exception:
          type: string
          format: byte
        assetScope:
          type: string
          format: byte
        assetGroupsIDs:
          type: array
          items:
            type: integer
        assetGroups:
          type: array
          items:
            type: string
        action:
          "$ref": "#/components/schemas/PolicyAction"
        severity:
          "$ref": "#/components/schemas/PolicySeverity"
        remediationGuidance:
          type: string
        missingInformationAction:
          "$ref": "#/components/schemas/PolicyAction"
        usingSystemAssetGroups:
          type: boolean
        unifiedPolicyId:
          type: string
        gracePeriod:
          type: string
          description: Grace period duration string in days
    PolicyType:
      type: string
      nullable: true
      enum:
      - COMPLIANCE
      - MALWARE
      - SECRET
      - TRUSTED_IMAGES
      description: One of the supported policy types
    EvaluationMode:
      type: string
      nullable: true
      enum:
      - PERIODIC
      - CONTINUOUS
      -
      description: One of the supported evaluation modes
    EvaluationStage:
      type: string
      nullable: true
      enum:
      - CI
      - RUNTIME
      - DEPLOY
      -
      description: One of the supported evaluation stages
    PolicyRuleGetResponseData:
      type: object
      description: The schema of policy_rule object
      required:
      - id
      - rule_id
      - policy_id
      - severity
      - action
      - policy_revision
      - rule_name
      - remediation_guidance
      - user_remediation_guidance
      properties:
        id:
          type: string
        rule_id:
          type: string
        policy_id:
          type: string
        severity:
          "$ref": "#/components/schemas/PolicySeverity"
        action:
          "$ref": "#/components/schemas/PolicyAction"
        policy_revision:
          type: integer
        rule_name:
          type: string
        remediation_guidance:
          type: string
        user_remediation_guidance:
          type: string
          description: Additional remediation guidance that can be added to the rule’s predefined guidance.
    PolicySeverity:
      type: string
      nullable: true
      enum:
      - LOW
      - MEDIUM
      - HIGH
      - CRITICAL
      -
      description: One of the supported policy severities
    PolicyAction:
      type: string
      nullable: true
      enum:
      - ISSUE
      - PREVENT
      -
      description: One of the supported policy actions
    PublicAPIErrorResponse:
      type: object
      required:
      - err_msg
      - metadata
      properties:
        err_msg:
          type: string
          description: The error message
        metadata:
          "$ref": "#/components/schemas/PublicAPIErrorMetadata"
    PublicAPIErrorMetadata:
      type: object
      description: Details for the PublicAPIError
      properties:
        code:
          "$ref": "#/components/schemas/Code"
      required:
      - code
    Code:
      type: string
      description: A short, programmatically safe string indicating the error code reported
      enum:
      - BAD_REQUEST
      - INTERNAL_ERROR
      - NOT_FOUND
      - FORBIDDEN
```

## Update a CWP Policy by ID (v2)

> Updates the configuration of an existing CWP policy. The policy ID is mandatory. \
>  Note: The policy revision will be automatically incremented upon a successful update. Fields not provided in the request body will be reset to their default values.\
> \
> **Required license:** Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v2/cwp/policies/{id}":
    put:
      tags:
      - Policies
      operationId: updatev2CwpPolicies
      summary: Update a CWP Policy by ID (v2)
      description: "Updates the configuration of an existing CWP policy. The policy ID is mandatory. \n Note: The policy revision will be automatically incremented upon a successful update. Fields not provided in the request body will be reset to their default values.\n\n**Required license:** Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus."
      parameters:
      - in: path
        name: id
        required: true
        schema:
          type: string
        description: The policy ID to delete
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      requestBody:
        description: Policy object to update. Policy ID is mandatory. Revision will be auto-incremented. All other data fields in the request will be updated. If a data field is not present, it is considered as filled with the default value and will be updated with the default.
        required: true
        content:
          application/json; charset=UTF-8:
            schema:
              "$ref": "#/components/schemas/PolicyPutRequestDataV2"
      responses:
        '204':
          description: Success
        '400':
          description: Client error
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/PublicAPIErrorResponse"
        '403':
          description: Forbidden error
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/PublicAPIErrorResponse"
        '404':
          description: Policy ID not found
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/PublicAPIErrorResponse"
        '500':
          description: Service had unexpected internal error
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/PublicAPIErrorResponse"
components:
  schemas:
    PolicyPutRequestDataV2:
      type: object
      description: The schema of a created policy
      required:
      - id
      - type
      - disabled
      - name
      - description
      - evaluationModes
      - evaluationStage
      - policyRules
      - condition
      - exception
      - assetScope
      - assetGroupsIDs
      - assetGroups
      - action
      - severity
      - remediationGuidance
      - usingSystemAssetGroups
      - gracePeriod
      properties:
        id:
          type: string
        type:
          "$ref": "#/components/schemas/PolicyType"
        disabled:
          type: boolean
        name:
          type: string
        description:
          type: string
        evaluationModes:
          type: array
          items:
            "$ref": "#/components/schemas/EvaluationMode"
        evaluationStage:
          "$ref": "#/components/schemas/EvaluationStage"
        policyRules:
          type: array
          description: Array of policy_rule objects related to the policy
          items:
            "$ref": "#/components/schemas/PolicyRulePostRequestData"
        condition:
          type: string
          format: byte
        exception:
          type: string
          format: byte
        assetScope:
          type: string
          format: byte
        assetGroupsIDs:
          type: array
          items:
            type: integer
        assetGroups:
          type: array
          items:
            type: string
        action:
          "$ref": "#/components/schemas/PolicyAction"
        severity:
          "$ref": "#/components/schemas/PolicySeverity"
        remediationGuidance:
          type: string
        createdBy:
          type: string
        missingInformationAction:
          "$ref": "#/components/schemas/PolicyAction"
        usingSystemAssetGroups:
          type: boolean
        unifiedPolicyId:
          type: string
        gracePeriod:
          type: string
          description: Grace period duration string in days
    PolicyType:
      type: string
      nullable: true
      enum:
      - COMPLIANCE
      - MALWARE
      - SECRET
      - TRUSTED_IMAGES
      description: One of the supported policy types
    EvaluationMode:
      type: string
      nullable: true
      enum:
      - PERIODIC
      - CONTINUOUS
      -
      description: One of the supported evaluation modes
    EvaluationStage:
      type: string
      nullable: true
      enum:
      - CI
      - RUNTIME
      - DEPLOY
      -
      description: One of the supported evaluation stages
    PolicyRulePostRequestData:
      type: object
      description: The schema of policy_rule object
      required:
      - rule_id
      - severity
      - action
      - user_remediation_guidance
      properties:
        rule_id:
          type: string
        severity:
          "$ref": "#/components/schemas/PolicySeverity"
        action:
          "$ref": "#/components/schemas/PolicyAction"
        user_remediation_guidance:
          type: string
    PolicySeverity:
      type: string
      nullable: true
      enum:
      - LOW
      - MEDIUM
      - HIGH
      - CRITICAL
      -
      description: One of the supported policy severities
    PolicyAction:
      type: string
      nullable: true
      enum:
      - ISSUE
      - PREVENT
      -
      description: One of the supported policy actions
    PublicAPIErrorResponse:
      type: object
      required:
      - err_msg
      - metadata
      properties:
        err_msg:
          type: string
          description: The error message
        metadata:
          "$ref": "#/components/schemas/PublicAPIErrorMetadata"
    PublicAPIErrorMetadata:
      type: object
      description: Details for the PublicAPIError
      properties:
        code:
          "$ref": "#/components/schemas/Code"
      required:
      - code
    Code:
      type: string
      description: A short, programmatically safe string indicating the error code reported
      enum:
      - BAD_REQUEST
      - INTERNAL_ERROR
      - NOT_FOUND
      - FORBIDDEN
```

