# Restore Distributions
Applies to: XSIAM XDR CLOUD
src: xsiam-api/restore-distributions/restore-distributions, xdr-api/restore-distributions/restore-distributions, cortex-cloud-api/restore-distributions/restore-distributions

Restore a previously deleted agent installation package by its distribution ID.

## Restore a deleted agent installation package

[only XSIAM]

> Restores a previously deleted agent installation package (distribution), re-enabling agent registration for agents that reference it.\
> \
> A distribution can be deleted via the \[Delete agent installation packages]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public\_api-v1-distributions-delete) API or from the \*\*Agent Installations\*\* screen in Cortex XSIAM. Restoring the distribution re-enables agent registration.\
> \
> If the distribution is already in an active (non-deleted) state, the API returns a message indicating it is already restored rather than returning an error.\
> \
> \*\*Required license:\*\* Cortex XSIAM.

[/only]

[only XDR]

> Restores a previously deleted agent installation package (distribution), re-enabling agent registration for agents that reference it.\
> \
> A distribution can be deleted via the \[Delete agent installation packages]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/endpoint-management#post-public\_api-v1-distributions-delete) API or from the \*\*Agent Installations\*\* screen in Cortex XDR. Restoring the distribution re-enables agent registration.\
> \
> If the distribution is already in an active (non-deleted) state, the API returns a message indicating it is already restored rather than returning an error.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Restores a previously deleted agent installation package (distribution), re-enabling agent registration for agents that reference it.\
> \
> A distribution can be deleted via the \[Delete agent installation packages]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/endpoint-management#post-public\_api-v1-distributions-delete) API or from the \*\*Agent Installations\*\* screen in Cortex Cloud. Restoring the distribution re-enables agent registration.\
> \
> If the distribution is already in an active (non-deleted) state, the API returns a message indicating it is already restored rather than returning an error.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security. In Cortex Cloud Posture Security, you need the Cortex Cloud Runtime Security add-on.

[/only]

Server: `https://api-yourfqdn`

Authentication:
- `ApiKeyAuth` (type apiKey, in header, name Authorization): API key for authenticating requests. Pass the API key in the `Authorization` header.
- `ApiKeyIdAuth` (type apiKey, in header, name x-xdr-auth-id): API key ID for authenticating requests. Pass the API key ID in the `x-xdr-auth-id` header.

Tag `RestoreDistributions`

**POST** `/public_api/v1/distributions/restore` (restoreDistribution)
Headers: `Authorization` (string, required): API key for authentication.; `x-xdr-auth-id` (string, required): API key ID for authentication.
Request body (application/json, required): Request body containing the distribution ID to restore.:
- `RestoreDistributionRequest`
Responses:
- 200: The restore operation was processed. The `reply` field contains a message indicating whether the distribution was successfully restored or was already in an active state.
  - `RestoreDistributionResponse`
- 400: Bad request. The `distribution_id` is missing or malformed.
  - `ErrorResponse`
- 401: Unauthorized. The API key or key ID is missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have permission to restore distributions.
  - `ErrorResponse`
- 404: Not found. No distribution exists with the specified `distribution_id`.
  - `ErrorResponse`
- 500: Internal server error. An unexpected error occurred while processing the restore request.
  - `ErrorResponse`

Schemas:
- `RestoreDistributionRequest` (object): Request body for restoring a deleted distribution.
  - Request body for restoring a deleted distribution.
  - `request_data` (object, required): Container for the restore request parameters.
    - `distribution_id` (string, required, minLength 1): The unique identifier of the distribution to restore. You can find this ID in the [Create distributions](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-distributions-create) API response, the [Get distributions](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-distributions-get_distributions) API response, or in the **Agent Installations** screen in Cortex.
- `RestoreDistributionResponse` (object): Response returned after a restore operation is processed.
  - Response returned after a restore operation is processed.
  - `reply` (string): A human-readable message describing the outcome of the restore operation. Returns `"Successfully restored distribution <id>"` when the distribution was restored, or `"Distribution <id> is already restored"` when the distribution was already in an active state.
- `ErrorResponse` (object): Standard error response returned when the request cannot be processed.
  - Standard error response returned when the request cannot be processed.
  - `reply` (object): Error details.
    - `err_code` (integer): HTTP status code of the error.
    - `err_extra` (string): Additional context or diagnostic information about the error.
    - `err_msg` (string): Human-readable description of the error.
