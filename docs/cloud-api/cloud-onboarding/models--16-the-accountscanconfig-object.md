# Models

Path: Cortex Cloud APIs > Cloud Onboarding > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/models
Part: 16 of 17
## The AccountScanConfig object

```yaml
components:
  schemas:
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
```

## The AccountScanConfigResponse object

```yaml
components:
  schemas:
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
```

