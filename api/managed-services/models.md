# Models
Applies to: XSIAM XDR CLOUD
src: xsiam-api/managed-services/models, xdr-api/managed-services/models, cortex-cloud-api/managed-services/models

## The ReportStatusDisplay object

Schemas:
- `ReportStatusDisplay` (string, enum: New, In Progress, On Hold, Resolved False Positive, Resolved True Positive, Resolved Other, Resolved Security Testing): Report status, expressed as its display value. Used in request payloads.
  - (string, enum: New, In Progress, On Hold, Resolved False Positive, Resolved True Positive, Resolved Other, Resolved Security Testing): Report status, expressed as its display value. Used in request payloads.

## The ReportStatusInternal object

Schemas:
- `ReportStatusInternal` (string, enum: NEW, IN_PROGRESS, ON_HOLD, RESOLVED_FP, RESOLVED_TP, RESOLVED_OTHER, RESOLVED_SECURITY_TESTING): Report status, expressed as its internal name. Always used in responses.
  - (string, enum: NEW, IN_PROGRESS, ON_HOLD, RESOLVED_FP, RESOLVED_TP, RESOLVED_OTHER, RESOLVED_SECURITY_TESTING): Report status, expressed as its internal name. Always used in responses.

## The Severity object

Schemas:
- `Severity` (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN): Severity level of the report.
  - (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN): Severity level of the report.

## The Classification object

Schemas:
- `Classification` (string, enum: MTH, Unit 42 MDR): Classification of the report. Note the MDR value is the literal string `Unit 42 MDR`, not `MDR`.
  - (string, enum: MTH, Unit 42 MDR): Classification of the report. Note the MDR value is the literal string `Unit 42 MDR`, not `MDR`.

## The Attachment object

Schemas:
- `Attachment` (object): A single parsed attachment entry. Keys are UPPER_SNAKE_CASE.
  - A single parsed attachment entry. Keys are UPPER_SNAKE_CASE.
  - `ATTACHMENT_NAME` (string): Original file name of the attachment. May be an empty string.
  - `ATTACHMENT_PATH` (string): Storage key of the attachment inside the public API GCS bucket
  - `ATTACHMENT_SIZE` (integer): Size of the attachment in bytes

## The EmbeddedComment object

Schemas:
- `Attachment` (object): A single parsed attachment entry. Keys are UPPER_SNAKE_CASE.
  - A single parsed attachment entry. Keys are UPPER_SNAKE_CASE.
  - `ATTACHMENT_NAME` (string): Original file name of the attachment. May be an empty string.
  - `ATTACHMENT_PATH` (string): Storage key of the attachment inside the public API GCS bucket
  - `ATTACHMENT_SIZE` (integer): Size of the attachment in bytes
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

## The ReportUpperCase object

Schemas:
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

## The ReportRawRow object

Schemas:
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

## The Comment object

[only XSIAM XDR]

Schemas:
- `Comment` (object): Standalone comment object returned by `get_comments`. Keys are lower_snake_case.
  - Standalone comment object returned by `get_comments`. Keys are lower_snake_case.
  - `comment_attachments` (array of string uri): Array of time-limited pre-signed download URLs, one per attachment. Empty array when the comment has no attachments. This is **not** a JSON-encoded object.
  - `comment_author_type` (integer, enum: 0, 1): Numeric author type: `0` = hunter/analyst authored, `1` = customer authored. Returned as an integer, not a string.
  - `comment_created_by` (string): Free-text author identifier supplied when the comment was created. Not validated and not necessarily an email.
  - `comment_id` (integer): Unique identifier of the comment
  - `comment_insert_time` (integer int64): Creation timestamp in milliseconds (epoch)
  - `comment_text` (string): Text content of the comment
  - `comment_update_time` (integer int64): Last update timestamp in epoch milliseconds, or null if never edited
  - `comment_username` (string): User name of the account that created the comment
  - `xsoar_source_id` (string): Source ID of the associated report

[/only]

[only CLOUD]

Schemas:
- `Comment` (object): Standalone comment object returned by `get_comments`. Keys are lower_snake_case.
  - Standalone comment object returned by `get_comments`. Keys are lower_snake_case.
  - `comment_attachments` (array of string uri): Array of time-limited pre-signed download URLs, one per attachment. Empty array when the comment has no attachments. This is **not** a JSON-encoded object.
  - `comment_author_type` (integer, enum: 0, 1): Numeric author type: `0` = hunter/analyst authored, `1` = customer authored. Returned as an integer, not a string.
  - `comment_created_by` (string): Free-text author identifier supplied when the comment was created. Not validated and not necessarily an email.
  - `comment_id` (integer): Unique identifier of the comment
  - `comment_insert_time` (integer int64): Creation timestamp in epoch milliseconds
  - `comment_text` (string): Text content of the comment
  - `comment_update_time` (integer int64): Last update timestamp in epoch milliseconds, or null if never edited
  - `comment_username` (string): User name of the account that created the comment
  - `xsoar_source_id` (string): Source ID of the associated report

[/only]

## The AddCommentRequestData object

Schemas:
- `AddCommentRequestData` (object)
  - `comment_created_by` (string, required): Email or username of the comment author. Free text; not validated against tenant users.
  - `comment_text` (string, required, maxLength 4096): The text content of the comment (maximum 4096 characters).
  - `extract_zip_file` (string, enum: true, false, 1, 0): Optional flag indicating the attachment is a zip archive to be extracted. Must be a **string**; only `"true"` (case-insensitive) or `"1"` enable extraction. A JSON boolean is rejected by type validation.
  - `path_to_file` (string): Optional storage key of an attachment already uploaded to the public API GCS bucket. Must start with one of: `send_report/`, `update_report/`, `add_comment/`, `update_comment/`, `comment/`.
  - `xsoar_source_id` (string, required): The unique identifier of the report to comment on

## The GetCommentsRequestData object

Schemas:
- `GetCommentsRequestData` (object): Supply either `xsoar_source_id`, or both `start_time` and `end_time`. If `xsoar_source_id` is present the time range is ignored.
  - Supply either `xsoar_source_id`, or both `start_time` and `end_time`. If `xsoar_source_id` is present the time range is ignored.
  - `end_time` (integer int64): End timestamp in epoch milliseconds. Must be supplied together with `start_time`.
  - `start_time` (integer int64): Start timestamp in epoch milliseconds. Must be supplied together with `end_time` and must not be greater than it.
  - `xsoar_source_id` (string): The unique identifier of the report

## The UpdateReportStatusRequestData object

[only XSIAM XDR]

Schemas:
- `ReportStatusDisplay` (string, enum: New, In Progress, On Hold, Resolved False Positive, Resolved True Positive, Resolved Other, Resolved Security Testing): Report status, expressed as its display value. Used in request payloads.
  - (string, enum: New, In Progress, On Hold, Resolved False Positive, Resolved True Positive, Resolved Other, Resolved Security Testing): Report status, expressed as its display value. Used in request payloads.
- `UpdateReportStatusRequestData` (object)
  - `report_status` (`ReportStatusDisplay`, required, enum: New, In Progress, On Hold, Resolved): New status to set on the report. Must be one of the supported status values.
  - `xsoar_source_id` (required): XSOAR source ID of the report to update. Accepts a string or an array of strings; only the first element of an array is used.
    - oneOf:
      - (string)
      - (array of string)
    - (): XSOAR source ID of the report to update. Accepts a string or an array of strings; only the first element of an array is used.

[/only]

[only CLOUD]

Schemas:
- `ReportStatusDisplay` (string, enum: New, In Progress, On Hold, Resolved False Positive, Resolved True Positive, Resolved Other, Resolved Security Testing): Report status, expressed as its display value. Used in request payloads.
  - (string, enum: New, In Progress, On Hold, Resolved False Positive, Resolved True Positive, Resolved Other, Resolved Security Testing): Report status, expressed as its display value. Used in request payloads.
- `UpdateReportStatusRequestData` (object)
  - `report_status` (`ReportStatusDisplay`, required)
  - `xsoar_source_id` (required): XSOAR source ID of the report to update. Accepts a string or an array of strings; only the first element of an array is used.
    - oneOf:
      - (string)
      - (array of string)
    - (): XSOAR source ID of the report to update. Accepts a string or an array of strings; only the first element of an array is used.

[/only]

## The UpdateReportAssignUserRequestData object

Schemas:
- `UpdateReportAssignUserRequestData` (object)
  - `user` (string): Identifier (typically email) of the user to assign the report to. Validated against the tenant's users. Omit or set to `null` to clear the assignment.
  - `username` (string): Display name of the assignee. Free text; not validated. Forced to `null` when `user` is `null`.
  - `xsoar_source_id` (required): XSOAR source ID of the report to update. Accepts a string or an array of strings; only the first element of an array is used.
    - oneOf:
      - (string)
      - (array of string)
    - (): XSOAR source ID of the report to update. Accepts a string or an array of strings; only the first element of an array is used.

## The GetReportsBySourceIdRequestData object

Schemas:
- `GetReportsBySourceIdRequestData` (object)
  - `xsoar_source_ids` (required): A single XSOAR source ID or an array of XSOAR source IDs. Values must be non-empty strings.
    - oneOf:
      - (string)
      - (array of string, minItems 1)
    - (): A single XSOAR source ID or an array of XSOAR source IDs. Values must be non-empty strings.

## The GetReportsByIncidentIdRequestData object

Schemas:
- `GetReportsByIncidentIdRequestData` (object)
  - `incident_ids` (required): A single incident ID or an array of incident IDs. Values must be non-empty **strings**; numeric JSON values are rejected.
    - oneOf:
      - (string)
      - (array of string, minItems 1)
    - (): A single incident ID or an array of incident IDs. Values must be non-empty **strings**; numeric JSON values are rejected.

## The GetReportsByStatusesRequestData object

[only XSIAM XDR]

Schemas:
- `GetReportsByStatusesRequestData` (object)
  - `report_statuses` (array of `ReportStatusDisplay`, required, minItems 1, items enum: New, In Progress, On Hold, Resolved): List of report statuses to filter by. At least one status must be provided. Each value must be one of the supported status values.
- `ReportStatusDisplay` (string, enum: New, In Progress, On Hold, Resolved False Positive, Resolved True Positive, Resolved Other, Resolved Security Testing): Report status, expressed as its display value. Used in request payloads.
  - (string, enum: New, In Progress, On Hold, Resolved False Positive, Resolved True Positive, Resolved Other, Resolved Security Testing): Report status, expressed as its display value. Used in request payloads.

[/only]

[only CLOUD]

Schemas:
- `GetReportsByStatusesRequestData` (object)
  - `report_statuses` (array of `ReportStatusDisplay`, required, minItems 1): Non-empty array of report statuses to filter by. Must be an array; a bare string is rejected.
- `ReportStatusDisplay` (string, enum: New, In Progress, On Hold, Resolved False Positive, Resolved True Positive, Resolved Other, Resolved Security Testing): Report status, expressed as its display value. Used in request payloads.
  - (string, enum: New, In Progress, On Hold, Resolved False Positive, Resolved True Positive, Resolved Other, Resolved Security Testing): Report status, expressed as its display value. Used in request payloads.

[/only]

## The AddCommentResponse object

Schemas:
- `AddCommentResponse` (object)
  - `reply` (boolean): `true` when the comment was added successfully. Failures are returned as an error response, not as `false`.

## The GetCommentsResponse object

[only XSIAM XDR]

Schemas:
- `Comment` (object): Standalone comment object returned by `get_comments`. Keys are lower_snake_case.
  - Standalone comment object returned by `get_comments`. Keys are lower_snake_case.
  - `comment_attachments` (array of string uri): Array of time-limited pre-signed download URLs, one per attachment. Empty array when the comment has no attachments. This is **not** a JSON-encoded object.
  - `comment_author_type` (integer, enum: 0, 1): Numeric author type: `0` = hunter/analyst authored, `1` = customer authored. Returned as an integer, not a string.
  - `comment_created_by` (string): Free-text author identifier supplied when the comment was created. Not validated and not necessarily an email.
  - `comment_id` (integer): Unique identifier of the comment
  - `comment_insert_time` (integer int64): Creation timestamp in milliseconds (epoch)
  - `comment_text` (string): Text content of the comment
  - `comment_update_time` (integer int64): Last update timestamp in epoch milliseconds, or null if never edited
  - `comment_username` (string): User name of the account that created the comment
  - `xsoar_source_id` (string): Source ID of the associated report
- `GetCommentsResponse` (object)
  - `reply` (object)
    - `data` (array of `Comment`): Array of comment objects matching the query
    - `status` (boolean): Operation success status

[/only]

[only CLOUD]

Schemas:
- `Comment` (object): Standalone comment object returned by `get_comments`. Keys are lower_snake_case.
  - Standalone comment object returned by `get_comments`. Keys are lower_snake_case.
  - `comment_attachments` (array of string uri): Array of time-limited pre-signed download URLs, one per attachment. Empty array when the comment has no attachments. This is **not** a JSON-encoded object.
  - `comment_author_type` (integer, enum: 0, 1): Numeric author type: `0` = hunter/analyst authored, `1` = customer authored. Returned as an integer, not a string.
  - `comment_created_by` (string): Free-text author identifier supplied when the comment was created. Not validated and not necessarily an email.
  - `comment_id` (integer): Unique identifier of the comment
  - `comment_insert_time` (integer int64): Creation timestamp in epoch milliseconds
  - `comment_text` (string): Text content of the comment
  - `comment_update_time` (integer int64): Last update timestamp in epoch milliseconds, or null if never edited
  - `comment_username` (string): User name of the account that created the comment
  - `xsoar_source_id` (string): Source ID of the associated report
- `GetCommentsResponse` (object)
  - `reply` (object)
    - `data` (array of `Comment`): Array of comment objects matching the query
    - `status` (boolean): Operation success status

[/only]

## The SingleReportResponse object

Schemas:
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
- `SingleReportResponse` (object): Response for the status-update and assignment-update endpoints. `reply.COMMENTS` and `reply.ATTACHMENTS` are always `null` here.
  - Response for the status-update and assignment-update endpoints. `reply.COMMENTS` and `reply.ATTACHMENTS` are always `null` here.
  - `reply` (`ReportUpperCase`)

## The GetReportsBySourceIdResponse object

Schemas:
- `Classification` (string, enum: MTH, Unit 42 MDR): Classification of the report. Note the MDR value is the literal string `Unit 42 MDR`, not `MDR`.
  - (string, enum: MTH, Unit 42 MDR): Classification of the report. Note the MDR value is the literal string `Unit 42 MDR`, not `MDR`.
- `GetReportsBySourceIdResponse` (object)
  - `reply` (object)
    - `data` (array of `ReportRawRow`): Array of raw report rows matching the requested source IDs. Note the lower_snake_case field names and the string-encoded `attachments`.
    - `status` (boolean): Operation success status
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

## The GetReportsByIncidentIdResponse object

Schemas:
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
- `GetReportsByIncidentIdResponse` (object)
  - `reply` (array of `ReportUpperCase`): Bare array of report objects matching the requested incident IDs. There is no `DATA`/`COUNT` wrapper on this endpoint.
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

## The GetAllReportsResponse object

Schemas:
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
- `GetAllReportsResponse` (object)
  - `reply` (object)
    - `COUNT` (integer): Number of reports matching the applied filters
    - `DATA` (array of `ReportUpperCase`): Array of report objects matching the query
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

## The BaseError object

Schemas:
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (integer): Numeric error code, mirroring the HTTP status code. Most validation and business-logic failures on these endpoints return 500.
    - `err_extra` (string): Specific reason for the failure. This is the field to inspect when diagnosing a rejected request.
    - `err_msg` (string): Generic error message, for example `An error occurred while processing XDR public API`.

[only XSIAM XDR]

## The Report object

Schemas:
- `Report` (object): MTH/MDR Report object
  - MTH/MDR Report object
  - `assigned_user` (string): Email of the assigned user
  - `assigned_user_pretty` (string): Display name of the assigned user
  - `attachments` (string): JSON-formatted string containing attachment information
  - `classification` (string): Classification of the report (MTH or MDR)
  - `description` (string): Detailed description of the report
  - `incident_id` (integer): Associated incident ID
  - `insert_time` (integer int64): Creation timestamp in milliseconds (epoch)
  - `name` (string): Name/title of the report
  - `report_status` (string, enum: NEW, IN_PROGRESS, ON_HOLD, RESOLVED): Internal status name of the report
  - `report_type` (string): Type of the report
  - `severity` (string): Severity level of the report. (For example, 'SEV_020_LOW', 'SEV_040_HIGH')
  - `update_time` (integer int64): Last update timestamp in milliseconds (epoch)
  - `xsoar_source_id` (string): Unique identifier of the report

[/only]
