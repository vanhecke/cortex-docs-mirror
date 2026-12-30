# Reports

Path: Cortex XSIAM APIs > Managed Services > Reports
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/managed-services/reports
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/managed-services/reports
Applies to: Cortex XSIAM, Cortex XDR
Part: 2 of 5

## Get reports by source ID

> Retrieves one or more MTH/MDR reports by their `xsoar_source_id` values.\
> \
> **Validation rules:**\
> - `xsoar_source_ids` is required and must be a non-empty string or a non-empty array of non-empty strings.\
> \
> **Response notes — this endpoint differs from all the others:**\
> - Rows are returned **exactly as stored in MySQL**, so field names are **lower_snake_case** (`xsoar_source_id`, `incident_id`, ...), unlike every other reports endpoint which returns UPPER_SNAKE_CASE.\
> - `attachments` is the **raw JSON column returned as a JSON-encoded string** (for example `"{}"` or `"{\"update_report/...\": {...}}"`), not a parsed array.\
> - There is **no `comments` field** on this response; comments are not joined here.\
> - `created_by` **is** included (it is absent from no shape, but note it is present here as a raw column).\
> - The response is wrapped in `reply.status` / `reply.data`.\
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
    GetReportsBySourceIdRequestData:
      type: object
      required:
      - xsoar_source_ids
      properties:
        xsoar_source_ids:
          description: A single XSOAR source ID or an array of XSOAR source IDs. Values must be non-empty strings.
          oneOf:
          - type: string
          - type: array
            items:
              type: string
            minItems: 1
    GetReportsBySourceIdResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            status:
              type: boolean
              description: Operation success status
            data:
              type: array
              items:
                "$ref": "#/components/schemas/ReportRawRow"
              description: Array of raw report rows matching the requested source IDs. Note the lower_snake_case field names and the string-encoded `attachments`.
    ReportRawRow:
      type: object
      description: 'MTH/MDR report as returned **only** by `get_reports_by_source_id`. This is the raw MySQL row: keys are lower_snake_case, `attachments` is a JSON-encoded string, and there is no `comments` field.'
      properties:
        xsoar_source_id:
          type: string
          description: Unique identifier of the report
        report_type:
          type: string
          nullable: true
          description: Type of the report
        insert_time:
          type: integer
          format: int64
          nullable: true
          description: Creation timestamp in epoch milliseconds
        update_time:
          type: integer
          format: int64
          nullable: true
          description: Last update timestamp in epoch milliseconds
        name:
          type: string
          nullable: true
          description: Name/title of the report
        description:
          type: string
          nullable: true
          description: Detailed description of the report
        created_by:
          type: string
          nullable: true
          description: Author of the report
        incident_id:
          type: integer
          format: int64
          nullable: true
          description: Associated incident ID
        severity:
          "$ref": "#/components/schemas/Severity"
        attachments:
          type: string
          nullable: true
          description: Raw MySQL JSON column, returned as a **JSON-encoded string**. `"{}"` when there are no attachments. Each key is the storage path and each value is an object with `attachment_name` and `attachment_size` (lower_snake_case).
        classification:
          "$ref": "#/components/schemas/Classification"
        assigned_user:
          type: string
          nullable: true
          description: Email/identifier of the assigned user
        assigned_user_pretty:
          type: string
          nullable: true
          description: Display name of the assigned user
        report_status:
          "$ref": "#/components/schemas/ReportStatusInternal"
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
  "/public_api/v1/mth/child/get_reports_by_source_id":
    post:
      summary: Get reports by source ID
      operationId: postGetReportsBySourceId
      description: |-
        Retrieves one or more MTH/MDR reports by their `xsoar_source_id` values.

        **Validation rules:**
        - `xsoar_source_ids` is required and must be a non-empty string or a non-empty array of non-empty strings.

        **Response notes — this endpoint differs from all the others:**
        - Rows are returned **exactly as stored in MySQL**, so field names are **lower_snake_case** (`xsoar_source_id`, `incident_id`, ...), unlike every other reports endpoint which returns UPPER_SNAKE_CASE.
        - `attachments` is the **raw JSON column returned as a JSON-encoded string** (for example `"{}"` or `"{\"update_report/...\": {...}}"`), not a parsed array.
        - There is **no `comments` field** on this response; comments are not joined here.
        - `created_by` **is** included (it is absent from no shape, but note it is present here as a raw column).
        - The response is wrapped in `reply.status` / `reply.data`.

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
        description: Request body for retrieving MTH/MDR reports by source ID.
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetReportsBySourceIdRequestData"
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
                "$ref": "#/components/schemas/GetReportsBySourceIdResponse"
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

