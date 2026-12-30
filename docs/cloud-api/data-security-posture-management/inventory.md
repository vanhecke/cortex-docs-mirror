# Inventory

Path: Cortex Cloud APIs > Data Security Posture Management > Inventory
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/data-security-posture-management/inventory
Server: https://api-yourfqdn
API version: Cortex Cloud
The Cortex Cloud Data Security solution is an agentless multi-cloud data security platform that discovers, classifies, protects, and governs sensitive data.

## Get data pattern inventory

> Get all data patterns found in the environment, including high-level aggregations for each of them.\
> \
> **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

```yaml
paths:
  "/public_api/v1/data-security/data-patterns":
    post:
      description: |-
        Get all data patterns found in the environment, including high-level aggregations for each of them.

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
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
      tags:
      - Inventory
      requestBody:
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/DasRequestBody"
        required: true
      responses:
        '200':
          description: OK
          content:
            "*/*":
              schema:
                "$ref": "#/components/schemas/DasResponseBody"
        '400':
          description: Bad Request
          content:
            "*/*":
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '500':
          description: Internal Server Error
          content:
            "*/*":
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
      summary: Get data pattern inventory
      operationId: postGetDataPatternInventory
components:
  schemas:
    DasRequestBody:
      type: object
      properties:
        filter:
          type: object
          properties: {}
        sort:
          type: array
          properties: {}
        next_page_token:
          type: string
          properties: {}
    DasResponseBody:
      type: object
      properties:
        data:
          "$ref": "#/components/schemas/JsonArray"
        metadata:
          "$ref": "#/components/schemas/DasResponseBodyMetadata"
      required:
      - data
      - metadata
    JsonArray:
      type: array
      properties: {}
    DasResponseBodyMetadata:
      type: object
      properties:
        total_count:
          type: integer
          format: int32
        filter_count:
          type: integer
          format: int32
        next_page_token:
          type: string
    ErrorResponse:
      type: object
      properties:
        err_msg:
          type: string
        err_extra:
          "$ref": "#/components/schemas/JsonArray"
      required:
      - err_msg
      - err_extra
```

## Get field inventory details

```yaml
paths:
  "/public_api/v1/data-security/objects/fields":
    post:
      description: "**Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management."
      tags:
      - Inventory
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
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/DasRequestBody"
        required: true
      responses:
        '200':
          description: OK
          content:
            "*/*":
              schema:
                "$ref": "#/components/schemas/DasResponseBody"
        '400':
          description: Bad Request
          content:
            "*/*":
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '500':
          description: Internal Server Error
          content:
            "*/*":
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
      summary: Get field inventory details
      operationId: postGetFieldInventoryDetails
components:
  schemas:
    DasRequestBody:
      type: object
      properties:
        filter:
          type: object
          properties: {}
        sort:
          type: array
          properties: {}
        next_page_token:
          type: string
          properties: {}
    DasResponseBody:
      type: object
      properties:
        data:
          "$ref": "#/components/schemas/JsonArray"
        metadata:
          "$ref": "#/components/schemas/DasResponseBodyMetadata"
      required:
      - data
      - metadata
    JsonArray:
      type: array
      properties: {}
    DasResponseBodyMetadata:
      type: object
      properties:
        total_count:
          type: integer
          format: int32
        filter_count:
          type: integer
          format: int32
        next_page_token:
          type: string
    ErrorResponse:
      type: object
      properties:
        err_msg:
          type: string
        err_extra:
          "$ref": "#/components/schemas/JsonArray"
      required:
      - err_msg
      - err_extra
```

## Get file inventory details

```yaml
paths:
  "/public_api/v1/data-security/objects/files":
    post:
      description: "**Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management."
      tags:
      - Inventory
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
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/DasRequestBody"
        required: true
      responses:
        '200':
          description: OK
          content:
            "*/*":
              schema:
                "$ref": "#/components/schemas/DasResponseBody"
        '400':
          description: Bad Request
          content:
            "*/*":
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '500':
          description: Internal Server Error
          content:
            "*/*":
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
      summary: Get file inventory details
      operationId: postGetFileInventoryDetails
components:
  schemas:
    DasRequestBody:
      type: object
      properties:
        filter:
          type: object
          properties: {}
        sort:
          type: array
          properties: {}
        next_page_token:
          type: string
          properties: {}
    DasResponseBody:
      type: object
      properties:
        data:
          "$ref": "#/components/schemas/JsonArray"
        metadata:
          "$ref": "#/components/schemas/DasResponseBodyMetadata"
      required:
      - data
      - metadata
    JsonArray:
      type: array
      properties: {}
    DasResponseBodyMetadata:
      type: object
      properties:
        total_count:
          type: integer
          format: int32
        filter_count:
          type: integer
          format: int32
        next_page_token:
          type: string
    ErrorResponse:
      type: object
      properties:
        err_msg:
          type: string
        err_extra:
          "$ref": "#/components/schemas/JsonArray"
      required:
      - err_msg
      - err_extra
```
