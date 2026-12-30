# Attestation Public Keys

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Attestation Public Keys
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/attestation-public-keys
Part: 5 of 5
## Delete a public key

> Soft-delete a public key. The key status changes to `deleted`.\
> \
> A successful call returns `200` with an empty body.\
> \
> **Required role:** Any role with the Asset Inventory (`asset_management_action`) or CLI Tool (`ci_tool_edit`) set to View/Edit.\
> \
> **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.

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

        **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG: either the Cortex XSIAM Cloud Posture add-on or the Cortex XSIAM Cloud Runtime Security add-on, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Migrate to a current XSIAM tier.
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
