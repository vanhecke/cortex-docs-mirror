# Reports

Path: Cortex Cloud APIs > Compliance Controls > Reports
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/compliance-controls/reports
Server: https://{tenant}.xdr.{region}.paloaltonetworks.com
API version: Cortex Cloud
Operations for managing reports

## Get compliance reports

> Retrieve archived compliance assessment reports with optional filtering, sorting and pagination.\
> - The response is concatenated using AND condition (OR is not supported)\
> - The maximum result set size is >100\
> - Offset is the zero-based number of assessment profiles from the start of the result set\
> \
> **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

```yaml
security:
- XDRAuth: []
  XDRAuthToken: []
components:
  securitySchemes:
    XDRAuth:
      type: apiKey
      in: header
      name: x-xdr-auth-id
      description: API Key ID for authentication
    XDRAuthToken:
      type: apiKey
      in: header
      name: Authorization
      description: API Key for authentication
  schemas:
    ReportFilter:
      type: object
      required:
      - field
      - operator
      - value
      properties:
        field:
          enum:
          - standard_name
          - assessment_profile_name
          - asset_group_name
          - score
          - evaluation_time
          description: |-
            Identifies the compliance report field the filter should match. Filters are based on the following keywords:
            - `standard_name`: Standard name
            - `assessment_profile_name`: Assessment profile name
            - `asset_group_name`: Asset Group name
            - `score`: Compliance score
            - `evaluation_time`: Evaluation time
        operator:
          enum:
          - eq
          - neq
          - contains
          - not_contains
          - gte
          - lte
          - range
          - relative_timestamp
          description: "Identifies the comparison operator you want to use for this filter. Valid keywords are:\n\n`eq` / `neq` / `contains` / `not_contains`: \n- `standard_name`, `assessment_profile_name`, `asset_group_name`: String\n\n`gte` / `lte` / `range` / `relative_timestamp`: \n- `evaluation_time``: Integer in timestamp epoch milliseconds\n\n`gte` / `lte` / `eq` / `neq`:\n- `score`: Integer"
        value:
          oneOf:
          - type: string
            description: 'When the `field` value is one of the following, the `value` is type string: `standard_name`, `assessment_profile_name`, `asset_group_name`'
          - type: integer
            description: 'When the `field` value is one of the following, the `value` is type integer: `evaluation_time`, `score`'
          description: Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter.
    ComplianceReport:
      type: object
      description: Archived compliance assessment report
      properties:
        REPORT_ID:
          type: integer
          description: Report ID. Use it as `report_id` in **Generate a download link for a compliance report**.
        STANDARD_NAME:
          type: string
          description: Compliance standard name
        ASSESSMENT_PROFILE:
          type: string
          description: Assessment profile name
        ASSET_GROUP:
          type: string
          description: Asset group name
        SCORE:
          type: number
          description: Compliance score
        CONTROLS_STATUS:
          type: array
          description: Number of controls per status
          items:
            type: object
            properties:
              count:
                type: integer
              value:
                type: string
              pretty_name:
                type: string
        FAILED_CONTROLS_SEVERITY:
          type: array
          description: Severity breakdown of failed controls
          items:
            type: object
            properties:
              count:
                type: integer
              value:
                type: string
              pretty_name:
                type: string
        EVALUATION_TIME:
          type: integer
          format: int64
          description: Evaluation time, epoch milliseconds (UTC)
        ASSESSMENT_PROFILE_ID:
          type: string
          description: Assessment profile ID
        CSV_FILE_DELETED:
          type: boolean
          description: "`true` when the CSV file is no longer available for download (by default, 3 days after the evaluation time)"
    Error:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: Error code
            err_msg:
              type: string
              description: Error message
            err_extra:
              type: object
              description: Additional error details
  responses:
    ReportsBadRequest:
      description: Bad request - invalid input parameters for reports
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
    InternalServerError:
      description: Internal server error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
paths:
  "/public_api/v1/compliance/get_reports":
    post:
      summary: Get compliance reports
      description: |
        Retrieve archived compliance assessment reports with optional filtering, sorting and pagination.
        - The response is concatenated using AND condition (OR is not supported)
        - The maximum result set size is >100
        - Offset is the zero-based number of assessment profiles from the start of the result set

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: getReports
      tags:
      - Reports
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  type: object
                  properties:
                    filters:
                      type: array
                      description: Optional filters to apply to the reports
                      items:
                        "$ref": "#/components/schemas/ReportFilter"
                    sort:
                      type: object
                      description: Sorting configuration
                      properties:
                        field:
                          type: string
                          enum:
                          - standard_name
                          - assessment_profile_name
                          - asset_group_name
                          - score
                          - evaluation_time
                          default: evaluation_time
                          description: Field to sort by
                        keyword:
                          type: string
                          enum:
                          - asc
                          - desc
                          default: asc
                          description: Sort direction
                    search_from:
                      type: integer
                      minimum: 0
                      default: 0
                      description: Starting index for pagination
                    search_to:
                      type: integer
                      minimum: 1
                      description: Ending index for pagination
      responses:
        '200':
          description: Successfully retrieved compliance reports
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      total_count:
                        type: integer
                        description: Total number of reports in the archive
                      result_count:
                        type: integer
                        description: Number of reports returned in this response (filter + paging)
                      filter_count:
                        type: integer
                        description: Number of reports matching the filter criteria
                      reports:
                        type: array
                        description: List of compliance reports
                        items:
                          "$ref": "#/components/schemas/ComplianceReport"
        '400':
          "$ref": "#/components/responses/ReportsBadRequest"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Generate a download link for a compliance report

> Generate a time-limited signed URL to download the PDF or CSV file of an archived compliance assessment report.\
> \
> This endpoint only serves reports that already exist in the reports archive. It does not generate a new report.\
> \
> **Workflow:**\
> 1. Call **Get compliance reports** (`/public_api/v1/compliance/get_reports`) and take the `REPORT_ID` of the report you want.\
> 2. Call this endpoint with the `report_id` and a `file_type`.\
> 3. Download the file from the returned `signed_url`.\
> \
> **File types:**\
> - `pdf`: the PDF report.\
> - `csv`: a ZIP archive that contains the CSV report.\
> \
> **Signed URL expiration:** by default, the URL is valid for 30 minutes from the time it is generated. After it expires, call this endpoint again.\
> \
> **CSV availability:** by default, CSV files are kept for 3 days after the report's evaluation time. After that, `CSV_FILE_DELETED` is `true` in the **Get compliance reports** response and a `csv` request returns `404`. If the CSV file is not available, request the `pdf` file instead.\
> \
> **Required role:** Any role with **Reports** set to **View** (`platform_compliance_report_view`).\
> \
> **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

```yaml
security:
- XDRAuth: []
  XDRAuthToken: []
components:
  securitySchemes:
    XDRAuth:
      type: apiKey
      in: header
      name: x-xdr-auth-id
      description: API Key ID for authentication
    XDRAuthToken:
      type: apiKey
      in: header
      name: Authorization
      description: API Key for authentication
  schemas:
    Error:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: Error code
            err_msg:
              type: string
              description: Error message
            err_extra:
              type: object
              description: Additional error details
    ErrorResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: Error code
            err_msg:
              type: string
              description: Error message describing what went wrong
            err_extra:
              type: object
              description: Additional error details
          required:
          - err_code
          - err_msg
  responses:
    Unauthorized:
      description: Authentication required
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
paths:
  "/public_api/v1/compliance/reports/generate-download-url":
    post:
      summary: Generate a download link for a compliance report
      description: |
        Generate a time-limited signed URL to download the PDF or CSV file of an archived compliance assessment report.

        This endpoint only serves reports that already exist in the reports archive. It does not generate a new report.

        **Workflow:**
        1. Call **Get compliance reports** (`/public_api/v1/compliance/get_reports`) and take the `REPORT_ID` of the report you want.
        2. Call this endpoint with the `report_id` and a `file_type`.
        3. Download the file from the returned `signed_url`.

        **File types:**
        - `pdf`: the PDF report.
        - `csv`: a ZIP archive that contains the CSV report.

        **Signed URL expiration:** by default, the URL is valid for 30 minutes from the time it is generated. After it expires, call this endpoint again.

        **CSV availability:** by default, CSV files are kept for 3 days after the report's evaluation time. After that, `CSV_FILE_DELETED` is `true` in the **Get compliance reports** response and a `csv` request returns `404`. If the CSV file is not available, request the `pdf` file instead.

        **Required role:** Any role with **Reports** set to **View** (`platform_compliance_report_view`).

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: generateReportDownloadUrl
      tags:
      - Reports
      requestBody:
        required: true
        description: The report to download and the file type.
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  type: object
                  required:
                  - report_id
                  - file_type
                  properties:
                    report_id:
                      type: integer
                      description: ID of the archived report. Use the `REPORT_ID` value returned by **Get compliance reports**.
                    file_type:
                      type: string
                      enum:
                      - pdf
                      - csv
                      description: File to download. `pdf` returns the PDF report. `csv` returns a ZIP archive that contains the CSV report.
      responses:
        '200':
          description: Signed URL generated.
          content:
            application/json:
              schema:
                type: object
                required:
                - reply
                properties:
                  reply:
                    type: object
                    required:
                    - signed_url
                    properties:
                      signed_url:
                        type: string
                        format: uri
                        description: Signed Google Cloud Storage URL for the report file. By default, the URL is valid for 30 minutes from the time it is generated.
        '400':
          description: Bad request. `report_id` or `file_type` is missing or invalid.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/Error"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          description: Caller lacks the required permission or the report exists but is outside the caller's authorized asset-group scope.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/Error"
        '404':
          description: Report doesn't exist or the requested archived file is unavailable or has been deleted.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/Error"
        '500':
          description: Internal server error.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/Error"
```
