# Reports

Path: Cortex XSIAM APIs > Managed Services > Reports
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/managed-services/reports
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/managed-services/reports
Applies to: Cortex XSIAM, Cortex XDR
Part: 3 of 5

## Get reports by incident ID

> Retrieves MTH/MDR reports associated with one or more incident IDs.\
> \
> **Validation rules:**\
> - `incident_ids` is required and must be a non-empty string or a non-empty array of non-empty **strings**. Numeric JSON values are rejected by input validation even though the underlying column is an integer — send IDs as strings.\
> \
> **Response notes:**\
> - `reply` is a **bare array** of reports. Unlike `get_all_reports` and `get_reports_by_statuses`, there is **no `DATA`/`COUNT` wrapper**, and unlike `get_reports_by_source_id` there is no `status`/`data` wrapper.\
> - Reports use the **UPPER_SNAKE_CASE** shape (`ReportUpperCase`) and include the `COMMENTS` array and the parsed `ATTACHMENTS` array.\
> - MTH reports typically have no incident association, so this endpoint mostly returns MDR reports.\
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
    GetReportsByIncidentIdRequestData:
      type: object
      required:
      - incident_ids
      properties:
        incident_ids:
          description: A single incident ID or an array of incident IDs. Values must be non-empty **strings**; numeric JSON values are rejected.
          oneOf:
          - type: string
          - type: array
            items:
              type: string
            minItems: 1
    GetReportsByIncidentIdResponse:
      type: object
      properties:
        reply:
          type: array
          items:
            "$ref": "#/components/schemas/ReportUpperCase"
          description: Bare array of report objects matching the requested incident IDs. There is no `DATA`/`COUNT` wrapper on this endpoint.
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
  "/public_api/v1/mth/child/get_reports_by_incident_id":
    post:
      summary: Get reports by incident ID
      operationId: postGetReportsByIncidentId
      description: |-
        Retrieves MTH/MDR reports associated with one or more incident IDs.

        **Validation rules:**
        - `incident_ids` is required and must be a non-empty string or a non-empty array of non-empty **strings**. Numeric JSON values are rejected by input validation even though the underlying column is an integer — send IDs as strings.

        **Response notes:**
        - `reply` is a **bare array** of reports. Unlike `get_all_reports` and `get_reports_by_statuses`, there is **no `DATA`/`COUNT` wrapper**, and unlike `get_reports_by_source_id` there is no `status`/`data` wrapper.
        - Reports use the **UPPER_SNAKE_CASE** shape (`ReportUpperCase`) and include the `COMMENTS` array and the parsed `ATTACHMENTS` array.
        - MTH reports typically have no incident association, so this endpoint mostly returns MDR reports.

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
        description: Request body for retrieving MTH/MDR reports by incident ID.
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetReportsByIncidentIdRequestData"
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
                "$ref": "#/components/schemas/GetReportsByIncidentIdResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      tags:
      - Reports
```

