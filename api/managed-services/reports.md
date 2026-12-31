# Reports
Applies to: XSIAM XDR CLOUD
Other versions: XSIAM XDR CLOUD `../compliance-controls/reports.md`
src: xsiam-api/managed-services/reports, xdr-api/managed-services/reports, cortex-cloud-api/managed-services/reports

APIs for retrieving MTH/MDR reports

## Get reports by source ID

> Retrieves one or more MTH/MDR reports by their \`xsoar\_source\_id\` values.\
> \
> \*\*Validation rules:\*\*\
> \- \`xsoar\_source\_ids\` is required and must be a non-empty string or a non-empty array of non-empty strings.\
> \
> \*\*Response notes — this endpoint differs from all the others:\*\*\
> \- Rows are returned \*\*exactly as stored in MySQL\*\*, so field names are \*\*lower\_snake\_case\*\* (\`xsoar\_source\_id\`, \`incident\_id\`, ...), unlike every other reports endpoint which returns UPPER\_SNAKE\_CASE.\
> \- \`attachments\` is the \*\*raw JSON column returned as a JSON-encoded string\*\* (for example \`"{}"\` or \`"{\\"update\_report/...\\": {...\}}"\`), not a parsed array.\
> \- There is \*\*no \`comments\` field\*\* on this response; comments are not joined here.\
> \- \`created\_by\` \*\*is\*\* included (it is absent from no shape, but note it is present here as a raw column).\
> \- The response is wrapped in \`reply.status\` / \`reply.data\`.\
> \
> \*\*Required licenses:\*\* MDR, MTH, Managed Cortex Pro, Managed Cortex Premium.\
> \
> \*\*Permissions:\*\* Users with Instance Administrator privileges only can access these endpoints.

Server: `https://api-yourfqdn`

Authentication:
- `Authorization` (type apiKey, in header, name Authorization): API Key for authentication

Tag `Reports`

**POST** `/public_api/v1/mth/child/get_reports_by_source_id` (postGetReportsBySourceId)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Request body for retrieving MTH/MDR reports by source ID.:
- `GetReportsBySourceIdRequestData`
- `request_data` (object): Request data wrapper
Responses:
- 200: Successful Response
  - `GetReportsBySourceIdResponse`
- 400: Bad Request - Invalid parameters or missing required fields
  - `BaseError`
- 401: Unauthorized - Invalid or missing API key
  - `BaseError`
- 403: Forbidden - Tenant not authorized for this endpoint, or the caller lacks Instance Administrator privileges
  - `BaseError`
- 500: Internal Server Error. Note: most business-logic and input-validation failures on these endpoints are also returned with HTTP 500 and `reply.err_code` 500, with the specific reason in `reply.err_extra`. Do not rely on a 400 status to detect a bad request; inspect `reply.err_extra`.
  - `BaseError`

Schemas:
- `GetReportsBySourceIdRequestData` (object)
  - `xsoar_source_ids` (required): A single XSOAR source ID or an array of XSOAR source IDs. Values must be non-empty strings.
    - oneOf:
      - (string)
      - (array of string, minItems 1)
    - (): A single XSOAR source ID or an array of XSOAR source IDs. Values must be non-empty strings.
- `GetReportsBySourceIdResponse` (object)
  - `reply` (object)
    - `data` (array of `ReportRawRow`): Array of raw report rows matching the requested source IDs. Note the lower_snake_case field names and the string-encoded `attachments`.
    - `status` (boolean): Operation success status
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (integer): Numeric error code, mirroring the HTTP status code. Most validation and business-logic failures on these endpoints return 500.
    - `err_extra` (string): Specific reason for the failure. This is the field to inspect when diagnosing a rejected request.
    - `err_msg` (string): Generic error message, for example `An error occurred while processing XDR public API`.
- `Classification` (string, enum: MTH, Unit 42 MDR): Classification of the report. Note the MDR value is the literal string `Unit 42 MDR`, not `MDR`.
  - (string, enum: MTH, Unit 42 MDR): Classification of the report. Note the MDR value is the literal string `Unit 42 MDR`, not `MDR`.
- `ReportRawRow` (object): MTH/MDR report as returned **only** by `get_reports_by_source_id`. This is the raw MySQL row: keys are lower_snake_case, `attachments` is a JSON-encoded string, and there is no `comments` field.
  - MTH/MDR report as returned **only** by `get_reports_by_source_id`. This is the raw MySQL row: keys are lower_snake_case, `attachments` is a JSON-encoded string, and there is no `comments` field.
  - `assigned_user` (string): Email/identifier of the assigned user
  - `assigned_user_pretty` (string): Display name of the assigned user
  - `attachments` (string): Raw MySQL JSON column, returned as a **JSON-encoded string**. `"{}"` when there are no attachments. Each key is the storage path and each value is an object with `attachment_name` and `attachment_size` (lower_snake_case).
  - `classification` (`Classification`)
  - `created_by` (string): Author of the report
  - `description` (string): Detailed description of the report
  - `incident_id` (integer int64): Associated incident ID
  - `insert_time` (integer int64): Creation timestamp in epoch milliseconds
  - `name` (string): Name/title of the report
  - `report_status` (`ReportStatusInternal`)
  - `report_type` (string): Type of the report
  - `severity` (`Severity`)
  - `update_time` (integer int64): Last update timestamp in epoch milliseconds
  - `xsoar_source_id` (string): Unique identifier of the report
- `ReportStatusInternal` (string, enum: NEW, IN_PROGRESS, ON_HOLD, RESOLVED_FP, RESOLVED_TP, RESOLVED_OTHER, RESOLVED_SECURITY_TESTING): Report status, expressed as its internal name. Always used in responses.
  - (string, enum: NEW, IN_PROGRESS, ON_HOLD, RESOLVED_FP, RESOLVED_TP, RESOLVED_OTHER, RESOLVED_SECURITY_TESTING): Report status, expressed as its internal name. Always used in responses.
- `Severity` (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN): Severity level of the report.
  - (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN): Severity level of the report.

## Get reports by incident ID

> Retrieves MTH/MDR reports associated with one or more incident IDs.\
> \
> \*\*Validation rules:\*\*\
> \- \`incident\_ids\` is required and must be a non-empty string or a non-empty array of non-empty \*\*strings\*\*. Numeric JSON values are rejected by input validation even though the underlying column is an integer — send IDs as strings.\
> \
> \*\*Response notes:\*\*\
> \- \`reply\` is a \*\*bare array\*\* of reports. Unlike \`get\_all\_reports\` and \`get\_reports\_by\_statuses\`, there is \*\*no \`DATA\`/\`COUNT\` wrapper\*\*, and unlike \`get\_reports\_by\_source\_id\` there is no \`status\`/\`data\` wrapper.\
> \- Reports use the \*\*UPPER\_SNAKE\_CASE\*\* shape (\`ReportUpperCase\`) and include the \`COMMENTS\` array and the parsed \`ATTACHMENTS\` array.\
> \- MTH reports typically have no incident association, so this endpoint mostly returns MDR reports.\
> \
> \*\*Required licenses:\*\* MDR, MTH, Managed Cortex Pro, Managed Cortex Premium.\
> \
> \*\*Permissions:\*\* Users with Instance Administrator privileges only can access these endpoints.

Server: `https://api-yourfqdn`

Authentication:
- `Authorization` (type apiKey, in header, name Authorization): API Key for authentication

Tag `Reports`

**POST** `/public_api/v1/mth/child/get_reports_by_incident_id` (postGetReportsByIncidentId)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Request body for retrieving MTH/MDR reports by incident ID.:
- `GetReportsByIncidentIdRequestData`
- `request_data` (object): Request data wrapper
Responses:
- 200: Successful Response
  - `GetReportsByIncidentIdResponse`
- 400: Bad Request - Invalid parameters or missing required fields
  - `BaseError`
- 401: Unauthorized - Invalid or missing API key
  - `BaseError`
- 403: Forbidden - Tenant not authorized for this endpoint, or the caller lacks Instance Administrator privileges
  - `BaseError`
- 500: Internal Server Error. Note: most business-logic and input-validation failures on these endpoints are also returned with HTTP 500 and `reply.err_code` 500, with the specific reason in `reply.err_extra`. Do not rely on a 400 status to detect a bad request; inspect `reply.err_extra`.
  - `BaseError`

Schemas:
- `GetReportsByIncidentIdRequestData` (object)
  - `incident_ids` (required): A single incident ID or an array of incident IDs. Values must be non-empty **strings**; numeric JSON values are rejected.
    - oneOf:
      - (string)
      - (array of string, minItems 1)
    - (): A single incident ID or an array of incident IDs. Values must be non-empty **strings**; numeric JSON values are rejected.
- `GetReportsByIncidentIdResponse` (object)
  - `reply` (array of `ReportUpperCase`): Bare array of report objects matching the requested incident IDs. There is no `DATA`/`COUNT` wrapper on this endpoint.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (integer): Numeric error code, mirroring the HTTP status code. Most validation and business-logic failures on these endpoints return 500.
    - `err_extra` (string): Specific reason for the failure. This is the field to inspect when diagnosing a rejected request.
    - `err_msg` (string): Generic error message, for example `An error occurred while processing XDR public API`.
- `Attachment` (object): A single parsed attachment entry. Keys are UPPER_SNAKE_CASE.
  - A single parsed attachment entry. Keys are UPPER_SNAKE_CASE.
  - `ATTACHMENT_NAME` (string): Original file name of the attachment. May be an empty string.
  - `ATTACHMENT_PATH` (string): Storage key of the attachment inside the public API GCS bucket
  - `ATTACHMENT_SIZE` (integer): Size of the attachment in bytes
- `Classification` (string, enum: MTH, Unit 42 MDR): Classification of the report. Note the MDR value is the literal string `Unit 42 MDR`, not `MDR`.
  - (string, enum: MTH, Unit 42 MDR): Classification of the report. Note the MDR value is the literal string `Unit 42 MDR`, not `MDR`.
- `EmbeddedComment` (object): A comment as embedded inside a `ReportUpperCase.COMMENTS` array. Keys are UPPER_SNAKE_CASE and the field set differs from the standalone `Comment` returned by `get_comments`.
  - A comment as embedded inside a `ReportUpperCase.COMMENTS` array. Keys are UPPER_SNAKE_CASE and the field set differs from the standalone `Comment` returned by `get_comments`.
  - `COMMENT_ATTACHMENTS` (array of `Attachment`): Parsed attachment metadata. Empty array when the comment has no attachments. Note these are metadata objects, not signed URLs — unlike the `get_comments` endpoint.
  - `COMMENT_CREATED_BY` (string): Author of the comment. For hunter-authored comments this is masked to the literal `Unit 42 Managed Services` unless the caller is an MTH research user.
  - `COMMENT_ID` (integer): Unique identifier of the comment
  - `COMMENT_INSERT_TIME` (integer int64): Creation timestamp in epoch milliseconds
  - `COMMENT_IS_HUNTER` (boolean): True when the comment was authored by a hunter/analyst rather than the customer
  - `COMMENT_TEXT` (string): Text content of the comment
  - `COMMENT_UPDATE_TIME` (integer int64): Last update timestamp in epoch milliseconds, or null if never edited
  - `COMMENT_USERNAME` (string): User name of the account that created the comment
- `ReportStatusInternal` (string, enum: NEW, IN_PROGRESS, ON_HOLD, RESOLVED_FP, RESOLVED_TP, RESOLVED_OTHER, RESOLVED_SECURITY_TESTING): Report status, expressed as its internal name. Always used in responses.
  - (string, enum: NEW, IN_PROGRESS, ON_HOLD, RESOLVED_FP, RESOLVED_TP, RESOLVED_OTHER, RESOLVED_SECURITY_TESTING): Report status, expressed as its internal name. Always used in responses.
- `ReportUpperCase` (object): MTH/MDR report as returned by `get_all_reports`, `get_reports_by_statuses`, `get_reports_by_incident_id`, `report/update/status`, and `report/update/assign`. All keys are UPPER_SNAKE_CASE.
  - MTH/MDR report as returned by `get_all_reports`, `get_reports_by_statuses`, `get_reports_by_incident_id`, `report/update/status`, and `report/update/assign`. All keys are UPPER_SNAKE_CASE.
  - `ASSIGNED_USER` (string): Email/identifier of the assigned user
  - `ASSIGNED_USER_PRETTY` (string): Display name of the assigned user
  - `ATTACHMENTS` (array of `Attachment`): Parsed attachment metadata. Empty array when the report has no attachments. **Always `null`** on the `report/update/status` and `report/update/assign` responses.
  - `CLASSIFICATION` (`Classification`)
  - `COMMENTS` (array of `EmbeddedComment`): Comments joined onto the report. Empty array when the report has no comments. **Always `null`** on the `report/update/status` and `report/update/assign` responses.
  - `CREATED_BY` (string): Author of the report. Normalized to `Unit42 Threat Hunting` or `Unit42 MDR` for Palo Alto Networks authored reports.
  - `DESCRIPTION` (string): Detailed description of the report
  - `INCIDENT_ID` (integer int64): Associated incident ID. Null for MTH reports, which are not incident-scoped.
  - `INSERT_TIME` (integer int64): Creation timestamp in epoch milliseconds
  - `NAME` (string): Name/title of the report
  - `REPORT_STATUS` (`ReportStatusInternal`)
  - `REPORT_TYPE` (string): Type of the report, as a display string. Examples: `Threat Report`, `Threat Report Update`, `Impact Report`, `Threat Inquiry`, `Threat Inquiry Update`, `Hunting Report`, `Emerging Threat Report`, `Active Campaigns Report`, `Baseline Hunting Report`, `Threat Profiling Report`, `Cyber Hygiene Report`, `Monthly Status Report`, `Evaluation Summary Report`, `Managed Case Report`.
  - `SEVERITY` (`Severity`)
  - `UPDATE_TIME` (integer int64): Last update timestamp in epoch milliseconds
  - `XSOAR_SOURCE_ID` (string): Unique identifier of the report
- `Severity` (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN): Severity level of the report.
  - (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN): Severity level of the report.

## Get all MTH/MDR reports

> Retrieves all MTH/MDR reports for the calling child tenant.\
> \
> This endpoint takes no request parameters; any supplied body is ignored. Send \`{}\`.\
> \
> \*\*Response notes:\*\*\
> \- Reports use the \*\*UPPER\_SNAKE\_CASE\*\* shape (\`ReportUpperCase\`) and include the joined \`COMMENTS\` array and the parsed \`ATTACHMENTS\` array.\
> \- \`COUNT\` is derived from the internal \`FILTER\_COUNT\` (number of reports matching the query). The internal \`TOTAL\_COUNT\` field is stripped from the response.\
> \- No paging is applied, so the full report set for the tenant is returned in one response.\
> \
> \*\*Required licenses:\*\* MDR, MTH, Managed Cortex Pro, Managed Cortex Premium.\
> \
> \*\*Permissions:\*\* Users with Instance Administrator privileges only can access these endpoints.

Server: `https://api-yourfqdn`

Authentication:
- `Authorization` (type apiKey, in header, name Authorization): API Key for authentication

Tag `Reports`

**POST** `/public_api/v1/mth/child/get_all_reports` (postGetAllReports)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Empty request body. No parameters are required; any supplied fields are ignored.:
- Empty request body. No parameters are required.
- `request_data` (object): Request data wrapper
Responses:
- 200: Successful Response
  - `GetAllReportsResponse`
- 400: Bad Request - Invalid parameters or missing required fields
  - `BaseError`
- 401: Unauthorized - Invalid or missing API key
  - `BaseError`
- 403: Forbidden - Tenant not authorized for this endpoint, or the caller lacks Instance Administrator privileges
  - `BaseError`
- 500: Internal Server Error. Note: most business-logic and input-validation failures on these endpoints are also returned with HTTP 500 and `reply.err_code` 500, with the specific reason in `reply.err_extra`. Do not rely on a 400 status to detect a bad request; inspect `reply.err_extra`.
  - `BaseError`

Schemas:
- `GetAllReportsResponse` (object)
  - `reply` (object)
    - `COUNT` (integer): Number of reports matching the applied filters
    - `DATA` (array of `ReportUpperCase`): Array of report objects matching the query
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (integer): Numeric error code, mirroring the HTTP status code. Most validation and business-logic failures on these endpoints return 500.
    - `err_extra` (string): Specific reason for the failure. This is the field to inspect when diagnosing a rejected request.
    - `err_msg` (string): Generic error message, for example `An error occurred while processing XDR public API`.
- `Attachment` (object): A single parsed attachment entry. Keys are UPPER_SNAKE_CASE.
  - A single parsed attachment entry. Keys are UPPER_SNAKE_CASE.
  - `ATTACHMENT_NAME` (string): Original file name of the attachment. May be an empty string.
  - `ATTACHMENT_PATH` (string): Storage key of the attachment inside the public API GCS bucket
  - `ATTACHMENT_SIZE` (integer): Size of the attachment in bytes
- `Classification` (string, enum: MTH, Unit 42 MDR): Classification of the report. Note the MDR value is the literal string `Unit 42 MDR`, not `MDR`.
  - (string, enum: MTH, Unit 42 MDR): Classification of the report. Note the MDR value is the literal string `Unit 42 MDR`, not `MDR`.
- `EmbeddedComment` (object): A comment as embedded inside a `ReportUpperCase.COMMENTS` array. Keys are UPPER_SNAKE_CASE and the field set differs from the standalone `Comment` returned by `get_comments`.
  - A comment as embedded inside a `ReportUpperCase.COMMENTS` array. Keys are UPPER_SNAKE_CASE and the field set differs from the standalone `Comment` returned by `get_comments`.
  - `COMMENT_ATTACHMENTS` (array of `Attachment`): Parsed attachment metadata. Empty array when the comment has no attachments. Note these are metadata objects, not signed URLs — unlike the `get_comments` endpoint.
  - `COMMENT_CREATED_BY` (string): Author of the comment. For hunter-authored comments this is masked to the literal `Unit 42 Managed Services` unless the caller is an MTH research user.
  - `COMMENT_ID` (integer): Unique identifier of the comment
  - `COMMENT_INSERT_TIME` (integer int64): Creation timestamp in epoch milliseconds
  - `COMMENT_IS_HUNTER` (boolean): True when the comment was authored by a hunter/analyst rather than the customer
  - `COMMENT_TEXT` (string): Text content of the comment
  - `COMMENT_UPDATE_TIME` (integer int64): Last update timestamp in epoch milliseconds, or null if never edited
  - `COMMENT_USERNAME` (string): User name of the account that created the comment
- `ReportStatusInternal` (string, enum: NEW, IN_PROGRESS, ON_HOLD, RESOLVED_FP, RESOLVED_TP, RESOLVED_OTHER, RESOLVED_SECURITY_TESTING): Report status, expressed as its internal name. Always used in responses.
  - (string, enum: NEW, IN_PROGRESS, ON_HOLD, RESOLVED_FP, RESOLVED_TP, RESOLVED_OTHER, RESOLVED_SECURITY_TESTING): Report status, expressed as its internal name. Always used in responses.
- `ReportUpperCase` (object): MTH/MDR report as returned by `get_all_reports`, `get_reports_by_statuses`, `get_reports_by_incident_id`, `report/update/status`, and `report/update/assign`. All keys are UPPER_SNAKE_CASE.
  - MTH/MDR report as returned by `get_all_reports`, `get_reports_by_statuses`, `get_reports_by_incident_id`, `report/update/status`, and `report/update/assign`. All keys are UPPER_SNAKE_CASE.
  - `ASSIGNED_USER` (string): Email/identifier of the assigned user
  - `ASSIGNED_USER_PRETTY` (string): Display name of the assigned user
  - `ATTACHMENTS` (array of `Attachment`): Parsed attachment metadata. Empty array when the report has no attachments. **Always `null`** on the `report/update/status` and `report/update/assign` responses.
  - `CLASSIFICATION` (`Classification`)
  - `COMMENTS` (array of `EmbeddedComment`): Comments joined onto the report. Empty array when the report has no comments. **Always `null`** on the `report/update/status` and `report/update/assign` responses.
  - `CREATED_BY` (string): Author of the report. Normalized to `Unit42 Threat Hunting` or `Unit42 MDR` for Palo Alto Networks authored reports.
  - `DESCRIPTION` (string): Detailed description of the report
  - `INCIDENT_ID` (integer int64): Associated incident ID. Null for MTH reports, which are not incident-scoped.
  - `INSERT_TIME` (integer int64): Creation timestamp in epoch milliseconds
  - `NAME` (string): Name/title of the report
  - `REPORT_STATUS` (`ReportStatusInternal`)
  - `REPORT_TYPE` (string): Type of the report, as a display string. Examples: `Threat Report`, `Threat Report Update`, `Impact Report`, `Threat Inquiry`, `Threat Inquiry Update`, `Hunting Report`, `Emerging Threat Report`, `Active Campaigns Report`, `Baseline Hunting Report`, `Threat Profiling Report`, `Cyber Hygiene Report`, `Monthly Status Report`, `Evaluation Summary Report`, `Managed Case Report`.
  - `SEVERITY` (`Severity`)
  - `UPDATE_TIME` (integer int64): Last update timestamp in epoch milliseconds
  - `XSOAR_SOURCE_ID` (string): Unique identifier of the report
- `Severity` (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN): Severity level of the report.
  - (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN): Severity level of the report.

## Get reports by statuses

> Retrieves MTH/MDR reports filtered by one or more status values.\
> \
> \*\*Validation rules:\*\*\
> \- \`report\_statuses\` is required and must be a non-empty \*\*array\*\* of strings. A bare string is rejected.\
> \- Each entry must be one of the supported \*\*display\*\* values: \`New\`, \`In Progress\`, \`On Hold\`, \`Resolved False Positive\`, \`Resolved True Positive\`, \`Resolved Other\`, \`Resolved Security Testing\`. There is no single \`Resolved\` value — the four resolved outcomes are distinct.\
> \- Invalid values fail the request with a message listing the supported statuses.\
> \
> \*\*Response notes:\*\*\
> \- Identical shape to \`get\_all\_reports\`: \`reply.DATA\` (array of \`ReportUpperCase\`) plus \`reply.COUNT\`.\
> \- \`REPORT\_STATUS\` in the response is the internal name (for example \`RESOLVED\_FP\`), not the display value used in the request.\
> \
> \*\*Required licenses:\*\* MDR, MTH, Managed Cortex Pro, Managed Cortex Premium.\
> \
> \*\*Permissions:\*\* Users with Instance Administrator privileges only can access these endpoints.

Server: `https://api-yourfqdn`

Authentication:
- `Authorization` (type apiKey, in header, name Authorization): API Key for authentication

Tag `Reports`

**POST** `/public_api/v1/mth/child/get_reports_by_statuses` (postGetReportsByStatuses)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Request body for retrieving MTH/MDR reports by statuses.:
- `GetReportsByStatusesRequestData`
- `request_data` (object): Request data wrapper
Responses:
- 200: Successful Response
  - `GetAllReportsResponse`
- 400: Bad Request - Invalid parameters or missing required fields
  - `BaseError`
- 401: Unauthorized - Invalid or missing API key
  - `BaseError`
- 403: Forbidden - Tenant not authorized for this endpoint, or the caller lacks Instance Administrator privileges
  - `BaseError`
- 500: Internal Server Error. Note: most business-logic and input-validation failures on these endpoints are also returned with HTTP 500 and `reply.err_code` 500, with the specific reason in `reply.err_extra`. Do not rely on a 400 status to detect a bad request; inspect `reply.err_extra`.
  - `BaseError`

[only XSIAM XDR]

Schemas:
- `GetReportsByStatusesRequestData` (object)
  - `report_statuses` (array of `ReportStatusDisplay`, required, minItems 1, items enum: New, In Progress, On Hold, Resolved): List of report statuses to filter by. At least one status must be provided. Each value must be one of the supported status values.
- `GetAllReportsResponse` (object)
  - `reply` (object)
    - `COUNT` (integer): Number of reports matching the applied filters
    - `DATA` (array of `ReportUpperCase`): Array of report objects matching the query
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (integer): Numeric error code, mirroring the HTTP status code. Most validation and business-logic failures on these endpoints return 500.
    - `err_extra` (string): Specific reason for the failure. This is the field to inspect when diagnosing a rejected request.
    - `err_msg` (string): Generic error message, for example `An error occurred while processing XDR public API`.
- `Attachment` (object): A single parsed attachment entry. Keys are UPPER_SNAKE_CASE.
  - A single parsed attachment entry. Keys are UPPER_SNAKE_CASE.
  - `ATTACHMENT_NAME` (string): Original file name of the attachment. May be an empty string.
  - `ATTACHMENT_PATH` (string): Storage key of the attachment inside the public API GCS bucket
  - `ATTACHMENT_SIZE` (integer): Size of the attachment in bytes
- `Classification` (string, enum: MTH, Unit 42 MDR): Classification of the report. Note the MDR value is the literal string `Unit 42 MDR`, not `MDR`.
  - (string, enum: MTH, Unit 42 MDR): Classification of the report. Note the MDR value is the literal string `Unit 42 MDR`, not `MDR`.
- `EmbeddedComment` (object): A comment as embedded inside a `ReportUpperCase.COMMENTS` array. Keys are UPPER_SNAKE_CASE and the field set differs from the standalone `Comment` returned by `get_comments`.
  - A comment as embedded inside a `ReportUpperCase.COMMENTS` array. Keys are UPPER_SNAKE_CASE and the field set differs from the standalone `Comment` returned by `get_comments`.
  - `COMMENT_ATTACHMENTS` (array of `Attachment`): Parsed attachment metadata. Empty array when the comment has no attachments. Note these are metadata objects, not signed URLs — unlike the `get_comments` endpoint.
  - `COMMENT_CREATED_BY` (string): Author of the comment. For hunter-authored comments this is masked to the literal `Unit 42 Managed Services` unless the caller is an MTH research user.
  - `COMMENT_ID` (integer): Unique identifier of the comment
  - `COMMENT_INSERT_TIME` (integer int64): Creation timestamp in epoch milliseconds
  - `COMMENT_IS_HUNTER` (boolean): True when the comment was authored by a hunter/analyst rather than the customer
  - `COMMENT_TEXT` (string): Text content of the comment
  - `COMMENT_UPDATE_TIME` (integer int64): Last update timestamp in epoch milliseconds, or null if never edited
  - `COMMENT_USERNAME` (string): User name of the account that created the comment
- `ReportStatusDisplay` (string, enum: New, In Progress, On Hold, Resolved False Positive, Resolved True Positive, Resolved Other, Resolved Security Testing): Report status, expressed as its display value. Used in request payloads.
  - (string, enum: New, In Progress, On Hold, Resolved False Positive, Resolved True Positive, Resolved Other, Resolved Security Testing): Report status, expressed as its display value. Used in request payloads.
- `ReportStatusInternal` (string, enum: NEW, IN_PROGRESS, ON_HOLD, RESOLVED_FP, RESOLVED_TP, RESOLVED_OTHER, RESOLVED_SECURITY_TESTING): Report status, expressed as its internal name. Always used in responses.
  - (string, enum: NEW, IN_PROGRESS, ON_HOLD, RESOLVED_FP, RESOLVED_TP, RESOLVED_OTHER, RESOLVED_SECURITY_TESTING): Report status, expressed as its internal name. Always used in responses.
- `ReportUpperCase` (object): MTH/MDR report as returned by `get_all_reports`, `get_reports_by_statuses`, `get_reports_by_incident_id`, `report/update/status`, and `report/update/assign`. All keys are UPPER_SNAKE_CASE.
  - MTH/MDR report as returned by `get_all_reports`, `get_reports_by_statuses`, `get_reports_by_incident_id`, `report/update/status`, and `report/update/assign`. All keys are UPPER_SNAKE_CASE.
  - `ASSIGNED_USER` (string): Email/identifier of the assigned user
  - `ASSIGNED_USER_PRETTY` (string): Display name of the assigned user
  - `ATTACHMENTS` (array of `Attachment`): Parsed attachment metadata. Empty array when the report has no attachments. **Always `null`** on the `report/update/status` and `report/update/assign` responses.
  - `CLASSIFICATION` (`Classification`)
  - `COMMENTS` (array of `EmbeddedComment`): Comments joined onto the report. Empty array when the report has no comments. **Always `null`** on the `report/update/status` and `report/update/assign` responses.
  - `CREATED_BY` (string): Author of the report. Normalized to `Unit42 Threat Hunting` or `Unit42 MDR` for Palo Alto Networks authored reports.
  - `DESCRIPTION` (string): Detailed description of the report
  - `INCIDENT_ID` (integer int64): Associated incident ID. Null for MTH reports, which are not incident-scoped.
  - `INSERT_TIME` (integer int64): Creation timestamp in epoch milliseconds
  - `NAME` (string): Name/title of the report
  - `REPORT_STATUS` (`ReportStatusInternal`)
  - `REPORT_TYPE` (string): Type of the report, as a display string. Examples: `Threat Report`, `Threat Report Update`, `Impact Report`, `Threat Inquiry`, `Threat Inquiry Update`, `Hunting Report`, `Emerging Threat Report`, `Active Campaigns Report`, `Baseline Hunting Report`, `Threat Profiling Report`, `Cyber Hygiene Report`, `Monthly Status Report`, `Evaluation Summary Report`, `Managed Case Report`.
  - `SEVERITY` (`Severity`)
  - `UPDATE_TIME` (integer int64): Last update timestamp in epoch milliseconds
  - `XSOAR_SOURCE_ID` (string): Unique identifier of the report
- `Severity` (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN): Severity level of the report.
  - (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN): Severity level of the report.

[/only]

[only CLOUD]

Schemas:
- `GetReportsByStatusesRequestData` (object)
  - `report_statuses` (array of `ReportStatusDisplay`, required, minItems 1): Non-empty array of report statuses to filter by. Must be an array; a bare string is rejected.
- `GetAllReportsResponse` (object)
  - `reply` (object)
    - `COUNT` (integer): Number of reports matching the applied filters
    - `DATA` (array of `ReportUpperCase`): Array of report objects matching the query
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (integer): Numeric error code, mirroring the HTTP status code. Most validation and business-logic failures on these endpoints return 500.
    - `err_extra` (string): Specific reason for the failure. This is the field to inspect when diagnosing a rejected request.
    - `err_msg` (string): Generic error message, for example `An error occurred while processing XDR public API`.
- `Attachment` (object): A single parsed attachment entry. Keys are UPPER_SNAKE_CASE.
  - A single parsed attachment entry. Keys are UPPER_SNAKE_CASE.
  - `ATTACHMENT_NAME` (string): Original file name of the attachment. May be an empty string.
  - `ATTACHMENT_PATH` (string): Storage key of the attachment inside the public API GCS bucket
  - `ATTACHMENT_SIZE` (integer): Size of the attachment in bytes
- `Classification` (string, enum: MTH, Unit 42 MDR): Classification of the report. Note the MDR value is the literal string `Unit 42 MDR`, not `MDR`.
  - (string, enum: MTH, Unit 42 MDR): Classification of the report. Note the MDR value is the literal string `Unit 42 MDR`, not `MDR`.
- `EmbeddedComment` (object): A comment as embedded inside a `ReportUpperCase.COMMENTS` array. Keys are UPPER_SNAKE_CASE and the field set differs from the standalone `Comment` returned by `get_comments`.
  - A comment as embedded inside a `ReportUpperCase.COMMENTS` array. Keys are UPPER_SNAKE_CASE and the field set differs from the standalone `Comment` returned by `get_comments`.
  - `COMMENT_ATTACHMENTS` (array of `Attachment`): Parsed attachment metadata. Empty array when the comment has no attachments. Note these are metadata objects, not signed URLs — unlike the `get_comments` endpoint.
  - `COMMENT_CREATED_BY` (string): Author of the comment. For hunter-authored comments this is masked to the literal `Unit 42 Managed Services` unless the caller is an MTH research user.
  - `COMMENT_ID` (integer): Unique identifier of the comment
  - `COMMENT_INSERT_TIME` (integer int64): Creation timestamp in epoch milliseconds
  - `COMMENT_IS_HUNTER` (boolean): True when the comment was authored by a hunter/analyst rather than the customer
  - `COMMENT_TEXT` (string): Text content of the comment
  - `COMMENT_UPDATE_TIME` (integer int64): Last update timestamp in epoch milliseconds, or null if never edited
  - `COMMENT_USERNAME` (string): User name of the account that created the comment
- `ReportStatusDisplay` (string, enum: New, In Progress, On Hold, Resolved False Positive, Resolved True Positive, Resolved Other, Resolved Security Testing): Report status, expressed as its display value. Used in request payloads.
  - (string, enum: New, In Progress, On Hold, Resolved False Positive, Resolved True Positive, Resolved Other, Resolved Security Testing): Report status, expressed as its display value. Used in request payloads.
- `ReportStatusInternal` (string, enum: NEW, IN_PROGRESS, ON_HOLD, RESOLVED_FP, RESOLVED_TP, RESOLVED_OTHER, RESOLVED_SECURITY_TESTING): Report status, expressed as its internal name. Always used in responses.
  - (string, enum: NEW, IN_PROGRESS, ON_HOLD, RESOLVED_FP, RESOLVED_TP, RESOLVED_OTHER, RESOLVED_SECURITY_TESTING): Report status, expressed as its internal name. Always used in responses.
- `ReportUpperCase` (object): MTH/MDR report as returned by `get_all_reports`, `get_reports_by_statuses`, `get_reports_by_incident_id`, `report/update/status`, and `report/update/assign`. All keys are UPPER_SNAKE_CASE.
  - MTH/MDR report as returned by `get_all_reports`, `get_reports_by_statuses`, `get_reports_by_incident_id`, `report/update/status`, and `report/update/assign`. All keys are UPPER_SNAKE_CASE.
  - `ASSIGNED_USER` (string): Email/identifier of the assigned user
  - `ASSIGNED_USER_PRETTY` (string): Display name of the assigned user
  - `ATTACHMENTS` (array of `Attachment`): Parsed attachment metadata. Empty array when the report has no attachments. **Always `null`** on the `report/update/status` and `report/update/assign` responses.
  - `CLASSIFICATION` (`Classification`)
  - `COMMENTS` (array of `EmbeddedComment`): Comments joined onto the report. Empty array when the report has no comments. **Always `null`** on the `report/update/status` and `report/update/assign` responses.
  - `CREATED_BY` (string): Author of the report. Normalized to `Unit42 Threat Hunting` or `Unit42 MDR` for Palo Alto Networks authored reports.
  - `DESCRIPTION` (string): Detailed description of the report
  - `INCIDENT_ID` (integer int64): Associated incident ID. Null for MTH reports, which are not incident-scoped.
  - `INSERT_TIME` (integer int64): Creation timestamp in epoch milliseconds
  - `NAME` (string): Name/title of the report
  - `REPORT_STATUS` (`ReportStatusInternal`)
  - `REPORT_TYPE` (string): Type of the report, as a display string. Examples: `Threat Report`, `Threat Report Update`, `Impact Report`, `Threat Inquiry`, `Threat Inquiry Update`, `Hunting Report`, `Emerging Threat Report`, `Active Campaigns Report`, `Baseline Hunting Report`, `Threat Profiling Report`, `Cyber Hygiene Report`, `Monthly Status Report`, `Evaluation Summary Report`, `Managed Case Report`.
  - `SEVERITY` (`Severity`)
  - `UPDATE_TIME` (integer int64): Last update timestamp in epoch milliseconds
  - `XSOAR_SOURCE_ID` (string): Unique identifier of the report
- `Severity` (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN): Severity level of the report.
  - (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN): Severity level of the report.

[/only]
