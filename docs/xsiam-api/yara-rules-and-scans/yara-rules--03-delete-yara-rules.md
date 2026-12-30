# YARA Rules

Path: Cortex XSIAM APIs > YARA Rules and Scans > YARA Rules
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/yara-rules-and-scans/yara-rules
Summary: Add, list, and delete YARA custom detection rules.
Part: 3 of 3
## Delete YARA rules

> Deletes one or more YARA custom detection rules by rule ID.\
> \
> Use the Get YARA rules endpoint to retrieve the rule IDs. Cortex deletes every rule ID that it\
> finds and reports the rule IDs it could not find in `failed_deletions`, so a request can succeed\
> partially. The `status` field summarizes the outcome:\
> \
> | Status | Meaning |\
> | --- | --- |\
> | `SUCCESS` | Every requested rule was deleted. |\
> | `PARTIAL` | Some rules were deleted and some rule IDs were not found. |\
> | `FAILED` | None of the requested rule IDs were found. |\
> \
> **Warning:** > Deleting a rule is permanent. Scans that are already running continue with the rule definitions\
> > they started with, but the rule is no longer available for new scans.\

> \
> Required licenses: Requires Cortex XSIAM Enterprise, Premium, or any other Cortex XSIAM license that includes endpoints.\
> \
> **Required permission:** Detections > Rules > View/Edit

```yaml
security:
- api-key-header-x-xdr-auth-id: []
  api-key-header-authorization: []
components:
  securitySchemes:
    api-key-header-x-xdr-auth-id:
      type: apiKey
      name: x-xdr-auth-id
      in: header
      description: The API key ID.
    api-key-header-authorization:
      type: apiKey
      name: Authorization
      in: header
      description: The API key.
  schemas:
    YaraDeleteRulesRequest:
      type: object
      description: Request to delete YARA custom detection rules.
      required:
      - request_data
      properties:
        request_data:
          type: object
          description: The request payload envelope.
          required:
          - rule_ids
          properties:
            rule_ids:
              type: array
              description: |
                The IDs of the rules to delete. Provide at least 1 ID and no more than 1000 IDs.
                Duplicate values are rejected.
              minItems: 1
              maxItems: 1000
              uniqueItems: true
              items:
                type: string
    YaraDeleteRulesResponse:
      type: object
      description: The outcome of a delete rules request.
      properties:
        reply:
          type: object
          properties:
            status:
              type: string
              description: |
                The overall outcome of the request. `SUCCESS` means every rule was deleted, `PARTIAL`
                means some rule IDs were not found, and `FAILED` means none were found.
              enum:
              - SUCCESS
              - PARTIAL
              - FAILED
            deleted_count:
              type: integer
              minimum: 0
              description: The number of rules that were deleted.
            failed_deletions:
              type: array
              description: The rule IDs that could not be deleted because they were not found.
              items:
                type: string
    ErrorResponse:
      type: object
      description: Standard error response returned when a request fails.
      properties:
        reply:
          type: object
          description: Error details container.
          properties:
            err_code:
              type: integer
              description: Numeric error code identifying the type of error.
            err_msg:
              type: string
              description: Human-readable error message describing what went wrong.
            err_extra:
              type: string
              description: Additional context about the error, if available.
  responses:
    BadRequest:
      description: Bad request. The request was malformed or contained invalid parameters.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    Unauthorized:
      description: Unauthorized. Authentication credentials are missing or invalid.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    PaymentRequired:
      description: |
        Payment required. Your tenant does not have the required license, or the YARA rules and scans
        feature is not enabled.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    Forbidden:
      description: Forbidden. The API key does not have the required permissions.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    InternalServerError:
      description: Internal server error.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
paths:
  "/public_api/v1/yara/delete/":
    post:
      tags:
      - YARA Rules
      summary: Delete YARA rules
      operationId: deleteYaraRules
      description: |
        Deletes one or more YARA custom detection rules by rule ID.

        Use the Get YARA rules endpoint to retrieve the rule IDs. Cortex deletes every rule ID that it
        finds and reports the rule IDs it could not find in `failed_deletions`, so a request can succeed
        partially. The `status` field summarizes the outcome:

        | Status | Meaning |
        | --- | --- |
        | `SUCCESS` | Every requested rule was deleted. |
        | `PARTIAL` | Some rules were deleted and some rule IDs were not found. |
        | `FAILED` | None of the requested rule IDs were found. |

        {% hint style="warning" %}
        Deleting a rule is permanent. Scans that are already running continue with the rule definitions
        they started with, but the rule is no longer available for new scans.
        {% endhint %}

        Required licenses: Requires Cortex XSIAM Enterprise, Premium, or any other Cortex XSIAM license that includes endpoints.

        **Required permission:** Detections > Rules > View/Edit
      requestBody:
        required: true
        description: The IDs of the rules to delete.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/YaraDeleteRulesRequest"
      responses:
        '200':
          description: The request was processed. Review `status` and `failed_deletions` to confirm the outcome.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/YaraDeleteRulesResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '402':
          "$ref": "#/components/responses/PaymentRequired"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```
