# Status
Applies to: XSIAM XDR CLOUD
src: xsiam-api/managed-services/status, xdr-api/managed-services/status, cortex-cloud-api/managed-services/status

APIs for updating report status

## Update report status

> Updates the status of an MTH/MDR report.\
> \
> \*\*Validation rules:\*\*\
> \- \`xsoar\_source\_id\` is required. It accepts a string or an array of strings; when an array is supplied only the \*\*first element\*\* is used and the rest are silently ignored.\
> \- \`report\_status\` is required and must be one of the supported \*\*display\*\* values: \`New\`, \`In Progress\`, \`On Hold\`, \`Resolved False Positive\`, \`Resolved True Positive\`, \`Resolved Other\`, \`Resolved Security Testing\`. The value is converted to its internal name before being stored.\
> \- If the report cannot be found, a generic error response is returned.\
> \
> \*\*Response notes:\*\*\
> \- Returns the updated report in the \*\*UPPER\_SNAKE\_CASE\*\* shape (\`ReportUpperCase\`).\
> \- \`COMMENTS\` is always \`null\` on this response — this endpoint reloads the report without its joined comments. Use \`get\_all\_reports\`, \`get\_reports\_by\_statuses\`, or \`get\_reports\_by\_incident\_id\` to retrieve comments.\
> \- \`ATTACHMENTS\` is \`null\` on this response for the same reason.\
> \- \`REPORT\_STATUS\` is the internal name (for example \`IN\_PROGRESS\`), not the display value that was sent in the request.\
> \
> \*\*Required licenses:\*\* MDR, MTH, Managed Cortex Pro, Managed Cortex Premium.\
> \
> \*\*Permissions:\*\* Users with Instance Administrator privileges only can access these endpoints.

Server: `https://api-yourfqdn`

Authentication:
- `Authorization` (type apiKey, in header, name Authorization): API Key for authentication

Tag `Status`

**POST** `/public_api/v1/mth/child/report/update/status` (postUpdateReportStatus)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Request body for updating the status of an MTH/MDR report.:
- `UpdateReportStatusRequestData`
- `request_data` (object): Request data wrapper
Responses:
- 200: Successful Response
  - `SingleReportResponse`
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
- `UpdateReportStatusRequestData` (object)
  - `report_status` (`ReportStatusDisplay`, required, enum: New, In Progress, On Hold, Resolved): New status to set on the report. Must be one of the supported status values.
  - `xsoar_source_id` (required): XSOAR source ID of the report to update. Accepts a string or an array of strings; only the first element of an array is used.
    - oneOf:
      - (string)
      - (array of string)
    - (): XSOAR source ID of the report to update. Accepts a string or an array of strings; only the first element of an array is used.
- `SingleReportResponse` (object): Response for the status-update and assignment-update endpoints. `reply.COMMENTS` and `reply.ATTACHMENTS` are always `null` here.
  - Response for the status-update and assignment-update endpoints. `reply.COMMENTS` and `reply.ATTACHMENTS` are always `null` here.
  - `reply` (`ReportUpperCase`)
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
- `UpdateReportStatusRequestData` (object)
  - `report_status` (`ReportStatusDisplay`, required)
  - `xsoar_source_id` (required): XSOAR source ID of the report to update. Accepts a string or an array of strings; only the first element of an array is used.
    - oneOf:
      - (string)
      - (array of string)
    - (): XSOAR source ID of the report to update. Accepts a string or an array of strings; only the first element of an array is used.
- `SingleReportResponse` (object): Response for the status-update and assignment-update endpoints. `reply.COMMENTS` and `reply.ATTACHMENTS` are always `null` here.
  - Response for the status-update and assignment-update endpoints. `reply.COMMENTS` and `reply.ATTACHMENTS` are always `null` here.
  - `reply` (`ReportUpperCase`)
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
