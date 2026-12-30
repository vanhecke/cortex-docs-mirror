# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 29 of 31
## The AttestationErrorStatus object

```yaml
components:
  schemas:
    AttestationErrorStatus:
      description: |-
        Error code that identifies the type of failure.
        - `PUBLIC_KEY_NOT_REGISTERED` (404): The named key doesn't exist.
        - `PUBLIC_KEY_ALREADY_REGISTERED` (409): You tried to add a key with a name that's already taken.
        - `UNSUPPORTED_PUBLIC_KEY_TYPE` (400): The supplied key isn't a supported type.
        - `INVALID_ROTATION_POLICY` (400): The rotation policy isn't valid.
        - `BAD_ROTATION_UPDATE` (400): The rotation change isn't allowed.
        - `INVALID_PRESIGNED_URL` (400): A supplied presigned URL is malformed or doesn't use HTTPS.
        - `INVALID_REQUEST_PARAMS`: The request parameters aren't valid.
        - `PIPELINE_NOT_FOUND` (404): The pipeline ID doesn't exist.
        - `NETWORK_ISSUE` (500): A downstream call failed.
        - `UNKNOWN_ERROR` (500): An unclassified failure occurred.
      enum:
      - PUBLIC_KEY_NOT_REGISTERED
      - PUBLIC_KEY_ALREADY_REGISTERED
      - UNSUPPORTED_PUBLIC_KEY_TYPE
      - INVALID_ROTATION_POLICY
      - BAD_ROTATION_UPDATE
      - INVALID_PRESIGNED_URL
      - INVALID_REQUEST_PARAMS
      - PIPELINE_NOT_FOUND
      - NETWORK_ISSUE
      - UNKNOWN_ERROR
      type: string
```

## The AttestationErrorResponse object

```yaml
components:
  schemas:
    AttestationErrorResponse:
      description: Response body returned for every expected error.
      properties:
        errorMessage:
          type: string
          description: Human-readable description of the error.
        errorStatus:
          "$ref": "#/components/schemas/AttestationErrorStatus"
      required:
      - errorMessage
      - errorStatus
      type: object
      additionalProperties: false
    AttestationErrorStatus:
      description: |-
        Error code that identifies the type of failure.
        - `PUBLIC_KEY_NOT_REGISTERED` (404): The named key doesn't exist.
        - `PUBLIC_KEY_ALREADY_REGISTERED` (409): You tried to add a key with a name that's already taken.
        - `UNSUPPORTED_PUBLIC_KEY_TYPE` (400): The supplied key isn't a supported type.
        - `INVALID_ROTATION_POLICY` (400): The rotation policy isn't valid.
        - `BAD_ROTATION_UPDATE` (400): The rotation change isn't allowed.
        - `INVALID_PRESIGNED_URL` (400): A supplied presigned URL is malformed or doesn't use HTTPS.
        - `INVALID_REQUEST_PARAMS`: The request parameters aren't valid.
        - `PIPELINE_NOT_FOUND` (404): The pipeline ID doesn't exist.
        - `NETWORK_ISSUE` (500): A downstream call failed.
        - `UNKNOWN_ERROR` (500): An unclassified failure occurred.
      enum:
      - PUBLIC_KEY_NOT_REGISTERED
      - PUBLIC_KEY_ALREADY_REGISTERED
      - UNSUPPORTED_PUBLIC_KEY_TYPE
      - INVALID_ROTATION_POLICY
      - BAD_ROTATION_UPDATE
      - INVALID_PRESIGNED_URL
      - INVALID_REQUEST_PARAMS
      - PIPELINE_NOT_FOUND
      - NETWORK_ISSUE
      - UNKNOWN_ERROR
      type: string
```

## The AttestationRotationInput object

```yaml
components:
  schemas:
    AttestationRotationInput:
      description: Rotation settings to apply to the key.
      properties:
        policyDays:
          type: number
          format: double
          description: Rotation period, in days. The server computes `nextRotationTS` from this value.
      required:
      - policyDays
      type: object
      additionalProperties: false
```

## The AddPublicKeyRequest object

```yaml
components:
  schemas:
    AddPublicKeyRequest:
      properties:
        keyName:
          type: string
          description: Unique name for the key.
        publicKey:
          type: string
          description: PEM-encoded public key. The PEM must be JSON-escaped (real newlines become `\n`).
        rotation:
          "$ref": "#/components/schemas/AttestationRotationInput"
      required:
      - keyName
      - publicKey
      - rotation
      type: object
      description: Request body for adding a public key. The key owner is taken from the authenticated caller, so don't include it in the body.
    AttestationRotationInput:
      description: Rotation settings to apply to the key.
      properties:
        policyDays:
          type: number
          format: double
          description: Rotation period, in days. The server computes `nextRotationTS` from this value.
      required:
      - policyDays
      type: object
      additionalProperties: false
```

## The PublicKeyWithMaterial object

```yaml
components:
  schemas:
    PublicKeyWithMaterial:
      description: Metadata for a public key, plus the key material. Only the get endpoint returns this object.
      allOf:
      - "$ref": "#/components/schemas/PublicKeyMetadata"
      - type: object
        properties:
          publicKey:
            type: string
            description: PEM-encoded public key material.
        required:
        - publicKey
    PublicKeyMetadata:
      description: Metadata for a public key. This object never contains key material.
      properties:
        keyName:
          type: string
          description: Name the key is registered under.
        publicKeyFingerprint:
          type: string
          description: Fingerprint of the key in `SHA256:<base64>` format. The backend derives the fingerprint from the DER-encoded SubjectPublicKeyInfo (SPKI).
        rotation:
          "$ref": "#/components/schemas/AttestationRotation"
        keyStatus:
          "$ref": "#/components/schemas/AttestationKeyStatus"
          description: Status of the key, derived at read time. When more than one status applies, the order of precedence is `deleted`, `expired`, `rotation-due`, `active`.
        createdAt:
          type: number
          format: double
          description: Time the key was created, in epoch milliseconds.
        updatedAt:
          type: number
          format: double
          description: Time the key was last updated, in epoch milliseconds.
      required:
      - keyName
      - publicKeyFingerprint
      - rotation
      - keyStatus
      - createdAt
      - updatedAt
      type: object
    AttestationRotation:
      description: Key rotation settings.
      properties:
        policyDays:
          type: number
          format: double
          description: Rotation period, in days.
        nextRotationTS:
          type: number
          format: double
          description: Time when the key is next due for rotation, in epoch milliseconds. The server computes this value from `policyDays`.
      required:
      - policyDays
      - nextRotationTS
      type: object
      additionalProperties: false
    AttestationKeyStatus:
      description: |-
        Status of the key. The status is derived at read time and is never stored.
        - `active`: The key is healthy.
        - `rotation-due`: The key is within 7 days of `nextRotationTS`.
        - `expired`: The key is past `nextRotationTS`.
        - `deleted`: The key is soft-deleted. This value takes precedence over the rotation-based values.
      enum:
      - active
      - rotation-due
      - expired
      - deleted
      type: string
```

## The UpdatePublicKeyRequest object

```yaml
components:
  schemas:
    UpdatePublicKeyRequest:
      description: Request body for updating a public key. Both fields are optional, so send only the fields you want to change.
      properties:
        publicKey:
          type: string
          description: Replacement PEM-encoded public key.
        rotation:
          "$ref": "#/components/schemas/AttestationRotationInput"
      type: object
      additionalProperties: false
    AttestationRotationInput:
      description: Rotation settings to apply to the key.
      properties:
        policyDays:
          type: number
          format: double
          description: Rotation period, in days. The server computes `nextRotationTS` from this value.
      required:
      - policyDays
      type: object
      additionalProperties: false
```

## The PublicKeyValidationResult object

```yaml
components:
  schemas:
    PublicKeyValidationResult:
      description: Result of validating a public key. Cosign supports ECDSA P-256, Ed25519, and RSA 2048, 3072, and 4096.
      properties:
        supported:
          type: boolean
          description: Whether the key type is supported. An unsupported key still returns `200`, so check this field for the result.
        keyType:
          type: string
          enum:
          - ecdsa
          - ed25519
          - rsa
          description: |-
            Algorithm of the key.
            - `ecdsa`: ECDSA key.
            - `ed25519`: Ed25519 key.
            - `rsa`: RSA key.
        curveOrSize:
          type: string
          description: ECDSA curve name or RSA key size, for example, `P-256`.
        normalizedPem:
          type: string
          description: Canonical SPKI PEM re-exported from the parsed key, so only validated bytes are persisted.
        fingerprint:
          type: string
          description: Fingerprint of the key.
        reason:
          type: string
          description: Reason the key isn't supported. Returned when `supported` is `false`. Typical values include `empty input`, `input exceeds maximum allowed size`, and `KMS key references are not supported (expected a PEM public key)`.
      required:
      - supported
      type: object
      additionalProperties: false
```

## The IsKeyTypeSupportedBody object

```yaml
components:
  schemas:
    IsKeyTypeSupportedBody:
      description: Request body for validating a public key.
      properties:
        publicKey:
          type: string
          description: PEM-encoded public key to validate. The PEM must be JSON-escaped (real newlines become `\n`).
      required:
      - publicKey
      type: object
      additionalProperties: false
```

## The PipelineWithSigningRow object

```yaml
components:
  schemas:
    PipelineWithSigningRow:
      description: Pipeline that performs artifact signing.
      properties:
        pipelineId:
          type: string
          description: Asset ID of the pipeline. Pipeline IDs are opaque, case-sensitive, 64-character hex strings.
        pipelineName:
          type: string
          description: Name of the pipeline.
        provider:
          type: string
          description: CI/CD provider that runs the pipeline.
        repositoryName:
          type: string
          description: Name of the repository that contains the pipeline.
        filePath:
          type: string
          description: Path of the pipeline definition file in the repository. This field is absent for assets that don't have a file.
      required:
      - pipelineId
      - pipelineName
      - provider
      type: object
```

## The AttestationPageRef object

```yaml
components:
  schemas:
    AttestationPageRef:
      description: Paging values to use to request the next page.
      properties:
        limit:
          type: number
          format: double
          description: Maximum number of rows to return in the next page.
        offset:
          type: number
          format: double
          description: Number of rows to skip to reach the next page.
      required:
      - limit
      - offset
      type: object
      additionalProperties: false
```

## The PipelinesWithSigningPage object

```yaml
components:
  schemas:
    PipelinesWithSigningPage:
      description: Page of pipelines that perform artifact signing.
      properties:
        hasNext:
          type: boolean
          description: Whether more results are available.
        nextPage:
          "$ref": "#/components/schemas/AttestationPageRef"
        pipelines:
          items:
            "$ref": "#/components/schemas/PipelineWithSigningRow"
          type: array
          description: Pipelines that perform artifact signing, ordered by `pipelineId`. An empty array means that no pipelines in the tenant perform signing.
      required:
      - hasNext
      - pipelines
      type: object
      additionalProperties: false
    AttestationPageRef:
      description: Paging values to use to request the next page.
      properties:
        limit:
          type: number
          format: double
          description: Maximum number of rows to return in the next page.
        offset:
          type: number
          format: double
          description: Number of rows to skip to reach the next page.
      required:
      - limit
      - offset
      type: object
      additionalProperties: false
    PipelineWithSigningRow:
      description: Pipeline that performs artifact signing.
      properties:
        pipelineId:
          type: string
          description: Asset ID of the pipeline. Pipeline IDs are opaque, case-sensitive, 64-character hex strings.
        pipelineName:
          type: string
          description: Name of the pipeline.
        provider:
          type: string
          description: CI/CD provider that runs the pipeline.
        repositoryName:
          type: string
          description: Name of the repository that contains the pipeline.
        filePath:
          type: string
          description: Path of the pipeline definition file in the repository. This field is absent for assets that don't have a file.
      required:
      - pipelineId
      - pipelineName
      - provider
      type: object
```

## The PipelinesWithSigningBody object

```yaml
components:
  schemas:
    PipelinesWithSigningBody:
      description: Request body for listing pipelines that perform signing. Both fields are optional. Send `{}` to accept the defaults.
      properties:
        limit:
          type: number
          format: double
          description: 'Maximum number of rows to return. Default: `50`.'
        offset:
          type: number
          format: double
          description: 'Number of rows to skip, for paging. Default: `0`.'
      type: object
      additionalProperties: false
```

## The VerifyKeyForPipeline object

```yaml
components:
  schemas:
    VerifyKeyForPipeline:
      description: Public key that verifies a pipeline.
      properties:
        keyName:
          type: string
          description: Name of the public key. The response never includes key material.
      required:
      - keyName
      type: object
      additionalProperties: false
```

## The PipelineVerificationKeys object

```yaml
components:
  schemas:
    PipelineVerificationKeys:
      description: Pipeline and the public keys that verify it.
      allOf:
      - "$ref": "#/components/schemas/PipelineWithSigningRow"
      - type: object
        properties:
          keys:
            items:
              "$ref": "#/components/schemas/VerifyKeyForPipeline"
            type: array
            description: Public keys that verify the pipeline. An empty array means that the pipeline exists but has never been signed.
        required:
        - keys
    PipelineWithSigningRow:
      description: Pipeline that performs artifact signing.
      properties:
        pipelineId:
          type: string
          description: Asset ID of the pipeline. Pipeline IDs are opaque, case-sensitive, 64-character hex strings.
        pipelineName:
          type: string
          description: Name of the pipeline.
        provider:
          type: string
          description: CI/CD provider that runs the pipeline.
        repositoryName:
          type: string
          description: Name of the repository that contains the pipeline.
        filePath:
          type: string
          description: Path of the pipeline definition file in the repository. This field is absent for assets that don't have a file.
      required:
      - pipelineId
      - pipelineName
      - provider
      type: object
    VerifyKeyForPipeline:
      description: Public key that verifies a pipeline.
      properties:
        keyName:
          type: string
          description: Name of the public key. The response never includes key material.
      required:
      - keyName
      type: object
      additionalProperties: false
```

## The VerifyKeysForPipelinesResult object

```yaml
components:
  schemas:
    VerifyKeysForPipelinesResult:
      description: Public keys that verify each requested pipeline.
      properties:
        results:
          items:
            "$ref": "#/components/schemas/PipelineVerificationKeys"
          type: array
          description: Matching pipelines and the keys that verify each one.
        truncated:
          type: boolean
          description: Whether the result cap was reached. If `true`, narrow your search.
      required:
      - results
      - truncated
      type: object
      additionalProperties: false
    PipelineVerificationKeys:
      description: Pipeline and the public keys that verify it.
      allOf:
      - "$ref": "#/components/schemas/PipelineWithSigningRow"
      - type: object
        properties:
          keys:
            items:
              "$ref": "#/components/schemas/VerifyKeyForPipeline"
            type: array
            description: Public keys that verify the pipeline. An empty array means that the pipeline exists but has never been signed.
        required:
        - keys
    PipelineWithSigningRow:
      description: Pipeline that performs artifact signing.
      properties:
        pipelineId:
          type: string
          description: Asset ID of the pipeline. Pipeline IDs are opaque, case-sensitive, 64-character hex strings.
        pipelineName:
          type: string
          description: Name of the pipeline.
        provider:
          type: string
          description: CI/CD provider that runs the pipeline.
        repositoryName:
          type: string
          description: Name of the repository that contains the pipeline.
        filePath:
          type: string
          description: Path of the pipeline definition file in the repository. This field is absent for assets that don't have a file.
      required:
      - pipelineId
      - pipelineName
      - provider
      type: object
    VerifyKeyForPipeline:
      description: Public key that verifies a pipeline.
      properties:
        keyName:
          type: string
          description: Name of the public key. The response never includes key material.
      required:
      - keyName
      type: object
      additionalProperties: false
```

## The VerifyKeysForPipelineBody object

```yaml
components:
  schemas:
    VerifyKeysForPipelineBody:
      description: Request body for listing the keys that verify a pipeline.
      properties:
        pipelines:
          items:
            type: string
          type: array
          description: Pipelines to look up. Each entry is a 64-character hex asset ID or a name fragment. You can send up to 10 entries per call. To get valid IDs, use the pipelines-with-signing endpoint.
      required:
      - pipelines
      type: object
      additionalProperties: false
```

## The PolicyExceptionReasonCategory object

```yaml
components:
  schemas:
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
```

