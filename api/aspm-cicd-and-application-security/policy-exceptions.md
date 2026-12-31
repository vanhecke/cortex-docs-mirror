# Policy Exceptions
Applies to: XSIAM XDR CLOUD
src: xsiam-api/aspm-cicd-and-application-security/policy-exceptions, xdr-api/aspm-cicd-and-application-security/policy-exceptions, cortex-cloud-api/aspm-cicd-and-application-security/policy-exceptions

APIs for managing policy exceptions. Exceptions apply to Application Security (`appsec`) policies. An exception takes effect only while it is `APPROVED` and has not expired.

## List all policy exceptions

[only XSIAM]

> Retrieves the policy exceptions, optionally filtered by ID, status, or creator. Each item in the response is the complete exception, with the same fields as the create and update responses. Filters are combined with a logical AND. The array is empty when no exception matches.\
> \
> The response is not paginated. All matching exceptions are returned in a single response.\
> \
> \*\*Required role:\*\* Any role with Posture Policy Exceptions (\`posture\_policy\_exceptions\_view\` or \`posture\_policy\_exceptions\_edit\`) set to View/Edit, or Posture Policy Exceptions Approval (\`posture\_policy\_exceptions\_approval\`) set to Edit.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.

[/only]

[only XDR]

> Retrieves the policy exceptions, optionally filtered by ID, status, or creator. Each item in the response is the complete exception, with the same fields as the create and update responses. Filters are combined with a logical AND. The array is empty when no exception matches.\
> \
> The response is not paginated. All matching exceptions are returned in a single response.\
> \
> \*\*Required role:\*\* Any role with Posture Policy Exceptions (\`posture\_policy\_exceptions\_view\` or \`posture\_policy\_exceptions\_edit\`) set to View/Edit, or Posture Policy Exceptions Approval (\`posture\_policy\_exceptions\_approval\`) set to Edit.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with the Cloud Posture add-on, together with the Application Security add-on. Alternatively, a Cloud Runtime Security license together with the Application Security add-on. Available on platform tenants only. Not available for Cortex XDR Prevent, Cortex XDR Pro per GB, or Cortex XDR Pro per TB.

[/only]

[only CLOUD]

> Retrieves the policy exceptions, optionally filtered by ID, status, or creator. Each item in the response is the complete exception, with the same fields as the create and update responses. Filters are combined with a logical AND. The array is empty when no exception matches.\
> \
> The response is not paginated. All matching exceptions are returned in a single response.\
> \
> \*\*Required role:\*\* Any role with Posture Policy Exceptions (\`posture\_policy\_exceptions\_view\` or \`posture\_policy\_exceptions\_edit\`) set to View/Edit, or Posture Policy Exceptions Approval (\`posture\_policy\_exceptions\_approval\`) set to Edit.\
> \
> \> #### Required license:\
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Policy Exceptions`

**GET** `/public_api/appsec/v1/policies/exceptions` (ListPolicyExceptions)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `id` (string uuid): Return only the exception with this ID.; `status` (`PolicyExceptionStatus`): Return only exceptions with this status: `PENDING_APPROVAL`, `APPROVED`, or `REJECTED`.; `createdBy` (string): Return only exceptions created by this user or API key (for example, `API Token 1`).
Responses:
- 200: OK. An array of policy exceptions.
  - (array of `PolicyException`)
- 401: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
- 422: Unprocessable Entity. A query parameter has an invalid value.
  - `ValidationErrorResponse`

Schemas:
- `PolicyExceptionStatus` (string, enum: PENDING_APPROVAL, APPROVED, REJECTED): Review status of a policy exception. - `PENDING_APPROVAL` — Waiting for review. The exception has no effect yet. - `APPROVED` — Approved. The exception is in effect. - `REJECTED` — Rejected. The exception has no effect.
  - (string, enum: PENDING_APPROVAL, APPROVED, REJECTED): Review status of a policy exception. - `PENDING_APPROVAL` — Waiting for review. The exception has no effect yet. - `APPROVED` — Approved. The exception is in effect. - `REJECTED` — Rejected. The exception has no effect.
- `PolicyException` (object): A policy exception.
  - A policy exception.
  - `assetGroupIds` (array of number double, required): IDs of the asset groups the exception is limited to. When empty, the exception is not limited to asset groups.
  - `bindings` (array of `PolicyExceptionBinding`, required): The policies that the exception applies to, one binding per policy type.
  - `conditions` (array of `CortexCondition`, required): Conditions that select the findings to exclude. Each condition must include a `Finding Type` field.
  - `createdBy` (string, required): User or API key that created the exception.
  - `dateCreated` (string date-time, required): Date and time the exception was created.
  - `dateExpires` (string date-time): Date and time the exception expires.
  - `dateModified` (string date-time, required): Date and time the exception was last modified.
  - `dateReviewed` (string date-time): Date and time of the last review.
  - `description` (string): Description of the exception, at most 2000 characters.
  - `id` (string, required): Unique identifier (UUID) of the exception.
  - `modifiedBy` (string): User or API key that last modified the exception.
  - `name` (string, required): Name of the exception. It must be unique and at most 200 characters.
  - `reasonCategory` (required): Reason for the exception.
    - allOf:
      - `PolicyExceptionReasonCategory`
    - (): Reason for the exception.
  - `reviewReason` (string): Optional approval note. Saved only if the exception is approved when it's created, which happens when the caller has the `posture_policy_exceptions_approval` permission or is an administrator. Otherwise this value is ignored.
  - `reviewedBy` (string): User or API key that last approved or rejected the exception.
  - `status` (required): Review status of the exception.
    - allOf:
      - `PolicyExceptionStatus`
    - (): Review status of the exception.
  - `userSbac` (array of number double, required): Asset group IDs that scope the caller's access when the exception was saved. `-1` means all asset groups.
- `ValidationErrorResponse` (object): Error returned when the request does not match the schema.
  - Error returned when the request does not match the schema.
  - `details` (object, required): The failed fields. Each key is the path of a field, and each value has the validation `message` and the rejected `value`.
    - (any key: object)
      - `message` (string)
      - `value` ()
  - `errorCode` (string, required, enum: ValidateError): Always `ValidateError`.
  - `message` (string, required): Always `Validation Failed`.
- `ConditionOperators` (string, enum: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, CONTAINS, CONTAINS_IN_LIST, EQ, GT, GTE, IN, JSON_WILDCARD, JSON_WILDCARD_NOT, LTE, LT, NCONTAINS, NEQ, NIN, NOT_CONTAINS_IN_LIST, RANGE, RELATIVE_TIMESTAMP, STARTS_WITH, WILDCARD, WILDCARD_NOT, withinGracePeriod): Condition operator for this filter.
  - (string, enum: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, CONTAINS, CONTAINS_IN_LIST, EQ, GT, GTE, IN, JSON_WILDCARD, JSON_WILDCARD_NOT, LTE, LT, NCONTAINS, NEQ, NIN, NOT_CONTAINS_IN_LIST, RANGE, RELATIVE_TIMESTAMP, STARTS_WITH, WILDCARD, WILDCARD_NOT, withinGracePeriod): Condition operator for this filter.
- `ConditionValue` (object): A structured condition value used for range queries or key-value pair matching.
  - A structured condition value used for range queries or key-value pair matching.
  - `from` (number double): The lower bound of a range query.
  - `key` (string): The key for key-value pair matching.
  - `to` (number double): The upper bound of a range query.
  - `value` (string): The value for key-value pair matching.
- `CortexCondition` (object): Condition or scope filter for the policy.
  - Condition or scope filter for the policy.
  - `AND` (array of `CortexCondition`)
  - `OR` (array of `CortexCondition`)
  - `SEARCH_FIELD` (string): Field the condition filter matches.
  - `SEARCH_TYPE` (`ConditionOperators`)
  - `SEARCH_VALUE` (): The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
    - anyOf:
      - (boolean)
      - `ConditionValue`
      - (number double)
      - (string)
    - (): The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
- `PolicyExceptionBinding` (object): Binds an exception to the policies of one policy type. A policy type can appear only once in `bindings`.
  - Binds an exception to the policies of one policy type. A policy type can appear only once in `bindings`.
  - `mode` (required): `GLOBAL` binds the exception to all policies of the type. `SPECIFIC` binds it to the policies in `policies`.
    - allOf:
      - `PolicyExceptionBindingType`
    - (): `GLOBAL` binds the exception to all policies of the type. `SPECIFIC` binds it to the policies in `policies`.
  - `policies` (array of `PolicyExceptionPolicyRef`): The policies to bind the exception to. Used with the `SPECIFIC` mode. The policy IDs are not validated.
  - `policyType` (required): Type of policy the binding applies to. Use `appsec` for Application Security policies.
    - anyOf:
      - `PolicyExceptionPolicyType`
      - (string)
    - (): Type of policy the binding applies to. Use `appsec` for Application Security policies.
- `PolicyExceptionBindingType` (string, enum: GLOBAL, SPECIFIC): How an exception is bound to policies of a policy type. - `GLOBAL` — The exception applies to all policies of the policy type. - `SPECIFIC` — The exception applies only to the policies listed in `policies`.
  - (string, enum: GLOBAL, SPECIFIC): How an exception is bound to policies of a policy type. - `GLOBAL` — The exception applies to all policies of the policy type. - `SPECIFIC` — The exception applies only to the policies listed in `policies`.
- `PolicyExceptionPolicyRef` (object): Reference to a policy that an exception is bound to.
  - Reference to a policy that an exception is bound to.
  - `policyId` (string, required): ID of the policy.
  - `policyName` (string, required): Name of the policy.
- `PolicyExceptionPolicyType` (string, enum: appsec, cloud_workload, cloud_security, vulnerability_management): Type of policy that an exception can be bound to. Application Security exceptions use `appsec`. Only `appsec` exceptions are applied during scans. - `appsec` — Application Security policies. - `cloud_workload` — Cloud workload policies. - `cloud_security` — Cloud security policies. - `vulnerability_management` — Vulnerability management policies.
  - (string, enum: appsec, cloud_workload, cloud_security, vulnerability_management): Type of policy that an exception can be bound to. Application Security exceptions use `appsec`. Only `appsec` exceptions are applied during scans. - `appsec` — Application Security policies. - `cloud_workload` — Cloud workload policies. - `cloud_security` — Cloud security policies. - `vulnerability_management` — Vulnerability management policies.
- `PolicyExceptionReasonCategory` (string, enum: RISK_ACCEPTED, VENDOR_DEPENDENCY, PLANNED_REMEDIATION, COMPENSATING_CONTROL, FALSE_POSITIVE, OTHER): Reason for the exception. - `RISK_ACCEPTED` — The organization accepts the risk. - `VENDOR_DEPENDENCY` — The risk depends on a vendor fix. - `PLANNED_REMEDIATION` — The finding will be fixed as planned. - `COMPENSATING_CONTROL` — Another control mitigates the risk. - `FALSE_POSITIVE` — The finding is not a real issue. - `OTHER` — Another reason.
  - (string, enum: RISK_ACCEPTED, VENDOR_DEPENDENCY, PLANNED_REMEDIATION, COMPENSATING_CONTROL, FALSE_POSITIVE, OTHER): Reason for the exception. - `RISK_ACCEPTED` — The organization accepts the risk. - `VENDOR_DEPENDENCY` — The risk depends on a vendor fix. - `PLANNED_REMEDIATION` — The finding will be fixed as planned. - `COMPENSATING_CONTROL` — Another control mitigates the risk. - `FALSE_POSITIVE` — The finding is not a real issue. - `OTHER` — Another reason.

## Create a policy exception

[only XSIAM]

> A policy exception excludes the findings that match its conditions from the policies it is bound to, so those findings no longer trigger the policy actions. \
> \
> Creates a policy exception. The \`name\` must be unique, \`description\` is required, and \`conditions\` must contain at least one condition that includes a Finding Type. Use \`bindings\` to bind the exception globally to all policies of a policy type (\`GLOBAL\`) or to specific policies (\`SPECIFIC\`); each policy type can appear once.\
> \
> The status of the new exception depends on the caller's permissions:\
> \
> \- If the caller has the \`posture\_policy\_exceptions\_approval\` permission or is an administrator, the exception is created as \`APPROVED\` and takes effect immediately.\
> \- Otherwise, the exception is created as \`PENDING\_APPROVAL\` and has no effect until it is approved.\
> \
> \*\*Limitations:\*\*\
> \- A \`SPECIFIC\` binding is not checked against existing policies. An unknown policy ID is accepted and binds nothing.\
> \- An exception excuses the policy it is bound to, not the action. When several policies trigger the same action on a finding, the action is suppressed only if every one of those policies is excepted.\
> \- \`assetGroupIds\` limits the exception to those asset groups. IDs that no longer exist are ignored; if none of them resolve, the exception never matches.\
> \
> \*\*Required role:\*\* Any role with Posture Policy Exceptions (\`posture\_policy\_exceptions\_edit\`) set to Edit, or Posture Policy Exceptions Approval (\`posture\_policy\_exceptions\_approval\`) set to Edit.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.

[/only]

[only XDR]

> A policy exception excludes the findings that match its conditions from the policies it is bound to, so those findings no longer trigger the policy actions. \
> \
> Creates a policy exception. The \`name\` must be unique, \`description\` is required, and \`conditions\` must contain at least one condition that includes a Finding Type. Use \`bindings\` to bind the exception globally to all policies of a policy type (\`GLOBAL\`) or to specific policies (\`SPECIFIC\`); each policy type can appear once.\
> \
> The status of the new exception depends on the caller's permissions:\
> \
> \- If the caller has the \`posture\_policy\_exceptions\_approval\` permission or is an administrator, the exception is created as \`APPROVED\` and takes effect immediately.\
> \- Otherwise, the exception is created as \`PENDING\_APPROVAL\` and has no effect until it is approved.\
> \
> \*\*Limitations:\*\*\
> \- A \`SPECIFIC\` binding is not checked against existing policies. An unknown policy ID is accepted and binds nothing.\
> \- An exception excuses the policy it is bound to, not the action. When several policies trigger the same action on a finding, the action is suppressed only if every one of those policies is excepted.\
> \- \`assetGroupIds\` limits the exception to those asset groups. IDs that no longer exist are ignored; if none of them resolve, the exception never matches.\
> \
> \*\*Required role:\*\* Any role with Posture Policy Exceptions (\`posture\_policy\_exceptions\_edit\`) set to Edit, or Posture Policy Exceptions Approval (\`posture\_policy\_exceptions\_approval\`) set to Edit.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with the Cloud Posture add-on, together with the Application Security add-on. Alternatively, a Cloud Runtime Security license together with the Application Security add-on. Available on platform tenants only. Not available for Cortex XDR Prevent, Cortex XDR Pro per GB, or Cortex XDR Pro per TB.

[/only]

[only CLOUD]

> A policy exception excludes the findings that match its conditions from the policies it is bound to, so those findings no longer trigger the policy actions. \
> \
> Creates a policy exception. The \`name\` must be unique, \`description\` is required, and \`conditions\` must contain at least one condition that includes a Finding Type. Use \`bindings\` to bind the exception globally to all policies of a policy type (\`GLOBAL\`) or to specific policies (\`SPECIFIC\`); each policy type can appear once.\
> \
> The status of the new exception depends on the caller's permissions:\
> \
> \- If the caller has the \`posture\_policy\_exceptions\_approval\` permission or is an administrator, the exception is created as \`APPROVED\` and takes effect immediately.\
> \- Otherwise, the exception is created as \`PENDING\_APPROVAL\` and has no effect until it is approved.\
> \
> \*\*Limitations:\*\*\
> \- A \`SPECIFIC\` binding is not checked against existing policies. An unknown policy ID is accepted and binds nothing.\
> \- An exception excuses the policy it is bound to, not the action. When several policies trigger the same action on a finding, the action is suppressed only if every one of those policies is excepted.\
> \- \`assetGroupIds\` limits the exception to those asset groups. IDs that no longer exist are ignored; if none of them resolve, the exception never matches.\
> \
> \*\*Required role:\*\* Any role with Posture Policy Exceptions (\`posture\_policy\_exceptions\_edit\`) set to Edit, or Posture Policy Exceptions Approval (\`posture\_policy\_exceptions\_approval\`) set to Edit.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Policy Exceptions`

**POST** `/public_api/appsec/v1/policies/exceptions` (CreatePolicyException)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): The policy exception to create.:
- `CreatePolicyExceptionRequest`
Responses:
- 201: Created. The new policy exception.
  - `PolicyException`
- 401: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
- 422: Unprocessable Entity. The request body failed validation.
  - oneOf:
    - `ValidationErrorResponse`
    - `PolicyExceptionValidationErrorResponse`

Schemas:
- `CreatePolicyExceptionRequest` (object): Request body to create a policy exception.
  - Request body to create a policy exception.
  - `assetGroupIds` (array of number double): IDs of the asset groups the exception is limited to. When empty, the exception is not limited to asset groups.
  - `bindings` (array of `PolicyExceptionBinding`, required): The policies that the exception applies to, one binding per policy type.
  - `conditions` (array of `CortexCondition`, required): Conditions that select the findings to exclude. Each condition must include a `Finding Type` field.
  - `dateExpires` (string): Date and time the exception expires. It must be in the future.
  - `description` (string, required, maxLength 2000): Description of the exception, at most 2000 characters.
  - `name` (string, required, maxLength 200): Name of the exception. It must be unique and at most 200 characters.
  - `reasonCategory` (required): Reason for the exception.
    - allOf:
      - `PolicyExceptionReasonCategory`
    - (): Reason for the exception.
  - `reviewReason` (string): Reason recorded with the review when the exception is approved at creation.
- `PolicyException` (object): A policy exception.
  - A policy exception.
  - `assetGroupIds` (array of number double, required): IDs of the asset groups the exception is limited to. When empty, the exception is not limited to asset groups.
  - `bindings` (array of `PolicyExceptionBinding`, required): The policies that the exception applies to, one binding per policy type.
  - `conditions` (array of `CortexCondition`, required): Conditions that select the findings to exclude. Each condition must include a `Finding Type` field.
  - `createdBy` (string, required): User or API key that created the exception.
  - `dateCreated` (string date-time, required): Date and time the exception was created.
  - `dateExpires` (string date-time): Date and time the exception expires.
  - `dateModified` (string date-time, required): Date and time the exception was last modified.
  - `dateReviewed` (string date-time): Date and time of the last review.
  - `description` (string): Description of the exception, at most 2000 characters.
  - `id` (string, required): Unique identifier (UUID) of the exception.
  - `modifiedBy` (string): User or API key that last modified the exception.
  - `name` (string, required): Name of the exception. It must be unique and at most 200 characters.
  - `reasonCategory` (required): Reason for the exception.
    - allOf:
      - `PolicyExceptionReasonCategory`
    - (): Reason for the exception.
  - `reviewReason` (string): Optional approval note. Saved only if the exception is approved when it's created, which happens when the caller has the `posture_policy_exceptions_approval` permission or is an administrator. Otherwise this value is ignored.
  - `reviewedBy` (string): User or API key that last approved or rejected the exception.
  - `status` (required): Review status of the exception.
    - allOf:
      - `PolicyExceptionStatus`
    - (): Review status of the exception.
  - `userSbac` (array of number double, required): Asset group IDs that scope the caller's access when the exception was saved. `-1` means all asset groups.
- `ValidationErrorResponse` (object): Error returned when the request does not match the schema.
  - Error returned when the request does not match the schema.
  - `details` (object, required): The failed fields. Each key is the path of a field, and each value has the validation `message` and the rejected `value`.
    - (any key: object)
      - `message` (string)
      - `value` ()
  - `errorCode` (string, required, enum: ValidateError): Always `ValidateError`.
  - `message` (string, required): Always `Validation Failed`.
- `PolicyExceptionValidationErrorResponse` (object): Error returned when a policy exception breaks a field rule.
  - Error returned when a policy exception breaks a field rule.
  - `details` (string, required): JSON-encoded array of objects with the `field` and the `message` of each failed rule.
  - `errorCode` (string, required, enum: PolicyExceptionValidationError): Always `PolicyExceptionValidationError`.
  - `message` (string, required): Summary of the failed rules.
- `ConditionOperators` (string, enum: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, CONTAINS, CONTAINS_IN_LIST, EQ, GT, GTE, IN, JSON_WILDCARD, JSON_WILDCARD_NOT, LTE, LT, NCONTAINS, NEQ, NIN, NOT_CONTAINS_IN_LIST, RANGE, RELATIVE_TIMESTAMP, STARTS_WITH, WILDCARD, WILDCARD_NOT, withinGracePeriod): Condition operator for this filter.
  - (string, enum: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, CONTAINS, CONTAINS_IN_LIST, EQ, GT, GTE, IN, JSON_WILDCARD, JSON_WILDCARD_NOT, LTE, LT, NCONTAINS, NEQ, NIN, NOT_CONTAINS_IN_LIST, RANGE, RELATIVE_TIMESTAMP, STARTS_WITH, WILDCARD, WILDCARD_NOT, withinGracePeriod): Condition operator for this filter.
- `ConditionValue` (object): A structured condition value used for range queries or key-value pair matching.
  - A structured condition value used for range queries or key-value pair matching.
  - `from` (number double): The lower bound of a range query.
  - `key` (string): The key for key-value pair matching.
  - `to` (number double): The upper bound of a range query.
  - `value` (string): The value for key-value pair matching.
- `CortexCondition` (object): Condition or scope filter for the policy.
  - Condition or scope filter for the policy.
  - `AND` (array of `CortexCondition`)
  - `OR` (array of `CortexCondition`)
  - `SEARCH_FIELD` (string): Field the condition filter matches.
  - `SEARCH_TYPE` (`ConditionOperators`)
  - `SEARCH_VALUE` (): The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
    - anyOf:
      - (boolean)
      - `ConditionValue`
      - (number double)
      - (string)
    - (): The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
- `PolicyExceptionBinding` (object): Binds an exception to the policies of one policy type. A policy type can appear only once in `bindings`.
  - Binds an exception to the policies of one policy type. A policy type can appear only once in `bindings`.
  - `mode` (required): `GLOBAL` binds the exception to all policies of the type. `SPECIFIC` binds it to the policies in `policies`.
    - allOf:
      - `PolicyExceptionBindingType`
    - (): `GLOBAL` binds the exception to all policies of the type. `SPECIFIC` binds it to the policies in `policies`.
  - `policies` (array of `PolicyExceptionPolicyRef`): The policies to bind the exception to. Used with the `SPECIFIC` mode. The policy IDs are not validated.
  - `policyType` (required): Type of policy the binding applies to. Use `appsec` for Application Security policies.
    - anyOf:
      - `PolicyExceptionPolicyType`
      - (string)
    - (): Type of policy the binding applies to. Use `appsec` for Application Security policies.
- `PolicyExceptionBindingType` (string, enum: GLOBAL, SPECIFIC): How an exception is bound to policies of a policy type. - `GLOBAL` — The exception applies to all policies of the policy type. - `SPECIFIC` — The exception applies only to the policies listed in `policies`.
  - (string, enum: GLOBAL, SPECIFIC): How an exception is bound to policies of a policy type. - `GLOBAL` — The exception applies to all policies of the policy type. - `SPECIFIC` — The exception applies only to the policies listed in `policies`.
- `PolicyExceptionPolicyRef` (object): Reference to a policy that an exception is bound to.
  - Reference to a policy that an exception is bound to.
  - `policyId` (string, required): ID of the policy.
  - `policyName` (string, required): Name of the policy.
- `PolicyExceptionPolicyType` (string, enum: appsec, cloud_workload, cloud_security, vulnerability_management): Type of policy that an exception can be bound to. Application Security exceptions use `appsec`. Only `appsec` exceptions are applied during scans. - `appsec` — Application Security policies. - `cloud_workload` — Cloud workload policies. - `cloud_security` — Cloud security policies. - `vulnerability_management` — Vulnerability management policies.
  - (string, enum: appsec, cloud_workload, cloud_security, vulnerability_management): Type of policy that an exception can be bound to. Application Security exceptions use `appsec`. Only `appsec` exceptions are applied during scans. - `appsec` — Application Security policies. - `cloud_workload` — Cloud workload policies. - `cloud_security` — Cloud security policies. - `vulnerability_management` — Vulnerability management policies.
- `PolicyExceptionReasonCategory` (string, enum: RISK_ACCEPTED, VENDOR_DEPENDENCY, PLANNED_REMEDIATION, COMPENSATING_CONTROL, FALSE_POSITIVE, OTHER): Reason for the exception. - `RISK_ACCEPTED` — The organization accepts the risk. - `VENDOR_DEPENDENCY` — The risk depends on a vendor fix. - `PLANNED_REMEDIATION` — The finding will be fixed as planned. - `COMPENSATING_CONTROL` — Another control mitigates the risk. - `FALSE_POSITIVE` — The finding is not a real issue. - `OTHER` — Another reason.
  - (string, enum: RISK_ACCEPTED, VENDOR_DEPENDENCY, PLANNED_REMEDIATION, COMPENSATING_CONTROL, FALSE_POSITIVE, OTHER): Reason for the exception. - `RISK_ACCEPTED` — The organization accepts the risk. - `VENDOR_DEPENDENCY` — The risk depends on a vendor fix. - `PLANNED_REMEDIATION` — The finding will be fixed as planned. - `COMPENSATING_CONTROL` — Another control mitigates the risk. - `FALSE_POSITIVE` — The finding is not a real issue. - `OTHER` — Another reason.
- `PolicyExceptionStatus` (string, enum: PENDING_APPROVAL, APPROVED, REJECTED): Review status of a policy exception. - `PENDING_APPROVAL` — Waiting for review. The exception has no effect yet. - `APPROVED` — Approved. The exception is in effect. - `REJECTED` — Rejected. The exception has no effect.
  - (string, enum: PENDING_APPROVAL, APPROVED, REJECTED): Review status of a policy exception. - `PENDING_APPROVAL` — Waiting for review. The exception has no effect yet. - `APPROVED` — Approved. The exception is in effect. - `REJECTED` — Rejected. The exception has no effect.

## Delete a policy exception

[only XSIAM]

> Permanently deletes the policy exception. This action can't be undone. The exception is also removed from every policy it was bound to.\
> \
> \*\*Required role:\*\* Any role with Posture Policy Exceptions (\`posture\_policy\_exceptions\_edit\`) set to Edit, or Posture Policy Exceptions Approval (\`posture\_policy\_exceptions\_approval\`) set to Edit.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.

[/only]

[only XDR]

> Permanently deletes the policy exception. This action can't be undone. The exception is also removed from every policy it was bound to.\
> \
> \*\*Required role:\*\* Any role with Posture Policy Exceptions (\`posture\_policy\_exceptions\_edit\`) set to Edit, or Posture Policy Exceptions Approval (\`posture\_policy\_exceptions\_approval\`) set to Edit.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with the Cloud Posture add-on, together with the Application Security add-on. Alternatively, a Cloud Runtime Security license together with the Application Security add-on. Available on platform tenants only. Not available for Cortex XDR Prevent, Cortex XDR Pro per GB, or Cortex XDR Pro per TB.

[/only]

[only CLOUD]

> Permanently deletes the policy exception. This action can't be undone. The exception is also removed from every policy it was bound to.\
> \
> \*\*Required role:\*\* Any role with Posture Policy Exceptions (\`posture\_policy\_exceptions\_edit\`) set to Edit, or Posture Policy Exceptions Approval (\`posture\_policy\_exceptions\_approval\`) set to Edit.\
> \
> \*\*Required license\*\*: Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Policy Exceptions`

**DELETE** `/public_api/appsec/v1/policies/exceptions/{id}` (DeletePolicyException)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `id` (string uuid, required): Unique identifier (UUID) of the policy exception. You can retrieve this value from the `id` field in the response of the **List all policy exceptions** endpoint.
Responses:
- 204: No Content. The policy exception was deleted. The response has no body.
- 401: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
- 404: Not Found. No policy exception exists with the specified ID.
  - `ErrorResponse`

Schemas:
- `ErrorResponse` (object): Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
  - Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
  - `errorCode` (string, required, not enum: ValidateError, PolicyExceptionValidationError): Error type, for example `BadParamsError`, `ForbiddenError`, `NotFoundError` or `ConflictError`.
  - `message` (string, required): Description of the error.

## Update a policy exception

[only XSIAM]

> Updates a policy exception. Send only the fields you want to change; omitted fields keep their current values. To remove the expiry date, send \`dateExpires: null\`.\
> \
> Any user with the \`posture\_policy\_exceptions\_edit\` permission can edit an exception in \`PENDING\_APPROVAL\` status. Editing an exception in \`APPROVED\` or \`REJECTED\` status requires the \`posture\_policy\_exceptions\_approval\` permission. Editing an exception doesn't change its status. The name must stay unique.\
> \
> \*\*Required role:\*\* Any role with Posture Policy Exceptions (\`posture\_policy\_exceptions\_edit\`) set to Edit, or Posture Policy Exceptions Approval (\`posture\_policy\_exceptions\_approval\`) set to Edit.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.

[/only]

[only XDR]

> Updates a policy exception. Send only the fields you want to change; omitted fields keep their current values. To remove the expiry date, send \`dateExpires: null\`.\
> \
>  Any user with the \`posture\_policy\_exceptions\_edit\` permission can edit an exception in \`PENDING\_APPROVAL\` status. Editing an exception in \`APPROVED\` or \`REJECTED\` status requires the \`posture\_policy\_exceptions\_approval\` permission. Editing an exception doesn't change its status. The name must stay unique.\
> \
> \*\*Required role:\*\* Any role with Posture Policy Exceptions (\`posture\_policy\_exceptions\_edit\`) set to Edit, or Posture Policy Exceptions Approval (\`posture\_policy\_exceptions\_approval\`) set to Edit.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with the Cloud Posture add-on, together with the Application Security add-on. Alternatively, a Cloud Runtime Security license together with the Application Security add-on. Available on platform tenants only. Not available for Cortex XDR Prevent, Cortex XDR Pro per GB, or Cortex XDR Pro per TB.

[/only]

[only CLOUD]

> Updates a policy exception. Send only the fields you want to change; omitted fields keep their current values. To remove the expiry date, send \`dateExpires: null\`.\
> \
> Any user with the \`posture\_policy\_exceptions\_edit\` permission can edit an exception in \`PENDING\_APPROVAL\` status. Editing an exception in \`APPROVED\` or \`REJECTED\` status requires the \`posture\_policy\_exceptions\_approval\` permission. Editing an exception doesn't change its status. The name must stay unique.\
> \
> \*\*Required role:\*\* Any role with Posture Policy Exceptions (\`posture\_policy\_exceptions\_edit\`) set to Edit, or Posture Policy Exceptions Approval (\`posture\_policy\_exceptions\_approval\`) set to Edit.\
> \
> \> #### Required license:\
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Policy Exceptions`

[only XSIAM CLOUD]

**PATCH** `/public_api/appsec/v1/policies/exceptions/{id}` (UpdatePolicyException)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `id` (string uuid, required): Unique identifier (UUID) of the policy exception. You can retrieve this value from the `id` field in the response of the **List all policy exceptions** endpoint.
Request body (application/json, required): The fields to change.:
- `UpdatePolicyExceptionRequest`
Responses:
- 200: OK. The updated policy exception.
  - `PolicyException`
- 401: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
- 403: Forbidden. The exception is `APPROVED` or `REJECTED` and the API key lacks the policy exception approval permission.
  - `ErrorResponse`
- 404: Not Found. No policy exception exists with the specified ID.
  - `ErrorResponse`
- 422: Unprocessable Entity. The request body failed validation.
  - oneOf:
    - `ValidationErrorResponse`
    - `PolicyExceptionValidationErrorResponse`

[/only]

[only XDR]

**PATCH** `/public_api/appsec/v1/policies/exceptions/{id}` (UpdatePolicyException)
Updates a policy exception. Send only the fields you want to change; omitted fields keep their current values. To remove the expiry date, send `dateExpires: null`. Any user with the `posture_policy_exceptions_edit` permission can edit an exception in `PENDING_APPROVAL` status. Editing an exception in `APPROVED` or `REJECTED` status requires the `posture_policy_exceptions_approval` permission. Editing an exception doesn't change its status. The name must stay unique. **Required role:** Any role with Posture Policy Exceptions (`posture_policy_exceptions_edit`) set to Edit, or Posture Policy Exceptions Approval (`posture_policy_exceptions_approval`) set to Edit. **Required license:** Cortex XDR Pro per Endpoint with the Cloud Posture add-on, together with the Application Security add-on. Alternatively, a Cloud Runtime Security license together with the Application Security add-on. Available on platform tenants only. Not available for Cortex XDR Prevent, Cortex XDR Pro per GB, or Cortex XDR Pro per TB.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `id` (string uuid, required): Unique identifier (UUID) of the policy exception. You can retrieve this value from the `id` field in the response of the **List all policy exceptions** endpoint.
Request body (application/json, required): The fields to change.:
- `UpdatePolicyExceptionRequest`
Responses:
- 200: OK. The updated policy exception.
  - `PolicyException`
- 401: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
- 403: Forbidden. The exception is `APPROVED` or `REJECTED` and the API key lacks the policy exception approval permission.
  - `ErrorResponse`
- 404: Not Found. No policy exception exists with the specified ID.
  - `ErrorResponse`
- 422: Unprocessable Entity. The request body failed validation.
  - oneOf:
    - `ValidationErrorResponse`
    - `PolicyExceptionValidationErrorResponse`

[/only]

Schemas:
- `UpdatePolicyExceptionRequest` (object): Request body to update a policy exception. All fields are optional; omitted fields keep their current values.
  - Request body to update a policy exception. All fields are optional; omitted fields keep their current values.
  - `assetGroupIds` (array of number double): IDs of the asset groups the exception is limited to. When empty, the exception is not limited to asset groups.
  - `bindings` (array of `PolicyExceptionBinding`): The policies that the exception applies to, one binding per policy type.
  - `conditions` (array of `CortexCondition`): Conditions that select the findings to exclude. Each condition must include a `Finding Type` field.
  - `dateExpires` (string): Date and time the exception expires. It must be in the future. Set to `null` to remove the expiry date.
  - `description` (string, maxLength 2000): Description of the exception, at most 2000 characters.
  - `name` (string, maxLength 200): Name of the exception. It must be unique and at most 200 characters.
  - `reasonCategory` (): Reason for the exception.
    - allOf:
      - `PolicyExceptionReasonCategory`
    - (): Reason for the exception.
- `PolicyException` (object): A policy exception.
  - A policy exception.
  - `assetGroupIds` (array of number double, required): IDs of the asset groups the exception is limited to. When empty, the exception is not limited to asset groups.
  - `bindings` (array of `PolicyExceptionBinding`, required): The policies that the exception applies to, one binding per policy type.
  - `conditions` (array of `CortexCondition`, required): Conditions that select the findings to exclude. Each condition must include a `Finding Type` field.
  - `createdBy` (string, required): User or API key that created the exception.
  - `dateCreated` (string date-time, required): Date and time the exception was created.
  - `dateExpires` (string date-time): Date and time the exception expires.
  - `dateModified` (string date-time, required): Date and time the exception was last modified.
  - `dateReviewed` (string date-time): Date and time of the last review.
  - `description` (string): Description of the exception, at most 2000 characters.
  - `id` (string, required): Unique identifier (UUID) of the exception.
  - `modifiedBy` (string): User or API key that last modified the exception.
  - `name` (string, required): Name of the exception. It must be unique and at most 200 characters.
  - `reasonCategory` (required): Reason for the exception.
    - allOf:
      - `PolicyExceptionReasonCategory`
    - (): Reason for the exception.
  - `reviewReason` (string): Optional approval note. Saved only if the exception is approved when it's created, which happens when the caller has the `posture_policy_exceptions_approval` permission or is an administrator. Otherwise this value is ignored.
  - `reviewedBy` (string): User or API key that last approved or rejected the exception.
  - `status` (required): Review status of the exception.
    - allOf:
      - `PolicyExceptionStatus`
    - (): Review status of the exception.
  - `userSbac` (array of number double, required): Asset group IDs that scope the caller's access when the exception was saved. `-1` means all asset groups.
- `ErrorResponse` (object): Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
  - Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
  - `errorCode` (string, required, not enum: ValidateError, PolicyExceptionValidationError): Error type, for example `BadParamsError`, `ForbiddenError`, `NotFoundError` or `ConflictError`.
  - `message` (string, required): Description of the error.
- `ValidationErrorResponse` (object): Error returned when the request does not match the schema.
  - Error returned when the request does not match the schema.
  - `details` (object, required): The failed fields. Each key is the path of a field, and each value has the validation `message` and the rejected `value`.
    - (any key: object)
      - `message` (string)
      - `value` ()
  - `errorCode` (string, required, enum: ValidateError): Always `ValidateError`.
  - `message` (string, required): Always `Validation Failed`.
- `PolicyExceptionValidationErrorResponse` (object): Error returned when a policy exception breaks a field rule.
  - Error returned when a policy exception breaks a field rule.
  - `details` (string, required): JSON-encoded array of objects with the `field` and the `message` of each failed rule.
  - `errorCode` (string, required, enum: PolicyExceptionValidationError): Always `PolicyExceptionValidationError`.
  - `message` (string, required): Summary of the failed rules.
- `ConditionOperators` (string, enum: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, CONTAINS, CONTAINS_IN_LIST, EQ, GT, GTE, IN, JSON_WILDCARD, JSON_WILDCARD_NOT, LTE, LT, NCONTAINS, NEQ, NIN, NOT_CONTAINS_IN_LIST, RANGE, RELATIVE_TIMESTAMP, STARTS_WITH, WILDCARD, WILDCARD_NOT, withinGracePeriod): Condition operator for this filter.
  - (string, enum: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, CONTAINS, CONTAINS_IN_LIST, EQ, GT, GTE, IN, JSON_WILDCARD, JSON_WILDCARD_NOT, LTE, LT, NCONTAINS, NEQ, NIN, NOT_CONTAINS_IN_LIST, RANGE, RELATIVE_TIMESTAMP, STARTS_WITH, WILDCARD, WILDCARD_NOT, withinGracePeriod): Condition operator for this filter.
- `ConditionValue` (object): A structured condition value used for range queries or key-value pair matching.
  - A structured condition value used for range queries or key-value pair matching.
  - `from` (number double): The lower bound of a range query.
  - `key` (string): The key for key-value pair matching.
  - `to` (number double): The upper bound of a range query.
  - `value` (string): The value for key-value pair matching.
- `CortexCondition` (object): Condition or scope filter for the policy.
  - Condition or scope filter for the policy.
  - `AND` (array of `CortexCondition`)
  - `OR` (array of `CortexCondition`)
  - `SEARCH_FIELD` (string): Field the condition filter matches.
  - `SEARCH_TYPE` (`ConditionOperators`)
  - `SEARCH_VALUE` (): The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
    - anyOf:
      - (boolean)
      - `ConditionValue`
      - (number double)
      - (string)
    - (): The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
- `PolicyExceptionBinding` (object): Binds an exception to the policies of one policy type. A policy type can appear only once in `bindings`.
  - Binds an exception to the policies of one policy type. A policy type can appear only once in `bindings`.
  - `mode` (required): `GLOBAL` binds the exception to all policies of the type. `SPECIFIC` binds it to the policies in `policies`.
    - allOf:
      - `PolicyExceptionBindingType`
    - (): `GLOBAL` binds the exception to all policies of the type. `SPECIFIC` binds it to the policies in `policies`.
  - `policies` (array of `PolicyExceptionPolicyRef`): The policies to bind the exception to. Used with the `SPECIFIC` mode. The policy IDs are not validated.
  - `policyType` (required): Type of policy the binding applies to. Use `appsec` for Application Security policies.
    - anyOf:
      - `PolicyExceptionPolicyType`
      - (string)
    - (): Type of policy the binding applies to. Use `appsec` for Application Security policies.
- `PolicyExceptionBindingType` (string, enum: GLOBAL, SPECIFIC): How an exception is bound to policies of a policy type. - `GLOBAL` — The exception applies to all policies of the policy type. - `SPECIFIC` — The exception applies only to the policies listed in `policies`.
  - (string, enum: GLOBAL, SPECIFIC): How an exception is bound to policies of a policy type. - `GLOBAL` — The exception applies to all policies of the policy type. - `SPECIFIC` — The exception applies only to the policies listed in `policies`.
- `PolicyExceptionPolicyRef` (object): Reference to a policy that an exception is bound to.
  - Reference to a policy that an exception is bound to.
  - `policyId` (string, required): ID of the policy.
  - `policyName` (string, required): Name of the policy.
- `PolicyExceptionPolicyType` (string, enum: appsec, cloud_workload, cloud_security, vulnerability_management): Type of policy that an exception can be bound to. Application Security exceptions use `appsec`. Only `appsec` exceptions are applied during scans. - `appsec` — Application Security policies. - `cloud_workload` — Cloud workload policies. - `cloud_security` — Cloud security policies. - `vulnerability_management` — Vulnerability management policies.
  - (string, enum: appsec, cloud_workload, cloud_security, vulnerability_management): Type of policy that an exception can be bound to. Application Security exceptions use `appsec`. Only `appsec` exceptions are applied during scans. - `appsec` — Application Security policies. - `cloud_workload` — Cloud workload policies. - `cloud_security` — Cloud security policies. - `vulnerability_management` — Vulnerability management policies.
- `PolicyExceptionReasonCategory` (string, enum: RISK_ACCEPTED, VENDOR_DEPENDENCY, PLANNED_REMEDIATION, COMPENSATING_CONTROL, FALSE_POSITIVE, OTHER): Reason for the exception. - `RISK_ACCEPTED` — The organization accepts the risk. - `VENDOR_DEPENDENCY` — The risk depends on a vendor fix. - `PLANNED_REMEDIATION` — The finding will be fixed as planned. - `COMPENSATING_CONTROL` — Another control mitigates the risk. - `FALSE_POSITIVE` — The finding is not a real issue. - `OTHER` — Another reason.
  - (string, enum: RISK_ACCEPTED, VENDOR_DEPENDENCY, PLANNED_REMEDIATION, COMPENSATING_CONTROL, FALSE_POSITIVE, OTHER): Reason for the exception. - `RISK_ACCEPTED` — The organization accepts the risk. - `VENDOR_DEPENDENCY` — The risk depends on a vendor fix. - `PLANNED_REMEDIATION` — The finding will be fixed as planned. - `COMPENSATING_CONTROL` — Another control mitigates the risk. - `FALSE_POSITIVE` — The finding is not a real issue. - `OTHER` — Another reason.
- `PolicyExceptionStatus` (string, enum: PENDING_APPROVAL, APPROVED, REJECTED): Review status of a policy exception. - `PENDING_APPROVAL` — Waiting for review. The exception has no effect yet. - `APPROVED` — Approved. The exception is in effect. - `REJECTED` — Rejected. The exception has no effect.
  - (string, enum: PENDING_APPROVAL, APPROVED, REJECTED): Review status of a policy exception. - `PENDING_APPROVAL` — Waiting for review. The exception has no effect yet. - `APPROVED` — Approved. The exception is in effect. - `REJECTED` — Rejected. The exception has no effect.

## Approve or reject a policy exception

[only XSIAM]

> Reviews a policy exception by approving or rejecting it.\
> \
> Allowed transitions:\
> \- \`PENDING\_APPROVAL\` to \`APPROVED\` or \`REJECTED\`.\
> \- \`APPROVED\` to \`REJECTED\`.\
> \- \`REJECTED\` to \`APPROVED\`.\
> \
> Setting the status the exception already has returns \`409\`. A \`reason\` is required when you reject an exception and optional when you approve it. Exceptions created by a caller with the approval permission are approved at creation, so they don't need this call.\
> \
> \*\*Required role:\*\* Any role with Posture Policy Exceptions Approval (\`posture\_policy\_exceptions\_approval\`) set to Edit.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.

[/only]

[only XDR]

> Reviews a policy exception by approving or rejecting it.\
> \
> Allowed transitions:\
> \- \`PENDING\_APPROVAL\` to \`APPROVED\` or \`REJECTED\`.\
> \- \`APPROVED\` to \`REJECTED\`.\
> \- \`REJECTED\` to \`APPROVED\`.\
> \
> Setting the status the exception already has returns \`409\`. A \`reason\` is required when you reject an exception and optional when you approve it. Exceptions created by a caller with the approval permission are approved at creation, so they don't need this call.\
> \
> \*\*Required role:\*\* Any role with Posture Policy Exceptions Approval (\`posture\_policy\_exceptions\_approval\`) set to Edit.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with the Cloud Posture add-on, together with the Application Security add-on. Alternatively, a Cloud Runtime Security license together with the Application Security add-on. Available on platform tenants only. Not available for Cortex XDR Prevent, Cortex XDR Pro per GB, or Cortex XDR Pro per TB.

[/only]

[only CLOUD]

> Reviews a policy exception by approving or rejecting it.\
> \
> Allowed transitions:\
> \- \`PENDING\_APPROVAL\` to \`APPROVED\` or \`REJECTED\`.\
> \- \`APPROVED\` to \`REJECTED\`.\
> \- \`REJECTED\` to \`APPROVED\`.\
> \
> Setting the status the exception already has returns \`409\`. A \`reason\` is required when you reject an exception and optional when you approve it. Exceptions created by a caller with the approval permission are approved at creation, so they don't need this call.\
> \
> \*\*Required role:\*\* Any role with Posture Policy Exceptions Approval (\`posture\_policy\_exceptions\_approval\`) set to Edit.\
> \
> \> #### Required license:\
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Policy Exceptions`

**POST** `/public_api/appsec/v1/policies/exceptions/{id}/status` (UpdatePolicyExceptionStatus)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `id` (string uuid, required): Unique identifier (UUID) of the policy exception. You can retrieve this value from the `id` field in the response of the **List all policy exceptions** endpoint.
Request body (application/json, required): The new review status and, for a rejection, the reason.:
- `PolicyExceptionStatusRequest`
Responses:
- 204: No Content. The status was changed. The response has no body.
- 401: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
- 403: Forbidden. The API key lacks the policy exception approval permission.
  - `ErrorResponse`
- 404: Not Found. No policy exception exists with the specified ID.
  - `ErrorResponse`
- 409: Conflict. The exception is already in the requested status.
  - `ErrorResponse`
- 422: Unprocessable Entity. The request body failed validation.
  - oneOf:
    - `ValidationErrorResponse`
    - `PolicyExceptionValidationErrorResponse`

Schemas:
- `PolicyExceptionStatusRequest` (object): Request body to approve or reject a policy exception.
  - Request body to approve or reject a policy exception.
  - `reason` (string): Reason for the review. Required when `status` is `REJECTED`; optional otherwise.
  - `status` (required): New review status: `APPROVED` or `REJECTED`.
    - allOf:
      - `PolicyExceptionReviewStatus`
    - (): New review status: `APPROVED` or `REJECTED`.
- `ErrorResponse` (object): Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
  - Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
  - `errorCode` (string, required, not enum: ValidateError, PolicyExceptionValidationError): Error type, for example `BadParamsError`, `ForbiddenError`, `NotFoundError` or `ConflictError`.
  - `message` (string, required): Description of the error.
- `ValidationErrorResponse` (object): Error returned when the request does not match the schema.
  - Error returned when the request does not match the schema.
  - `details` (object, required): The failed fields. Each key is the path of a field, and each value has the validation `message` and the rejected `value`.
    - (any key: object)
      - `message` (string)
      - `value` ()
  - `errorCode` (string, required, enum: ValidateError): Always `ValidateError`.
  - `message` (string, required): Always `Validation Failed`.
- `PolicyExceptionValidationErrorResponse` (object): Error returned when a policy exception breaks a field rule.
  - Error returned when a policy exception breaks a field rule.
  - `details` (string, required): JSON-encoded array of objects with the `field` and the `message` of each failed rule.
  - `errorCode` (string, required, enum: PolicyExceptionValidationError): Always `PolicyExceptionValidationError`.
  - `message` (string, required): Summary of the failed rules.
- `PolicyExceptionReviewStatus` (): Status that a reviewer can set: `APPROVED` or `REJECTED`.
  - anyOf:
    - `PolicyExceptionStatus.Approved`
    - `PolicyExceptionStatus.Rejected`
  - (): Status that a reviewer can set: `APPROVED` or `REJECTED`.
- `PolicyExceptionStatus.Approved` (string, enum: APPROVED): The approved status. - `APPROVED` — Approved. The exception is in effect.
  - (string, enum: APPROVED): The approved status. - `APPROVED` — Approved. The exception is in effect.
- `PolicyExceptionStatus.Rejected` (string, enum: REJECTED): The rejected status. - `REJECTED` — Rejected. The exception has no effect.
  - (string, enum: REJECTED): The rejected status. - `REJECTED` — Rejected. The exception has no effect.
