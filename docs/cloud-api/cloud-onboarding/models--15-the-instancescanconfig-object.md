# Models

Path: Cortex Cloud APIs > Cloud Onboarding > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/models
Part: 15 of 17
## The InstanceScanConfig object

```yaml
components:
  schemas:
    InstanceScanConfig:
      type: object
      description: |-
        Instance-level scan configuration, used in request bodies. Each module block you provide replaces that module's configuration. An omitted module is left untouched. Only `ads` and `dspm` can be sent. Sending `kspm` or `registry` returns a validation error. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). The capability stored on the instance isn't checked, so if you omit `additional_capabilities`, a request that sets `enabled` to `true` is rejected even when the capability is already active on the instance. Setting `enabled` to `false` doesn't require the capability.

        For the shape returned by `POST /public_api/v1/cloud_onboarding/get_edit_instance_details`, see `InstanceScanConfigResponse`.
      properties:
        ads:
          type: object
          nullable: true
          description: Agentless Disk Scanning configuration for the instance.
          properties:
            enabled:
              type: boolean
              description: Whether Agentless Disk Scanning is active.
            entities_scope:
              allOf:
              - "$ref": "#/components/schemas/ScanConfigEntitiesScope"
              nullable: true
              description: Narrows Agentless Disk Scanning to a subset of cloud entities.
            tags:
              allOf:
              - "$ref": "#/components/schemas/ScanConfigTags"
              nullable: true
              description: Narrows which hosts Agentless Disk Scanning scans, using tag rules.
          required:
          - enabled
        dspm:
          type: object
          nullable: true
          description: Data Security Posture Management configuration for the instance.
          properties:
            enabled:
              type: boolean
              description: Whether Data Security Posture Management scanning is active.
            entities_scope:
              allOf:
              - "$ref": "#/components/schemas/ScanConfigEntitiesScope"
              nullable: true
              description: Narrows Data Security Posture Management scanning to a subset of cloud entities.
            regions:
              allOf:
              - "$ref": "#/components/schemas/ScanConfigRegions"
              nullable: true
              description: Narrows Data Security Posture Management scanning to a subset of regions.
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
    ScanConfigRegions:
      type: object
      description: A region-based scan filter. When `enabled` is `true`, `type` is required and each value must be a valid region for the cloud service provider.
      properties:
        enabled:
          type: boolean
          description: Whether the region filter is active.
        type:
          type: string
          enum:
          - INCLUDE
          - EXCLUDE
          nullable: true
          description: Whether the listed regions are included in or excluded from scanning. Required when `enabled` is `true`.
        values:
          type: array
          nullable: true
          description: The region identifiers to match. Each value is validated against the region list of the cloud service provider and partition.
          items:
            type: string
            minLength: 1
      required:
      - enabled
```

## The InstanceScanConfigResponse object

```yaml
components:
  schemas:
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

