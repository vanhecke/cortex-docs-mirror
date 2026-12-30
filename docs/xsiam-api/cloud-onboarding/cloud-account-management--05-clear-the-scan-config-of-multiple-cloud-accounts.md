# Cloud Account Management

Path: Cortex XSIAM APIs > Cloud Onboarding > Cloud Account Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-onboarding/cloud-account-management
Part: 5 of 5
## Clear the scan config of multiple cloud accounts

> Clear all per-module scan configuration overrides for many cloud accounts of a single integration instance, so that each account inherits the instance default configuration. The operation is all-or-nothing: if any account fails nothing is written.\
> \
> This clears every module override at once. To replace specific module overrides instead of removing them, use `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`.\
> \
> **Batch limits:** `account_ids` must be non-empty and contain at most 500 IDs. Duplicate IDs are removed before processing. Blank or whitespace-only IDs are rejected.\
> \
> **Warning:** > Only one bulk account scan-config operation (`bulk_set_account_scan_config` or `bulk_clear_account_scan_config`) can run against a given instance at a time. A concurrent request isn't queued. It fails immediately with HTTP 400 and the message "another scan-config operation is in progress for this connector". Instance edits, such as `edit_instance`, don't take this lock.\

> \
> **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/bulk_clear_account_scan_config":
    post:
      tags:
      - Cloud account management
      summary: Clear the scan config of multiple cloud accounts
      description: |-
        Clear all per-module scan configuration overrides for many cloud accounts of a single integration instance, so that each account inherits the instance default configuration. The operation is all-or-nothing: if any account fails nothing is written.

        This clears every module override at once. To replace specific module overrides instead of removing them, use `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`.

        **Batch limits:** `account_ids` must be non-empty and contain at most 500 IDs. Duplicate IDs are removed before processing. Blank or whitespace-only IDs are rejected.

        {% hint style="warning" %}
        Only one bulk account scan-config operation (`bulk_set_account_scan_config` or `bulk_clear_account_scan_config`) can run against a given instance at a time. A concurrent request isn't queued. It fails immediately with HTTP 400 and the message "another scan-config operation is in progress for this connector". Instance edits, such as `edit_instance`, don't take this lock.
        {% endhint %}

        **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/BulkClearAccountScanConfigRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/BulkAccountScanConfigResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      operationId: bulkClearAccountScanConfig
components:
  schemas:
    BulkClearAccountScanConfigRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            account_ids:
              type: array
              description: The cloud account IDs to clear. Must be non-empty and contain at most 500 IDs. Duplicates are removed before processing. Blank or whitespace-only IDs are rejected.
              minItems: 1
              maxItems: 500
              items:
                type: string
                minLength: 1
                pattern: "\\S"
            instance_id:
              type: string
              description: The integration instance ID that owns the accounts.
              minLength: 1
          required:
          - account_ids
          - instance_id
          description: The accounts whose scan configuration overrides should be cleared so that they inherit the instance default. The operation is all-or-nothing.
    BulkAccountScanConfigResponse:
      type: object
      properties:
        reply:
          type: object
          description: The main payload of the response, containing operation-specific data.
      description: Response returned when the bulk scan configuration operation succeeds for every listed account.
    BaseError:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: string
              description: Error code
            err_msg:
              type: string
              description: Error message
            err_extra:
              type: string
              description: Extra information about the error
  responses:
    BadRequest:
      description: Bad Request
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
    ValidationError:
      description: Invalid Client Request Error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
    InternalServerError:
      description: Internal Server Error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
```
