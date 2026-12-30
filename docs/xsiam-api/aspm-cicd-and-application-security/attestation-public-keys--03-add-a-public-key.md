# Attestation Public Keys

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Attestation Public Keys
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/attestation-public-keys
Part: 3 of 5
## Add a public key

> Register a new public key. The key material is validated and stored encrypted.\
> \
> The key owner is taken from the authenticated caller, so don't include it in the request body.\
> \
> The PEM must be JSON-escaped (real newlines become `\n`). To avoid escaping it manually, run the following command, and then pass `-d @body.json` in your request:\
> \
> ```bash\
> jq -Rs '{keyName:"my-cosign-key", publicKey:., rotation:{policyDays:90}}' < mykey.pub > body.json\
> ```\
> \
> **Required role:** Any role with the Asset Inventory (`asset_management_action`) or CLI Tool (`ci_tool_edit`) set to View/Edit.\
> \
> **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.

````yaml
security: []
paths:
  "/public_api/appsec/v1/attestation/public-key/add":
    post:
      operationId: addPublicKey
      tags:
      - Attestation public keys
      summary: Add a public key
      description: |-
        Register a new public key. The key material is validated and stored encrypted.

        The key owner is taken from the authenticated caller, so don't include it in the request body.

        The PEM must be JSON-escaped (real newlines become `\n`). To avoid escaping it manually, run the following command, and then pass `-d @body.json` in your request:

        ```bash
        jq -Rs '{keyName:"my-cosign-key", publicKey:., rotation:{policyDays:90}}' < mykey.pub > body.json
        ```

        **Required role:** Any role with the Asset Inventory (`asset_management_action`) or CLI Tool (`ci_tool_edit`) set to View/Edit.

        **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.
      responses:
        '200':
          description: The key is registered. The response contains the key metadata.
          content:
            application/json:
              schema:
                anyOf:
                - "$ref": "#/components/schemas/PublicKeyMetadata"
                - "$ref": "#/components/schemas/AttestationErrorResponse"
        '400':
          description: Bad request. The key type isn't supported.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AttestationErrorResponse"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '409':
          description: Conflict. A key with this name is already registered.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AttestationErrorResponse"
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
        description: Public key to register.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/AddPublicKeyRequest"
components:
  schemas:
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

## List public keys

> Get the metadata for all registered public keys. The response doesn't include key material.\
> \
> A tenant with no keys returns an empty array (`[]`).\
> \
> **Required role:** Any role with the Asset Inventory (`asset_management`) or CLI Tool (`ci_tool_view`) set to View.\
> \
> **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.

````yaml
security: []
paths:
  "/public_api/appsec/v1/attestation/public-key/list":
    get:
      operationId: listPublicKeys
      tags:
      - Attestation public keys
      summary: List public keys
      description: |-
        Get the metadata for all registered public keys. The response doesn't include key material.

        A tenant with no keys returns an empty array (`[]`).

        **Required role:** Any role with the Asset Inventory (`asset_management`) or CLI Tool (`ci_tool_view`) set to View.

        **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.
      responses:
        '200':
          description: Metadata for all registered keys.
          content:
            application/json:
              schema:
                anyOf:
                - items:
                    "$ref": "#/components/schemas/PublicKeyMetadata"
                  type: array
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
components:
  schemas:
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

