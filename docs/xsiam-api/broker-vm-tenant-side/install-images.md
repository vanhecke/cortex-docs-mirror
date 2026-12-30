# Install images

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Install images
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/install-images
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-tenant-side/install-images
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/install-images
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Server: https://api-{fqdn}
API version: 1.0.0

Obtain signed download URLs for the Broker VM installation images in the supported hypervisor formats (OVA, QCOW2, VHD, VHD_AZURE, VMDK).

## Get a signed URL for a Broker VM install image

> Return a short-lived signed URL for the Broker VM installation\
> image in the requested hypervisor format. The signed URL is valid\
> for direct download from object storage; the caller does not need\
> to re-authenticate.\
> \
> The request body carries the image type inside a `request_data`\
> object, consistent with the other GET-but-with-body endpoints in\
> this spec (the backend gates allow GET on this route and parse the\
> body identically to a POST). A bare `{"type": "OVA"}` body or a\
> `?type=` query parameter is rejected with `400 Bad Request`\
> (`Missing image type parameter`).\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.

```yaml
security:
- XDRAuth: []
  XDRAuthToken: []
components:
  securitySchemes:
    XDRAuth:
      type: apiKey
      in: header
      name: Authorization
      description: |
        The tenant API key value, sent as the literal `Authorization`
        header value (no `Bearer ` prefix).
    XDRAuthToken:
      type: apiKey
      in: header
      name: x-xdr-auth-id
      description: |
        The tenant API key identifier corresponding to the value sent in
        `Authorization`.
  schemas:
    DownloadImageRequest:
      description: 'Body for `downloadInstallImage`. The `type` selector, nested inside `request_data`, picks the hypervisor image format.

        '
      type: object
      required:
      - request_data
      additionalProperties: false
      properties:
        request_data:
          type: object
          required:
          - type
          additionalProperties: false
          properties:
            type:
              "$ref": "#/components/schemas/ImageType"
    ImageType:
      type: string
      description: Hypervisor format of a Broker VM install image.
      enum:
      - OVA
      - QCOW2
      - VHD
      - VHD_AZURE
      - VMDK
    ImageDownloadInfo:
      description: 'Payload returned by `downloadInstallImage`. The `download_url` is a short-lived signed URL for direct image download.

        '
      type: object
      required:
      - image_type
      - download_url
      - file_name
      properties:
        image_type:
          "$ref": "#/components/schemas/ImageType"
        download_url:
          type: string
          format: uri
          description: Short-lived signed URL for direct image download.
        file_name:
          type: string
          description: Suggested filename for the download.
        version:
          type: string
          nullable: true
          description: Broker VM platform version embedded in the image.
    PapiErrorEnvelope:
      type: object
      description: |
        Top-level wrapper for every non-2xx JSON response. The error
        details are nested inside `reply`.
      required:
      - reply
      properties:
        reply:
          "$ref": "#/components/schemas/PapiErrorResponse"
    PapiErrorResponse:
      type: object
      description: |
        Canonical error envelope returned by every non-2xx response on
        this surface. On the wire it is nested inside the top-level
        `reply` object, e.g. `{"reply": {"description": "..."}}`.
      required:
      - description
      properties:
        description:
          type: string
          description: Human-readable error message.
        errors:
          type: array
          description: |
            Per-field validation failures. Present only on
            `400 Bad Request` responses originating from Pydantic schema
            validation; otherwise omitted.
          items:
            "$ref": "#/components/schemas/PapiFieldError"
    PapiFieldError:
      description: 'One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.

        '
      type: object
      required:
      - field
      - message
      properties:
        field:
          type: string
          description: |
            Dotted path to the offending field within the request body,
            using ` -> ` as separator for nested keys
            (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
        message:
          type: string
          description: Pydantic validation message.
  responses:
    BadRequest:
      description: |
        Request validation failed. `errors` is present when the failure
        originates from Pydantic schema validation; otherwise only
        `description` is populated.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    Unauthorized:
      description: 'Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.

        '
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    Forbidden:
      description: |
        Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the
        targeted broker is a cluster member and the operation is rejected
        at that level.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    NotFound:
      description: The targeted resource does not exist.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    InternalServerError:
      description: Unexpected server-side failure.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
paths:
  "/public_api/v1/brokers/images/":
    get:
      tags:
      - images
      operationId: downloadInstallImage
      summary: Get a signed URL for a Broker VM install image
      description: |
        Return a short-lived signed URL for the Broker VM installation
        image in the requested hypervisor format. The signed URL is valid
        for direct download from object storage; the caller does not need
        to re-authenticate.

        The request body carries the image type inside a `request_data`
        object, consistent with the other GET-but-with-body endpoints in
        this spec (the backend gates allow GET on this route and parse the
        body identically to a POST). A bare `{"type": "OVA"}` body or a
        `?type=` query parameter is rejected with `400 Bad Request`
        (`Missing image type parameter`).

        **Required permission:** Data Broker > Broker Service > View/Edit.
      requestBody:
        required: true
        description: Image type selector.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/DownloadImageRequest"
      responses:
        '200':
          description: Signed download metadata.
          content:
            application/json:
              schema:
                type: object
                required:
                - reply
                properties:
                  reply:
                    "$ref": "#/components/schemas/ImageDownloadInfo"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          "$ref": "#/components/responses/NotFound"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```
