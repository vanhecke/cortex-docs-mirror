# Attestation Public Keys

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Attestation Public Keys
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/attestation-public-keys
Part: 4 of 4
## Get a public key

> Get the metadata and key material for a single public key. This is the only endpoint that returns the key material.\
> \
> **Required role:** Any role with the Asset Inventory (`asset_management`) or CLI Tool (`ci_tool_view`) set to View.\
> \
> **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

````yaml
security: []
paths:
  "/public_api/appsec/v1/attestation/public-key/get":
    get:
      operationId: getPublicKey
      tags:
      - Attestation public keys
      summary: Get a public key
      description: |-
        Get the metadata and key material for a single public key. This is the only endpoint that returns the key material.

        **Required role:** Any role with the Asset Inventory (`asset_management`) or CLI Tool (`ci_tool_view`) set to View.

        **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.
      responses:
        '200':
          description: The key metadata and key material.
          content:
            application/json:
              schema:
                anyOf:
                - "$ref": "#/components/schemas/PublicKeyWithMaterial"
                - "$ref": "#/components/schemas/AttestationErrorResponse"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          description: Not found. The key isn't registered.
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
      - in: query
        name: publicKeyName
        required: true
        description: Name of the public key to get.
        schema:
          type: string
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

## Update a public key

> Update the key material or rotation period of a registered public key. Specify the key name in the query string and the changes in the request body. Both body fields are optional, so send only the fields you want to change.\
> \
> A successful call returns `200` with an empty body. To confirm the change, get the key.\
> \
> To print only the status code, run:\
> \
> ```bash\
> curl -o /dev/null -w '%{http_code}\n' -X POST "$BASE/public-key/update?publicKeyName=my-cosign-key" \\
>   -H "Authorization: $CORTEX_API_KEY" \\
>   -H "x-xdr-auth-id: $CORTEX_API_KEY_ID" \\
>   -H "Content-Type: application/json" \\
>   -d '{ "rotation": { "policyDays": 30 } }'\
> ```\
> \
> **Required role:** Any role with the Asset Inventory (`asset_management_action`) or CLI Tool (`ci_tool_edit`) set to View/Edit.\
> \
> **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

````yaml
security: []
paths:
  "/public_api/appsec/v1/attestation/public-key/update":
    post:
      operationId: updatePublicKey
      tags:
      - Attestation public keys
      summary: Update a public key
      description: |-
        Update the key material or rotation period of a registered public key. Specify the key name in the query string and the changes in the request body. Both body fields are optional, so send only the fields you want to change.

        A successful call returns `200` with an empty body. To confirm the change, get the key.

        To print only the status code, run:

        ```bash
        curl -o /dev/null -w '%{http_code}\n' -X POST "$BASE/public-key/update?publicKeyName=my-cosign-key" \
          -H "Authorization: $CORTEX_API_KEY" \
          -H "x-xdr-auth-id: $CORTEX_API_KEY_ID" \
          -H "Content-Type: application/json" \
          -d '{ "rotation": { "policyDays": 30 } }'
        ```

        **Required role:** Any role with the Asset Inventory (`asset_management_action`) or CLI Tool (`ci_tool_edit`) set to View/Edit.

        **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.
      responses:
        '200':
          description: The key is updated. The response body is empty.
          content:
            application/json:
              schema:
                anyOf:
                - {}
                - "$ref": "#/components/schemas/AttestationErrorResponse"
        '400':
          description: Bad request. The replacement key isn't supported.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AttestationErrorResponse"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          description: Not found. The key isn't registered.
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
      - in: query
        name: publicKeyName
        required: true
        description: Name of the public key to update.
        schema:
          type: string
      requestBody:
        required: true
        description: Changes to apply to the key.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/UpdatePublicKeyRequest"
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

## Delete a public key

> Soft-delete a public key. The key status changes to `deleted`.\
> \
> A successful call returns `200` with an empty body.\
> \
> **Required role:** Any role with the Asset Inventory (`asset_management_action`) or CLI Tool (`ci_tool_edit`) set to View/Edit.\
> \
> **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

````yaml
security: []
paths:
  "/public_api/appsec/v1/attestation/public-key/delete":
    delete:
      operationId: deletePublicKey
      tags:
      - Attestation public keys
      summary: Delete a public key
      description: |-
        Soft-delete a public key. The key status changes to `deleted`.

        A successful call returns `200` with an empty body.

        **Required role:** Any role with the Asset Inventory (`asset_management_action`) or CLI Tool (`ci_tool_edit`) set to View/Edit.

        **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.
      responses:
        '200':
          description: The key is deleted. The response body is empty.
          content:
            application/json:
              schema:
                anyOf:
                - {}
                - "$ref": "#/components/schemas/AttestationErrorResponse"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          description: Not found. The key isn't registered or is already deleted.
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
      - in: query
        name: publicKeyName
        required: true
        description: Name of the public key to delete.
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
