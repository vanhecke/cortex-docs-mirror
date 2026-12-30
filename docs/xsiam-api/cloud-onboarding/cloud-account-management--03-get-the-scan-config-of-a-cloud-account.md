# Cloud Account Management

Path: Cortex XSIAM APIs > Cloud Onboarding > Cloud Account Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-onboarding/cloud-account-management
Part: 3 of 5
## Get the scan config of a cloud account

> Retrieve the effective scan configuration of a single cloud account, along with the account's environment.\
> \
> The returned `scan_config` reflects the account's own per-module overrides merged over the instance configuration. Modules that the account doesn't override inherit the instance-level configuration.\
> \
> The response always includes all four modules (`ads`, `dspm`, `kspm`, and `registry`), and every module includes its effective `enabled` value. For `kspm` and `registry`, `enabled` is derived from the instance capability and is read-only. The `dspm` module can also include `data_assets_classification_options`. The top-level `is_overridden` flag is `true` when the account overrides at least one module.\
> \
> The response shape differs from the `scan_config` request body of `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`, which accepts `enabled` only for `ads` and `dspm`.\
> \
> Use `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config` to set overrides and `POST /public_api/v1/cloud_onboarding/bulk_clear_account_scan_config` to reset them.\
> \
> **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/get_account_scan_config":
    post:
      tags:
      - Cloud account management
      summary: Get the scan config of a cloud account
      description: |-
        Retrieve the effective scan configuration of a single cloud account, along with the account's environment.

        The returned `scan_config` reflects the account's own per-module overrides merged over the instance configuration. Modules that the account doesn't override inherit the instance-level configuration.

        The response always includes all four modules (`ads`, `dspm`, `kspm`, and `registry`), and every module includes its effective `enabled` value. For `kspm` and `registry`, `enabled` is derived from the instance capability and is read-only. The `dspm` module can also include `data_assets_classification_options`. The top-level `is_overridden` flag is `true` when the account overrides at least one module.

        The response shape differs from the `scan_config` request body of `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`, which accepts `enabled` only for `ads` and `dspm`.

        Use `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config` to set overrides and `POST /public_api/v1/cloud_onboarding/bulk_clear_account_scan_config` to reset them.

        **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetAccountScanConfigRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetAccountScanConfigResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      operationId: getAccountScanConfig
components:
  schemas:
    GetAccountScanConfigRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            account_id:
              type: string
              description: The cloud account ID whose scan configuration should be retrieved.
              minLength: 1
            instance_id:
              type: string
              description: The integration instance ID that owns the account.
              minLength: 1
          required:
          - account_id
          - instance_id
          description: Identifies the cloud account whose scan configuration should be retrieved. Both `account_id` and `instance_id` are required.
    GetAccountScanConfigResponse:
      type: object
      properties:
        reply:
          type: object
          description: The account's environment and its effective scan configuration.
          properties:
            environment:
              type: string
              enum:
              - NONE
              - DEVELOPMENT
              - STAGING
              - TESTING
              - PRODUCTION
              description: The environment type assigned to the cloud account.
            scan_config:
              allOf:
              - "$ref": "#/components/schemas/AccountScanConfigResponse"
              description: 'The effective scan configuration for the account: its own per-module overrides merged over the instance configuration. All four modules are always returned, together with the top-level `is_overridden` flag.'
      description: Response containing the account's environment and its effective scan configuration.
    AccountScanConfigResponse:
      type: object
      description: |-
        The effective scan configuration of a cloud account, as returned by `POST /public_api/v1/cloud_onboarding/get_account_scan_config`. This response shape differs from the `AccountScanConfig` request body:

        - All four modules (`ads`, `dspm`, `kspm`, and `registry`) are always returned.
        - Every module includes its effective `enabled` value, including `kspm` and `registry`. For `kspm` and `registry`, `enabled` is derived from the instance capability and is read-only.
        - `dspm` can include `data_assets_classification_options`.
        - The top-level `is_overridden` flag is always returned.
      properties:
        ads:
          type: object
          description: The effective Agentless Disk Scanning configuration for the account.
          properties:
            enabled:
              type: boolean
              description: Whether Agentless Disk Scanning is active for this account.
            tags:
              allOf:
              - "$ref": "#/components/schemas/ScanConfigTags"
              description: The effective tag filter for Agentless Disk Scanning. Returned only when a tag filter is set.
          required:
          - enabled
        dspm:
          type: object
          description: The effective Data Security Posture Management configuration for the account.
          properties:
            enabled:
              type: boolean
              description: Whether Data Security Posture Management scanning is active for this account.
            data_assets_classification_options:
              allOf:
              - "$ref": "#/components/schemas/ScanConfigDataClassificationOptions"
              description: The effective data classification options. Returned only when classification options are set.
          required:
          - enabled
        kspm:
          type: object
          description: The effective Kubernetes Security Posture Management configuration for the account.
          properties:
            enabled:
              type: boolean
              description: Whether Kubernetes Security Posture Management is active for this account. Derived from the instance capability. Read-only.
            tags:
              allOf:
              - "$ref": "#/components/schemas/ScanConfigTags"
              description: The effective tag filter for Kubernetes Security Posture Management. Returned only when a tag filter is set.
          required:
          - enabled
        registry:
          type: object
          description: The effective registry scanning configuration for the account.
          properties:
            enabled:
              type: boolean
              description: Whether registry scanning is active for this account. Derived from the instance capability. Read-only.
            scope:
              type: object
              description: The effective registry scope filter. Returned only when a registry scope is set.
              additionalProperties: true
          required:
          - enabled
        is_overridden:
          type: boolean
          description: "`true` if the account has an override for at least one module. `false` if the account inherits the instance configuration for every module."
      required:
      - ads
      - dspm
      - kspm
      - registry
      - is_overridden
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
    ScanConfigDataClassificationOptions:
      type: object
      description: The effective data classification options for Data Security Posture Management, keyed by data service ID. Each entry identifies the service, whether data classification is enabled for it, and how often it's scanned. You can't set this field at the instance level. To override it for cloud accounts, send the whole map in `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`.
      additionalProperties:
        type: object
        properties:
          name:
            type: string
            description: The data service name.
          enabled:
            type: boolean
            description: Whether data classification is enabled for the service.
          interval:
            type: integer
            description: The scan interval for the service, in hours.
          dependent_services:
            type: array
            description: The dependent data services that are classified together with this service.
            items:
              type: string
        additionalProperties: true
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

