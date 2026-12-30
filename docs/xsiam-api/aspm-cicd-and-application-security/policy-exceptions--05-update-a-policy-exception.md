# Policy Exceptions

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Policy Exceptions
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/policy-exceptions
Part: 5 of 6
## Update a policy exception

> Updates a policy exception. Send only the fields you want to change; omitted fields keep their current values. To remove the expiry date, send `dateExpires: null`.\
> \
> Any user with the `posture_policy_exceptions_edit` permission can edit an exception in `PENDING_APPROVAL` status. Editing an exception in `APPROVED` or `REJECTED` status requires the `posture_policy_exceptions_approval` permission. Editing an exception doesn't change its status. The name must stay unique.\
> \
> **Required role:** Any role with Posture Policy Exceptions (`posture_policy_exceptions_edit`) set to Edit, or Posture Policy Exceptions Approval (`posture_policy_exceptions_approval`) set to Edit.\
> \
> **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.

```yaml
security: []
paths:
  "/public_api/appsec/v1/policies/exceptions/{id}":
    patch:
      operationId: UpdatePolicyException
      summary: Update a policy exception
      tags:
      - Policy Exceptions
      parameters:
      - in: header
        name: Authorization
        required: true
        description: "{api_key}"
        schema:
          type: string
      - in: header
        name: x-xdr-auth-id
        required: true
        description: "{api_key_id}"
        schema:
          type: string
      - in: path
        name: id
        required: true
        schema:
          type: string
          format: uuid
        description: Unique identifier (UUID) of the policy exception. You can retrieve this value from the `id` field in the response of the **List all policy exceptions** endpoint.
      description: |-
        Updates a policy exception. Send only the fields you want to change; omitted fields keep their current values. To remove the expiry date, send `dateExpires: null`.

        Any user with the `posture_policy_exceptions_edit` permission can edit an exception in `PENDING_APPROVAL` status. Editing an exception in `APPROVED` or `REJECTED` status requires the `posture_policy_exceptions_approval` permission. Editing an exception doesn't change its status. The name must stay unique.

        **Required role:** Any role with Posture Policy Exceptions (`posture_policy_exceptions_edit`) set to Edit, or Posture Policy Exceptions Approval (`posture_policy_exceptions_approval`) set to Edit.

        **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.
      requestBody:
        required: true
        description: The fields to change.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/UpdatePolicyExceptionRequest"
      responses:
        '200':
          description: OK. The updated policy exception.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PolicyException"
        '401':
          description: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
        '403':
          description: Forbidden. The exception is `APPROVED` or `REJECTED` and the API key lacks the policy exception approval permission.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '404':
          description: Not Found. No policy exception exists with the specified ID.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '422':
          description: Unprocessable Entity. The request body failed validation.
          content:
            application/json:
              schema:
                oneOf:
                - "$ref": "#/components/schemas/ValidationErrorResponse"
                - "$ref": "#/components/schemas/PolicyExceptionValidationErrorResponse"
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

