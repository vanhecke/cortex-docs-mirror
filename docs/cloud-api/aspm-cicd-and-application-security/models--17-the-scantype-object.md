# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 17 of 31
## The ScanType object

```yaml
components:
  schemas:
    ScanType:
      enum:
      - pr
      - cicd
      - periodic
      type: string
```

## The SeverityEnum object

```yaml
components:
  schemas:
    SeverityEnum:
      enum:
      - Critical
      - High
      - Medium
      - Low
      type: string
```

## The SuppressionType object

```yaml
components:
  schemas:
    SuppressionType:
      enum:
      - Inline
      type: string
```

## The UpdateRequest object

```yaml
components:
  schemas:
    UpdateRequest:
      "$ref": "#/components/schemas/Partial_BasePolicyRequest"
    Partial_BasePolicyRequest:
      type: object
      required:
      - conditions
      properties:
        name:
          type: string
          description: A unique name for the AppSec policy.
        description:
          type: string
          description: A brief description of the AppSec policy's purpose.
        conditions:
          "$ref": "#/components/schemas/PolicyCondition"
        scope:
          "$ref": "#/components/schemas/PolicyScope"
        triggers:
          "$ref": "#/components/schemas/AppsecPolicyTriggersandActions"
        relatedDetectionRules:
          type: array
          description: List of related detection rules.
          items:
            type: string
        enabled:
          type: boolean
          description: Whether the policy is enabled.
        suggestionId:
          type: string
          description: Unique identifier for the suggested policy.
        assetGroupIds:
          type: array
          description: List of asset groups to which the policy applies. If the array is empty, the policy applies to all asset groups.
          items:
            type: number
            format: double
        onlyApplyToAiScanner:
          type: boolean
          description: When `true`, the policy matches only findings from the AI Code Security (LLM) scanner.
        userSbac:
          type: array
          description: Asset group IDs representing the user's scoped-based access control (SBAC) permissions at the time the policy is modified. Controls which asset groups the policy applies to based on the modifier's access. When empty, the policy applies to all asset groups.
          items:
            type: number
            format: double
        exceptionIds:
          items:
            type: string
          type: array
          description: 'IDs of the policy exceptions bound to this policy. Omit to leave the bindings unchanged, send an empty array to remove all bindings, or send a list to replace the current bindings. Requires the policy exception edit permission. Only `APPROVED`, non-expired exceptions bound in `SPECIFIC` mode can be linked. Any other ID returns `422`, with the reason for each ID: `notFound`, `rejected` (the exception isn''t approved yet (it''s pending approval) or it was rejected), `expired` or `globalMode`.'
    PolicyCondition:
      type: object
      title: PolicyCondition
      description: "Defines the specific criteria (conditions) that will trigger the policy. You can combine multiple conditions to create complex rules for when the policy should be applied. If you combine multiple `Finding Type` values using `OR`, only the common fields across those types will be valid.\n\n**Note:** \n* When used in `AND`, all conditions within this array must be met. \n* When used in `OR`, at least one condition within this array must be met.\n* Selecting `Finding Type` determines which condition fields you can configure. Each `Finding Type` supports a specific set of condition fields. To see which fields are allowed for each type, see the [Supported Condition Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) table."
      additionalProperties: false
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      properties:
        SEARCH_FIELD:
          type: string
          description: Defines the field the condition filter should match. To see which fields are allowed for each type, see the [Supported Condition Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) table.
        SEARCH_TYPE:
          "$ref": "#/components/schemas/ConditionOperators"
        SEARCH_VALUE:
          description: Value that the condition filter must match. The type of this field will differ depending on the `SEARCH_FIELD` that you specified.
          anyOf:
          - type: boolean
          - type: number
            format: double
          - type: string
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
    ConditionOperators:
      type: string
      enum:
      - ARRAY_CONTAINS
      - ARRAY_NOT_CONTAINS
      - CONTAINS
      - CONTAINS_IN_LIST
      - EQ
      - GT
      - GTE
      - IN
      - JSON_WILDCARD
      - JSON_WILDCARD_NOT
      - LTE
      - LT
      - NCONTAINS
      - NEQ
      - NIN
      - NOT_CONTAINS_IN_LIST
      - RANGE
      - RELATIVE_TIMESTAMP
      - STARTS_WITH
      - WILDCARD
      - WILDCARD_NOT
      - withinGracePeriod
      title: ConditionOperators
      description: Condition operator for this filter.
    CortexCondition:
      type: object
      title: CortexCondition
      description: 'Condition or scope filter for the policy. '
      additionalProperties: false
      properties:
        SEARCH_FIELD:
          type: string
          description: Field the condition filter matches.
        SEARCH_TYPE:
          "$ref": "#/components/schemas/ConditionOperators"
        SEARCH_VALUE:
          description: The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
          anyOf:
          - type: boolean
          - "$ref": "#/components/schemas/ConditionValue"
          - type: number
            format: double
          - type: string
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
    ConditionValue:
      properties:
        from:
          type: number
          format: double
          description: The lower bound of a range query.
        to:
          type: number
          format: double
          description: The upper bound of a range query.
        key:
          type: string
          description: The key for key-value pair matching.
        value:
          type: string
          description: The value for key-value pair matching.
      type: object
      additionalProperties: false
      description: A structured condition value used for range queries or key-value pair matching.
    PolicyScope:
      type: object
      title: PolicyScope
      description: "Defines the type of assets to be evaluated by the policy (the scope). You can combine multiple conditions to create complex rules for when the policy should be applied.\n\n**Note:** \n* When used in `AND`, all conditions within this array must be met. \n* When used in `OR`, at least one condition within this array must be met.\n* Cannot be used if `assetGroupIds` are set.\n\nFor the list of available scope fields, see the [Supported Scope Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) table."
      additionalProperties: false
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      properties:
        SEARCH_FIELD:
          type: string
          description: Defines the field the matching criteria filter should match. To see which fields are allowed for each type, see the [Supported Scope Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) table.
        SEARCH_TYPE:
          "$ref": "#/components/schemas/ConditionOperators"
        SEARCH_VALUE:
          description: Value that the condition filter must match. The type of this field will differ depending on the `SEARCH_FIELD` that you specified.
          anyOf:
          - type: boolean
          - type: number
            format: double
          - type: string
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
    AppsecPolicyTriggersandActions:
      title: AppsecPolicyTriggersandActions
      type: object
      description: Defines when the AppSec policy should be evaluated. Configure triggers for periodic code scans, Pull Requests (PRs), CI Code scan, CI image scans, and Registry image scans. At least one trigger must have `isEnabled` set to `true`.
      required:
      - cicd
      - ciImage
      - ide
      - imageRegistry
      - periodic
      - pr
      - preReceive
      properties:
        cicd:
          type: object
          description: Configuration for the CI Code  trigger. If `true`, the policy is evaluated on CI/CD pipeline events.
          minProperties: 1
          maxProperties: 3
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - blockCicd
              - reportCicd
              - reportIssue
              properties:
                blockCicd:
                  type: boolean
                  description: Indicates if triggering the policy should block the CI/CD pipeline.
                reportCicd:
                  type: boolean
                  description: Indicates if triggering the policy should soft fail the CI/CD pipeline in the platform.
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              description: Indicates whether the CI Code Scan trigger is enabled.
              default: true
            overrideIssueSeverity:
              description: "**Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept."
              enum:
              - Critical
              - High
              - Medium
              - Low
              nullable: true
        ciImage:
          type: object
          description: Configuration for the CI image trigger. If `true`, the policy is evaluated during CI image scans.
          required:
          - actions
          - isEnabled
          - overrideIssueSeverity
          properties:
            actions:
              type: object
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - blockCicd
              - reportCicd
              - reportIssue
              properties:
                blockCicd:
                  type: boolean
                  description: Indicates if triggering the policy should block the CI image.
                reportCicd:
                  type: boolean
                  description: Indicates if triggering the policy should soft fail the CI image in the platform.
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              description: Indicates whether the CI Image Scan trigger is enabled.
              default: true
            overrideIssueSeverity:
              enum:
              - Critical
              - High
              - Medium
              - Low
              description: Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
              nullable: true
        ide:
          type: object
          description: Configuration for the IDE Scan trigger. If `true`, the policy is evaluated during scans inside the developer IDE while code is being written, providing early feedback.
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: Actions to take when the policy is triggered in the IDE. All actions are required.
              required:
              - reportIde
              properties:
                reportIde:
                  type: boolean
                  description: Indicates if triggering the policy should show an informative report in the IDE.
            isEnabled:
              type: boolean
              description: Indicates whether the IDE Scan trigger is enabled.
        imageRegistry:
          type: object
          description: Configuration for the image registry trigger. If `true`, the policy is evaluated during registry image scans.
          required:
          - actions
          - isEnabled
          - overrideIssueSeverity
          properties:
            actions:
              type: object
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - reportIssue
              properties:
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              description: Indicates whether the Registry Image Scan trigger is enabled.
            overrideIssueSeverity:
              enum:
              - Critical
              - High
              - Medium
              - Low
              description: Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
              nullable: true
        periodic:
          type: object
          minProperties: 1
          maxProperties: 3
          description: Configuration for the periodic code scan (scheduled) trigger. If `true`, the policy is evaluated.
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              minProperties: 1
              maxProperties: 2
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - reportIssue
              properties:
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              default: true
              description: Indicates whether the Periodic Scan trigger is enabled.
            overrideIssueSeverity:
              description: "**Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept."
              enum:
              - Critical
              - High
              - Medium
              - Low
              nullable: true
        pr:
          type: object
          description: Configuration for the pull request (PR) trigger. If `true`, the policy is evaluated on Pull Request (PR) events
          minProperties: 1
          maxProperties: 3
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: 'Actions to take when the policy detects its target risk and the policy is triggered. '
              required:
              - blockPr
              - reportIssue
              - reportPrComment
              properties:
                blockPr:
                  type: boolean
                  description: Indicates if triggering the policy should block the pull request.
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
                reportPrComment:
                  type: boolean
                  description: Indicates if triggering the policy should create comments on the pull request.
            isEnabled:
              type: boolean
              description: Indicates whether the PR Scan trigger is enabled.
              default: true
            overrideIssueSeverity:
              enum:
              - Critical
              - High
              - Medium
              - Low
              description: "**Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept."
              nullable: true
        preReceive:
          type: object
          description: Configuration for the pre-receive trigger. If `true`, the policy is evaluated on the pre-receive hook before changes are accepted into the repository. Supported only for Secrets findings.
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: 'Actions to take when the policy detects its target risk and the policy is triggered. '
              required:
              - blockPreReceive
              - reportPreReceive
              properties:
                blockPreReceive:
                  type: boolean
                  description: Indicates if triggering the policy should block the push at the Git pre-receive hook.
                reportPreReceive:
                  type: boolean
                  description: Indicates if triggering the policy should show an informative report at the Git pre-receive hook without blocking the push.
            isEnabled:
              type: boolean
              description: Indicates whether the pre-receive trigger is enabled.
              default: true
```

## The ValidateCustomRuleRequestParams object

```yaml
components:
  schemas:
    ValidateCustomRuleRequestParams:
      properties:
        framework:
          "$ref": "#/components/schemas/FrameworkName"
        definition:
          type: string
      required:
      - framework
      - definition
      type: object
      additionalProperties: false
    FrameworkName:
      type: string
      enum:
      - ARM
      - BICEP
      - CLOUDFORMATION
      - KUBERNETES
      - TERRAFORM
      title: FrameworkName
      description: Name of the configured Infrastructure as Code (IaC) framework for this rule definition. **Note:** Applicable only when `scanner` is set to `IAC`.
```

