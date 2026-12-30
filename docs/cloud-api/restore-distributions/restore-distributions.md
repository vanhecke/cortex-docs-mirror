# Restore Distributions

Path: Cortex Cloud APIs > Restore Distributions
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/restore-distributions/restore-distributions
Server: https://api-yourfqdn
API version: Cortex Cloud
Restore a previously deleted agent installation package by its distribution ID.

## Restore a deleted agent installation package

> Restores a previously deleted agent installation package (distribution), re-enabling agent registration for agents that reference it.\
> \
> A distribution can be deleted via the Delete agent installation packages API or from the **Agent Installations** screen in Cortex Cloud. Restoring the distribution re-enables agent registration.\
> \
> If the distribution is already in an active (non-deleted) state, the API returns a message indicating it is already restored rather than returning an error.\
> \
> **Required license:** Cortex Cloud Runtime Security. In Cortex Cloud Posture Security, you need the Cortex Cloud Runtime Security add-on.

```yaml
security:
- ApiKeyAuth: []
  ApiKeyIdAuth: []
components:
  securitySchemes:
    ApiKeyAuth:
      type: apiKey
      in: header
      name: Authorization
      description: API key for authenticating requests. Pass the API key in the `Authorization` header.
    ApiKeyIdAuth:
      type: apiKey
      in: header
      name: x-xdr-auth-id
      description: API key ID for authenticating requests. Pass the API key ID in the `x-xdr-auth-id` header.
  schemas:
    RestoreDistributionRequest:
      type: object
      description: Request body for restoring a deleted distribution.
      required:
      - request_data
      properties:
        request_data:
          type: object
          description: Container for the restore request parameters.
          required:
          - distribution_id
          properties:
            distribution_id:
              type: string
              description: The unique identifier of the distribution to restore. You can find this ID in the [Create distributions](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/endpoint-management#post-public_api-v1-distributions-create) API response, the [Get distributions](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/endpoint-management#post-public_api-v1-distributions-get_distributions) API response, or in the **Agent Installations** screen in Cortex Cloud.
              minLength: 1
    RestoreDistributionResponse:
      type: object
      description: Response returned after a restore operation is processed.
      properties:
        reply:
          type: string
          description: A human-readable message describing the outcome of the restore operation. Returns `"Successfully restored distribution <id>"` when the distribution was restored, or `"Distribution <id> is already restored"` when the distribution was already in an active state.
    ErrorResponse:
      type: object
      description: Standard error response returned when the request cannot be processed.
      properties:
        reply:
          type: object
          description: Error details.
          properties:
            err_code:
              type: integer
              description: HTTP status code of the error.
            err_msg:
              type: string
              description: Human-readable description of the error.
            err_extra:
              type: string
              description: Additional context or diagnostic information about the error.
paths:
  "/public_api/v1/distributions/restore":
    post:
      operationId: restoreDistribution
      summary: Restore a deleted agent installation package
      description: |-
        Restores a previously deleted agent installation package (distribution), re-enabling agent registration for agents that reference it.

        A distribution can be deleted via the [Delete agent installation packages](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/endpoint-management#post-public_api-v1-distributions-delete) API or from the **Agent Installations** screen in Cortex Cloud. Restoring the distribution re-enables agent registration.

        If the distribution is already in an active (non-deleted) state, the API returns a message indicating it is already restored rather than returning an error.

        **Required license:** Cortex Cloud Runtime Security. In Cortex Cloud Posture Security, you need the Cortex Cloud Runtime Security add-on.
      tags:
      - RestoreDistributions
      parameters:
      - name: Authorization
        in: header
        description: API key for authentication.
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: API key ID for authentication.
        required: true
        schema:
          type: string
      requestBody:
        required: true
        description: Request body containing the distribution ID to restore.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/RestoreDistributionRequest"
      responses:
        '200':
          description: The restore operation was processed. The `reply` field contains a message indicating whether the distribution was successfully restored or was already in an active state.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/RestoreDistributionResponse"
        '400':
          description: Bad request. The `distribution_id` is missing or malformed.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '401':
          description: Unauthorized. The API key or key ID is missing or invalid.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '403':
          description: Forbidden. The API key does not have permission to restore distributions.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '404':
          description: Not found. No distribution exists with the specified `distribution_id`.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '500':
          description: Internal server error. An unexpected error occurred while processing the restore request.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
```
