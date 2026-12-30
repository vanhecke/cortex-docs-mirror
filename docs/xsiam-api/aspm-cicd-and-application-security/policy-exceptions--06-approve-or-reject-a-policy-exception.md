# Policy Exceptions

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Policy Exceptions
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/policy-exceptions
Part: 6 of 6
## Approve or reject a policy exception

> Reviews a policy exception by approving or rejecting it.\
> \
> Allowed transitions:\
> - `PENDING_APPROVAL` to `APPROVED` or `REJECTED`.\
> - `APPROVED` to `REJECTED`.\
> - `REJECTED` to `APPROVED`.\
> \
> Setting the status the exception already has returns `409`. A `reason` is required when you reject an exception and optional when you approve it. Exceptions created by a caller with the approval permission are approved at creation, so they don't need this call.\
> \
> **Required role:** Any role with Posture Policy Exceptions Approval (`posture_policy_exceptions_approval`) set to Edit.\
> \
> **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.

```yaml
security: []
paths:
  "/public_api/appsec/v1/policies/exceptions/{id}/status":
    post:
      operationId: UpdatePolicyExceptionStatus
      summary: Approve or reject a policy exception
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
        Reviews a policy exception by approving or rejecting it.

        Allowed transitions:
        - `PENDING_APPROVAL` to `APPROVED` or `REJECTED`.
        - `APPROVED` to `REJECTED`.
        - `REJECTED` to `APPROVED`.

        Setting the status the exception already has returns `409`. A `reason` is required when you reject an exception and optional when you approve it. Exceptions created by a caller with the approval permission are approved at creation, so they don't need this call.

        **Required role:** Any role with Posture Policy Exceptions Approval (`posture_policy_exceptions_approval`) set to Edit.

        **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.
      requestBody:
        required: true
        description: The new review status and, for a rejection, the reason.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/PolicyExceptionStatusRequest"
      responses:
        '204':
          description: No Content. The status was changed. The response has no body.
        '401':
          description: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
        '403':
          description: Forbidden. The API key lacks the policy exception approval permission.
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
        '409':
          description: Conflict. The exception is already in the requested status.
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
