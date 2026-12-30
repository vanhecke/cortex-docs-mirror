# Policy Exceptions

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Policy Exceptions
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/policy-exceptions
Part: 3 of 5
## Create a policy exception

> A policy exception excludes the findings that match its conditions from the policies it is bound to, so those findings no longer trigger the policy actions. \
> \
> Creates a policy exception. The `name` must be unique, `description` is required, and `conditions` must contain at least one condition that includes a Finding Type. Use `bindings` to bind the exception globally to all policies of a policy type (`GLOBAL`) or to specific policies (`SPECIFIC`); each policy type can appear once.\
> \
> The status of the new exception depends on the caller's permissions:\
> \
> - If the caller has the `posture_policy_exceptions_approval` permission or is an administrator, the exception is created as `APPROVED` and takes effect immediately.\
> - Otherwise, the exception is created as `PENDING_APPROVAL` and has no effect until it is approved.\
> \
> **Limitations:**\
> - A `SPECIFIC` binding is not checked against existing policies. An unknown policy ID is accepted and binds nothing.\
> - An exception excuses the policy it is bound to, not the action. When several policies trigger the same action on a finding, the action is suppressed only if every one of those policies is excepted.\
> - `assetGroupIds` limits the exception to those asset groups. IDs that no longer exist are ignored; if none of them resolve, the exception never matches.\
> \
> **Required role:** Any role with Posture Policy Exceptions (`posture_policy_exceptions_edit`) set to Edit, or Posture Policy Exceptions Approval (`posture_policy_exceptions_approval`) set to Edit.\
> \
> **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

```yaml
security: []
paths:
  "/public_api/appsec/v1/policies/exceptions":
    post:
      operationId: CreatePolicyException
      summary: Create a policy exception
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
      description: "A policy exception excludes the findings that match its conditions from the policies it is bound to, so those findings no longer trigger the policy actions. \n\nCreates a policy exception. The `name` must be unique, `description` is required, and `conditions` must contain at least one condition that includes a Finding Type. Use `bindings` to bind the exception globally to all policies of a policy type (`GLOBAL`) or to specific policies (`SPECIFIC`); each policy type can appear once.\n\nThe status of the new exception depends on the caller's permissions:\n\n- If the caller has the `posture_policy_exceptions_approval` permission or is an administrator, the exception is created as `APPROVED` and takes effect immediately.\n- Otherwise, the exception is created as `PENDING_APPROVAL` and has no effect until it is approved.\n\n**Limitations:**\n- A `SPECIFIC` binding is not checked against existing policies. An unknown policy ID is accepted and binds nothing.\n- An exception excuses the policy it is bound to, not the action. When several policies trigger the same action on a finding, the action is suppressed only if every one of those policies is excepted.\n- `assetGroupIds` limits the exception to those asset groups. IDs that no longer exist are ignored; if none of them resolve, the exception never matches.\n\n**Required role:** Any role with Posture Policy Exceptions (`posture_policy_exceptions_edit`) set to Edit, or Posture Policy Exceptions Approval (`posture_policy_exceptions_approval`) set to Edit.\n\n**Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on."
      requestBody:
        required: true
        description: The policy exception to create.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/CreatePolicyExceptionRequest"
      responses:
        '201':
          description: Created. The new policy exception.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PolicyException"
        '401':
          description: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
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

## Delete a policy exception

> Permanently deletes the policy exception. This action can't be undone. The exception is also removed from every policy it was bound to.\
> \
> **Required role:** Any role with Posture Policy Exceptions (`posture_policy_exceptions_edit`) set to Edit, or Posture Policy Exceptions Approval (`posture_policy_exceptions_approval`) set to Edit.\
> \
> **Required license**: Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

```yaml
security: []
paths:
  "/public_api/appsec/v1/policies/exceptions/{id}":
    delete:
      operationId: DeletePolicyException
      summary: Delete a policy exception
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
        Permanently deletes the policy exception. This action can't be undone. The exception is also removed from every policy it was bound to.

        **Required role:** Any role with Posture Policy Exceptions (`posture_policy_exceptions_edit`) set to Edit, or Posture Policy Exceptions Approval (`posture_policy_exceptions_approval`) set to Edit.

        **Required license**: Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.
      responses:
        '204':
          description: No Content. The policy exception was deleted. The response has no body.
        '401':
          description: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
        '404':
          description: Not Found. No policy exception exists with the specified ID.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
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

