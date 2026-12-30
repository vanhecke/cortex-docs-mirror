# Models

Path: Cortex Cloud APIs > Asset Compliance > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/asset-compliance/models
API version: 1.0.0
## The GetAssetComplianceRequest object

```yaml
components:
  schemas:
    GetAssetComplianceRequest:
      type: object
      description: Request payload for retrieving asset compliance data. Supports filtering, sorting, and pagination.
      required:
      - request_data
      properties:
        request_data:
          type: object
          required:
          - asset_id
          - last_evaluation_time
          properties:
            asset_id:
              type: string
              description: Asset identifier for which to retrieve control findings
            last_evaluation_time:
              type: integer
              format: int64
              description: Unix timestamp in milliseconds for the evaluation time
            filters:
              type: array
              items:
                "$ref": "#/components/schemas/FilterObject"
              description: Array of filter objects for filtering control findings
              default: []
            sort:
              allOf:
              - "$ref": "#/components/schemas/SortObject"
              description: Sort configuration (defaults to standard asc)
            search_from:
              type: integer
              minimum: 0
              default: 0
              description: Starting index for pagination
            search_to:
              type: integer
              minimum: 1
              maximum: 100
              default: 100
              description: Ending index for pagination
    FilterObject:
      type: object
      description: |-
        Filter criteria for querying asset compliance data. Supports filtering by standard, control, severity, status, category, or source.

        **Valid filter combinations:**

        For the complete list of supported fields, operators, and values, see [Asset Compliance Filter Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/asset-compliance/asset-compliance-papi-tables#asset-compliance-filter-fields).
      required:
      - field
      - operator
      - value
      properties:
        field:
          type: string
          enum:
          - standard
          - category
          - control
          - severity
          - status
          - source
          description: Field to filter on
        operator:
          type: string
          enum:
          - eq
          - neq
          - contains
          - not_contains
          description: 'Filter operator to apply. Note: `contains` and `not_contains` are only valid for string fields (standard, category, control, source).

            '
        value:
          type: string
          description: 'Value to filter by. For severity field, use: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`. For status field, use: `FAILED`, `PASSED`, `NOT_ASSESSED`.

            '
    SortObject:
      type: object
      description: Sorting criteria for query results. Specify field and direction.
      properties:
        field:
          type: string
          enum:
          - standard
          - category
          - control
          - severity
          - status
          description: Field to sort by
          default: standard
        keyword:
          type: string
          enum:
          - asc
          - desc
          default: asc
          description: Sort direction
```

## The AssetComplianceResponse object

```yaml
components:
  schemas:
    AssetComplianceResponse:
      type: object
      description: Response containing asset compliance data including compliance status, findings, and associated standards.
      properties:
        reply:
          type: object
          required:
          - total_count
          - result_count
          - filter_count
          - assets
          properties:
            total_count:
              type: integer
              description: Total number of control findings available
            result_count:
              type: integer
              description: Number of control findings returned after filtering and pagination
            filter_count:
              type: integer
              description: Number of control findings matching the applied filters
            assets:
              type: array
              items:
                "$ref": "#/components/schemas/ControlFinding"
              description: Array of control findings for the asset
    ControlFinding:
      type: object
      description: Compliance control finding information
      properties:
        STANDARD:
          type: string
          description: Name of the compliance standard
        STANDARD_REVISION:
          type: string
          description: Revision identifier of the compliance standard
        CATEGORY:
          type: string
          description: Control category or domain
        CONTROL_REVISION:
          type: string
          description: Revision identifier of the specific control
        CONTROL:
          type: string
          description: Control identifier and name
        SEVERITY:
          type: string
          enum:
          - SEV_010_INFO
          - SEV_020_LOW
          - SEV_030_MEDIUM
          - SEV_040_HIGH
          - SEV_050_CRITICAL
          description: Severity level of the control finding
        RULE_IDS:
          type: array
          items:
            type: string
          description: Array of rule identifiers associated with this finding
        LAST_EVALUATION_TIME:
          type: integer
          format: int64
          description: Unix timestamp of the last evaluation
        STATUS:
          type: string
          enum:
          - FAILED
          - PASSED
          - NOT_ASSESSED
          description: Assessment status of the control
        SOURCE:
          type: string
          description: Source of the control assessment
```

## The ControlFinding object

```yaml
components:
  schemas:
    ControlFinding:
      type: object
      description: Compliance control finding information
      properties:
        STANDARD:
          type: string
          description: Name of the compliance standard
        STANDARD_REVISION:
          type: string
          description: Revision identifier of the compliance standard
        CATEGORY:
          type: string
          description: Control category or domain
        CONTROL_REVISION:
          type: string
          description: Revision identifier of the specific control
        CONTROL:
          type: string
          description: Control identifier and name
        SEVERITY:
          type: string
          enum:
          - SEV_010_INFO
          - SEV_020_LOW
          - SEV_030_MEDIUM
          - SEV_040_HIGH
          - SEV_050_CRITICAL
          description: Severity level of the control finding
        RULE_IDS:
          type: array
          items:
            type: string
          description: Array of rule identifiers associated with this finding
        LAST_EVALUATION_TIME:
          type: integer
          format: int64
          description: Unix timestamp of the last evaluation
        STATUS:
          type: string
          enum:
          - FAILED
          - PASSED
          - NOT_ASSESSED
          description: Assessment status of the control
        SOURCE:
          type: string
          description: Source of the control assessment
```

## The FilterObject object

```yaml
components:
  schemas:
    FilterObject:
      type: object
      description: |-
        Filter criteria for querying asset compliance data. Supports filtering by standard, control, severity, status, category, or source.

        **Valid filter combinations:**

        For the complete list of supported fields, operators, and values, see [Asset Compliance Filter Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/asset-compliance/asset-compliance-papi-tables#asset-compliance-filter-fields).
      required:
      - field
      - operator
      - value
      properties:
        field:
          type: string
          enum:
          - standard
          - category
          - control
          - severity
          - status
          - source
          description: Field to filter on
        operator:
          type: string
          enum:
          - eq
          - neq
          - contains
          - not_contains
          description: 'Filter operator to apply. Note: `contains` and `not_contains` are only valid for string fields (standard, category, control, source).

            '
        value:
          type: string
          description: 'Value to filter by. For severity field, use: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`. For status field, use: `FAILED`, `PASSED`, `NOT_ASSESSED`.

            '
```

## The SortObject object

```yaml
components:
  schemas:
    SortObject:
      type: object
      description: Sorting criteria for query results. Specify field and direction.
      properties:
        field:
          type: string
          enum:
          - standard
          - category
          - control
          - severity
          - status
          description: Field to sort by
          default: standard
        keyword:
          type: string
          enum:
          - asc
          - desc
          default: asc
          description: Sort direction
```

## The ErrorResponse object

```yaml
components:
  schemas:
    ErrorResponse:
      type: object
      description: Standard error response returned when the API request fails.
      properties:
        reply:
          type: object
          required:
          - err_code
          - err_msg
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
```
