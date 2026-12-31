# Compliance Assets
Applies to: XSIAM XDR CLOUD
src: xsiam-api/compliance-controls/compliance-assets, xdr-api/compliance-controls/compliance-assets, cortex-cloud-api/compliance-controls/compliance-assets

Operations for retrieving compliance assets

## Get compliance assets

[only XSIAM XDR]

> Retrieve compliance assets with required assessment profile revision and last evaluation time, with optional filtering, sorting and pagination.\
> \
> \*\*Filtering Support:\*\*\
> \- \*\*String fields\*\* (\`asset\_name\`, \`rule\_name\`, \`control\_name\`, \`rule\_type\`): \`eq\`, \`neq\`, \`contains\`, \`not\_contains\`\
> \- \*\*Status fields\*\* (\`asset\_type\`, \`status\`, \`severity\`): \`eq\`, \`neq\`\
> \- Status valid values: \[\`Failed\`, \`Passed\`, \`Not Assessed\`] (case-sensitive). The \`STATUS\` field in the response uses the values \`FAILED\`, \`PASSED\`, and \`NOT\_ASSESSED\`.\
> \- Severity valid values: \[\`low\`, \`medium\`, \`high\`, \`critical\`, \`info\`, \`informational\`]\
> \
> \*\*Sorting Support:\*\*\
> \- Available fields: \`asset\_name\`, \`asset\_type\`, \`status\`, \`rule\_name\`, \`control\_name\`, \`severity\`, \`rule\_type\`\
> \- Sort orders: \`asc\`, \`desc\`\
> \- Default: \`asset\_name\` in ascending order\
> \
> \*\*Pagination:\*\* (max number of elements is 100)\
> \
> \*\*Required license:\*\* Cortex

[/only]

[only CLOUD]

> Retrieve compliance assets with required assessment profile revision and last evaluation time, with optional filtering, sorting and pagination.\
> \
> \*\*Filtering Support:\*\*\
> \- \*\*String fields\*\* (\`asset\_name\`, \`rule\_name\`, \`control\_name\`, \`rule\_type\`): \`eq\`, \`neq\`, \`contains\`, \`not\_contains\`\
> \- \*\*Status fields\*\* (\`asset\_type\`, \`status\`, \`severity\`): \`eq\`, \`neq\`\
> \- Status valid values: \[\`Failed\`, \`Passed\`, \`Not Assessed\`] (case-sensitive). The \`STATUS\` field in the response uses the values \`FAILED\`, \`PASSED\`, and \`NOT\_ASSESSED\`.\
> \- Severity valid values: \[\`low\`, \`medium\`, \`high\`, \`critical\`, \`info\`, \`informational\`]\
> \
> \*\*Sorting Support:\*\*\
> \- Available fields: \`asset\_name\`, \`asset\_type\`, \`status\`, \`rule\_name\`, \`control\_name\`, \`severity\`, \`rule\_type\`\
> \- Sort orders: \`asc\`, \`desc\`\
> \- Default: \`asset\_name\` in ascending order\
> \
> \*\*Pagination:\*\* (max number of elements is 100)\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Compliance Assets`

**POST** `/public_api/v1/compliance/get_assets` (getComplianceAssets)
Request body (application/json, required):
- `GetAssetsRequest`
Responses:
- 200: Successfully retrieved compliance assets
  - `AssetsResponse`
- 400: Bad request - invalid input parameters
  - `Error`
- 401: Authentication required
  - `ErrorResponse`
- 403: Access denied - insufficient permissions
  - `ErrorResponse`
- 500: Internal server error
  - `Error`

Schemas:
- `GetAssetsRequest` (object)
  - `request_data` (object, required)
    - `assessment_profile_revision` (string, required): Assessment profile revision identifier
    - `filters` (array of `AssetFilterObject`): Array of filter objects for filtering assets
    - `last_evaluation_time` (integer int64, required): Last evaluation timestamp in epoch format
    - `search_from` (integer, minimum 0, default `0`): Starting index for pagination
    - `search_to` (integer, minimum 1, default `100`): Ending index for pagination
    - `sort` (`AssetSortObject`)
- `AssetsResponse` (object)
  - `reply` (object)
    - `assets` (array of `ComplianceAsset`): Array of compliance assets
    - `filter_count` (integer): Number of assets matching the applied filters
    - `result_count` (integer): Number of assets matching the applied filters + paging
    - `total_count` (integer): Total number of assets available
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer, required): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string, required): Error message describing what went wrong
- `AssetFilterObject` (object): Filter object for querying compliance assets
  - allOf:
    - if:
      - `field` (enum: asset_name, rule_name, control_name, rule_type, ASSET_NAME, RULE_NAME, CONTROL_NAME, RULE_TYPE)
    - then:
      - `operator` (enum: eq, neq, contains, not_contains)
    - if:
      - `field` (enum: asset_type, status, severity, ASSET_TYPE, STATUS, SEVERITY)
    - then:
      - `operator` (enum: eq, neq)
    - if:
      - `field` (enum: status, STATUS)
    - then:
      - `value` (enum: Failed, Passed, Not Assessed)
    - if:
      - `field` (enum: severity, SEVERITY)
    - then:
      - `value` (enum: low, medium, high, critical, info, informational)
  - Filter object for querying compliance assets
  - `field` (string, required, enum: asset_name, asset_type, status, rule_name, control_name, severity, rule_type, SEVERITY, ASSET_NAME, ASSET_TYPE, STATUS, RULE_NAME, CONTROL_NAME, RULE_TYPE): Field to filter on
  - `operator` (string, required): Filter operator to apply
  - `value` (string, required): Value to filter by
- `AssetSortObject` (object)
  - `field` (string, default `asset_name`, enum: asset_name, asset_type, status, rule_name, control_name, severity, rule_type): Field to sort by
  - `keyword` (string, default `asc`, enum: asc, desc): Sort direction
- `ComplianceAsset` (object): Compliance asset information
  - Compliance asset information
  - `ASSET_ID` (string): Identifier for the asset
  - `ASSET_NAME` (string): Name of the asset
  - `ASSET_STRONG_ID` (string): Strong identifier for the asset
  - `ASSET_TYPE` (string): Type of the asset
  - `CONTROL` (string): Associated compliance control
  - `CONTROL_REVISION_ID` (integer int64): Identifier for the associated compliance control
  - `ORGANIZATION` (string): Organization identifier
  - `PROVIDER` (string): Cloud provider
  - `REALM` (string): Realm identifier
  - `REGION` (string): Geographic region
  - `RULE_NAME` (string): Name of the compliance rule
  - `RULE_REVISION_ID` (string): Identifier for the compliance rule
  - `RULE_TYPE` (string): Type of the compliance rule
  - `SEVERITY` (string, enum: low, medium, high, critical): Severity level of the compliance issue
  - `SOURCE` (string): Asset source
  - `STATUS` (string, enum: FAILED, PASSED, NOT_ASSESSED): Compliance status of the asset
  - `TAGS` (object): Asset tags
    - (any key: string)
