# Attestation Pipelines
Applies to: XSIAM XDR CLOUD
src: xsiam-api/aspm-cicd-and-application-security/attestation-pipelines, xdr-api/aspm-cicd-and-application-security/attestation-pipelines, cortex-cloud-api/aspm-cicd-and-application-security/attestation-pipelines

Run read-only lookups over pipeline signing data. Find out which pipelines perform artifact signing and which public keys verify a given pipeline.

## List pipelines that perform signing

[only XSIAM]

> Get the IDs of the pipelines that perform artifact signing. This endpoint tells you which pipelines sign, not what the signing outcome was. The response has no status field, and the request has no filter parameter.\
> \
> Results are ordered by \`pipelineId\`, which is unique and never changes. This keeps paging with \`limit\` and \`offset\` stable, so pages don't overlap or drop rows.\
> \
> A tenant with no signing pipelines returns \`{ "hasNext": false, "pipelines": \[] }\`.\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.

[/only]

[only XDR]

> Get the IDs of the pipelines that perform artifact signing. This endpoint tells you which pipelines sign, not what the signing outcome was. The response has no status field, and the request has no filter parameter.\
> \
> Results are ordered by \`pipelineId\`, which is unique and never changes. This keeps paging with \`limit\` and \`offset\` stable, so pages don't overlap or drop rows.\
> \
> A tenant with no signing pipelines returns \`{ "hasNext": false, "pipelines": \[] }\`.\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with either the Cortex XDR Cloud Posture add-on or the Cortex Cloud Runtime Security add-on, together with the Cortex XDR Application Security add-on. Not available for Cortex XDR Prevent or Cortex XDR Pro per GB.

[/only]

[only CLOUD]

> Get the IDs of the pipelines that perform artifact signing. This endpoint tells you which pipelines sign, not what the signing outcome was. The response has no status field, and the request has no filter parameter.\
> \
> Results are ordered by \`pipelineId\`, which is unique and never changes. This keeps paging with \`limit\` and \`offset\` stable, so pages don't overlap or drop rows.\
> \
> A tenant with no signing pipelines returns \`{ "hasNext": false, "pipelines": \[] }\`.\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Attestation pipelines`

**POST** `/public_api/appsec/v1/attestation/pipelines-with-signing` (PipelinesWithSigning)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Paging values. Send `{}` to accept the defaults.:
- `PipelinesWithSigningBody`
Responses:
- 200: A page of pipelines that perform signing.
  - anyOf:
    - `PipelinesWithSigningPage`
    - `AttestationErrorResponse`
- 401: Unauthorized - The request is unauthenticated. Pass the correct auth credentials.
  - `BillingErrorResponse`
- 403: Forbidden - Access to the resource is prohibited. Try with different auth credentials.
  - `BillingErrorResponse`

Schemas:
- `PipelinesWithSigningBody` (object): Request body for listing pipelines that perform signing. Both fields are optional. Send `{}` to accept the defaults.
  - Request body for listing pipelines that perform signing. Both fields are optional. Send `{}` to accept the defaults.
  - `limit` (number double): Maximum number of rows to return. Default: `50`.
  - `offset` (number double): Number of rows to skip, for paging. Default: `0`.
- `PipelinesWithSigningPage` (object): Page of pipelines that perform artifact signing.
  - Page of pipelines that perform artifact signing.
  - `hasNext` (boolean, required): Whether more results are available.
  - `nextPage` (`AttestationPageRef`)
  - `pipelines` (array of `PipelineWithSigningRow`, required): Pipelines that perform artifact signing, ordered by `pipelineId`. An empty array means that no pipelines in the tenant perform signing.
- `AttestationErrorResponse` (object): Response body returned for every expected error.
  - Response body returned for every expected error.
  - `errorMessage` (string, required): Human-readable description of the error.
  - `errorStatus` (`AttestationErrorStatus`, required)
- `BillingErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): The HTTP status code of the error.
    - `err_extra` (string): A detailed message explaining the cause of the error.
    - `err_msg` (string): A short description of the error type.
- `AttestationErrorStatus` (string, enum: PUBLIC_KEY_NOT_REGISTERED, PUBLIC_KEY_ALREADY_REGISTERED, UNSUPPORTED_PUBLIC_KEY_TYPE, INVALID_ROTATION_POLICY, BAD_ROTATION_UPDATE, INVALID_PRESIGNED_URL, INVALID_REQUEST_PARAMS, PIPELINE_NOT_FOUND, NETWORK_ISSUE, UNKNOWN_ERROR): Error code that identifies the type of failure. - `PUBLIC_KEY_NOT_REGISTERED` (404): The named key doesn't exist. - `PUBLIC_KEY_ALREADY_REGISTERED` (409): You tried to add a key with a name that's already taken. - `UNSUPPORTED_PUBLIC_KEY_TYPE` (400): The supplied key isn't a supported type. - `INVALID_ROTATION_POLICY` (400): The rotation policy isn't valid. - `BAD_ROTATION_UPDATE` (400): The rotation change isn't allowed. - `INVALID_PRESIGNED_URL` (400): A supplied presigned URL is malformed or doesn't use HTTPS. - `INVALID_REQUEST_PARAMS`: The request parameters aren't valid. - `PIPELINE_NOT_FOUND` (404): The pipeline ID doesn't exist. - `NETWORK_ISSUE` (500): A downstream call failed. - `UNKNOWN_ERROR` (500): An unclassified failure occurred.
  - (string, enum: PUBLIC_KEY_NOT_REGISTERED, PUBLIC_KEY_ALREADY_REGISTERED, UNSUPPORTED_PUBLIC_KEY_TYPE, INVALID_ROTATION_POLICY, BAD_ROTATION_UPDATE, INVALID_PRESIGNED_URL, INVALID_REQUEST_PARAMS, PIPELINE_NOT_FOUND, NETWORK_ISSUE, UNKNOWN_ERROR): Error code that identifies the type of failure. - `PUBLIC_KEY_NOT_REGISTERED` (404): The named key doesn't exist. - `PUBLIC_KEY_ALREADY_REGISTERED` (409): You tried to add a key with a name that's already taken. - `UNSUPPORTED_PUBLIC_KEY_TYPE` (400): The supplied key isn't a supported type. - `INVALID_ROTATION_POLICY` (400): The rotation policy isn't valid. - `BAD_ROTATION_UPDATE` (400): The rotation change isn't allowed. - `INVALID_PRESIGNED_URL` (400): A supplied presigned URL is malformed or doesn't use HTTPS. - `INVALID_REQUEST_PARAMS`: The request parameters aren't valid. - `PIPELINE_NOT_FOUND` (404): The pipeline ID doesn't exist. - `NETWORK_ISSUE` (500): A downstream call failed. - `UNKNOWN_ERROR` (500): An unclassified failure occurred.
- `AttestationPageRef` (object): Paging values to use to request the next page.
  - Paging values to use to request the next page.
  - `limit` (number double, required): Maximum number of rows to return in the next page.
  - `offset` (number double, required): Number of rows to skip to reach the next page.
- `PipelineWithSigningRow` (object): Pipeline that performs artifact signing.
  - Pipeline that performs artifact signing.
  - `filePath` (string): Path of the pipeline definition file in the repository. This field is absent for assets that don't have a file.
  - `pipelineId` (string, required): Asset ID of the pipeline. Pipeline IDs are opaque, case-sensitive, 64-character hex strings.
  - `pipelineName` (string, required): Name of the pipeline.
  - `provider` (string, required): CI/CD provider that runs the pipeline.
  - `repositoryName` (string): Name of the repository that contains the pipeline.

## List keys that verify a pipeline

[only XSIAM]

> Get the names of the public keys that verify a pipeline. The response never includes key material.\
> \
> Pipeline IDs are opaque, case-sensitive, 64-character hex strings, not \`org/repo/workflow\` names. To get valid IDs, list the pipelines that perform signing.\
> \
> A pipeline that exists but has never been signed returns a result with an empty \`keys\` array and a \`200\` status. This is a valid answer, not an error.\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.

[/only]

[only XDR]

> Get the names of the public keys that verify a pipeline. The response never includes key material.\
> \
> Pipeline IDs are opaque, case-sensitive, 64-character hex strings, not \`org/repo/workflow\` names. To get valid IDs, list the pipelines that perform signing.\
> \
> A pipeline that exists but has never been signed returns a result with an empty \`keys\` array and a \`200\` status. This is a valid answer, not an error.\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with either the Cortex XDR Cloud Posture add-on or the Cortex Cloud Runtime Security add-on, together with the Cortex XDR Application Security add-on. Not available for Cortex XDR Prevent or Cortex XDR Pro per GB.

[/only]

[only CLOUD]

> Get the names of the public keys that verify a pipeline. The response never includes key material.\
> \
> Pipeline IDs are opaque, case-sensitive, 64-character hex strings, not \`org/repo/workflow\` names. To get valid IDs, list the pipelines that perform signing.\
> \
> A pipeline that exists but has never been signed returns a result with an empty \`keys\` array and a \`200\` status. This is a valid answer, not an error.\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Attestation pipelines`

**POST** `/public_api/appsec/v1/attestation/verify-keys-for-pipeline` (VerifyKeysForPipeline)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Pipeline to look up.:
- `VerifyKeysForPipelineBody`
Responses:
- 200: The keys that verify the pipeline.
  - anyOf:
    - `VerifyKeysForPipelinesResult`
    - `AttestationErrorResponse`
- 401: Unauthorized - The request is unauthenticated. Pass the correct auth credentials.
  - `BillingErrorResponse`
- 403: Forbidden - Access to the resource is prohibited. Try with different auth credentials.
  - `BillingErrorResponse`
- 404: Not found. The pipeline doesn't exist.
  - `AttestationErrorResponse`

Schemas:
- `VerifyKeysForPipelineBody` (object): Request body for listing the keys that verify a pipeline.
  - Request body for listing the keys that verify a pipeline.
  - `pipelines` (array of string, required): Pipelines to look up. Each entry is a 64-character hex asset ID or a name fragment. You can send up to 10 entries per call. To get valid IDs, use the pipelines-with-signing endpoint.
- `VerifyKeysForPipelinesResult` (object): Public keys that verify each requested pipeline.
  - Public keys that verify each requested pipeline.
  - `results` (array of `PipelineVerificationKeys`, required): Matching pipelines and the keys that verify each one.
  - `truncated` (boolean, required): Whether the result cap was reached. If `true`, narrow your search.
- `AttestationErrorResponse` (object): Response body returned for every expected error.
  - Response body returned for every expected error.
  - `errorMessage` (string, required): Human-readable description of the error.
  - `errorStatus` (`AttestationErrorStatus`, required)
- `BillingErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): The HTTP status code of the error.
    - `err_extra` (string): A detailed message explaining the cause of the error.
    - `err_msg` (string): A short description of the error type.
- `AttestationErrorStatus` (string, enum: PUBLIC_KEY_NOT_REGISTERED, PUBLIC_KEY_ALREADY_REGISTERED, UNSUPPORTED_PUBLIC_KEY_TYPE, INVALID_ROTATION_POLICY, BAD_ROTATION_UPDATE, INVALID_PRESIGNED_URL, INVALID_REQUEST_PARAMS, PIPELINE_NOT_FOUND, NETWORK_ISSUE, UNKNOWN_ERROR): Error code that identifies the type of failure. - `PUBLIC_KEY_NOT_REGISTERED` (404): The named key doesn't exist. - `PUBLIC_KEY_ALREADY_REGISTERED` (409): You tried to add a key with a name that's already taken. - `UNSUPPORTED_PUBLIC_KEY_TYPE` (400): The supplied key isn't a supported type. - `INVALID_ROTATION_POLICY` (400): The rotation policy isn't valid. - `BAD_ROTATION_UPDATE` (400): The rotation change isn't allowed. - `INVALID_PRESIGNED_URL` (400): A supplied presigned URL is malformed or doesn't use HTTPS. - `INVALID_REQUEST_PARAMS`: The request parameters aren't valid. - `PIPELINE_NOT_FOUND` (404): The pipeline ID doesn't exist. - `NETWORK_ISSUE` (500): A downstream call failed. - `UNKNOWN_ERROR` (500): An unclassified failure occurred.
  - (string, enum: PUBLIC_KEY_NOT_REGISTERED, PUBLIC_KEY_ALREADY_REGISTERED, UNSUPPORTED_PUBLIC_KEY_TYPE, INVALID_ROTATION_POLICY, BAD_ROTATION_UPDATE, INVALID_PRESIGNED_URL, INVALID_REQUEST_PARAMS, PIPELINE_NOT_FOUND, NETWORK_ISSUE, UNKNOWN_ERROR): Error code that identifies the type of failure. - `PUBLIC_KEY_NOT_REGISTERED` (404): The named key doesn't exist. - `PUBLIC_KEY_ALREADY_REGISTERED` (409): You tried to add a key with a name that's already taken. - `UNSUPPORTED_PUBLIC_KEY_TYPE` (400): The supplied key isn't a supported type. - `INVALID_ROTATION_POLICY` (400): The rotation policy isn't valid. - `BAD_ROTATION_UPDATE` (400): The rotation change isn't allowed. - `INVALID_PRESIGNED_URL` (400): A supplied presigned URL is malformed or doesn't use HTTPS. - `INVALID_REQUEST_PARAMS`: The request parameters aren't valid. - `PIPELINE_NOT_FOUND` (404): The pipeline ID doesn't exist. - `NETWORK_ISSUE` (500): A downstream call failed. - `UNKNOWN_ERROR` (500): An unclassified failure occurred.
- `PipelineVerificationKeys` (): Pipeline and the public keys that verify it.
  - allOf:
    - `PipelineWithSigningRow`
    - `keys` (array of `VerifyKeyForPipeline`, required): Public keys that verify the pipeline. An empty array means that the pipeline exists but has never been signed.
  - (): Pipeline and the public keys that verify it.
- `PipelineWithSigningRow` (object): Pipeline that performs artifact signing.
  - Pipeline that performs artifact signing.
  - `filePath` (string): Path of the pipeline definition file in the repository. This field is absent for assets that don't have a file.
  - `pipelineId` (string, required): Asset ID of the pipeline. Pipeline IDs are opaque, case-sensitive, 64-character hex strings.
  - `pipelineName` (string, required): Name of the pipeline.
  - `provider` (string, required): CI/CD provider that runs the pipeline.
  - `repositoryName` (string): Name of the repository that contains the pipeline.
- `VerifyKeyForPipeline` (object): Public key that verifies a pipeline.
  - Public key that verifies a pipeline.
  - `keyName` (string, required): Name of the public key. The response never includes key material.
