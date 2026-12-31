# Models
Applies to: XSIAM XDR CLOUD
src: xsiam-api/data-security-posture-management/models, xdr-api/data-security-posture-management/models, cortex-cloud-api/data-security-posture-management/models

## The DasRequestBody object

Schemas:
- `DasRequestBody` (object)
  - `filter` (object)
  - `next_page_token` (string)
  - `sort` (array)

## The JsonElement object

Schemas:
- `JsonElement` (object)

## The JsonArray object

Schemas:
- `JsonArray` (array)

## The ErrorResponse object

Schemas:
- `ErrorResponse` (object)
  - `err_extra` (`JsonArray`, required)
  - `err_msg` (string, required)
- `JsonArray` (array)

## The DasResponseBodyMetadata object

Schemas:
- `DasResponseBodyMetadata` (object)
  - `filter_count` (integer int32)
  - `next_page_token` (string)
  - `total_count` (integer int32)

## The DasResponseBody object

Schemas:
- `DasResponseBody` (object)
  - `data` (`JsonArray`, required)
  - `metadata` (`DasResponseBodyMetadata`, required)
- `DasResponseBodyMetadata` (object)
  - `filter_count` (integer int32)
  - `next_page_token` (string)
  - `total_count` (integer int32)
- `JsonArray` (array)

## The Map object

Schemas:
- `Map` (object)

## The Map\_String object

Schemas:
- `Map_String` (string)
  - (string)
