# Compliance Assets

Path: Cortex Cloud APIs > Compliance Controls > Compliance Assets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/compliance-controls/compliance-assets
Server: https://{tenant}.xdr.{region}.paloaltonetworks.com
API version: Cortex Cloud
Operations for retrieving compliance assets

## Get compliance assets

> Retrieve compliance assets with required assessment profile revision and last evaluation time, with optional filtering, sorting and pagination.\
> \
> **Filtering Support:**\
> - **String fields** (`asset_name`, `rule_name`, `control_name`, `rule_type`): `eq`, `neq`, `contains`, `not_contains`\
> - **Status fields** (`asset_type`, `status`, `severity`): `eq`, `neq`\
> - Status valid values: [`Failed`, `Passed`, `Not Assessed`] (case-sensitive). The `STATUS` field in the response uses the values `FAILED`, `PASSED`, and `NOT_ASSESSED`.\
> - Severity valid values: [`low`, `medium`, `high`, `critical`, `info`, `informational`]\
> \
> **Sorting Support:**\
> - Available fields: `asset_name`, `asset_type`, `status`, `rule_name`, `control_name`, `severity`, `rule_type`\
> - Sort orders: `asc`, `desc`\
> - Default: `asset_name` in ascending order\
> \
> **Pagination:** (max number of elements is 100)\
> \
> **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

```yaml
security:
- XDRAuth: []
  XDRAuthToken: []
components:
  securitySchemes:
    XDRAuth:
      type: apiKey
      in: header
      name: x-xdr-auth-id
      description: API Key ID for authentication
    XDRAuthToken:
      type: apiKey
      in: header
      name: Authorization
      description: API Key for authentication
  schemas:
    GetAssetsRequest:
      type: object
      required:
      - request_data
      properties:
        request_data:
          type: object
          required:
          - assessment_profile_revision
          - last_evaluation_time
          properties:
            assessment_profile_revision:
              type: string
              description: Assessment profile revision identifier
            last_evaluation_time:
              type: integer
              format: int64
              description: Last evaluation timestamp in epoch format
            filters:
              type: array
              description: Array of filter objects for filtering assets
              items:
                "$ref": "#/components/schemas/AssetFilterObject"
            sort:
              "$ref": "#/components/schemas/AssetSortObject"
            search_from:
              type: integer
              minimum: 0
              default: 0
              description: Starting index for pagination
            search_to:
              type: integer
              minimum: 1
              default: 100
              description: Ending index for pagination
    AssetFilterObject:
      type: object
      description: Filter object for querying compliance assets
      required:
      - field
      - operator
      - value
      properties:
        field:
          type: string
          enum:
          - asset_name
          - asset_type
          - status
          - rule_name
          - control_name
          - severity
          - rule_type
          - SEVERITY
          - ASSET_NAME
          - ASSET_TYPE
          - STATUS
          - RULE_NAME
          - CONTROL_NAME
          - RULE_TYPE
          description: Field to filter on
        operator:
          type: string
          description: Filter operator to apply
        value:
          type: string
          description: Value to filter by
      allOf:
      - if:
          properties:
            field:
              enum:
              - asset_name
              - rule_name
              - control_name
              - rule_type
              - ASSET_NAME
              - RULE_NAME
              - CONTROL_NAME
              - RULE_TYPE
        then:
          properties:
            operator:
              enum:
              - eq
              - neq
              - contains
              - not_contains
      - if:
          properties:
            field:
              enum:
              - asset_type
              - status
              - severity
              - ASSET_TYPE
              - STATUS
              - SEVERITY
        then:
          properties:
            operator:
              enum:
              - eq
              - neq
      - if:
          properties:
            field:
              enum:
              - status
              - STATUS
        then:
          properties:
            value:
              enum:
              - Failed
              - Passed
              - Not Assessed
      - if:
          properties:
            field:
              enum:
              - severity
              - SEVERITY
        then:
          properties:
            value:
              enum:
              - low
              - medium
              - high
              - critical
              - info
              - informational
    AssetSortObject:
      type: object
      properties:
        field:
          type: string
          enum:
          - asset_name
          - asset_type
          - status
          - rule_name
          - control_name
          - severity
          - rule_type
          description: Field to sort by
          default: asset_name
        keyword:
          type: string
          enum:
          - asc
          - desc
          default: asc
          description: Sort direction
    AssetsResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            total_count:
              type: integer
              description: Total number of assets available
            result_count:
              type: integer
              description: Number of assets matching the applied filters + paging
            filter_count:
              type: integer
              description: Number of assets matching the applied filters
            assets:
              type: array
              description: Array of compliance assets
              items:
                "$ref": "#/components/schemas/ComplianceAsset"
    ComplianceAsset:
      type: object
      description: Compliance asset information
      properties:
        ASSET_ID:
          type: string
          description: Identifier for the asset
        ASSET_NAME:
          type: string
          description: Name of the asset
        ASSET_TYPE:
          type: string
          description: Type of the asset
        STATUS:
          type: string
          enum:
          - FAILED
          - PASSED
          - NOT_ASSESSED
          description: Compliance status of the asset
        RULE_NAME:
          type: string
          description: Name of the compliance rule
        CONTROL:
          type: string
          description: Associated compliance control
        RULE_REVISION_ID:
          type: string
          description: Identifier for the compliance rule
        CONTROL_REVISION_ID:
          type: integer
          format: int64
          description: Identifier for the associated compliance control
        SOURCE:
          type: string
          description: Asset source
        SEVERITY:
          type: string
          enum:
          - low
          - medium
          - high
          - critical
          description: Severity level of the compliance issue
        RULE_TYPE:
          type: string
          description: Type of the compliance rule
        PROVIDER:
          type: string
          description: Cloud provider
        REGION:
          type: string
          description: Geographic region
        REALM:
          type: string
          description: Realm identifier
        TAGS:
          type: object
          additionalProperties:
            type: string
          description: Asset tags
        ORGANIZATION:
          type: string
          nullable: true
          description: Organization identifier
        ASSET_STRONG_ID:
          type: string
          description: Strong identifier for the asset
    Error:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: Error code
            err_msg:
              type: string
              description: Error message
            err_extra:
              type: object
              description: Additional error details
    ErrorResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: Error code
            err_msg:
              type: string
              description: Error message describing what went wrong
            err_extra:
              type: object
              description: Additional error details
          required:
          - err_code
          - err_msg
  responses:
    BadRequest:
      description: Bad request - invalid input parameters
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
    Unauthorized:
      description: Authentication required
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    Forbidden:
      description: Access denied - insufficient permissions
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    InternalServerError:
      description: Internal server error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
paths:
  "/public_api/v1/compliance/get_assets":
    post:
      summary: Get compliance assets
      description: |-
        Retrieve compliance assets with required assessment profile revision and last evaluation time, with optional filtering, sorting and pagination.

        **Filtering Support:**
        - **String fields** (`asset_name`, `rule_name`, `control_name`, `rule_type`): `eq`, `neq`, `contains`, `not_contains`
        - **Status fields** (`asset_type`, `status`, `severity`): `eq`, `neq`
        - Status valid values: [`Failed`, `Passed`, `Not Assessed`] (case-sensitive). The `STATUS` field in the response uses the values `FAILED`, `PASSED`, and `NOT_ASSESSED`.
        - Severity valid values: [`low`, `medium`, `high`, `critical`, `info`, `informational`]

        **Sorting Support:**
        - Available fields: `asset_name`, `asset_type`, `status`, `rule_name`, `control_name`, `severity`, `rule_type`
        - Sort orders: `asc`, `desc`
        - Default: `asset_name` in ascending order

        **Pagination:** (max number of elements is 100)

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: getComplianceAssets
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetAssetsRequest"
      responses:
        '200':
          description: Successfully retrieved compliance assets
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AssetsResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      tags:
      - Compliance Assets
```
