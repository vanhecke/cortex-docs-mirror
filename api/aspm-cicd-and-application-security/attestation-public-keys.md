# Attestation Public Keys
Applies to: XSIAM XDR CLOUD
src: xsiam-api/aspm-cicd-and-application-security/attestation-public-keys, xdr-api/aspm-cicd-and-application-security/attestation-public-keys, cortex-cloud-api/aspm-cicd-and-application-security/attestation-public-keys

Use the Attestation API to manage the public keys that verify signed CI/CD artifacts (cosign attestations). Register, list, read, update, and delete keys, and validate a key before you register it.

#### Conventions

* `publicKeyName` is always a query parameter, including on the update endpoint, which also takes a request body.
* The delete endpoint uses the `DELETE` method. The update endpoint uses `POST`, not `PUT` or `PATCH`.
* The update and delete endpoints return no body. A successful call returns `200` with an empty response.

#### Error format

Every expected error returns the same two-field body, with the HTTP status set according to the `errorStatus` value:

```json
{
  "errorMessage": "human-readable description",
  "errorStatus": "PUBLIC_KEY_NOT_REGISTERED"
}
```

Unexpected failures are handled by the platform's generic 500 handler and don't include this body.

## Check whether a key type is supported

[only XSIAM]

> Validate a public key without registering it. This is the quickest way to check a key before you add it.\
> \
> An unsupported key still returns \`200\`. The result is in the response body, not the status code.\
> \
> To validate a key file directly without escaping the PEM manually, run the following command, and then pass \`-d @body.json\` in your request:\
> \
> \`\`\`bash\
> jq -Rs '{publicKey: .}' < mykey.pub > body.json\
> \`\`\`\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.

[/only]

[only XDR]

> Validate a public key without registering it. This is the quickest way to check a key before you add it.\
> \
> An unsupported key still returns \`200\`. The result is in the response body, not the status code.\
> \
> To validate a key file directly without escaping the PEM manually, run the following command, and then pass \`-d @body.json\` in your request:\
> \
> \`\`\`bash\
> jq -Rs '{publicKey: .}' < mykey.pub > body.json\
> \`\`\`\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with either the Cortex XDR Cloud Posture add-on or the Cortex Cloud Runtime Security add-on, together with the Cortex XDR Application Security add-on. Not available for Cortex XDR Prevent or Cortex XDR Pro per GB.

[/only]

[only CLOUD]

> Validate a public key without registering it. This is the quickest way to check a key before you add it.\
> \
> An unsupported key still returns \`200\`. The result is in the response body, not the status code.\
> \
> To validate a key file directly without escaping the PEM manually, run the following command, and then pass \`-d @body.json\` in your request:\
> \
> \`\`\`bash\
> jq -Rs '{publicKey: .}' < mykey.pub > body.json\
> \`\`\`\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Attestation public keys`: Use the Attestation API to manage the public keys that verify signed CI/CD artifacts (cosign attestations). Register, list, read, update, and delete keys, and validate a key before you register it. ### Conventions - `publicKeyName` is always a query parameter, including on the update endpoint, which also takes a request body. - The delete endpoint uses the `DELETE` method. The update endpoint uses `POST`, not `PUT` or `PATCH`. - The update and delete endpoints return no body. A successful call returns `200` with an empty response. ### Error format Every expected error returns the same two-field body, with the HTTP status set according to the `errorStatus` value: ```json { "errorMessage": "human-readable description", "errorStatus": "PUBLIC_KEY_NOT_REGISTERED" } ``` Unexpected failures are handled by the platform's generic 500 handler and don't include this body.

**POST** `/public_api/appsec/v1/attestation/public-key/is-key-type-supported` (IsKeyTypeSupported)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Public key to validate.:
- `IsKeyTypeSupportedBody`
Responses:
- 200: The validation result.
  - anyOf:
    - `PublicKeyValidationResult`
    - `AttestationErrorResponse`
- 401: Unauthorized - The request is unauthenticated. Pass the correct auth credentials.
  - `BillingErrorResponse`
- 403: Forbidden - Access to the resource is prohibited. Try with different auth credentials.
  - `BillingErrorResponse`

Schemas:
- `IsKeyTypeSupportedBody` (object): Request body for validating a public key.
  - Request body for validating a public key.
  - `publicKey` (string, required): PEM-encoded public key to validate. The PEM must be JSON-escaped (real newlines become `\n`).
- `PublicKeyValidationResult` (object): Result of validating a public key. Cosign supports ECDSA P-256, Ed25519, and RSA 2048, 3072, and 4096.
  - Result of validating a public key. Cosign supports ECDSA P-256, Ed25519, and RSA 2048, 3072, and 4096.
  - `curveOrSize` (string): ECDSA curve name or RSA key size, for example, `P-256`.
  - `fingerprint` (string): Fingerprint of the key.
  - `keyType` (string, enum: ecdsa, ed25519, rsa): Algorithm of the key. - `ecdsa`: ECDSA key. - `ed25519`: Ed25519 key. - `rsa`: RSA key.
  - `normalizedPem` (string): Canonical SPKI PEM re-exported from the parsed key, so only validated bytes are persisted.
  - `reason` (string): Reason the key isn't supported. Returned when `supported` is `false`. Typical values include `empty input`, `input exceeds maximum allowed size`, and `KMS key references are not supported (expected a PEM public key)`.
  - `supported` (boolean, required): Whether the key type is supported. An unsupported key still returns `200`, so check this field for the result.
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

## Check whether a public key exists

[only XSIAM]

> Check whether a public key with the specified name is registered.\
> \
> A key that was never registered returns \`{ "exists": false }\` with a \`200\` status. This is an answer, not an error.\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.

[/only]

[only XDR]

> Check whether a public key with the specified name is registered.\
> \
> A key that was never registered returns \`{ "exists": false }\` with a \`200\` status. This is an answer, not an error.\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with either the Cortex XDR Cloud Posture add-on or the Cortex Cloud Runtime Security add-on, together with the Cortex XDR Application Security add-on. Not available for Cortex XDR Prevent or Cortex XDR Pro per GB.

[/only]

[only CLOUD]

> Check whether a public key with the specified name is registered.\
> \
> A key that was never registered returns \`{ "exists": false }\` with a \`200\` status. This is an answer, not an error.\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Attestation public keys`: Use the Attestation API to manage the public keys that verify signed CI/CD artifacts (cosign attestations). Register, list, read, update, and delete keys, and validate a key before you register it. ### Conventions - `publicKeyName` is always a query parameter, including on the update endpoint, which also takes a request body. - The delete endpoint uses the `DELETE` method. The update endpoint uses `POST`, not `PUT` or `PATCH`. - The update and delete endpoints return no body. A successful call returns `200` with an empty response. ### Error format Every expected error returns the same two-field body, with the HTTP status set according to the `errorStatus` value: ```json { "errorMessage": "human-readable description", "errorStatus": "PUBLIC_KEY_NOT_REGISTERED" } ``` Unexpected failures are handled by the platform's generic 500 handler and don't include this body.

**GET** `/public_api/appsec/v1/attestation/public-key/is-key-exist` (IsKeyExist)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `publicKeyName` (string, required): Name of the public key to check.
Responses:
- 200: Whether or not the key exists.
  - anyOf:
    - `exists` (boolean, required): Whether a key with the specified name is registered.
    - `AttestationErrorResponse`
- 401: Unauthorized - The request is unauthenticated. Pass the correct auth credentials.
  - `BillingErrorResponse`
- 403: Forbidden - Access to the resource is prohibited. Try with different auth credentials.
  - `BillingErrorResponse`

Schemas:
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

## Add a public key

[only XSIAM]

> Register a new public key. The key material is validated and stored encrypted.\
> \
> The key owner is taken from the authenticated caller, so don't include it in the request body.\
> \
> The PEM must be JSON-escaped (real newlines become \`\n\`). To avoid escaping it manually, run the following command, and then pass \`-d @body.json\` in your request:\
> \
> \`\`\`bash\
> jq -Rs '{keyName:"my-cosign-key", publicKey:., rotation:{policyDays:90\}}' < mykey.pub > body.json\
> \`\`\`\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\_action\`) or CLI Tool (\`ci\_tool\_edit\`) set to View/Edit.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.

[/only]

[only XDR]

> Register a new public key. The key material is validated and stored encrypted.\
> \
> The key owner is taken from the authenticated caller, so don't include it in the request body.\
> \
> The PEM must be JSON-escaped (real newlines become \`\n\`). To avoid escaping it manually, run the following command, and then pass \`-d @body.json\` in your request:\
> \
> \`\`\`bash\
> jq -Rs '{keyName:"my-cosign-key", publicKey:., rotation:{policyDays:90\}}' < mykey.pub > body.json\
> \`\`\`\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\_action\`) or CLI Tool (\`ci\_tool\_edit\`) set to View/Edit.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with either the Cortex XDR Cloud Posture add-on or the Cortex Cloud Runtime Security add-on, together with the Cortex XDR Application Security add-on. Not available for Cortex XDR Prevent or Cortex XDR Pro per GB.

[/only]

[only CLOUD]

> Register a new public key. The key material is validated and stored encrypted.\
> \
> The key owner is taken from the authenticated caller, so don't include it in the request body.\
> \
> The PEM must be JSON-escaped (real newlines become \`\n\`). To avoid escaping it manually, run the following command, and then pass \`-d @body.json\` in your request:\
> \
> \`\`\`bash\
> jq -Rs '{keyName:"my-cosign-key", publicKey:., rotation:{policyDays:90\}}' < mykey.pub > body.json\
> \`\`\`\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\_action\`) or CLI Tool (\`ci\_tool\_edit\`) set to View/Edit.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Attestation public keys`: Use the Attestation API to manage the public keys that verify signed CI/CD artifacts (cosign attestations). Register, list, read, update, and delete keys, and validate a key before you register it. ### Conventions - `publicKeyName` is always a query parameter, including on the update endpoint, which also takes a request body. - The delete endpoint uses the `DELETE` method. The update endpoint uses `POST`, not `PUT` or `PATCH`. - The update and delete endpoints return no body. A successful call returns `200` with an empty response. ### Error format Every expected error returns the same two-field body, with the HTTP status set according to the `errorStatus` value: ```json { "errorMessage": "human-readable description", "errorStatus": "PUBLIC_KEY_NOT_REGISTERED" } ``` Unexpected failures are handled by the platform's generic 500 handler and don't include this body.

**POST** `/public_api/appsec/v1/attestation/public-key/add` (addPublicKey)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Public key to register.:
- `AddPublicKeyRequest`
Responses:
- 200: The key is registered. The response contains the key metadata.
  - anyOf:
    - `PublicKeyMetadata`
    - `AttestationErrorResponse`
- 400: Bad request. The key type isn't supported.
  - `AttestationErrorResponse`
- 401: Unauthorized - The request is unauthenticated. Pass the correct auth credentials.
  - `BillingErrorResponse`
- 403: Forbidden - Access to the resource is prohibited. Try with different auth credentials.
  - `BillingErrorResponse`
- 409: Conflict. A key with this name is already registered.
  - `AttestationErrorResponse`

Schemas:
- `AddPublicKeyRequest` (object): Request body for adding a public key. The key owner is taken from the authenticated caller, so don't include it in the body.
  - Request body for adding a public key. The key owner is taken from the authenticated caller, so don't include it in the body.
  - `keyName` (string, required): Unique name for the key.
  - `publicKey` (string, required): PEM-encoded public key. The PEM must be JSON-escaped (real newlines become `\n`).
  - `rotation` (`AttestationRotationInput`, required)
- `PublicKeyMetadata` (object): Metadata for a public key. This object never contains key material.
  - Metadata for a public key. This object never contains key material.
  - `createdAt` (number double, required): Time the key was created, in epoch milliseconds.
  - `keyName` (string, required): Name the key is registered under.
  - `keyStatus` (`AttestationKeyStatus`, required): Status of the key, derived at read time. When more than one status applies, the order of precedence is `deleted`, `expired`, `rotation-due`, `active`.
  - `publicKeyFingerprint` (string, required): Fingerprint of the key in `SHA256:<base64>` format. The backend derives the fingerprint from the DER-encoded SubjectPublicKeyInfo (SPKI).
  - `rotation` (`AttestationRotation`, required)
  - `updatedAt` (number double, required): Time the key was last updated, in epoch milliseconds.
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
- `AttestationKeyStatus` (string, enum: active, rotation-due, expired, deleted): Status of the key. The status is derived at read time and is never stored. - `active`: The key is healthy. - `rotation-due`: The key is within 7 days of `nextRotationTS`. - `expired`: The key is past `nextRotationTS`. - `deleted`: The key is soft-deleted. This value takes precedence over the rotation-based values.
  - (string, enum: active, rotation-due, expired, deleted): Status of the key. The status is derived at read time and is never stored. - `active`: The key is healthy. - `rotation-due`: The key is within 7 days of `nextRotationTS`. - `expired`: The key is past `nextRotationTS`. - `deleted`: The key is soft-deleted. This value takes precedence over the rotation-based values.
- `AttestationRotation` (object): Key rotation settings.
  - Key rotation settings.
  - `nextRotationTS` (number double, required): Time when the key is next due for rotation, in epoch milliseconds. The server computes this value from `policyDays`.
  - `policyDays` (number double, required): Rotation period, in days.
- `AttestationRotationInput` (object): Rotation settings to apply to the key.
  - Rotation settings to apply to the key.
  - `policyDays` (number double, required): Rotation period, in days. The server computes `nextRotationTS` from this value.

## List public keys

[only XSIAM]

> Get the metadata for all registered public keys. The response doesn't include key material.\
> \
> A tenant with no keys returns an empty array (\`\[]\`).\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.

[/only]

[only XDR]

> Get the metadata for all registered public keys. The response doesn't include key material.\
> \
> A tenant with no keys returns an empty array (\`\[]\`).\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with either the Cortex XDR Cloud Posture add-on or the Cortex Cloud Runtime Security add-on, together with the Cortex XDR Application Security add-on. Not available for Cortex XDR Prevent or Cortex XDR Pro per GB.

[/only]

[only CLOUD]

> Get the metadata for all registered public keys. The response doesn't include key material.\
> \
> A tenant with no keys returns an empty array (\`\[]\`).\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Attestation public keys`: Use the Attestation API to manage the public keys that verify signed CI/CD artifacts (cosign attestations). Register, list, read, update, and delete keys, and validate a key before you register it. ### Conventions - `publicKeyName` is always a query parameter, including on the update endpoint, which also takes a request body. - The delete endpoint uses the `DELETE` method. The update endpoint uses `POST`, not `PUT` or `PATCH`. - The update and delete endpoints return no body. A successful call returns `200` with an empty response. ### Error format Every expected error returns the same two-field body, with the HTTP status set according to the `errorStatus` value: ```json { "errorMessage": "human-readable description", "errorStatus": "PUBLIC_KEY_NOT_REGISTERED" } ``` Unexpected failures are handled by the platform's generic 500 handler and don't include this body.

**GET** `/public_api/appsec/v1/attestation/public-key/list` (listPublicKeys)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Metadata for all registered keys.
  - anyOf:
    - (array of `PublicKeyMetadata`)
    - `AttestationErrorResponse`
- 401: Unauthorized - The request is unauthenticated. Pass the correct auth credentials.
  - `BillingErrorResponse`
- 403: Forbidden - Access to the resource is prohibited. Try with different auth credentials.
  - `BillingErrorResponse`

Schemas:
- `PublicKeyMetadata` (object): Metadata for a public key. This object never contains key material.
  - Metadata for a public key. This object never contains key material.
  - `createdAt` (number double, required): Time the key was created, in epoch milliseconds.
  - `keyName` (string, required): Name the key is registered under.
  - `keyStatus` (`AttestationKeyStatus`, required): Status of the key, derived at read time. When more than one status applies, the order of precedence is `deleted`, `expired`, `rotation-due`, `active`.
  - `publicKeyFingerprint` (string, required): Fingerprint of the key in `SHA256:<base64>` format. The backend derives the fingerprint from the DER-encoded SubjectPublicKeyInfo (SPKI).
  - `rotation` (`AttestationRotation`, required)
  - `updatedAt` (number double, required): Time the key was last updated, in epoch milliseconds.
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
- `AttestationKeyStatus` (string, enum: active, rotation-due, expired, deleted): Status of the key. The status is derived at read time and is never stored. - `active`: The key is healthy. - `rotation-due`: The key is within 7 days of `nextRotationTS`. - `expired`: The key is past `nextRotationTS`. - `deleted`: The key is soft-deleted. This value takes precedence over the rotation-based values.
  - (string, enum: active, rotation-due, expired, deleted): Status of the key. The status is derived at read time and is never stored. - `active`: The key is healthy. - `rotation-due`: The key is within 7 days of `nextRotationTS`. - `expired`: The key is past `nextRotationTS`. - `deleted`: The key is soft-deleted. This value takes precedence over the rotation-based values.
- `AttestationRotation` (object): Key rotation settings.
  - Key rotation settings.
  - `nextRotationTS` (number double, required): Time when the key is next due for rotation, in epoch milliseconds. The server computes this value from `policyDays`.
  - `policyDays` (number double, required): Rotation period, in days.

## Get a public key

[only XSIAM]

> Get the metadata and key material for a single public key. This is the only endpoint that returns the key material.\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.

[/only]

[only XDR]

> Get the metadata and key material for a single public key. This is the only endpoint that returns the key material.\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with either the Cortex XDR Cloud Posture add-on or the Cortex Cloud Runtime Security add-on, together with the Cortex XDR Application Security add-on. Not available for Cortex XDR Prevent or Cortex XDR Pro per GB.

[/only]

[only CLOUD]

> Get the metadata and key material for a single public key. This is the only endpoint that returns the key material.\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\`) or CLI Tool (\`ci\_tool\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Attestation public keys`: Use the Attestation API to manage the public keys that verify signed CI/CD artifacts (cosign attestations). Register, list, read, update, and delete keys, and validate a key before you register it. ### Conventions - `publicKeyName` is always a query parameter, including on the update endpoint, which also takes a request body. - The delete endpoint uses the `DELETE` method. The update endpoint uses `POST`, not `PUT` or `PATCH`. - The update and delete endpoints return no body. A successful call returns `200` with an empty response. ### Error format Every expected error returns the same two-field body, with the HTTP status set according to the `errorStatus` value: ```json { "errorMessage": "human-readable description", "errorStatus": "PUBLIC_KEY_NOT_REGISTERED" } ``` Unexpected failures are handled by the platform's generic 500 handler and don't include this body.

**GET** `/public_api/appsec/v1/attestation/public-key/get` (getPublicKey)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `publicKeyName` (string, required): Name of the public key to get.
Responses:
- 200: The key metadata and key material.
  - anyOf:
    - `PublicKeyWithMaterial`
    - `AttestationErrorResponse`
- 401: Unauthorized - The request is unauthenticated. Pass the correct auth credentials.
  - `BillingErrorResponse`
- 403: Forbidden - Access to the resource is prohibited. Try with different auth credentials.
  - `BillingErrorResponse`
- 404: Not found. The key isn't registered.
  - `AttestationErrorResponse`

Schemas:
- `PublicKeyWithMaterial` (): Metadata for a public key, plus the key material. Only the get endpoint returns this object.
  - allOf:
    - `PublicKeyMetadata`
    - `publicKey` (string, required): PEM-encoded public key material.
  - (): Metadata for a public key, plus the key material. Only the get endpoint returns this object.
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
- `AttestationKeyStatus` (string, enum: active, rotation-due, expired, deleted): Status of the key. The status is derived at read time and is never stored. - `active`: The key is healthy. - `rotation-due`: The key is within 7 days of `nextRotationTS`. - `expired`: The key is past `nextRotationTS`. - `deleted`: The key is soft-deleted. This value takes precedence over the rotation-based values.
  - (string, enum: active, rotation-due, expired, deleted): Status of the key. The status is derived at read time and is never stored. - `active`: The key is healthy. - `rotation-due`: The key is within 7 days of `nextRotationTS`. - `expired`: The key is past `nextRotationTS`. - `deleted`: The key is soft-deleted. This value takes precedence over the rotation-based values.
- `AttestationRotation` (object): Key rotation settings.
  - Key rotation settings.
  - `nextRotationTS` (number double, required): Time when the key is next due for rotation, in epoch milliseconds. The server computes this value from `policyDays`.
  - `policyDays` (number double, required): Rotation period, in days.
- `PublicKeyMetadata` (object): Metadata for a public key. This object never contains key material.
  - Metadata for a public key. This object never contains key material.
  - `createdAt` (number double, required): Time the key was created, in epoch milliseconds.
  - `keyName` (string, required): Name the key is registered under.
  - `keyStatus` (`AttestationKeyStatus`, required): Status of the key, derived at read time. When more than one status applies, the order of precedence is `deleted`, `expired`, `rotation-due`, `active`.
  - `publicKeyFingerprint` (string, required): Fingerprint of the key in `SHA256:<base64>` format. The backend derives the fingerprint from the DER-encoded SubjectPublicKeyInfo (SPKI).
  - `rotation` (`AttestationRotation`, required)
  - `updatedAt` (number double, required): Time the key was last updated, in epoch milliseconds.

## Update a public key

[only XSIAM]

> Update the key material or rotation period of a registered public key. Specify the key name in the query string and the changes in the request body. Both body fields are optional, so send only the fields you want to change.\
> \
> A successful call returns \`200\` with an empty body. To confirm the change, get the key.\
> \
> To print only the status code, run:\
> \
> \`\`\`bash\
> curl -o /dev/null -w '%{http\_code}\n' -X POST "$BASE/public-key/update?publicKeyName=my-cosign-key" \\\
>   -H "Authorization: $CORTEX\_API\_KEY" \\\
>   -H "x-xdr-auth-id: $CORTEX\_API\_KEY\_ID" \\\
>   -H "Content-Type: application/json" \\\
>   -d '{ "rotation": { "policyDays": 30 } }'\
> \`\`\`\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\_action\`) or CLI Tool (\`ci\_tool\_edit\`) set to View/Edit.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.

[/only]

[only XDR]

> Update the key material or rotation period of a registered public key. Specify the key name in the query string and the changes in the request body. Both body fields are optional, so send only the fields you want to change.\
> \
> A successful call returns \`200\` with an empty body. To confirm the change, get the key.\
> \
> To print only the status code, run:\
> \
> \`\`\`bash\
> curl -o /dev/null -w '%{http\_code}\n' -X POST "$BASE/public-key/update?publicKeyName=my-cosign-key" \\\
>   -H "Authorization: $CORTEX\_API\_KEY" \\\
>   -H "x-xdr-auth-id: $CORTEX\_API\_KEY\_ID" \\\
>   -H "Content-Type: application/json" \\\
>   -d '{ "rotation": { "policyDays": 30 } }'\
> \`\`\`\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\_action\`) or CLI Tool (\`ci\_tool\_edit\`) set to View/Edit.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with either the Cortex XDR Cloud Posture add-on or the Cortex Cloud Runtime Security add-on, together with the Cortex XDR Application Security add-on. Not available for Cortex XDR Prevent or Cortex XDR Pro per GB.

[/only]

[only CLOUD]

> Update the key material or rotation period of a registered public key. Specify the key name in the query string and the changes in the request body. Both body fields are optional, so send only the fields you want to change.\
> \
> A successful call returns \`200\` with an empty body. To confirm the change, get the key.\
> \
> To print only the status code, run:\
> \
> \`\`\`bash\
> curl -o /dev/null -w '%{http\_code}\n' -X POST "$BASE/public-key/update?publicKeyName=my-cosign-key" \\\
>   -H "Authorization: $CORTEX\_API\_KEY" \\\
>   -H "x-xdr-auth-id: $CORTEX\_API\_KEY\_ID" \\\
>   -H "Content-Type: application/json" \\\
>   -d '{ "rotation": { "policyDays": 30 } }'\
> \`\`\`\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\_action\`) or CLI Tool (\`ci\_tool\_edit\`) set to View/Edit.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Attestation public keys`: Use the Attestation API to manage the public keys that verify signed CI/CD artifacts (cosign attestations). Register, list, read, update, and delete keys, and validate a key before you register it. ### Conventions - `publicKeyName` is always a query parameter, including on the update endpoint, which also takes a request body. - The delete endpoint uses the `DELETE` method. The update endpoint uses `POST`, not `PUT` or `PATCH`. - The update and delete endpoints return no body. A successful call returns `200` with an empty response. ### Error format Every expected error returns the same two-field body, with the HTTP status set according to the `errorStatus` value: ```json { "errorMessage": "human-readable description", "errorStatus": "PUBLIC_KEY_NOT_REGISTERED" } ``` Unexpected failures are handled by the platform's generic 500 handler and don't include this body.

[only XSIAM]

**POST** `/public_api/appsec/v1/attestation/public-key/update` (updatePublicKey)
Update the key material or rotation period of a registered public key. Specify the key name in the query string and the changes in the request body. Both body fields are optional, so send only the fields you want to change. A successful call returns `200` with an empty body. To confirm the change, get the key. To print only the status code, run: ```bash curl -o /dev/null -w '%{http_code}\n' -X POST "$BASE/public-key/update?publicKeyName=my-cosign-key" \ -H "Authorization: $CORTEX_API_KEY" \ -H "x-xdr-auth-id: $CORTEX_API_KEY_ID" \ -H "Content-Type: application/json" \ -d '{ "rotation": { "policyDays": 30 } }' ``` **Required role:** Any role with the Asset Inventory (`asset_management_action`) or CLI Tool (`ci_tool_edit`) set to View/Edit. **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `publicKeyName` (string, required): Name of the public key to update.
Request body (application/json, required): Changes to apply to the key.:
- `UpdatePublicKeyRequest`
Responses:
- 200: The key is updated. The response body is empty.
  - anyOf:
    - `AttestationErrorResponse`
- 400: Bad request. The replacement key isn't supported.
  - `AttestationErrorResponse`
- 401: Unauthorized - The request is unauthenticated. Pass the correct auth credentials.
  - `BillingErrorResponse`
- 403: Forbidden - Access to the resource is prohibited. Try with different auth credentials.
  - `BillingErrorResponse`
- 404: Not found. The key isn't registered.
  - `AttestationErrorResponse`

[/only]

[only XDR]

**POST** `/public_api/appsec/v1/attestation/public-key/update` (updatePublicKey)
Update the key material or rotation period of a registered public key. Specify the key name in the query string and the changes in the request body. Both body fields are optional, so send only the fields you want to change. A successful call returns `200` with an empty body. To confirm the change, get the key. To print only the status code, run: ```bash curl -o /dev/null -w '%{http_code}\n' -X POST "$BASE/public-key/update?publicKeyName=my-cosign-key" \ -H "Authorization: $CORTEX_API_KEY" \ -H "x-xdr-auth-id: $CORTEX_API_KEY_ID" \ -H "Content-Type: application/json" \ -d '{ "rotation": { "policyDays": 30 } }' ``` **Required role:** Any role with the Asset Inventory (`asset_management_action`) or CLI Tool (`ci_tool_edit`) set to View/Edit. **Required license:** Cortex XDR Pro per Endpoint with either the Cortex XDR Cloud Posture add-on or the Cortex Cloud Runtime Security add-on, together with the Cortex XDR Application Security add-on. Not available for Cortex XDR Prevent or Cortex XDR Pro per GB.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `publicKeyName` (string, required): Name of the public key to update.
Request body (application/json, required): Changes to apply to the key.:
- `UpdatePublicKeyRequest`
Responses:
- 200: The key is updated. The response body is empty.
  - anyOf:
    - `AttestationErrorResponse`
- 400: Bad request. The replacement key isn't supported.
  - `AttestationErrorResponse`
- 401: Unauthorized - The request is unauthenticated. Pass the correct auth credentials.
  - `BillingErrorResponse`
- 403: Forbidden - Access to the resource is prohibited. Try with different auth credentials.
  - `BillingErrorResponse`
- 404: Not found. The key isn't registered.
  - `AttestationErrorResponse`

[/only]

[only CLOUD]

**POST** `/public_api/appsec/v1/attestation/public-key/update` (updatePublicKey)
Update the key material or rotation period of a registered public key. Specify the key name in the query string and the changes in the request body. Both body fields are optional, so send only the fields you want to change. A successful call returns `200` with an empty body. To confirm the change, get the key. To print only the status code, run: ```bash curl -o /dev/null -w '%{http_code}\n' -X POST "$BASE/public-key/update?publicKeyName=my-cosign-key" \ -H "Authorization: $CORTEX_API_KEY" \ -H "x-xdr-auth-id: $CORTEX_API_KEY_ID" \ -H "Content-Type: application/json" \ -d '{ "rotation": { "policyDays": 30 } }' ``` **Required role:** Any role with the Asset Inventory (`asset_management_action`) or CLI Tool (`ci_tool_edit`) set to View/Edit. **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `publicKeyName` (string, required): Name of the public key to update.
Request body (application/json, required): Changes to apply to the key.:
- `UpdatePublicKeyRequest`
Responses:
- 200: The key is updated. The response body is empty.
  - anyOf:
    - `AttestationErrorResponse`
- 400: Bad request. The replacement key isn't supported.
  - `AttestationErrorResponse`
- 401: Unauthorized - The request is unauthenticated. Pass the correct auth credentials.
  - `BillingErrorResponse`
- 403: Forbidden - Access to the resource is prohibited. Try with different auth credentials.
  - `BillingErrorResponse`
- 404: Not found. The key isn't registered.
  - `AttestationErrorResponse`

[/only]

Schemas:
- `UpdatePublicKeyRequest` (object): Request body for updating a public key. Both fields are optional, so send only the fields you want to change.
  - Request body for updating a public key. Both fields are optional, so send only the fields you want to change.
  - `publicKey` (string): Replacement PEM-encoded public key.
  - `rotation` (`AttestationRotationInput`)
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
- `AttestationRotationInput` (object): Rotation settings to apply to the key.
  - Rotation settings to apply to the key.
  - `policyDays` (number double, required): Rotation period, in days. The server computes `nextRotationTS` from this value.

## Delete a public key

[only XSIAM]

> Soft-delete a public key. The key status changes to \`deleted\`.\
> \
> A successful call returns \`200\` with an empty body.\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\_action\`) or CLI Tool (\`ci\_tool\_edit\`) set to View/Edit.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.

[/only]

[only XDR]

> Soft-delete a public key. The key status changes to \`deleted\`.\
> \
> A successful call returns \`200\` with an empty body.\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\_action\`) or CLI Tool (\`ci\_tool\_edit\`) set to View/Edit.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with either the Cortex XDR Cloud Posture add-on or the Cortex Cloud Runtime Security add-on, together with the Cortex XDR Application Security add-on. Not available for Cortex XDR Prevent or Cortex XDR Pro per GB.

[/only]

[only CLOUD]

> Soft-delete a public key. The key status changes to \`deleted\`.\
> \
> A successful call returns \`200\` with an empty body.\
> \
> \*\*Required role:\*\* Any role with the Asset Inventory (\`asset\_management\_action\`) or CLI Tool (\`ci\_tool\_edit\`) set to View/Edit.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Attestation public keys`: Use the Attestation API to manage the public keys that verify signed CI/CD artifacts (cosign attestations). Register, list, read, update, and delete keys, and validate a key before you register it. ### Conventions - `publicKeyName` is always a query parameter, including on the update endpoint, which also takes a request body. - The delete endpoint uses the `DELETE` method. The update endpoint uses `POST`, not `PUT` or `PATCH`. - The update and delete endpoints return no body. A successful call returns `200` with an empty response. ### Error format Every expected error returns the same two-field body, with the HTTP status set according to the `errorStatus` value: ```json { "errorMessage": "human-readable description", "errorStatus": "PUBLIC_KEY_NOT_REGISTERED" } ``` Unexpected failures are handled by the platform's generic 500 handler and don't include this body.

**DELETE** `/public_api/appsec/v1/attestation/public-key/delete` (deletePublicKey)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `publicKeyName` (string, required): Name of the public key to delete.
Responses:
- 200: The key is deleted. The response body is empty.
  - anyOf:
    - `AttestationErrorResponse`
- 401: Unauthorized - The request is unauthenticated. Pass the correct auth credentials.
  - `BillingErrorResponse`
- 403: Forbidden - Access to the resource is prohibited. Try with different auth credentials.
  - `BillingErrorResponse`
- 404: Not found. The key isn't registered or is already deleted.
  - `AttestationErrorResponse`

Schemas:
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
