# Issues

Path: Cortex AgentiX APIs > Cortex Agentix > Issues
Source: https://cortex-docs.paloaltonetworks.com/agentix-api/cortex-agentix/issues
Part: 4 of 5
## Create a new issue exception

> This endpoint allows users to create a new issue exception by providing the necessary details.\
> **Users can only create one exception at a time.**\
> - The request must include the following required fields:\
>   - `name`\
>   - `rule`\
>   - `justification_text`\
>   - `justification_category`\
>   - `expiration_ts`\
>   - `approver_email`\
> \
> - Optional fields:\
>   - `external_exception_id`\
> \
> If the tenant has approval required enabled, the `approver_email` field is mandatory and the exception will be created with `Pending Status` status. Otherwise, the exception is `Self Approved` automatically.\
> \
> The `requestor_name` and `requestor_email` fields are automatically populated from the API key context.\
> \
> **Required permission:** `Exception Management Admin View/Edit`, `Exception Approver Admin View/Edit`\
> \
> For the complete list of fields you can use as `SEARCH_FIELD` in the `rule` parameter, see Issue exception supported fields.\
> \
> Required license: **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**

```yaml
paths:
  "/public_api/v1/issue_exceptions/":
    post:
      summary: Create a new issue exception
      description: |-
        This endpoint allows users to create a new issue exception by providing the necessary details.
        **Users can only create one exception at a time.**
        - The request must include the following required fields:
          - `name`
          - `rule`
          - `justification_text`
          - `justification_category`
          - `expiration_ts`
          - `approver_email`

        - Optional fields:
          - `external_exception_id`

        If the tenant has approval required enabled, the `approver_email` field is mandatory and the exception will be created with `Pending Status` status. Otherwise, the exception is `Self Approved` automatically.

        The `requestor_name` and `requestor_email` fields are automatically populated from the API key context.

        **Required permission:** `Exception Management Admin View/Edit`, `Exception Approver Admin View/Edit`

        For the complete list of fields you can use as `SEARCH_FIELD` in the `rule` parameter, see [Issue exception supported fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/issues-apis/issues-papi-tables#supported-fields-for-issue-exception-filters).

        Required license: **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**
      operationId: createIssueException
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
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  "$ref": "#/components/schemas/CreateIssueException"
      responses:
        '200':
          description: Exception created successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      exception_id:
                        type: integer
                        description: ID of the newly created exception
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
    CreateIssueException:
      type: object
      description: Request data for creating a new issue exception.
      required:
      - name
      - rule
      - justification_text
      - justification_category
      - approver_email
      - expiration_ts
      properties:
        name:
          type: string
          description: Human-readable name for the exception
        external_exception_id:
          type: string
          nullable: true
          description: Optional external tracking ID for the exception
        rule:
          type: string
          description: JSON-encoded filter rule defining which issues this exception applies to. Uses the standard Cortex filter format with `AND`/`OR` structure. The value of each `SEARCH_FIELD` must be one of the supported field names — see [Issue exception supported fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/issues-apis/issues-papi-tables#supported-fields-for-issue-exception-filters) for the complete list.
        justification_text:
          type: string
          description: Free-text justification explaining why this exception is needed
        justification_category:
          type: string
          enum:
          - COMPENSATING_CONTROL
          - PLANNED_REMEDIATION
          - RISK_ACCEPTED
          - VENDOR_DEPENDENCY
          description: Category of justification for the exception
        approval_justification:
          type: string
          description: Free-text justification explaining why this exception is approved or rejected
        approver_email:
          type: string
          description: Email of the designated approver. Required when the tenant has approval workflow enabled. Must match a registered approver.
        expiration_ts:
          type: string
          format: date-time
          description: Expiration date/time for the exception. Accepts ISO 8601 date-time or date-only format. Date-only values are normalized to end-of-day UTC (23:59:59).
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

## Disable an issue exception

> This endpoint allows users to disable an existing issue exception. This will trigger a reversion scan to restore matching issues that were previously suppressed by this exception. **A disabled exception cannot be reactivated.**\
> \
> **Required permission:** `Exception Management Admin View/Edit`, `Exception Approver Admin View/Edit`\
> \
> \
> Required license: **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**

```yaml
paths:
  "/public_api/v1/issue_exceptions/disable/":
    post:
      summary: Disable an issue exception
      description: |-
        This endpoint allows users to disable an existing issue exception. This will trigger a reversion scan to restore matching issues that were previously suppressed by this exception. **A disabled exception cannot be reactivated.**

        **Required permission:** `Exception Management Admin View/Edit`, `Exception Approver Admin View/Edit`


        Required license: **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**
      operationId: disableIssueException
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
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  required:
                  - exception_id
                  properties:
                    exception_id:
                      type: integer
                      description: ID of the issue exception to disable
      responses:
        '200':
          description: Exception disabled successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      rows_affected:
                        type: integer
                        description: Number of database rows affected
                      status:
                        type: string
                        description: New status of the exception
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '500':
          "$ref": "#/components/responses/InternalError"
      tags:
      - Issues
components:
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

