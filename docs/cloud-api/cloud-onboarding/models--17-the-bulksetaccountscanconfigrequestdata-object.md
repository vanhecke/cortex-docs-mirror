# Models

Path: Cortex Cloud APIs > Cloud Onboarding > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/models
Part: 17 of 17
## The BulkSetAccountScanConfigRequestData object

```yaml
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
```

## The BulkClearAccountScanConfigRequestData object

```yaml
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
```

## The BulkAccountScanConfigResponse object

```yaml
components:
  schemas:
    BulkAccountScanConfigResponse:
      type: object
      properties:
        reply:
          type: object
          description: The main payload of the response, containing operation-specific data.
      description: Response returned when the bulk scan configuration operation succeeds for every listed account.
```

## The GetCustomTemplateFieldsRequestData object

```yaml
components:
  schemas:
    GetCustomTemplateFieldsRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            template_id:
              type: string
              minLength: 32
              maxLength: 32
              description: The ID of the pending cloud instance (template) created by `create_instance_template`. Must be exactly 32 characters.
          description: Identifies the pending cloud instance whose template fields to return.
          required:
          - template_id
          additionalProperties: false
      required:
      - request_data
```

## The CustomFieldOption object

```yaml
components:
  schemas:
    CustomFieldOption:
      type: object
      description: An allowed value for the field.
      properties:
        name:
          type: string
          description: The value to send in the request.
        pretty_name:
          type: string
          description: The display name of the value.
```

## The CustomField object

```yaml
components:
  schemas:
    CustomField:
      type: object
      description: A field that is set by the deployed authentication template.
      properties:
        name:
          type: string
          description: The key to use for the field in the request.
        pretty_name:
          type: string
          description: The display name of the field.
        value:
          type: string
          nullable: true
          description: The current or Cortex-defined value of the field. `null` or an empty string means you must provide the value.
        scope:
          type: string
          description: Where to place the field in the request. Omitted, or an empty string, for fields that go at the root of `request_data`. `credentials` means the `credentials` object. `resources_data` means directly in the `resources_data` object. `resources_data.<module>` means a nested object in `resources_data` that follows the dot-separated path.
        editable:
          type: boolean
          description: "`true` if you must provide the value. `false` if the value is set by Cortex; any value you send is ignored."
        options:
          type: array
          items:
            "$ref": "#/components/schemas/CustomFieldOption"
          description: The allowed values for the field. Returned for the `provisioning_method` field only.
    CustomFieldOption:
      type: object
      description: An allowed value for the field.
      properties:
        name:
          type: string
          description: The value to send in the request.
        pretty_name:
          type: string
          description: The display name of the value.
```

## The CustomFieldsResponse object

```yaml
components:
  schemas:
    CustomFieldsResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            fields:
              type: array
              items:
                "$ref": "#/components/schemas/CustomField"
              description: 'The fields set by the authentication template, ordered by placement in the request: `provisioning_method`, root account fields, `credentials`, and then `resources_data` modules.'
    CustomField:
      type: object
      description: A field that is set by the deployed authentication template.
      properties:
        name:
          type: string
          description: The key to use for the field in the request.
        pretty_name:
          type: string
          description: The display name of the field.
        value:
          type: string
          nullable: true
          description: The current or Cortex-defined value of the field. `null` or an empty string means you must provide the value.
        scope:
          type: string
          description: Where to place the field in the request. Omitted, or an empty string, for fields that go at the root of `request_data`. `credentials` means the `credentials` object. `resources_data` means directly in the `resources_data` object. `resources_data.<module>` means a nested object in `resources_data` that follows the dot-separated path.
        editable:
          type: boolean
          description: "`true` if you must provide the value. `false` if the value is set by Cortex; any value you send is ignored."
        options:
          type: array
          items:
            "$ref": "#/components/schemas/CustomFieldOption"
          description: The allowed values for the field. Returned for the `provisioning_method` field only.
    CustomFieldOption:
      type: object
      description: An allowed value for the field.
      properties:
        name:
          type: string
          description: The value to send in the request.
        pretty_name:
          type: string
          description: The display name of the value.
```

## The CreateCustomConnectorRequestData object

```yaml
components:
  schemas:
    CreateCustomConnectorRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            template_id:
              type: string
              minLength: 32
              maxLength: 32
              description: The ID of the pending cloud instance (template) that you deployed. Must be exactly 32 characters.
            provisioning_method:
              type: string
              enum:
              - CF
              - TF
              - ARM
              description: The method used to deploy the template. `CF` is CloudFormation (AWS only), `TF` is Terraform, and `ARM` is Azure Resource Manager (Azure only). On AWS, `TF` is supported for the `ACCOUNT` scope only.
            account_id:
              type: string
              description: The CSP account ID. Required when returned as editable by `get_custom_template_fields`.
            account_name:
              type: string
              description: The display name of the account.
            account_group:
              type: string
              description: The ID of the account group, for example the AWS organizational unit ID. Required for the `ACCOUNT_GROUP` scope when returned as editable.
            organization_id:
              type: string
              description: The CSP organization ID. Required for the `ORGANIZATION` scope when returned as editable.
            csp_org_id:
              type: string
              description: The CSP organization ID when it differs from `organization_id`. If omitted, `organization_id` is used.
            credentials:
              type: object
              additionalProperties: true
              description: Fields with a `credentials` scope, such as `role_arn` and `external_id` for AWS, or `region_name` for OCI. If the scope has more segments, such as `credentials.<name>`, nest the field by the scope path.
            resources_data:
              type: object
              additionalProperties: true
              description: 'Fields with a `resources_data` or `resources_data.<module>` scope. Place `resources_data` fields directly in this object, for example `{"service_account_email": "..."}`. Nest `resources_data.<module>` fields by the scope path, for example `{"outpost_scanner": {"outpost_scanner_role_arn": "arn:aws:iam::..."}}`.'
          description: The template ID, provisioning method, and the values from the deployed template outputs.
          required:
          - template_id
          - provisioning_method
          additionalProperties: false
      required:
      - request_data
```

## The CreateCustomConnectorResponse object

```yaml
components:
  schemas:
    CreateCustomConnectorResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            id:
              type: string
              description: The ID of the new cloud instance.
```

## The GetCustomConnectorFieldsRequestData object

```yaml
components:
  schemas:
    GetCustomConnectorFieldsRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            id:
              type: string
              minLength: 1
              description: The ID of the cloud instance with a pending edit.
          description: Identifies the cloud instance whose pending edit fields to return.
          required:
          - id
          additionalProperties: false
      required:
      - request_data
```

## The EditCustomConnectorRequestData object

```yaml
components:
  schemas:
    EditCustomConnectorRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            id:
              type: string
              minLength: 1
              description: The ID of the cloud instance with a pending edit.
            resources_data:
              type: object
              additionalProperties: true
              description: 'Fields with `editable: true` and a `resources_data.<module>` scope, nested by the scope path.'
          description: The cloud instance ID and the values from the updated template outputs.
          required:
          - id
          additionalProperties: false
      required:
      - request_data
```

## The EditCustomConnectorResponse object

```yaml
components:
  schemas:
    EditCustomConnectorResponse:
      type: object
      properties:
        reply:
          type: object
          nullable: true
          description: Empty on success.
```
