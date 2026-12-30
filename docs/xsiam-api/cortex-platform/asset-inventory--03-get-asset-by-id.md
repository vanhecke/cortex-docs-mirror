# Asset Inventory

Path: Cortex XSIAM APIs > Cortex Platform > Asset Inventory
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/asset-inventory
Part: 3 of 3
## Get asset by ID

> Retrieve detailed information about the asset specified by asset ID.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/assets/{id}":
    get:
      tags:
      - Asset inventory
      summary: Get asset by ID
      operationId: get-public_api-v1-assets-by-id
      parameters:
      - name: id
        in: path
        description: Asset ID
        required: true
        schema:
          type: string
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      type: object
                      properties:
                        xdm.asset.last_observed:
                          type: integer
                          description: Timestamp of when the asset was last observed
                        xdm.asset.cloud.region:
                          type: string
                          description: Region of the cloud asset
                          nullable: true
                        xdm.asset.id:
                          type: string
                          description: Asset ID
                        xdm.asset.provider:
                          type: string
                        xdm.asset.first_observed:
                          type: integer
                          description: Timestamp of when the asset was first observed
                        xdm.asset.type.name:
                          type: string
                          description: Represents the provider-specific name for a particular asset within a category
                        xdm.asset.strong_id:
                          type: string
                        xdm.asset.name:
                          type: string
                          description: Asset name
                          nullable: true
                        xdm.asset.type.class:
                          type: string
                          description: The highest-level grouping of assets based on their general purpose or domain. It is a broad classification that defines the overall function of the assets.
                        xdm.asset.type.id:
                          type: string
                          description: Asset type ID
                        xdm.asset.type.category:
                          type: string
                          description: A more detailed grouping within a class. It categorizes assets based on their normalized function or common type, regardless of the provider or implementation.
                        issues_critical:
                          type: integer
                        xdm.asset.realm:
                          type: string
                        xdm.asset.group_ids:
                          type: array
                          description: List of asset group IDs
                          items:
                            type: string
                        cases_breakdown:
                          type: object
                          properties:
                            critical:
                              type: integer
                              description: Number of critical cases
                            high:
                              type: integer
                              description: Number of high cases
                            low:
                              type: integer
                              description: Number of low cases
                            medium:
                              type: integer
                              description: Number of medium cases
                        issues_breakdown:
                          type: object
                          properties:
                            critical:
                              type: integer
                              description: Number of critical issues
                            high:
                              type: integer
                              description: Number of high issues
                            low:
                              type: integer
                              description: Number of low issues
                            medium:
                              type: integer
                              description: Number of medium issues
                        cases_critical:
                          type: integer
                        xdm.asset.owners:
                          type: array
                          description: Names of the owners of the asset, for example email addresses or person names. Owners are collected from all sources that report the asset, and duplicates are removed. Can be used as a filter field in POST /public_api/v1/assets.
                          items:
                            type: string
                          nullable: true
                        xdm.asset.owners_obj:
                          type: array
                          description: The owners of the asset with their derivation details. Each object has the owner `name` and the `type` that describes how the owner was derived, for example `tag` (from a cloud tag) or `cmdb` (from a CMDB record). The same person can appear in more than one object, so this array can be longer than `xdm.asset.owners`. Returned for display and provenance. You cannot filter or sort by this field.
                          items:
                            type: object
                            properties:
                              name:
                                type: string
                                description: The owner name.
                              type:
                                type: string
                                description: How the owner was derived, for example `tag` or `cmdb`.
                          nullable: true
                        xdm.host.ipv4_addresses:
                          type: array
                          items:
                            type: string
                  metadata:
                    type: object
                    properties:
                      filter_count:
                        type: integer
                      total_count:
                        type: integer
        '403':
          description: Unauthorized
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/UnauthorizedErrorResponse"
        '404':
          description: Asset Not Found
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/NotFoundErrorResponse"
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GenericErrorResponse"
      description: |-
        Retrieve detailed information about the asset specified by asset ID.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
components:
  schemas:
    UnauthorizedErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
    NotFoundErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
    GenericErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
```

## Get raw fields of asset by ID

> Get the raw fields of the asset specified by asset ID.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/assets/{id}/raw_fields":
    get:
      tags:
      - Asset inventory
      summary: Get raw fields of asset by ID
      operationId: get-public_api-v1-assets-raw-fields-by-id
      parameters:
      - name: id
        in: path
        description: Asset ID
        required: true
        schema:
          type: string
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      data:
                        type: array
                        items:
                          type: object
                          properties:
                            xdm__asset__raw_fields:
                              type: object
                              properties:
                                Platform Discovery:
                                  type: object
                                  properties:
                                    Adjustable:
                                      type: boolean
                                    Description:
                                      type: string
                                    GlobalQuota:
                                      type: boolean
                                    QuotaAppliedAtLevel:
                                      type: string
                                    QuotaArn:
                                      type: string
                                    QuotaCode:
                                      type: string
                                    QuotaName:
                                      type: string
                                    ServiceCode:
                                      type: string
                                    ServiceName:
                                      type: string
                                    Unit:
                                      type: string
                                    Value:
                                      type: integer
                      metadata:
                        type: object
                        properties:
                          filter_count:
                            type: integer
                          total_count:
                            type: integer
        '403':
          description: Unauthorized
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/UnauthorizedErrorResponse"
        '404':
          description: Asset Not Found
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/NotFoundErrorResponse"
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GenericErrorResponse"
      description: |-
        Get the raw fields of the asset specified by asset ID.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
components:
  schemas:
    UnauthorizedErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
    NotFoundErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
    GenericErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
```

## Get schema of asset inventory

> Get the schema of the asset inventory, including the field names, pretty field names, and field type for every entry in the data model.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/assets/schema":
    get:
      tags:
      - Asset inventory
      summary: Get schema of asset inventory
      operationId: get-public_api-v1-assets-get-schema
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetSchemaResponse"
        '403':
          description: Unauthorized
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/UnauthorizedErrorResponse"
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GenericErrorResponse"
      description: |-
        Get the schema of the asset inventory, including the field names, pretty field names, and field type for every entry in the data model.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
components:
  schemas:
    GetSchemaResponse:
      type: object
      properties:
        reply:
          "$ref": "#/components/schemas/GetSchemaResponse_reply"
    GetSchemaResponse_reply:
      type: object
      properties:
        data:
          type: array
          items:
            "$ref": "#/components/schemas/SchemaField"
    SchemaField:
      type: object
      properties:
        field_name:
          type: string
          description: Data model field name
        field_pretty_name:
          type: string
          description: Data model pretty field name
        data_type:
          type: string
          enum:
          - TEXT
          - ENUM
          - INT
          - JSON
          - BOOLEAN
          - TIMESTAMP
          - FLOAT
          description: Data type
    UnauthorizedErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
    GenericErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
```

## Get enum values of specified field

```yaml
paths:
  "/public_api/v1/assets/enum/{field_name}":
    get:
      tags:
      - Asset inventory
      summary: Get enum values of specified field
      operationId: get-public_api-v1-assets-get-enum-by-field-name
      parameters:
      - name: field_name
        in: path
        description: Field name - must be of type Enum
        required: true
        schema:
          type: string
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/EnumValuesResponse"
        '400':
          description: Bad Request. The field does not exist or is not of type ENUM.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/BadRequestErrorResponse"
        '403':
          description: Unauthorized
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/UnauthorizedErrorResponse"
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GenericErrorResponse"
      description: "**Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus."
components:
  schemas:
    EnumValuesResponse:
      type: object
      properties:
        reply:
          "$ref": "#/components/schemas/EnumValuesResponse_reply"
    EnumValuesResponse_reply:
      type: object
      properties:
        data:
          type: array
          items:
            "$ref": "#/components/schemas/EnumField"
    EnumField:
      type: object
      properties:
        NAME:
          type: string
        PRETTY_NAME:
          type: string
    BadRequestErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
    UnauthorizedErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
    GenericErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
```
