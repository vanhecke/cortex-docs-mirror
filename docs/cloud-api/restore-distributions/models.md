# Models

Path: Cortex Cloud APIs > Restore Distributions > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/restore-distributions/models
API version: Cortex Cloud
## The RestoreDistributionRequest object

```yaml
components:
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
```

## The RestoreDistributionResponse object

```yaml
components:
  schemas:
    RestoreDistributionResponse:
      type: object
      description: Response returned after a restore operation is processed.
      properties:
        reply:
          type: string
          description: A human-readable message describing the outcome of the restore operation. Returns `"Successfully restored distribution <id>"` when the distribution was restored, or `"Distribution <id> is already restored"` when the distribution was already in an active state.
```

## The ErrorResponse object

```yaml
components:
  schemas:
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
```
