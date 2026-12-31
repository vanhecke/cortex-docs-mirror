# Models
Applies to: XSIAM XDR CLOUD
src: xsiam-api/restore-distributions/models, xdr-api/restore-distributions/models, cortex-cloud-api/restore-distributions/models

## The RestoreDistributionRequest object

Schemas:
- `RestoreDistributionRequest` (object): Request body for restoring a deleted distribution.
  - Request body for restoring a deleted distribution.
  - `request_data` (object, required): Container for the restore request parameters.
    - `distribution_id` (string, required, minLength 1): The unique identifier of the distribution to restore. You can find this ID in the [Create distributions](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-distributions-create) API response, the [Get distributions](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-distributions-get_distributions) API response, or in the **Agent Installations** screen in Cortex.

## The RestoreDistributionResponse object

Schemas:
- `RestoreDistributionResponse` (object): Response returned after a restore operation is processed.
  - Response returned after a restore operation is processed.
  - `reply` (string): A human-readable message describing the outcome of the restore operation. Returns `"Successfully restored distribution <id>"` when the distribution was restored, or `"Distribution <id> is already restored"` when the distribution was already in an active state.

## The ErrorResponse object

Schemas:
- `ErrorResponse` (object): Standard error response returned when the request cannot be processed.
  - Standard error response returned when the request cannot be processed.
  - `reply` (object): Error details.
    - `err_code` (integer): HTTP status code of the error.
    - `err_extra` (string): Additional context or diagnostic information about the error.
    - `err_msg` (string): Human-readable description of the error.
