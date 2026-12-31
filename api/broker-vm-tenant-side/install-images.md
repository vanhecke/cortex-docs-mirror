# Install images
Applies to: XSIAM XDR CLOUD
src: xsiam-api/broker-vm-tenant-side/install-images, xdr-api/broker-vm-tenant-side/install-images, cortex-cloud-api/broker-vm-tenant-side/install-images

Obtain signed download URLs for the Broker VM installation images in the supported hypervisor formats (OVA, QCOW2, VHD, VHD\_AZURE, VMDK).

## Get a signed URL for a Broker VM install image

> Return a short-lived signed URL for the Broker VM installation\
> image in the requested hypervisor format. The signed URL is valid\
> for direct download from object storage; the caller does not need\
> to re-authenticate.\
> \
> The request body carries the image type inside a \`request\_data\`\
> object, consistent with the other GET-but-with-body endpoints in\
> this spec (the backend gates allow GET on this route and parse the\
> body identically to a POST). A bare \`{"type": "OVA"}\` body or a\
> \`?type=\` query parameter is rejected with \`400 Bad Request\`\
> (\`Missing image type parameter\`).\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.

[shared B0004 B0005]

Tag `images`

**GET** `/public_api/v1/brokers/images/` (downloadInstallImage)
Request body (application/json, required): Image type selector.:
- `DownloadImageRequest`
Responses:
- 200: Signed download metadata.
  - `reply` (`ImageDownloadInfo`, required)
- 400: Request validation failed. `errors` is present when the failure originates from Pydantic schema validation; otherwise only `description` is populated.
  - `PapiErrorEnvelope`
- 401: Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.
  - `PapiErrorEnvelope`
- 403: Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the targeted broker is a cluster member and the operation is rejected at that level.
  - `PapiErrorEnvelope`
- 404: The targeted resource does not exist.
  - `PapiErrorEnvelope`
- 500: Unexpected server-side failure.
  - `PapiErrorEnvelope`

Schemas:
- `DownloadImageRequest` (object): Body for `downloadInstallImage`. The `type` selector, nested inside `request_data`, picks the hypervisor image format.
  - Body for `downloadInstallImage`. The `type` selector, nested inside `request_data`, picks the hypervisor image format.
  - `request_data` (object, required)
    - `type` (`ImageType`, required)
- `ImageDownloadInfo` (object): Payload returned by `downloadInstallImage`. The `download_url` is a short-lived signed URL for direct image download.
  - Payload returned by `downloadInstallImage`. The `download_url` is a short-lived signed URL for direct image download.
  - `download_url` (string uri, required): Short-lived signed URL for direct image download.
  - `file_name` (string, required): Suggested filename for the download.
  - `image_type` (`ImageType`, required)
  - `version` (string): Broker VM platform version embedded in the image.
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `ImageType` (string, enum: OVA, QCOW2, VHD, VHD_AZURE, VMDK): Hypervisor format of a Broker VM install image.
  - (string, enum: OVA, QCOW2, VHD, VHD_AZURE, VMDK): Hypervisor format of a Broker VM install image.
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.
