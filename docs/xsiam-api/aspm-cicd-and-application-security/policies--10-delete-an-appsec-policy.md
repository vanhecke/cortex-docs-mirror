# Policies

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Policies
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/policies
Part: 10 of 10
## Delete an AppSec policy

> Deletes a custom policy. Out-of-the-box policies cannot be deleted.\
> \
> Open issues that matched only the deleted policy are auto-resolved on the next scan. The API returns a policy impact notice. To preview the effect without deleting the policy, set `estimateIssuesImpactOnly=true`.\
> \
> **Required role:** Any role with AppSec Policies (`app_sec_policies_edit`) set to Edit.\
> \
> **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.

```yaml
security: []
paths:
  "/public_api/appsec/v1/policies/{policyId}":
    delete:
      operationId: DeletePolicy
      responses:
        '200':
          description: OK. The policy was deleted, or the impact of deleting it was estimated. The body is a policy impact notice.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PolicyImpactNotice"
        '401':
          description: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
        '403':
          description: Forbidden. The policy is an out-of-the-box policy; only custom policies can be changed or deleted.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '422':
          description: Unprocessable Entity. The policy ID is unknown (or the policy is already deleted), or `estimateIssuesImpactOnly` is not a boolean.
          content:
            application/json:
              schema:
                oneOf:
                - "$ref": "#/components/schemas/ErrorResponse"
                - "$ref": "#/components/schemas/ValidationErrorResponse"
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
      - in: path
        name: policyId
        description: Unique identifier for the policy
        required: true
        schema:
          type: string
      - in: query
        name: estimateIssuesImpactOnly
        required: false
        schema:
          type: boolean
          default: false
        description: When `true`, the API only estimates the impact and returns a policy impact notice. The policy is **not** deleted. When `false` or omitted, the change is applied.
      summary: Delete an AppSec policy
      tags:
      - Policies
      description: |-
        Deletes a custom policy. Out-of-the-box policies cannot be deleted.

        Open issues that matched only the deleted policy are auto-resolved on the next scan. The API returns a policy impact notice. To preview the effect without deleting the policy, set `estimateIssuesImpactOnly=true`.

        **Required role:** Any role with AppSec Policies (`app_sec_policies_edit`) set to Edit.

        **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.
components:
  schemas:
    PolicyImpactNotice:
      properties:
        message:
          type: string
          description: Human-readable summary of the action and its effect on open issues. When `estimate_only` is `true` the message states that the policy was not changed.
        estimated_issues_count:
          type: number
          format: double
          nullable: true
          description: Estimated number of open issues that are affected. `null` when the number cannot be computed; the disable or delete still succeeds.
        estimate_only:
          type: boolean
          description: "`true` when the request was an estimate (`estimateIssuesImpactOnly=true`) and the policy was not changed; `false` when the change was applied."
      required:
      - message
      - estimated_issues_count
      - estimate_only
      type: object
      additionalProperties: false
      description: Describes what happens to open issues when a policy is disabled or deleted. Open issues that matched only that policy are auto-resolved on the next scan, unless they match another active policy.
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
```
