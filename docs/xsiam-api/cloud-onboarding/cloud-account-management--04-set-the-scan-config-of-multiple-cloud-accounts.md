# Cloud Account Management

Path: Cortex XSIAM APIs > Cloud Onboarding > Cloud Account Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-onboarding/cloud-account-management
Part: 4 of 5
## Set the scan config of multiple cloud accounts

> Apply one scan configuration to many cloud accounts of a single integration instance. The operation is all-or-nothing: validation runs once up front, and if any account fails nothing is written.\
> \
> Each module section you provide fully replaces that account's existing override for that module. Modules you omit are left untouched. To remove overrides entirely, use `POST /public_api/v1/cloud_onboarding/bulk_clear_account_scan_config`.\
> \
> **Module gating:** Only `ads` and `dspm` accept an `enabled` flag, and enabling either requires the matching capability (`agentless_disk_scanning` or `data_security_posture_management`) to be active on the parent instance. The `kspm` and `registry` modules carry no `enabled` flag — their activation is derived from the instance capability.\
> \
> **Override semantics:** A value is stored as an account override only when it differs from the instance configuration. If you send the same `enabled`, `tags`, or `scope` value as the instance, the account keeps inheriting that value from the instance. Setting `enabled` to `false` excludes an account that the instance includes, but setting `enabled` to `true` doesn't include an account that the instance `entities_scope` excludes.\
> \
> **DSPM data classification:** To enable or disable data classification per data service for the listed accounts, send `dspm.data_assets_classification_options`. The map you send replaces the account's whole classification map. Get the current map from `scan_config.dspm.data_assets_classification_options` in the `POST /public_api/v1/cloud_onboarding/get_account_scan_config` response, change only the values you need, and send the whole map back. The map must list exactly the data services in the instance default, each with the same `name`. If the instance has no default classification map, the request fails with HTTP 400.\
> \
> **Batch limits:** `account_ids` must be non-empty and contain at most 500 IDs. Duplicate IDs are removed before processing. Blank or whitespace-only IDs are rejected.\
> \
> **Warning:** > Only one bulk account scan-config operation (`bulk_set_account_scan_config` or `bulk_clear_account_scan_config`) can run against a given instance at a time. A concurrent request isn't queued. It fails immediately with HTTP 400 and the message "another scan-config operation is in progress for this connector". Instance edits, such as `edit_instance`, don't take this lock.\

> \
> **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/bulk_set_account_scan_config":
    post:
      tags:
      - Cloud account management
      summary: Set the scan config of multiple cloud accounts
      description: |-
        Apply one scan configuration to many cloud accounts of a single integration instance. The operation is all-or-nothing: validation runs once up front, and if any account fails nothing is written.

        Each module section you provide fully replaces that account's existing override for that module. Modules you omit are left untouched. To remove overrides entirely, use `POST /public_api/v1/cloud_onboarding/bulk_clear_account_scan_config`.

        **Module gating:** Only `ads` and `dspm` accept an `enabled` flag, and enabling either requires the matching capability (`agentless_disk_scanning` or `data_security_posture_management`) to be active on the parent instance. The `kspm` and `registry` modules carry no `enabled` flag — their activation is derived from the instance capability.

        **Override semantics:** A value is stored as an account override only when it differs from the instance configuration. If you send the same `enabled`, `tags`, or `scope` value as the instance, the account keeps inheriting that value from the instance. Setting `enabled` to `false` excludes an account that the instance includes, but setting `enabled` to `true` doesn't include an account that the instance `entities_scope` excludes.

        **DSPM data classification:** To enable or disable data classification per data service for the listed accounts, send `dspm.data_assets_classification_options`. The map you send replaces the account's whole classification map. Get the current map from `scan_config.dspm.data_assets_classification_options` in the `POST /public_api/v1/cloud_onboarding/get_account_scan_config` response, change only the values you need, and send the whole map back. The map must list exactly the data services in the instance default, each with the same `name`. If the instance has no default classification map, the request fails with HTTP 400.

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
              "$ref": "#/components/schemas/BulkSetAccountScanConfigRequestData"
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
      operationId: bulkSetAccountScanConfig
components:
  schemas:
    BulkSetAccountScanConfigRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            account_ids:
              type: array
              description: The cloud account IDs to update. Must be non-empty and contain at most 500 IDs. Duplicates are removed before processing. Blank or whitespace-only IDs are rejected.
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
            scan_config:
              allOf:
              - "$ref": "#/components/schemas/AccountScanConfig"
              description: The scan configuration to apply to every listed account.
          required:
          - account_ids
          - instance_id
          - scan_config
          description: The accounts to update and the scan configuration to apply to all of them. The operation is all-or-nothing.
    AccountScanConfig:
      type: object
      description: |-
        Per-account scan configuration. Each module block you provide fully replaces that account's override for that module; an omitted module is left untouched.

        Only `ads` and `dspm` accept an `enabled` flag. The `kspm` and `registry` modules carry no `enabled` flag — their activation is derived from the instance capability. The `entities_scope` and `regions` dimensions are instance-level only and cannot be set per account.

        An account value is stored as an override only when it differs from the instance configuration. Sending the same `enabled`, `tags`, or `scope` value as the instance leaves the account inheriting from the instance. Setting `enabled` to `false` excludes an account that the instance includes, but setting `enabled` to `true` doesn't include an account that the instance `entities_scope` excludes.

        The `dspm.data_assets_classification_options` map is stored as an account override only when it differs from the instance default. If it matches the instance default, or differs only in `dependent_services`, the account keeps inheriting the instance map.

        This schema describes the request body. For the shape returned by `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, see `AccountScanConfigResponse`.
      properties:
        ads:
          type: object
          nullable: true
          description: Agentless Disk Scanning configuration for the account.
          properties:
            enabled:
              type: boolean
              description: Whether Agentless Disk Scanning is active for this account. Required when the `ads` block is provided. Enabling requires the `agentless_disk_scanning` capability to be active on the instance.
            tags:
              allOf:
              - "$ref": "#/components/schemas/ScanConfigTags"
              nullable: true
              description: Narrows which hosts Agentless Disk Scanning scans for this account, using tag rules.
          required:
          - enabled
        dspm:
          type: object
          nullable: true
          description: Data Security Posture Management configuration for the account.
          properties:
            enabled:
              type: boolean
              description: Whether Data Security Posture Management scanning is active for this account. Required when the `dspm` block is provided. Enabling requires the `data_security_posture_management` capability to be active on the instance.
            data_assets_classification_options:
              allOf:
              - "$ref": "#/components/schemas/AccountScanConfigDataClassificationOptions"
              nullable: true
              description: Enables or disables data classification per data service for this account. Replaces the account's whole classification map. If you send the `dspm` block without this field, the account inherits the instance default classification map.
          required:
          - enabled
        kspm:
          type: object
          nullable: true
          description: Kubernetes Security Posture Management configuration for the account. Activation is derived from the instance capability, so this module carries no `enabled` flag.
          properties:
            tags:
              allOf:
              - "$ref": "#/components/schemas/ScanConfigTags"
              nullable: true
              description: Narrows which resources Kubernetes Security Posture Management scans for this account, using tag rules.
        registry:
          type: object
          nullable: true
          description: Registry scanning configuration for the account. Activation is derived from the instance capability, so this module carries no `enabled` flag.
          properties:
            scope:
              type: object
              nullable: true
              description: Narrows which registries are scanned for this account.
              properties:
                enabled:
                  type: boolean
                  description: Whether the registry scope filter is active.
                filter_data:
                  type: array
                  nullable: true
                  description: The registry filter definitions to apply.
                  items:
                    type: object
              required:
              - enabled
    ScanConfigTags:
      type: object
      description: A tag-based scan filter. When `enabled` is `true`, `type` is required.
      properties:
        enabled:
          type: boolean
          description: Whether the tag filter is active.
        type:
          type: string
          enum:
          - INCLUDE
          - EXCLUDE
          nullable: true
          description: Whether the listed tags are included in or excluded from scanning. Required when `enabled` is `true`.
        values:
          type: array
          nullable: true
          description: The tags to match.
          items:
            "$ref": "#/components/schemas/ScanConfigTagEntry"
      required:
      - enabled
    ScanConfigTagEntry:
      type: object
      description: A single key/value tag used by a tag-based scan filter.
      properties:
        key:
          type: string
          description: The tag key.
          minLength: 1
        value:
          type: string
          description: The tag value.
        deletable:
          type: boolean
          nullable: true
          description: Whether this tag entry can be removed.
      required:
      - key
      - value
    AccountScanConfigDataClassificationOptions:
      type: object
      nullable: true
      description: |-
        The Data Security Posture Management data classification options to apply to a cloud account, keyed by data service ID. Service IDs vary by cloud provider and instance.

        The whole map is replaced. Follow these rules:

        - List exactly the data services in the instance default. A missing or extra service returns HTTP 400.
        - Give each service the same `name` as in the instance default.
        - If the instance has no default classification map, this field is rejected with HTTP 400.

        To build the map, call `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, take `scan_config.dspm.data_assets_classification_options` as is, change only the values you need, and send the whole map back.

        The example is for an instance whose default map has only `MYSQL` and `S3_BUCKET`.
      additionalProperties:
        type: object
        additionalProperties: false
        properties:
          name:
            type: string
            description: The data service name. Must match the name of this service in the instance default.
          enabled:
            type: boolean
            description: Whether data classification is enabled for the service.
          interval:
            type: integer
            minimum: 1
            description: The scan interval for the service, in hours.
          dependent_services:
            type: array
            nullable: true
            description: Optional. The dependent data services to classify together with this service. Each value must come from this service's `dependent_services` list in the instance default.
            items:
              type: string
        required:
        - name
        - enabled
        - interval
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

