# Models

Path: Cortex Cloud APIs > Data Security Posture Management > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/data-security-posture-management/models
API version: Cortex Cloud
## The DasRequestBody object

```yaml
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
```

## The JsonElement object

```yaml
components:
  schemas:
    JsonElement:
      type: object
      properties: {}
```

## The JsonArray object

```yaml
components:
  schemas:
    JsonArray:
      type: array
      properties: {}
```

## The ErrorResponse object

```yaml
components:
  schemas:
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
    JsonArray:
      type: array
      properties: {}
```

## The DasResponseBodyMetadata object

```yaml
components:
  schemas:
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
```

## The DasResponseBody object

```yaml
components:
  schemas:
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
```

## The Map object

```yaml
components:
  schemas:
    Map:
      type: object
      properties: {}
```

## The Map_String object

```yaml
components:
  schemas:
    Map_String:
      type: string
```
