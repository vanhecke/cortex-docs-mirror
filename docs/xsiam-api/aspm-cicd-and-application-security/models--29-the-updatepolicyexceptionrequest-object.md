# Models

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/models
Part: 29 of 31
## The UpdatePolicyExceptionRequest object

```yaml
components:
  schemas:
    UpdatePolicyExceptionRequest:
      properties:
        dateExpires:
          type: string
          nullable: true
          description: Date and time the exception expires. It must be in the future. Set to `null` to remove the expiry date.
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
      type: object
      description: Request body to update a policy exception. All fields are optional; omitted fields keep their current values.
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

## The PolicyExceptionStatus.Approved object

```yaml
components:
  schemas:
    PolicyExceptionStatus.Approved:
      enum:
      - APPROVED
      type: string
      description: |-
        The approved status.
        - `APPROVED` — Approved. The exception is in effect.
```

## The PolicyExceptionStatus.Rejected object

```yaml
components:
  schemas:
    PolicyExceptionStatus.Rejected:
      enum:
      - REJECTED
      type: string
      description: |-
        The rejected status.
        - `REJECTED` — Rejected. The exception has no effect.
```

## The PolicyExceptionReviewStatus object

```yaml
components:
  schemas:
    PolicyExceptionReviewStatus:
      anyOf:
      - "$ref": "#/components/schemas/PolicyExceptionStatus.Approved"
      - "$ref": "#/components/schemas/PolicyExceptionStatus.Rejected"
      description: 'Status that a reviewer can set: `APPROVED` or `REJECTED`.'
    PolicyExceptionStatus.Approved:
      enum:
      - APPROVED
      type: string
      description: |-
        The approved status.
        - `APPROVED` — Approved. The exception is in effect.
    PolicyExceptionStatus.Rejected:
      enum:
      - REJECTED
      type: string
      description: |-
        The rejected status.
        - `REJECTED` — Rejected. The exception has no effect.
```

## The PolicyExceptionStatusRequest object

```yaml
components:
  schemas:
    PolicyExceptionStatusRequest:
      properties:
        reason:
          type: string
          description: Reason for the review. Required when `status` is `REJECTED`; optional otherwise.
        status:
          allOf:
          - "$ref": "#/components/schemas/PolicyExceptionReviewStatus"
          description: 'New review status: `APPROVED` or `REJECTED`.'
      required:
      - status
      type: object
      description: Request body to approve or reject a policy exception.
    PolicyExceptionReviewStatus:
      anyOf:
      - "$ref": "#/components/schemas/PolicyExceptionStatus.Approved"
      - "$ref": "#/components/schemas/PolicyExceptionStatus.Rejected"
      description: 'Status that a reviewer can set: `APPROVED` or `REJECTED`.'
    PolicyExceptionStatus.Approved:
      enum:
      - APPROVED
      type: string
      description: |-
        The approved status.
        - `APPROVED` — Approved. The exception is in effect.
    PolicyExceptionStatus.Rejected:
      enum:
      - REJECTED
      type: string
      description: |-
        The rejected status.
        - `REJECTED` — Rejected. The exception has no effect.
```

## The ErrorResponse object

```yaml
components:
  schemas:
    ErrorResponse:
      type: object
      required:
      - errorCode
      - message
      properties:
        errorCode:
          type: string
          description: Error type, for example `BadParamsError`, `ForbiddenError`, `NotFoundError` or `ConflictError`.
          not:
            enum:
            - ValidateError
            - PolicyExceptionValidationError
        message:
          type: string
          description: Description of the error.
      description: Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
      additionalProperties: false
```

## The ValidationErrorResponse object

```yaml
components:
  schemas:
    ValidationErrorResponse:
      type: object
      required:
      - errorCode
      - message
      - details
      properties:
        errorCode:
          type: string
          enum:
          - ValidateError
          description: Always `ValidateError`.
        message:
          type: string
          description: Always `Validation Failed`.
        details:
          type: object
          additionalProperties:
            type: object
            properties:
              message:
                type: string
              value: {}
          description: The failed fields. Each key is the path of a field, and each value has the validation `message` and the rejected `value`.
      description: Error returned when the request does not match the schema.
      additionalProperties: false
```

## The PolicyExceptionValidationErrorResponse object

```yaml
components:
  schemas:
    PolicyExceptionValidationErrorResponse:
      type: object
      required:
      - errorCode
      - message
      - details
      properties:
        errorCode:
          type: string
          enum:
          - PolicyExceptionValidationError
          description: Always `PolicyExceptionValidationError`.
        message:
          type: string
          description: Summary of the failed rules.
        details:
          type: string
          description: JSON-encoded array of objects with the `field` and the `message` of each failed rule.
      description: Error returned when a policy exception breaks a field rule.
      additionalProperties: false
```

## The PublicPolicy object

