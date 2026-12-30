# Models

Path: Cortex XSIAM APIs > Managed Services > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/managed-services/models
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/managed-services/models
Applies to: Cortex XSIAM, Cortex XDR
Part: 4 of 4

## The GetAllReportsResponse object

```yaml
components:
  schemas:
    GetAllReportsResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            DATA:
              type: array
              items:
                "$ref": "#/components/schemas/ReportUpperCase"
              description: Array of report objects matching the query
            COUNT:
              type: integer
              description: Number of reports matching the applied filters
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
```

## The BaseError object

```yaml
components:
  schemas:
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
```

## The Report object

```yaml
components:
  schemas:
    Report:
      type: object
      description: MTH/MDR Report object
      properties:
        xsoar_source_id:
          type: string
          description: Unique identifier of the report
        report_type:
          type: string
          description: Type of the report
        insert_time:
          type: integer
          format: int64
          description: Creation timestamp in milliseconds (epoch)
        name:
          type: string
          description: Name/title of the report
        description:
          type: string
          description: Detailed description of the report
        incident_id:
          type: integer
          nullable: true
          description: Associated incident ID
        update_time:
          type: integer
          format: int64
          description: Last update timestamp in milliseconds (epoch)
        severity:
          type: string
          description: Severity level of the report. (For example, 'SEV_020_LOW', 'SEV_040_HIGH')
        attachments:
          type: string
          description: JSON-formatted string containing attachment information
        classification:
          type: string
          description: Classification of the report (MTH or MDR)
        assigned_user:
          type: string
          nullable: true
          description: Email of the assigned user
        report_status:
          type: string
          description: Internal status name of the report
          enum:
          - NEW
          - IN_PROGRESS
          - ON_HOLD
          - RESOLVED
        assigned_user_pretty:
          type: string
          nullable: true
          description: Display name of the assigned user
```
