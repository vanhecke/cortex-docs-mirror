# Issues

Path: Cortex AgentiX APIs > Cortex Agentix > Issues
Source: https://cortex-docs.paloaltonetworks.com/agentix-api/cortex-agentix/issues
Part: 5 of 5
## Retrieve issue exceptions based on filters

> This endpoint retrieves a list of issue exceptions that match the specified filter criteria. It supports filtering along with sorting and pagination. \
> \
> **Required permission:** `Exception Management Admin View`, `Exception Approver Admin View`\
> \
> \
> Required license: **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**

```yaml
paths:
  "/public_api/v1/issue_exceptions/search/":
    post:
      summary: Retrieve issue exceptions based on filters
      description: "This endpoint retrieves a list of issue exceptions that match the specified filter criteria. It supports filtering along with sorting and pagination. \n\n**Required permission:** `Exception Management Admin View`, `Exception Approver Admin View`\n\n\nRequired license: **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**"
      operationId: searchIssueExceptions
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        required: false
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  properties:
                    filters:
                      type: object
                      description: Filter criteria using AND/OR structure. Each filter condition contains SEARCH_FIELD, SEARCH_TYPE, and SEARCH_VALUE.
                      properties:
                        SEARCH_FIELD:
                          type: string
                          enum:
                          - EXCEPTION_ID
                          - EXTERNAL_EXCEPTION_ID
                          - NAME
                          - STATUS
                          - EXPIRATION_TS
                          - IMPACTED_ISSUES_COUNT
                          - BACKWARD_SCAN_STATUS
                          - JUSTIFICATION_CATEGORY
                          - REQUESTOR_NAME
                          - APPROVER_NAME
                          - CREATED_TS
                          - APPROVAL_TS
                          - JUSTIFICATION_TEXT
                          - APPROVAL_JUSTIFICATION
                          - REQUESTOR_EMAIL
                          - APPROVER_EMAIL
                          description: String that identifies the exception field the filter is matching.
                        SEARCH_TYPE:
                          type: string
                          enum:
                          - EQ
                          - NEQ
                          - GTE
                          - LTE
                          - GT
                          - LT
                          - IN
                          - CONTAINS
                          - CONTAINS_NOT
                          description: |-
                            Identifies the comparison operator to use for this filter. The following list shows which operators can be used for each filter field:

                            - **EQ** / **NEQ** - use with all fields
                            - **GTE** / **LTE** / **GT** / **LT** - use with `EXCEPTION_ID`, `EXPIRATION_TS`, `IMPACTED_ISSUES_COUNT`, `CREATED_TS`, `APPROVAL_TS`
                            - **IN** - use with `EXCEPTION_ID`, `STATUS`, `BACKWARD_SCAN_STATUS`, `JUSTIFICATION_CATEGORY`
                            - **CONTAINS** / **CONTAINS_NOT** — use with `EXTERNAL_EXCEPTION_ID`, `NAME`, `REQUESTOR_NAME`, `APPROVER_NAME`, `JUSTIFICATION_TEXT`, `APPROVAL_JUSTIFICATION`, `REQUESTOR_EMAIL`, `APPROVER_EMAIL`
                        SEARCH_VALUE:
                          description: |-
                            Value that this filter must match. The contents of this field will differ depending on the field that you specified for this filter:

                            - EXCEPTION_ID — Integer, e.g. `1`, `42`
                            - EXTERNAL_EXCEPTION_ID — String, e.g. `"EXT-001"`
                            - NAME — String, e.g. `"CVE Exception"`
                            - STATUS — String. Values are: `APPROVED`, `DISABLED`, `EXPIRED`, `NO_DECISION_MADE`, `PENDING_DECISION`, `REJECTED`, `SELF_APPROVED`
                            - EXPIRATION_TS — Epoch milliseconds, e.g. `1712448000000`
                            - IMPACTED_ISSUES_COUNT — Integer, e.g. `0`, `10`, `100`
                            - BACKWARD_SCAN_STATUS — String. Values are: `COMPLETED`, `FAILED`, `IN_PROGRESS`, `PENDING`
                            - JUSTIFICATION_CATEGORY — String. Values are: `COMPENSATING_CONTROL`, `PLANNED_REMEDIATION`, `RISK_ACCEPTED`, `VENDOR_DEPENDENCY`
                            - REQUESTOR_NAME — String, e.g. `"John Doe"`
                            - APPROVER_NAME — String, e.g. `"Jane Smith"`
                            - CREATED_TS — Epoch milliseconds, e.g. `1712448000000`
                            - APPROVAL_TS — Epoch milliseconds, e.g. `1712448000000`
                            - JUSTIFICATION_TEXT — String, e.g. `"Risk accepted per policy"`
                            - APPROVAL_JUSTIFICATION — String, e.g. `"Approved by security team"`
                            - REQUESTOR_EMAIL — String, e.g. `"john@example.com"`
                            - APPROVER_EMAIL — String, e.g. `"jane@example.com"`
                          oneOf:
                          - type: string
                          - type: integer
                          - type: array
                            items:
                              type: string
                    search_from:
                      type: integer
                      default: 0
                      description: Starting index for pagination.
                    search_to:
                      type: integer
                      default: 100
                      description: Ending index for pagination.
                    sort:
                      type: object
                      nullable: true
                      description: Sort configuration
                      properties:
                        FIELD:
                          type: string
                          description: Field name to sort by
                        ORDER:
                          type: string
                          enum:
                          - ASC
                          - DESC
                          description: Sort direction
      responses:
        '200':
          description: Exceptions retrieved successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      exceptions:
                        type: array
                        description: List of matching exception objects
                        items:
                          "$ref": "#/components/schemas/IssueException"
                      filter_count:
                        type: integer
                        description: Number of exceptions matching the applied filters
                      total_count:
                        type: integer
                        description: Total number of exceptions (ignoring filters)
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '500':
          "$ref": "#/components/responses/InternalError"
      tags:
      - Issues
components:
  schemas:
    IssueException:
      type: object
      description: Full issue exception object as returned by the public API
      properties:
        exception_id:
          type: integer
          nullable: true
          description: Auto-incremented exception ID
        external_exception_id:
          type: string
          nullable: true
          description: External tracking ID
        name:
          type: string
          description: Exception name
        status:
          type: string
          enum:
          - APPROVED
          - DISABLED
          - EXPIRED
          - NO_DECISION_MADE
          - PENDING_DECISION
          - REJECTED
          - SELF_APPROVED
          description: Exception status
        rule:
          type: string
          description: JSON-encoded filter rule
        pretty_rule:
          type: string
          nullable: true
          description: Human-readable representation of the rule
        justification_text:
          type: string
          description: Justification text
        justification_category:
          type: string
          enum:
          - COMPENSATING_CONTROL
          - PLANNED_REMEDIATION
          - RISK_ACCEPTED
          - VENDOR_DEPENDENCY
          nullable: true
          description: Justification category
        approval_justification:
          type: string
          nullable: true
          description: Approval decision justification
        requestor_name:
          type: string
          description: Name of the user who requested the exception
        requestor_email:
          type: string
          description: Email of the user who requested the exception
        approver_email:
          type: string
          nullable: true
          description: Email of the assigned approver
        approver_name:
          type: string
          nullable: true
          description: Name of the assigned approver
        created_ts:
          type: string
          format: date-time
          nullable: true
          description: Creation timestamp
        modified_ts:
          type: string
          format: date-time
          nullable: true
          description: Last modification timestamp
        approval_ts:
          type: string
          format: date-time
          nullable: true
          description: Approval decision timestamp
        expiration_ts:
          type: string
          format: date-time
          description: Exception expiration timestamp
        impacted_issues_count:
          type: integer
          description: Number of issues impacted by this exception
        backward_scan_status:
          type: string
          enum:
          - COMPLETED
          - FAILED
          - IN_PROGRESS
          - PENDING
          nullable: true
          description: Status of backward scan
        backward_scan_ts:
          type: string
          format: date-time
          nullable: true
          description: Timestamp of the last backward scan
        reversion_scan_status:
          type: string
          enum:
          - COMPLETED
          - FAILED
          - IN_PROGRESS
          - PENDING
          nullable: true
          description: Reversion scan status
        reversion_scan_ts:
          type: string
          format: date-time
          nullable: true
          description: Timestamp of the last reversion scan
  responses:
    BadRequest:
      description: Bad request
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    Unauthorized:
      description: Unauthorized access
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    InternalError:
      description: Internal server error
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
```

## Insert parsed alerts

> Upload alerts from external alert sources in Cortex XDR format. Cortex XDR displays alerts that are parsed successfully in related incidents and views.\
> \
> You can send 600 alerts per minute. Each request can contain a maximum of 60 alerts.\
> \
> Required license: **Cortex XDR Pro per Endpoint** or **Cortex XDR Pro per GB**

```yaml
security:
- api_key: []
components:
  securitySchemes:
    api_key:
      type: apiKey
      name: Authorization
      in: header
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
paths:
  "/public_api/v1/alerts/insert_parsed_alerts/":
    post:
      operationId: insertParsedAlerts
      tags:
      - Issues
      summary: Insert parsed alerts
      description: |-
        Upload alerts from external alert sources in Cortex XDR format. Cortex XDR displays alerts that are parsed successfully in related incidents and views.

        You can send 600 alerts per minute. Each request can contain a maximum of 60 alerts.

        Required license: **Cortex XDR Pro per Endpoint** or **Cortex XDR Pro per GB**
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: The request payload containing the alerts to upload.
                  properties:
                    alerts:
                      type: array
                      description: The external alerts you want to upload to Cortex XDR.
                      items:
                        type: object
                        properties:
                          product:
                            type: string
                            description: The name of the product that generated the alert.
                          vendor:
                            type: string
                            description: The name of the vendor that generated the alert.
                          local_ip:
                            type: string
                            description: The local IPv4 address associated with the alert.
                          local_port:
                            type: string
                            description: The local port associated with the alert.
                          remote_ip:
                            type: string
                            description: The remote IPv4 address associated with the alert.
                          remote_port:
                            type: string
                            description: The remote port associated with the alert.
                          event_timestamp:
                            type: integer
                            description: The Unix timestamp (in milliseconds) of when the event occurred.
                          severity:
                            type: string
                            description: The severity of the alert.
                            enum:
                            - Low
                            - Medium
                            - High
                            - Critical
                          alert_name:
                            type: string
                            description: The name of the alert.
                          alert_description:
                            type: string
                            description: A description of the alert.
                          action_status:
                            type: string
                            description: The action status of the alert (for example, `Reported`).
                          local_ip_v6:
                            type: string
                            description: The local IPv6 address associated with the alert.
                          remote_ip_v6:
                            type: string
                            description: The remote IPv6 address associated with the alert.
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: boolean
                description: "`true` indicates the upload was successful."
        '400':
          description: Bad Request. Got an invalid JSON.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal server error. A unified status for API communication type errors.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
```
