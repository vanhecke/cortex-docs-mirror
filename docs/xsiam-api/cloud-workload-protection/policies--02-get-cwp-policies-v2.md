# Policies

Path: Cortex XSIAM APIs > Cloud Workload Protection > Policies
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-workload-protection/policies
Part: 2 of 5
## Get CWP Policies (v2)

> Fetches a list of all CWP policy instances. You can filter the results by policy type (e.g., COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES). By default, all policy types are returned. Use the disableVerbose flag to optimize performance by skipping asset group data updates.\
> \
> **Required license:** Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v2/cwp/policies":
    get:
      tags:
      - Policies
      operationId: getv2CwpPolicies
      summary: Get CWP Policies (v2)
      description: |-
        Fetches a list of all CWP policy instances. You can filter the results by policy type (e.g., COMPLIANCE, MALWARE, SECRET, TRUSTED_IMAGES). By default, all policy types are returned. Use the disableVerbose flag to optimize performance by skipping asset group data updates.

        **Required license:** Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.
      parameters:
      - in: query
        name: types
        schema:
          type: array
          items:
            "$ref": "#/components/schemas/PolicyType"
        description: The policies type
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
                "$ref": "#/components/schemas/GetPoliciesResponseV2"
        '400':
          description: Client error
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
    PolicyType:
      type: string
      nullable: true
      enum:
      - COMPLIANCE
      - MALWARE
      - SECRET
      - TRUSTED_IMAGES
      description: One of the supported policy types
    GetPoliciesResponseV2:
      description: The response you get when calling the `get policies V2` path
      type: array
      items:
        "$ref": "#/components/schemas/PolicyGetResponseDataV2"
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

## Add CWP Policies (v2)

> Creates new CWP policy. This version supports advanced configuration including policyRules, gracePeriod, and usingSystemAssetGroups.\
> \
> **Required license:** Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v2/cwp/policies":
    post:
      tags:
      - Policies
      operationId: addv2CwpPolicies
      summary: Add CWP Policies (v2)
      description: |-
        Creates new CWP policy. This version supports advanced configuration including policyRules, gracePeriod, and usingSystemAssetGroups.

        **Required license:** Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.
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
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      requestBody:
        description: Policy to add.
        required: true
        content:
          application/json; charset=UTF-8:
            schema:
              "$ref": "#/components/schemas/PolicyPostRequestDataV2"
      responses:
        '201':
          description: Success
          content:
            application/json; charset=UTF-8:
              schema:
                type: object
                properties:
                  id:
                    type: string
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
        '500':
          description: Service had unexpected internal error
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/PublicAPIErrorResponse"
components:
  schemas:
    PolicyPostRequestDataV2:
      type: object
      description: The schema of a created policy
      required:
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
      - createdBy
      - usingSystemAssetGroups
      - gracePeriod
      properties:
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

