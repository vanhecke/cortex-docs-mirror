# Status

Path: Cortex XSIAM APIs > Managed Services > Status
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/managed-services/status
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/managed-services/status
Applies to: Cortex XSIAM, Cortex XDR
Server: https://api-yourfqdn
API version: 1.0.1

APIs for updating report status

## Update report status

> Updates the status of an MTH/MDR report.\
> \
> **Validation rules:**\
> - `xsoar_source_id` is required. It accepts a string or an array of strings; when an array is supplied only the **first element** is used and the rest are silently ignored.\
> - `report_status` is required and must be one of the supported **display** values: `New`, `In Progress`, `On Hold`, `Resolved False Positive`, `Resolved True Positive`, `Resolved Other`, `Resolved Security Testing`. The value is converted to its internal name before being stored.\
> - If the report cannot be found, a generic error response is returned.\
> \
> **Response notes:**\
> - Returns the updated report in the **UPPER_SNAKE_CASE** shape (`ReportUpperCase`).\
> - `COMMENTS` is always `null` on this response — this endpoint reloads the report without its joined comments. Use `get_all_reports`, `get_reports_by_statuses`, or `get_reports_by_incident_id` to retrieve comments.\
> - `ATTACHMENTS` is `null` on this response for the same reason.\
> - `REPORT_STATUS` is the internal name (for example `IN_PROGRESS`), not the display value that was sent in the request.\
> \
> **Required licenses:** MDR, MTH, Managed XSIAM Pro, Managed XSIAM Premium.\
> \
> **Permissions:** Users with Instance Administrator privileges only can access these endpoints.

```yaml
security:
- Authorization: []
components:
  securitySchemes:
    Authorization:
      type: apiKey
      name: Authorization
      in: header
      description: API Key for authentication
  schemas:
    UpdateReportStatusRequestData:
      type: object
      required:
      - xsoar_source_id
      - report_status
      properties:
        xsoar_source_id:
          description: XSOAR source ID of the report to update. Accepts a string or an array of strings; only the first element of an array is used.
          oneOf:
          - type: string
          - type: array
            items:
              type: string
        report_status:
          "$ref": "#/components/schemas/ReportStatusDisplay"
          type: string
          enum:
          - New
          - In Progress
          - On Hold
          - Resolved
          description: New status to set on the report. Must be one of the supported status values.
    ReportStatusDisplay:
      type: string
      description: Report status, expressed as its display value. Used in request payloads.
      enum:
      - New
      - In Progress
      - On Hold
      - Resolved False Positive
      - Resolved True Positive
      - Resolved Other
      - Resolved Security Testing
    SingleReportResponse:
      type: object
      description: Response for the status-update and assignment-update endpoints. `reply.COMMENTS` and `reply.ATTACHMENTS` are always `null` here.
      properties:
        reply:
          "$ref": "#/components/schemas/ReportUpperCase"
    ReportUpperCase:
      type: object
      description: MTH/MDR report as returned by `get_all_reports`, `get_reports_by_statuses`, `get_reports_by_incident_id`, `report/update/status`, and `report/update/assign`. All keys are UPPER_SNAKE_CASE.
      properties:
        XSOAR_SOURCE_ID:
          type: string
          description: Unique identifier of the report
        NAME:
          type: string
          nullable: true
          description: Name/title of the report
        DESCRIPTION:
          type: string
          nullable: true
          description: Detailed description of the report
        CREATED_BY:
          type: string
          nullable: true
          description: Author of the report. Normalized to `Unit42 Threat Hunting` or `Unit42 MDR` for Palo Alto Networks authored reports.
        INSERT_TIME:
          type: integer
          format: int64
          nullable: true
          description: Creation timestamp in epoch milliseconds
        UPDATE_TIME:
          type: integer
          format: int64
          nullable: true
          description: Last update timestamp in epoch milliseconds
        ATTACHMENTS:
          type: array
          nullable: true
          items:
            "$ref": "#/components/schemas/Attachment"
          description: Parsed attachment metadata. Empty array when the report has no attachments. **Always `null`** on the `report/update/status` and `report/update/assign` responses.
        INCIDENT_ID:
          type: integer
          format: int64
          nullable: true
          description: Associated incident ID. Null for MTH reports, which are not incident-scoped.
        REPORT_TYPE:
          type: string
          nullable: true
          description: 'Type of the report, as a display string. Examples: `Threat Report`, `Threat Report Update`, `Impact Report`, `Threat Inquiry`, `Threat Inquiry Update`, `Hunting Report`, `Emerging Threat Report`, `Active Campaigns Report`, `Baseline Hunting Report`, `Threat Profiling Report`, `Cyber Hygiene Report`, `Monthly Status Report`, `Evaluation Summary Report`, `Managed Case Report`.'
        SEVERITY:
          "$ref": "#/components/schemas/Severity"
        COMMENTS:
          type: array
          nullable: true
          items:
            "$ref": "#/components/schemas/EmbeddedComment"
          description: Comments joined onto the report. Empty array when the report has no comments. **Always `null`** on the `report/update/status` and `report/update/assign` responses.
        CLASSIFICATION:
          "$ref": "#/components/schemas/Classification"
        ASSIGNED_USER:
          type: string
          nullable: true
          description: Email/identifier of the assigned user
        ASSIGNED_USER_PRETTY:
          type: string
          nullable: true
          description: Display name of the assigned user
        REPORT_STATUS:
          "$ref": "#/components/schemas/ReportStatusInternal"
    Attachment:
      type: object
      description: A single parsed attachment entry. Keys are UPPER_SNAKE_CASE.
      properties:
        ATTACHMENT_PATH:
          type: string
          description: Storage key of the attachment inside the public API GCS bucket
        ATTACHMENT_SIZE:
          type: integer
          nullable: true
          description: Size of the attachment in bytes
        ATTACHMENT_NAME:
          type: string
          nullable: true
          description: Original file name of the attachment. May be an empty string.
    Severity:
      type: string
      nullable: true
      description: Severity level of the report.
      enum:
      - SEV_010_INFO
      - SEV_020_LOW
      - SEV_030_MEDIUM
      - SEV_040_HIGH
      - SEV_050_CRITICAL
      - SEV_090_UNKNOWN
    EmbeddedComment:
      type: object
      description: A comment as embedded inside a `ReportUpperCase.COMMENTS` array. Keys are UPPER_SNAKE_CASE and the field set differs from the standalone `Comment` returned by `get_comments`.
      properties:
        COMMENT_ID:
          type: integer
          description: Unique identifier of the comment
        COMMENT_CREATED_BY:
          type: string
          description: Author of the comment. For hunter-authored comments this is masked to the literal `Unit 42 Managed Services` unless the caller is an MTH research user.
        COMMENT_TEXT:
          type: string
          nullable: true
          description: Text content of the comment
        COMMENT_INSERT_TIME:
          type: integer
          format: int64
          description: Creation timestamp in epoch milliseconds
        COMMENT_UPDATE_TIME:
          type: integer
          format: int64
          nullable: true
          description: Last update timestamp in epoch milliseconds, or null if never edited
        COMMENT_USERNAME:
          type: string
          nullable: true
          description: User name of the account that created the comment
        COMMENT_ATTACHMENTS:
          type: array
          items:
            "$ref": "#/components/schemas/Attachment"
          description: Parsed attachment metadata. Empty array when the comment has no attachments. Note these are metadata objects, not signed URLs — unlike the `get_comments` endpoint.
        COMMENT_IS_HUNTER:
          type: boolean
          description: True when the comment was authored by a hunter/analyst rather than the customer
    Classification:
      type: string
      description: Classification of the report. Note the MDR value is the literal string `Unit 42 MDR`, not `MDR`.
      enum:
      - MTH
      - Unit 42 MDR
    ReportStatusInternal:
      type: string
      description: Report status, expressed as its internal name. Always used in responses.
      enum:
      - NEW
      - IN_PROGRESS
      - ON_HOLD
      - RESOLVED_FP
      - RESOLVED_TP
      - RESOLVED_OTHER
      - RESOLVED_SECURITY_TESTING
    BaseError:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: Numeric error code, mirroring the HTTP status code. Most validation and business-logic failures on these endpoints return 500.
            err_msg:
              type: string
              description: Generic error message, for example `An error occurred while processing XDR public API`.
            err_extra:
              type: string
              nullable: true
              description: Specific reason for the failure. This is the field to inspect when diagnosing a rejected request.
  responses:
    BadRequest:
      description: Bad Request - Invalid parameters or missing required fields
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
    Unauthorized:
      description: Unauthorized - Invalid or missing API key
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
    Forbidden:
      description: Forbidden - Tenant not authorized for this endpoint, or the caller lacks Instance Administrator privileges
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
    InternalServerError:
      description: |-
        Internal Server Error.

        Note: most business-logic and input-validation failures on these endpoints are also returned with HTTP 500 and `reply.err_code` 500, with the specific reason in `reply.err_extra`. Do not rely on a 400 status to detect a bad request; inspect `reply.err_extra`.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
paths:
  "/public_api/v1/mth/child/report/update/status":
    post:
      summary: Update report status
      operationId: postUpdateReportStatus
      description: |-
        Updates the status of an MTH/MDR report.

        **Validation rules:**
        - `xsoar_source_id` is required. It accepts a string or an array of strings; when an array is supplied only the **first element** is used and the rest are silently ignored.
        - `report_status` is required and must be one of the supported **display** values: `New`, `In Progress`, `On Hold`, `Resolved False Positive`, `Resolved True Positive`, `Resolved Other`, `Resolved Security Testing`. The value is converted to its internal name before being stored.
        - If the report cannot be found, a generic error response is returned.

        **Response notes:**
        - Returns the updated report in the **UPPER_SNAKE_CASE** shape (`ReportUpperCase`).
        - `COMMENTS` is always `null` on this response — this endpoint reloads the report without its joined comments. Use `get_all_reports`, `get_reports_by_statuses`, or `get_reports_by_incident_id` to retrieve comments.
        - `ATTACHMENTS` is `null` on this response for the same reason.
        - `REPORT_STATUS` is the internal name (for example `IN_PROGRESS`), not the display value that was sent in the request.

        **Required licenses:** MDR, MTH, Managed XSIAM Pro, Managed XSIAM Premium.

        **Permissions:** Users with Instance Administrator privileges only can access these endpoints.
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      requestBody:
        description: Request body for updating the status of an MTH/MDR report.
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/UpdateReportStatusRequestData"
              properties:
                request_data:
                  type: object
                  description: Request data wrapper
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/SingleReportResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      tags:
      - Status
```
