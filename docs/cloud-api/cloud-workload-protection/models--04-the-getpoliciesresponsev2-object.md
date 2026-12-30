# Models

Path: Cortex Cloud APIs > Cloud Workload Protection > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-workload-protection/models
Part: 4 of 9
## The GetPoliciesResponseV2 object

```yaml
components:
  schemas:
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
```

## The PolicyGetResponseDataV2 object

```yaml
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
```

## The PolicyRuleGetResponseData object

```yaml
components:
  schemas:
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
```

## The PolicyPostRequestDataV2 object

```yaml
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
```

## The PolicyRulePostRequestData object

```yaml
components:
  schemas:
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
```

## The PolicyPutRequestDataV2 object

```yaml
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
```

## The SBOM object

