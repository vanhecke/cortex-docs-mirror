# Policy Exceptions

Path: Cortex XDR 6.x APIs > ASPM, CICD and Application Security > Policy Exceptions
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/aspm-cicd-and-application-security/policy-exceptions
Part: 4 of 6
## Delete a policy exception

> Permanently deletes the policy exception. This action can't be undone. The exception is also removed from every policy it was bound to.\
> \
> **Required role:** Any role with Posture Policy Exceptions (`posture_policy_exceptions_edit`) set to Edit, or Posture Policy Exceptions Approval (`posture_policy_exceptions_approval`) set to Edit.\
> \
> **Required license:** Cortex XDR Pro per Endpoint with the Cloud Posture add-on, together with the Application Security add-on. Alternatively, a Cloud Runtime Security license together with the Application Security add-on. Available on platform tenants only. Not available for Cortex XDR Prevent, Cortex XDR Pro per GB, or Cortex XDR Pro per TB.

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

        **Required license:** Cortex XDR Pro per Endpoint with the Cloud Posture add-on, together with the Application Security add-on. Alternatively, a Cloud Runtime Security license together with the Application Security add-on. Available on platform tenants only. Not available for Cortex XDR Prevent, Cortex XDR Pro per GB, or Cortex XDR Pro per TB.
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

