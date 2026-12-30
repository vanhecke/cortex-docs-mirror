# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 30 of 31
## The PolicyExceptionPolicyType object

```yaml
components:
  schemas:
    PolicyExceptionPolicyType:
      enum:
      - appsec
      - cloud_workload
      - cloud_security
      - vulnerability_management
      type: string
      description: |-
        Type of policy that an exception can be bound to. Application Security exceptions use `appsec`. Only `appsec` exceptions are applied during scans.
        - `appsec` — Application Security policies.
        - `cloud_workload` — Cloud workload policies.
        - `cloud_security` — Cloud security policies.
        - `vulnerability_management` — Vulnerability management policies.
```

## The PolicyExceptionBindingType object

```yaml
components:
  schemas:
    PolicyExceptionBindingType:
      enum:
      - GLOBAL
      - SPECIFIC
      type: string
      description: |-
        How an exception is bound to policies of a policy type.
        - `GLOBAL` — The exception applies to all policies of the policy type.
        - `SPECIFIC` — The exception applies only to the policies listed in `policies`.
```

## The PolicyExceptionPolicyRef object

```yaml
components:
  schemas:
    PolicyExceptionPolicyRef:
      properties:
        policyName:
          type: string
          description: Name of the policy.
        policyId:
          type: string
          description: ID of the policy.
      required:
      - policyName
      - policyId
      type: object
      description: Reference to a policy that an exception is bound to.
```

## The PolicyExceptionBinding object

```yaml
components:
  schemas:
    PolicyExceptionBinding:
      properties:
        policies:
          items:
            "$ref": "#/components/schemas/PolicyExceptionPolicyRef"
          type: array
          description: The policies to bind the exception to. Used with the `SPECIFIC` mode. The policy IDs are not validated.
        mode:
          allOf:
          - "$ref": "#/components/schemas/PolicyExceptionBindingType"
          description: "`GLOBAL` binds the exception to all policies of the type. `SPECIFIC` binds it to the policies in `policies`."
        policyType:
          anyOf:
          - "$ref": "#/components/schemas/PolicyExceptionPolicyType"
          - type: string
          description: Type of policy the binding applies to. Use `appsec` for Application Security policies.
      required:
      - mode
      - policyType
      type: object
      description: Binds an exception to the policies of one policy type. A policy type can appear only once in `bindings`.
    PolicyExceptionPolicyRef:
      properties:
        policyName:
          type: string
          description: Name of the policy.
        policyId:
          type: string
          description: ID of the policy.
      required:
      - policyName
      - policyId
      type: object
      description: Reference to a policy that an exception is bound to.
    PolicyExceptionBindingType:
      enum:
      - GLOBAL
      - SPECIFIC
      type: string
      description: |-
        How an exception is bound to policies of a policy type.
        - `GLOBAL` — The exception applies to all policies of the policy type.
        - `SPECIFIC` — The exception applies only to the policies listed in `policies`.
    PolicyExceptionPolicyType:
      enum:
      - appsec
      - cloud_workload
      - cloud_security
      - vulnerability_management
      type: string
      description: |-
        Type of policy that an exception can be bound to. Application Security exceptions use `appsec`. Only `appsec` exceptions are applied during scans.
        - `appsec` — Application Security policies.
        - `cloud_workload` — Cloud workload policies.
        - `cloud_security` — Cloud security policies.
        - `vulnerability_management` — Vulnerability management policies.
```

## The PolicyExceptionStatus object

```yaml
components:
  schemas:
    PolicyExceptionStatus:
      enum:
      - PENDING_APPROVAL
      - APPROVED
      - REJECTED
      type: string
      description: |-
        Review status of a policy exception.
        - `PENDING_APPROVAL` — Waiting for review. The exception has no effect yet.
        - `APPROVED` — Approved. The exception is in effect.
        - `REJECTED` — Rejected. The exception has no effect.
```

## The PolicyException object

```yaml
components:
  schemas:
    PolicyException:
      properties:
        userSbac:
          items:
            type: number
            format: double
          type: array
          description: Asset group IDs that scope the caller's access when the exception was saved. `-1` means all asset groups.
        reviewReason:
          type: string
          description: Optional approval note. Saved only if the exception is approved when it's created, which happens when the caller has the `posture_policy_exceptions_approval` permission or is an administrator. Otherwise this value is ignored.
        dateReviewed:
          type: string
          format: date-time
          description: Date and time of the last review.
        reviewedBy:
          type: string
          description: User or API key that last approved or rejected the exception.
        modifiedBy:
          type: string
          description: User or API key that last modified the exception.
        dateModified:
          type: string
          format: date-time
          description: Date and time the exception was last modified.
        dateCreated:
          type: string
          format: date-time
          description: Date and time the exception was created.
        createdBy:
          type: string
          description: User or API key that created the exception.
        dateExpires:
          type: string
          format: date-time
          description: Date and time the exception expires.
        status:
          allOf:
          - "$ref": "#/components/schemas/PolicyExceptionStatus"
          description: Review status of the exception.
        assetGroupIds:
          items:
            type: number
            format: double
          type: array
          description: IDs of the asset groups the exception is limited to. When empty, the exception is not limited to asset groups.
        conditions:
          items:
            "$ref": "#/components/schemas/CortexCondition"
          type: array
          description: Conditions that select the findings to exclude. Each condition must include a `Finding Type` field.
        bindings:
          items:
            "$ref": "#/components/schemas/PolicyExceptionBinding"
          type: array
          description: The policies that the exception applies to, one binding per policy type.
        reasonCategory:
          allOf:
          - "$ref": "#/components/schemas/PolicyExceptionReasonCategory"
          description: Reason for the exception.
        description:
          type: string
          description: Description of the exception, at most 2000 characters.
        name:
          type: string
          description: Name of the exception. It must be unique and at most 200 characters.
        id:
          type: string
          description: Unique identifier (UUID) of the exception.
      required:
      - userSbac
      - dateModified
      - dateCreated
      - createdBy
      - status
      - assetGroupIds
      - conditions
      - bindings
      - reasonCategory
      - name
      - id
      type: object
      description: A policy exception.
    PolicyExceptionStatus:
      enum:
      - PENDING_APPROVAL
      - APPROVED
      - REJECTED
      type: string
      description: |-
        Review status of a policy exception.
        - `PENDING_APPROVAL` — Waiting for review. The exception has no effect yet.
        - `APPROVED` — Approved. The exception is in effect.
        - `REJECTED` — Rejected. The exception has no effect.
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
    PolicyExceptionBinding:
      properties:
        policies:
          items:
            "$ref": "#/components/schemas/PolicyExceptionPolicyRef"
          type: array
          description: The policies to bind the exception to. Used with the `SPECIFIC` mode. The policy IDs are not validated.
        mode:
          allOf:
          - "$ref": "#/components/schemas/PolicyExceptionBindingType"
          description: "`GLOBAL` binds the exception to all policies of the type. `SPECIFIC` binds it to the policies in `policies`."
        policyType:
          anyOf:
          - "$ref": "#/components/schemas/PolicyExceptionPolicyType"
          - type: string
          description: Type of policy the binding applies to. Use `appsec` for Application Security policies.
      required:
      - mode
      - policyType
      type: object
      description: Binds an exception to the policies of one policy type. A policy type can appear only once in `bindings`.
    PolicyExceptionPolicyRef:
      properties:
        policyName:
          type: string
          description: Name of the policy.
        policyId:
          type: string
          description: ID of the policy.
      required:
      - policyName
      - policyId
      type: object
      description: Reference to a policy that an exception is bound to.
    PolicyExceptionBindingType:
      enum:
      - GLOBAL
      - SPECIFIC
      type: string
      description: |-
        How an exception is bound to policies of a policy type.
        - `GLOBAL` — The exception applies to all policies of the policy type.
        - `SPECIFIC` — The exception applies only to the policies listed in `policies`.
    PolicyExceptionPolicyType:
      enum:
      - appsec
      - cloud_workload
      - cloud_security
      - vulnerability_management
      type: string
      description: |-
        Type of policy that an exception can be bound to. Application Security exceptions use `appsec`. Only `appsec` exceptions are applied during scans.
        - `appsec` — Application Security policies.
        - `cloud_workload` — Cloud workload policies.
        - `cloud_security` — Cloud security policies.
        - `vulnerability_management` — Vulnerability management policies.
    PolicyExceptionReasonCategory:
      enum:
      - RISK_ACCEPTED
      - VENDOR_DEPENDENCY
      - PLANNED_REMEDIATION
      - COMPENSATING_CONTROL
      - FALSE_POSITIVE
      - OTHER
      type: string
      description: |-
        Reason for the exception.
        - `RISK_ACCEPTED` — The organization accepts the risk.
        - `VENDOR_DEPENDENCY` — The risk depends on a vendor fix.
        - `PLANNED_REMEDIATION` — The finding will be fixed as planned.
        - `COMPENSATING_CONTROL` — Another control mitigates the risk.
        - `FALSE_POSITIVE` — The finding is not a real issue.
        - `OTHER` — Another reason.
```

## The CreatePolicyExceptionRequest object

```yaml
components:
  schemas:
    CreatePolicyExceptionRequest:
      properties:
        reviewReason:
          type: string
          description: Reason recorded with the review when the exception is approved at creation.
        dateExpires:
          type: string
          description: Date and time the exception expires. It must be in the future.
        assetGroupIds:
          items:
            type: number
            format: double
          type: array
          description: IDs of the asset groups the exception is limited to. When empty, the exception is not limited to asset groups.
        conditions:
          items:
            "$ref": "#/components/schemas/CortexCondition"
          type: array
          description: Conditions that select the findings to exclude. Each condition must include a `Finding Type` field.
        bindings:
          items:
            "$ref": "#/components/schemas/PolicyExceptionBinding"
          type: array
          description: The policies that the exception applies to, one binding per policy type.
        reasonCategory:
          allOf:
          - "$ref": "#/components/schemas/PolicyExceptionReasonCategory"
          description: Reason for the exception.
        description:
          type: string
          maxLength: 2000
          description: Description of the exception, at most 2000 characters.
        name:
          type: string
          maxLength: 200
          description: Name of the exception. It must be unique and at most 200 characters.
      required:
      - description
      - conditions
      - bindings
      - reasonCategory
      - name
      type: object
      description: Request body to create a policy exception.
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
    PolicyExceptionBinding:
      properties:
        policies:
          items:
            "$ref": "#/components/schemas/PolicyExceptionPolicyRef"
          type: array
          description: The policies to bind the exception to. Used with the `SPECIFIC` mode. The policy IDs are not validated.
        mode:
          allOf:
          - "$ref": "#/components/schemas/PolicyExceptionBindingType"
          description: "`GLOBAL` binds the exception to all policies of the type. `SPECIFIC` binds it to the policies in `policies`."
        policyType:
          anyOf:
          - "$ref": "#/components/schemas/PolicyExceptionPolicyType"
          - type: string
          description: Type of policy the binding applies to. Use `appsec` for Application Security policies.
      required:
      - mode
      - policyType
      type: object
      description: Binds an exception to the policies of one policy type. A policy type can appear only once in `bindings`.
    PolicyExceptionPolicyRef:
      properties:
        policyName:
          type: string
          description: Name of the policy.
        policyId:
          type: string
          description: ID of the policy.
      required:
      - policyName
      - policyId
      type: object
      description: Reference to a policy that an exception is bound to.
    PolicyExceptionBindingType:
      enum:
      - GLOBAL
      - SPECIFIC
      type: string
      description: |-
        How an exception is bound to policies of a policy type.
        - `GLOBAL` — The exception applies to all policies of the policy type.
        - `SPECIFIC` — The exception applies only to the policies listed in `policies`.
    PolicyExceptionPolicyType:
      enum:
      - appsec
      - cloud_workload
      - cloud_security
      - vulnerability_management
      type: string
      description: |-
        Type of policy that an exception can be bound to. Application Security exceptions use `appsec`. Only `appsec` exceptions are applied during scans.
        - `appsec` — Application Security policies.
        - `cloud_workload` — Cloud workload policies.
        - `cloud_security` — Cloud security policies.
        - `vulnerability_management` — Vulnerability management policies.
    PolicyExceptionReasonCategory:
      enum:
      - RISK_ACCEPTED
      - VENDOR_DEPENDENCY
      - PLANNED_REMEDIATION
      - COMPENSATING_CONTROL
      - FALSE_POSITIVE
      - OTHER
      type: string
      description: |-
        Reason for the exception.
        - `RISK_ACCEPTED` — The organization accepts the risk.
        - `VENDOR_DEPENDENCY` — The risk depends on a vendor fix.
        - `PLANNED_REMEDIATION` — The finding will be fixed as planned.
        - `COMPENSATING_CONTROL` — Another control mitigates the risk.
        - `FALSE_POSITIVE` — The finding is not a real issue.
        - `OTHER` — Another reason.
```

