# Attestation Public Keys

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Attestation Public Keys
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/attestation-public-keys
Part: 2 of 5
## Check whether a key type is supported

> Validate a public key without registering it. This is the quickest way to check a key before you add it.\
> \
> An unsupported key still returns `200`. The result is in the response body, not the status code.\
> \
> To validate a key file directly without escaping the PEM manually, run the following command, and then pass `-d @body.json` in your request:\
> \
> ```bash\
> jq -Rs '{publicKey: .}' < mykey.pub > body.json\
> ```\
> \
> **Required role:** Any role with the Asset Inventory (`asset_management`) or CLI Tool (`ci_tool_view`) set to View.\
> \
> **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.

````yaml
security: []
paths:
  "/public_api/appsec/v1/attestation/public-key/is-key-type-supported":
    post:
      operationId: IsKeyTypeSupported
      tags:
      - Attestation public keys
      summary: Check whether a key type is supported
      description: |-
        Validate a public key without registering it. This is the quickest way to check a key before you add it.

        An unsupported key still returns `200`. The result is in the response body, not the status code.

        To validate a key file directly without escaping the PEM manually, run the following command, and then pass `-d @body.json` in your request:

        ```bash
        jq -Rs '{publicKey: .}' < mykey.pub > body.json
        ```

        **Required role:** Any role with the Asset Inventory (`asset_management`) or CLI Tool (`ci_tool_view`) set to View.

        **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.
      responses:
        '200':
          description: The validation result.
          content:
            application/json:
              schema:
                anyOf:
                - "$ref": "#/components/schemas/PublicKeyValidationResult"
                - "$ref": "#/components/schemas/AttestationErrorResponse"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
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
      requestBody:
        required: true
        description: Public key to validate.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/IsKeyTypeSupportedBody"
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
    BillingErrorResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: The HTTP status code of the error.
            err_msg:
              type: string
              description: A short description of the error type.
            err_extra:
              type: string
              description: A detailed message explaining the cause of the error.
              nullable: true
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
  responses:
    Unauthorized:
      description: Unauthorized - The request is unauthenticated. Pass the correct auth credentials.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BillingErrorResponse"
    Forbidden:
      description: Forbidden - Access to the resource is prohibited. Try with different auth credentials.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BillingErrorResponse"
````

## Check whether a public key exists

> Check whether a public key with the specified name is registered.\
> \
> A key that was never registered returns `{ "exists": false }` with a `200` status. This is an answer, not an error.\
> \
> **Required role:** Any role with the Asset Inventory (`asset_management`) or CLI Tool (`ci_tool_view`) set to View.\
> \
> **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.

````yaml
security: []
paths:
  "/public_api/appsec/v1/attestation/public-key/is-key-exist":
    get:
      operationId: IsKeyExist
      tags:
      - Attestation public keys
      summary: Check whether a public key exists
      description: |-
        Check whether a public key with the specified name is registered.

        A key that was never registered returns `{ "exists": false }` with a `200` status. This is an answer, not an error.

        **Required role:** Any role with the Asset Inventory (`asset_management`) or CLI Tool (`ci_tool_view`) set to View.

        **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.
      responses:
        '200':
          description: Whether or not the key exists.
          content:
            application/json:
              schema:
                anyOf:
                - properties:
                    exists:
                      type: boolean
                      description: Whether a key with the specified name is registered.
                  required:
                  - exists
                  type: object
                - "$ref": "#/components/schemas/AttestationErrorResponse"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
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
      - in: query
        name: publicKeyName
        required: true
        description: Name of the public key to check.
        schema:
          type: string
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
    BillingErrorResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: The HTTP status code of the error.
            err_msg:
              type: string
              description: A short description of the error type.
            err_extra:
              type: string
              description: A detailed message explaining the cause of the error.
              nullable: true
  responses:
    Unauthorized:
      description: Unauthorized - The request is unauthenticated. Pass the correct auth credentials.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BillingErrorResponse"
    Forbidden:
      description: Forbidden - Access to the resource is prohibited. Try with different auth credentials.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BillingErrorResponse"
````

