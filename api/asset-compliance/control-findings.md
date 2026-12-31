# Control Findings
Applies to: XSIAM XDR CLOUD
src: xsiam-api/asset-compliance/control-findings, xdr-api/asset-compliance/control-findings, cortex-cloud-api/asset-compliance/control-findings

REST API for retrieving compliance results for an asset.

## Get asset compliance results

> Retrieve compliance standard and control results for a specific asset ID, with optional filtering, sorting and pagination.\
> \
> Required params:\
> \- \`asset\_id\` (string) - The asset identifier\
> \- \`last\_evaluation\_time\` (integer) - Unix timestamp in milliseconds for the evaluation time\
> \
> \*\*Filtering Support:\*\*\
> \- \*\*String fields\*\* (\`standard\`, \`category\`, \`control\`, \`source\`): \`eq\`, \`neq\`, \`contains\`, \`not\_contains\`\
> \- \*\*Status fields\*\* (\`status\`, \`severity\`): \`eq\`, \`neq\`\
> \- Status valid values: \[\`FAILED\`, \`PASSED\`, \`NOT\_ASSESSED\`]\
> \- Severity valid values: \[\`SEV\_010\_INFO\`, \`SEV\_020\_LOW\`, \`SEV\_030\_MEDIUM\`, \`SEV\_040\_HIGH\`, \`SEV\_050\_CRITICAL\`]\
> \
> \*\*Sorting Support:\*\*\
> \- Available fields: \`standard\`, \`category\`, \`control\`, \`severity\`, \`status\`\
> \- Sort orders: \`asc\`, \`desc\`\
> \- Default: \`standard\` in ascending order\
> \
> \*\*Pagination:\*\* (max number of elements is 100)

[shared B0003]

Authentication:
- `XDRAuth` (type apiKey, in header, name x-xdr-auth-id): Cortex API Key ID for authentication
- `XDRAuthToken` (type apiKey, in header, name Authorization): Cortex API Key for authentication

Tag `Control Findings`

**POST** `/public_api/v1/compliance/get_asset` (getAssetCompliance)
Request body (application/json, required):
- `GetAssetComplianceRequest`
Responses:
- 200: Successfully retrieved control findings
  - `AssetComplianceResponse`
- 400: Bad request - invalid parameters or request format
  - `ErrorResponse`
- 401: Authentication required
  - `ErrorResponse`
- 403: Access denied - insufficient permissions
  - `ErrorResponse`
- 500: Internal server error
  - `ErrorResponse`

Schemas:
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
- `AssetComplianceResponse` (object): Response containing asset compliance data including compliance status, findings, and associated standards.
  - Response containing asset compliance data including compliance status, findings, and associated standards.
  - `reply` (object)
    - `assets` (array of `ControlFinding`, required): Array of control findings for the asset
    - `filter_count` (integer, required): Number of control findings matching the applied filters
    - `result_count` (integer, required): Number of control findings returned after filtering and pagination
    - `total_count` (integer, required): Total number of control findings available
- `ErrorResponse` (object): Standard error response returned when the API request fails.
  - Standard error response returned when the API request fails.
  - `reply` (object)
    - `err_code` (integer, required): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string, required): Error message describing what went wrong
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
- `FilterObject` (object): Filter criteria for querying asset compliance data. Supports filtering by standard, control, severity, status, category, or source. **Valid filter combinations:** For the complete list of supported fields, operators, and values, see [Asset Compliance Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/asset-compliance/asset-compliance-papi-tables#asset-compliance-filter-fields).
  - Filter criteria for querying asset compliance data. Supports filtering by standard, control, severity, status, category, or source. **Valid filter combinations:** For the complete list of supported fields, operators, and values, see [Asset Compliance Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/asset-compliance/asset-compliance-papi-tables#asset-compliance-filter-fields).
  - `field` (string, required, enum: standard, category, control, severity, status, source): Field to filter on
  - `operator` (string, required, enum: eq, neq, contains, not_contains): Filter operator to apply. Note: `contains` and `not_contains` are only valid for string fields (standard, category, control, source).
  - `value` (string, required): Value to filter by. For severity field, use: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`. For status field, use: `FAILED`, `PASSED`, `NOT_ASSESSED`.
- `SortObject` (object): Sorting criteria for query results. Specify field and direction.
  - Sorting criteria for query results. Specify field and direction.
  - `field` (string, default `standard`, enum: standard, category, control, severity, status): Field to sort by
  - `keyword` (string, default `asc`, enum: asc, desc): Sort direction
