# Inventory
Applies to: XDR CLOUD
src: xdr-api/data-security-posture-management/inventory, cortex-cloud-api/data-security-posture-management/inventory

The Cortex Data Security solution is an agentless multi-cloud data security platform that discovers, classifies, protects, and governs sensitive data.

## Get data pattern inventory

[only XDR]

> Get all data patterns found in the environment, including high-level aggregations for each of them.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Get all data patterns found in the environment, including high-level aggregations for each of them.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Inventory`

**POST** `/public_api/v1/data-security/data-patterns` (postGetDataPatternInventory)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `DasRequestBody`
Responses:
- 200: OK
  - `DasResponseBody`
- 400: Bad Request
  - `ErrorResponse`
- 500: Internal Server Error
  - `ErrorResponse`

Schemas:
- `DasRequestBody` (object)
  - `filter` (object)
  - `next_page_token` (string)
  - `sort` (array)
- `DasResponseBody` (object)
  - `data` (`JsonArray`, required)
  - `metadata` (`DasResponseBodyMetadata`, required)
- `ErrorResponse` (object)
  - `err_extra` (`JsonArray`, required)
  - `err_msg` (string, required)
- `DasResponseBodyMetadata` (object)
  - `filter_count` (integer int32)
  - `next_page_token` (string)
  - `total_count` (integer int32)
- `JsonArray` (array)

## Get field inventory details

[only XDR]

> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Inventory`

**POST** `/public_api/v1/data-security/objects/fields` (postGetFieldInventoryDetails)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `DasRequestBody`
Responses:
- 200: OK
  - `DasResponseBody`
- 400: Bad Request
  - `ErrorResponse`
- 500: Internal Server Error
  - `ErrorResponse`

Schemas:
- `DasRequestBody` (object)
  - `filter` (object)
  - `next_page_token` (string)
  - `sort` (array)
- `DasResponseBody` (object)
  - `data` (`JsonArray`, required)
  - `metadata` (`DasResponseBodyMetadata`, required)
- `ErrorResponse` (object)
  - `err_extra` (`JsonArray`, required)
  - `err_msg` (string, required)
- `DasResponseBodyMetadata` (object)
  - `filter_count` (integer int32)
  - `next_page_token` (string)
  - `total_count` (integer int32)
- `JsonArray` (array)

## Get file inventory details

[only XDR]

> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Inventory`

**POST** `/public_api/v1/data-security/objects/files` (postGetFileInventoryDetails)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `DasRequestBody`
Responses:
- 200: OK
  - `DasResponseBody`
- 400: Bad Request
  - `ErrorResponse`
- 500: Internal Server Error
  - `ErrorResponse`

Schemas:
- `DasRequestBody` (object)
  - `filter` (object)
  - `next_page_token` (string)
  - `sort` (array)
- `DasResponseBody` (object)
  - `data` (`JsonArray`, required)
  - `metadata` (`DasResponseBodyMetadata`, required)
- `ErrorResponse` (object)
  - `err_extra` (`JsonArray`, required)
  - `err_msg` (string, required)
- `DasResponseBodyMetadata` (object)
  - `filter_count` (integer int32)
  - `next_page_token` (string)
  - `total_count` (integer int32)
- `JsonArray` (array)
