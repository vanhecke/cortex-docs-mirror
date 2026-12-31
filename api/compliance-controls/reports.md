# Reports
Applies to: XSIAM XDR CLOUD
Other versions: XSIAM XDR CLOUD `../managed-services/reports.md`
src: xsiam-api/compliance-controls/reports, xdr-api/compliance-controls/reports, cortex-cloud-api/compliance-controls/reports

Operations for managing reports

## Get compliance reports

[only XSIAM]

> Retrieve archived compliance assessment reports with optional filtering, sorting and pagination.\
> \- The response is concatenated using AND condition (OR is not supported)\
> \- The maximum result set size is >100\
> \- Offset is the zero-based number of assessment profiles from the start of the result set\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Retrieve archived compliance assessment reports with optional filtering, sorting and pagination.\
> \- The response is concatenated using AND condition (OR is not supported)\
> \- The maximum result set size is >100\
> \- Offset is the zero-based number of assessment profiles from the start of the result set\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Retrieve archived compliance assessment reports with optional filtering, sorting and pagination.\
> \- The response is concatenated using AND condition (OR is not supported)\
> \- The maximum result set size is >100\
> \- Offset is the zero-based number of assessment profiles from the start of the result set\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Reports`

**POST** `/public_api/v1/compliance/get_reports` (getReports)
Request body (application/json, required):
- `request_data` (object, required)
  - `filters` (array of `ReportFilter`): Optional filters to apply to the reports
  - `search_from` (integer, minimum 0, default `0`): Starting index for pagination
  - `search_to` (integer, minimum 1): Ending index for pagination
  - `sort` (object): Sorting configuration
    - `field` (string, default `evaluation_time`, enum: standard_name, assessment_profile_name, asset_group_name, score, evaluation_time): Field to sort by
    - `keyword` (string, default `asc`, enum: asc, desc): Sort direction
Responses:
- 200: Successfully retrieved compliance reports
  - `reply` (object)
    - `filter_count` (integer): Number of reports matching the filter criteria
    - `reports` (array of `ComplianceReport`): List of compliance reports
    - `result_count` (integer): Number of reports returned in this response (filter + paging)
    - `total_count` (integer): Total number of reports in the archive
- 400: Bad request - invalid input parameters for reports
  - `Error`
- 500: Internal server error
  - `Error`

Schemas:
- `ReportFilter` (object)
  - `field` (required, enum: standard_name, assessment_profile_name, asset_group_name, score, evaluation_time): Identifies the compliance report field the filter should match. Filters are based on the following keywords: - `standard_name`: Standard name - `assessment_profile_name`: Assessment profile name - `asset_group_name`: Asset Group name - `score`: Compliance score - `evaluation_time`: Evaluation time
  - `operator` (required, enum: eq, neq, contains, not_contains, gte, lte, range, relative_timestamp): Identifies the comparison operator you want to use for this filter. Valid keywords are: `eq` / `neq` / `contains` / `not_contains`: - `standard_name`, `assessment_profile_name`, `asset_group_name`: String `gte` / `lte` / `range` / `relative_timestamp`: - `evaluation_time``: Integer in timestamp epoch milliseconds `gte` / `lte` / `eq` / `neq`: - `score`: Integer
  - `value` (required): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter.
    - oneOf:
      - (string): When the `field` value is one of the following, the `value` is type string: `standard_name`, `assessment_profile_name`, `asset_group_name`
      - (integer): When the `field` value is one of the following, the `value` is type integer: `evaluation_time`, `score`
    - (): Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter.
- `ComplianceReport` (object): Archived compliance assessment report
  - Archived compliance assessment report
  - `ASSESSMENT_PROFILE` (string): Assessment profile name
  - `ASSESSMENT_PROFILE_ID` (string): Assessment profile ID
  - `ASSET_GROUP` (string): Asset group name
  - `CONTROLS_STATUS` (array of object): Number of controls per status
    - `count` (integer)
    - `pretty_name` (string)
    - `value` (string)
  - `CSV_FILE_DELETED` (boolean): `true` when the CSV file is no longer available for download (by default, 3 days after the evaluation time)
  - `EVALUATION_TIME` (integer int64): Evaluation time, epoch milliseconds (UTC)
  - `FAILED_CONTROLS_SEVERITY` (array of object): Severity breakdown of failed controls
    - `count` (integer)
    - `pretty_name` (string)
    - `value` (string)
  - `REPORT_ID` (integer): Report ID. Use it as `report_id` in **Generate a download link for a compliance report**.
  - `SCORE` (number): Compliance score
  - `STANDARD_NAME` (string): Compliance standard name
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message

## Generate a download link for a compliance report

[only XSIAM]

> Generate a time-limited signed URL to download the PDF or CSV file of an archived compliance assessment report.\
> \
> This endpoint only serves reports that already exist in the reports archive. It does not generate a new report.\
> \
> \*\*Workflow:\*\*\
> 1\. Call \*\*Get compliance reports\*\* (\`/public\_api/v1/compliance/get\_reports\`) and take the \`REPORT\_ID\` of the report you want.\
> 2\. Call this endpoint with the \`report\_id\` and a \`file\_type\`.\
> 3\. Download the file from the returned \`signed\_url\`.\
> \
> \*\*File types:\*\*\
> \- \`pdf\`: the PDF report.\
> \- \`csv\`: a ZIP archive that contains the CSV report.\
> \
> \*\*Signed URL expiration:\*\* by default, the URL is valid for 30 minutes from the time it is generated. After it expires, call this endpoint again.\
> \
> \*\*CSV availability:\*\* by default, CSV files are kept for 3 days after the report's evaluation time. After that, \`CSV\_FILE\_DELETED\` is \`true\` in the \*\*Get compliance reports\*\* response and a \`csv\` request returns \`404\`. If the CSV file is not available, request the \`pdf\` file instead.\
> \
> \*\*Required role:\*\* Any role with \*\*Reports\*\* set to \*\*View\*\* (\`platform\_compliance\_report\_view\`).\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Generate a time-limited signed URL to download the PDF or CSV file of an archived compliance assessment report.\
> \
> This endpoint only serves reports that already exist in the reports archive. It does not generate a new report.\
> \
> \*\*Workflow:\*\*\
> 1\. Call \*\*Get compliance reports\*\* (\`/public\_api/v1/compliance/get\_reports\`) and take the \`REPORT\_ID\` of the report you want.\
> 2\. Call this endpoint with the \`report\_id\` and a \`file\_type\`.\
> 3\. Download the file from the returned \`signed\_url\`.\
> \
> \*\*File types:\*\*\
> \- \`pdf\`: the PDF report.\
> \- \`csv\`: a ZIP archive that contains the CSV report.\
> \
> \*\*Signed URL expiration:\*\* by default, the URL is valid for 30 minutes from the time it is generated. After it expires, call this endpoint again.\
> \
> \*\*CSV availability:\*\* by default, CSV files are kept for 3 days after the report's evaluation time. After that, \`CSV\_FILE\_DELETED\` is \`true\` in the \*\*Get compliance reports\*\* response and a \`csv\` request returns \`404\`. If the CSV file is not available, request the \`pdf\` file instead.\
> \
> \*\*Required role:\*\* Any role with \*\*Reports\*\* set to \*\*View\*\* (\`platform\_compliance\_report\_view\`).\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Generate a time-limited signed URL to download the PDF or CSV file of an archived compliance assessment report.\
> \
> This endpoint only serves reports that already exist in the reports archive. It does not generate a new report.\
> \
> \*\*Workflow:\*\*\
> 1\. Call \*\*Get compliance reports\*\* (\`/public\_api/v1/compliance/get\_reports\`) and take the \`REPORT\_ID\` of the report you want.\
> 2\. Call this endpoint with the \`report\_id\` and a \`file\_type\`.\
> 3\. Download the file from the returned \`signed\_url\`.\
> \
> \*\*File types:\*\*\
> \- \`pdf\`: the PDF report.\
> \- \`csv\`: a ZIP archive that contains the CSV report.\
> \
> \*\*Signed URL expiration:\*\* by default, the URL is valid for 30 minutes from the time it is generated. After it expires, call this endpoint again.\
> \
> \*\*CSV availability:\*\* by default, CSV files are kept for 3 days after the report's evaluation time. After that, \`CSV\_FILE\_DELETED\` is \`true\` in the \*\*Get compliance reports\*\* response and a \`csv\` request returns \`404\`. If the CSV file is not available, request the \`pdf\` file instead.\
> \
> \*\*Required role:\*\* Any role with \*\*Reports\*\* set to \*\*View\*\* (\`platform\_compliance\_report\_view\`).\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Reports`

**POST** `/public_api/v1/compliance/reports/generate-download-url` (generateReportDownloadUrl)
Request body (application/json, required): The report to download and the file type.:
- `request_data` (object, required)
  - `file_type` (string, required, enum: pdf, csv): File to download. `pdf` returns the PDF report. `csv` returns a ZIP archive that contains the CSV report.
  - `report_id` (integer, required): ID of the archived report. Use the `REPORT_ID` value returned by **Get compliance reports**.
Responses:
- 200: Signed URL generated.
  - `reply` (object, required)
    - `signed_url` (string uri, required): Signed Google Cloud Storage URL for the report file. By default, the URL is valid for 30 minutes from the time it is generated.
- 400: Bad request. `report_id` or `file_type` is missing or invalid.
  - `Error`
- 401: Authentication required
  - `ErrorResponse`
- 403: Caller lacks the required permission or the report exists but is outside the caller's authorized asset-group scope.
  - `Error`
- 404: Report doesn't exist or the requested archived file is unavailable or has been deleted.
  - `Error`
- 500: Internal server error.
  - `Error`

Schemas:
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
