# Models
Applies to: XSIAM XDR CLOUD
src: xsiam-api/asset-compliance/models, xdr-api/asset-compliance/models, cortex-cloud-api/asset-compliance/models

## The GetAssetComplianceRequest object

Schemas:
- `FilterObject` (object): Filter criteria for querying asset compliance data. Supports filtering by standard, control, severity, status, category, or source. **Valid filter combinations:** For the complete list of supported fields, operators, and values, see [Asset Compliance Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/asset-compliance/asset-compliance-papi-tables#asset-compliance-filter-fields).
  - Filter criteria for querying asset compliance data. Supports filtering by standard, control, severity, status, category, or source. **Valid filter combinations:** For the complete list of supported fields, operators, and values, see [Asset Compliance Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/asset-compliance/asset-compliance-papi-tables#asset-compliance-filter-fields).
  - `field` (string, required, enum: standard, category, control, severity, status, source): Field to filter on
  - `operator` (string, required, enum: eq, neq, contains, not_contains): Filter operator to apply. Note: `contains` and `not_contains` are only valid for string fields (standard, category, control, source).
  - `value` (string, required): Value to filter by. For severity field, use: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`. For status field, use: `FAILED`, `PASSED`, `NOT_ASSESSED`.
- `GetAssetComplianceRequest` (object): Request payload for retrieving asset compliance data. Supports filtering, sorting, and pagination.
  - Request payload for retrieving asset compliance data. Supports filtering, sorting, and pagination.
  - `request_data` (object, required)
    - `asset_id` (string, required): Asset identifier for which to retrieve control findings
    - `filters` (array of `FilterObject`, default `[]`): Array of filter objects for filtering control findings
    - `last_evaluation_time` (integer int64, required): Unix timestamp in milliseconds for the evaluation time
    - `search_from` (integer, minimum 0, default `0`): Starting index for pagination
    - `search_to` (integer, minimum 1, maximum 100, default `100`): Ending index for pagination
    - `sort` (): Sort configuration (defaults to standard asc)
      - allOf:
        - `SortObject`
      - (): Sort configuration (defaults to standard asc)
- `SortObject` (object): Sorting criteria for query results. Specify field and direction.
  - Sorting criteria for query results. Specify field and direction.
  - `field` (string, default `standard`, enum: standard, category, control, severity, status): Field to sort by
  - `keyword` (string, default `asc`, enum: asc, desc): Sort direction

## The AssetComplianceResponse object

Schemas:
- `AssetComplianceResponse` (object): Response containing asset compliance data including compliance status, findings, and associated standards.
  - Response containing asset compliance data including compliance status, findings, and associated standards.
  - `reply` (object)
    - `assets` (array of `ControlFinding`, required): Array of control findings for the asset
    - `filter_count` (integer, required): Number of control findings matching the applied filters
    - `result_count` (integer, required): Number of control findings returned after filtering and pagination
    - `total_count` (integer, required): Total number of control findings available
- `ControlFinding` (object): Compliance control finding information
  - Compliance control finding information
  - `CATEGORY` (string): Control category or domain
  - `CONTROL` (string): Control identifier and name
  - `CONTROL_REVISION` (string): Revision identifier of the specific control
  - `LAST_EVALUATION_TIME` (integer int64): Unix timestamp of the last evaluation
  - `RULE_IDS` (array of string): Array of rule identifiers associated with this finding
  - `SEVERITY` (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL): Severity level of the control finding
  - `SOURCE` (string): Source of the control assessment
  - `STANDARD` (string): Name of the compliance standard
  - `STANDARD_REVISION` (string): Revision identifier of the compliance standard
  - `STATUS` (string, enum: FAILED, PASSED, NOT_ASSESSED): Assessment status of the control

## The ControlFinding object

Schemas:
- `ControlFinding` (object): Compliance control finding information
  - Compliance control finding information
  - `CATEGORY` (string): Control category or domain
  - `CONTROL` (string): Control identifier and name
  - `CONTROL_REVISION` (string): Revision identifier of the specific control
  - `LAST_EVALUATION_TIME` (integer int64): Unix timestamp of the last evaluation
  - `RULE_IDS` (array of string): Array of rule identifiers associated with this finding
  - `SEVERITY` (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL): Severity level of the control finding
  - `SOURCE` (string): Source of the control assessment
  - `STANDARD` (string): Name of the compliance standard
  - `STANDARD_REVISION` (string): Revision identifier of the compliance standard
  - `STATUS` (string, enum: FAILED, PASSED, NOT_ASSESSED): Assessment status of the control

## The FilterObject object

Schemas:
- `FilterObject` (object): Filter criteria for querying asset compliance data. Supports filtering by standard, control, severity, status, category, or source. **Valid filter combinations:** For the complete list of supported fields, operators, and values, see [Asset Compliance Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/asset-compliance/asset-compliance-papi-tables#asset-compliance-filter-fields).
  - Filter criteria for querying asset compliance data. Supports filtering by standard, control, severity, status, category, or source. **Valid filter combinations:** For the complete list of supported fields, operators, and values, see [Asset Compliance Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/asset-compliance/asset-compliance-papi-tables#asset-compliance-filter-fields).
  - `field` (string, required, enum: standard, category, control, severity, status, source): Field to filter on
  - `operator` (string, required, enum: eq, neq, contains, not_contains): Filter operator to apply. Note: `contains` and `not_contains` are only valid for string fields (standard, category, control, source).
  - `value` (string, required): Value to filter by. For severity field, use: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`. For status field, use: `FAILED`, `PASSED`, `NOT_ASSESSED`.

## The SortObject object

Schemas:
- `SortObject` (object): Sorting criteria for query results. Specify field and direction.
  - Sorting criteria for query results. Specify field and direction.
  - `field` (string, default `standard`, enum: standard, category, control, severity, status): Field to sort by
  - `keyword` (string, default `asc`, enum: asc, desc): Sort direction

## The ErrorResponse object

Schemas:
- `ErrorResponse` (object): Standard error response returned when the API request fails.
  - Standard error response returned when the API request fails.
  - `reply` (object)
    - `err_code` (integer, required): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string, required): Error message describing what went wrong
