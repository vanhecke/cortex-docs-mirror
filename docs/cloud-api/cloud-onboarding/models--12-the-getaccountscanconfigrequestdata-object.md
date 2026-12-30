# Models

Path: Cortex Cloud APIs > Cloud Onboarding > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/models
Part: 12 of 17
## The GetAccountScanConfigRequestData object

```yaml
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
```

## The GetAccountScanConfigResponse object

```yaml
components:
  schemas:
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
```

## The GetEditInstanceDetailsResponse object

```yaml
components:
  schemas:
    GetEditInstanceDetailsResponse:
      type: object
      properties:
        reply:
          type: object
          description: The editable configuration of the integration instance, containing the current fields and any pending changes.
          properties:
            fields:
              type: object
              description: The current editable configuration fields of the integration instance. Includes `scan_config`, the instance-level scan configuration that per-account overrides inherit from.
              properties:
                scan_config:
                  allOf:
                  - "$ref": "#/components/schemas/InstanceScanConfigResponse"
                  description: The instance-level scan configuration, reported for all four modules. This shape differs from the `scan_config` request body. See `InstanceScanConfigResponse`.
              additionalProperties: true
            pending_changes:
              type: object
              description: Pending (not-yet-applied) configuration changes for the integration instance.
      description: Response containing the current editable configuration of the integration instance and any pending (not-yet-applied) changes.
    InstanceScanConfigResponse:
      type: object
      description: |-
        The instance-level scan configuration, as returned in `fields.scan_config` by `POST /public_api/v1/cloud_onboarding/get_edit_instance_details`. This response shape differs from the `InstanceScanConfig` request body:

        - All four modules (`ads`, `dspm`, `kspm`, and `registry`) are returned. `kspm` and `registry` contain only their capability-derived `enabled` value.
        - `dspm.regions` is always returned. When no region filter is set, it defaults to `{"type": "EXCLUDE", "values": []}` with no `enabled` key.
        - `dspm` can include `data_assets_classification_options`.
        - `entities_scope` is returned only when one is set.
      properties:
        ads:
          type: object
          description: Agentless Disk Scanning configuration for the instance.
          properties:
            enabled:
              type: boolean
              description: Whether Agentless Disk Scanning is active.
            entities_scope:
              allOf:
              - "$ref": "#/components/schemas/ScanConfigEntitiesScope"
              description: The entity scope for Agentless Disk Scanning. Returned only when one is set.
            tags:
              allOf:
              - "$ref": "#/components/schemas/ScanConfigTags"
              description: The tag filter for Agentless Disk Scanning. Returned only when one is set.
          required:
          - enabled
        dspm:
          type: object
          description: Data Security Posture Management configuration for the instance.
          properties:
            enabled:
              type: boolean
              description: Whether Data Security Posture Management scanning is active.
            entities_scope:
              allOf:
              - "$ref": "#/components/schemas/ScanConfigEntitiesScope"
              description: The entity scope for Data Security Posture Management. Returned only when one is set.
            regions:
              "$ref": "#/components/schemas/ScanConfigRegionsResponse"
            data_assets_classification_options:
              allOf:
              - "$ref": "#/components/schemas/ScanConfigDataClassificationOptions"
              description: The data classification options. Returned only when classification options are set.
          required:
          - enabled
          - regions
        kspm:
          type: object
          description: Kubernetes Security Posture Management status for the instance.
          properties:
            enabled:
              type: boolean
              description: Whether Kubernetes Security Posture Management is active. Derived from the `kubernetes_security` capability. Read-only.
          required:
          - enabled
        registry:
          type: object
          description: Registry scanning status for the instance.
          properties:
            enabled:
              type: boolean
              description: Whether registry scanning is active. Derived from the `registry_scanning` capability. Read-only.
          required:
          - enabled
    ScanConfigEntitiesScope:
      type: object
      description: |-
        Narrows a module to a subset of cloud entities. When `enabled` is `true`, `type` is required. Only the identifier lists valid for the instance's cloud service provider may be sent:

        - `AWS` — `account_ids`, `organizational_unit_ids`
        - `AZURE` — `subscription_ids`, `management_group_ids`
        - `GCP` — `project_ids`, `folder_ids`
        - `OCI` — `compartment_ids`
        - `ALIBABA_CLOUD`, `IBM_CLOUD` — None. Alibaba Cloud and IBM Cloud don't support identifier lists in `entities_scope`, and any identifier list returns a validation error.
      properties:
        enabled:
          type: boolean
          description: Whether the entity scope is active.
        type:
          type: string
          enum:
          - INCLUDE
          - EXCLUDE
          nullable: true
          description: Whether the listed entities are included in or excluded from scanning. Required when `enabled` is `true`.
        account_ids:
          type: array
          nullable: true
          description: Cloud account IDs. Valid for AWS only.
          items:
            type: string
            minLength: 1
        organizational_unit_ids:
          type: array
          nullable: true
          description: Organizational unit IDs. Valid for AWS.
          items:
            type: string
            minLength: 1
        subscription_ids:
          type: array
          nullable: true
          description: Subscription IDs. Valid for Azure.
          items:
            type: string
            minLength: 1
        management_group_ids:
          type: array
          nullable: true
          description: Management group IDs. Valid for Azure.
          items:
            type: string
            minLength: 1
        project_ids:
          type: array
          nullable: true
          description: Project IDs. Valid for GCP.
          items:
            type: string
            minLength: 1
        folder_ids:
          type: array
          nullable: true
          description: Folder IDs. Valid for GCP.
          items:
            type: string
            minLength: 1
        compartment_ids:
          type: array
          nullable: true
          description: Compartment IDs. Valid for OCI.
          items:
            type: string
            minLength: 1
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
    ScanConfigRegionsResponse:
      type: object
      description: 'The region filter for Data Security Posture Management. This object is always returned. When no region filter is set, it defaults to `{"type": "EXCLUDE", "values": []}` with no `enabled` key, which means no regions are excluded.'
      properties:
        enabled:
          type: boolean
          description: Whether the region filter is active. Omitted when no region filter is set.
        type:
          type: string
          enum:
          - INCLUDE
          - EXCLUDE
          nullable: true
          description: Whether the listed regions are included in or excluded from scanning.
        values:
          type: array
          nullable: true
          description: The region identifiers to match.
          items:
            type: string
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

## The GetManualConnectorIdentifiersRequestData object

