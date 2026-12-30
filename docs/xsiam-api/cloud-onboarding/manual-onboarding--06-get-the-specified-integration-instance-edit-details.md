# Manual Onboarding

Path: Cortex XSIAM APIs > Cloud Onboarding > Manual Onboarding
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-onboarding/manual-onboarding
Part: 6 of 11
## Get the specified integration instance edit details

> Retrieve the current editable configuration of the specified integration instance, including any pending (not-yet-applied) changes. Use this endpoint before calling `POST /public_api/v1/cloud_onboarding/edit_manual_instance` to inspect the current state and identify which fields can be modified.\
> \
> The response contains two objects:\
> \
> - `fields` — the current live configuration of the instance.\
> - `pending_changes` — configuration changes that have been submitted but not yet applied (for example, because the updated authentication template has not been re-deployed in the CSP).\
> \
> The `fields.scan_config` object reports the instance-level scan configuration for all four modules, and its shape differs from the `scan_config` request body. `kspm` and `registry` are returned with their capability-derived `enabled` value, `dspm` always includes `regions` and can include `data_assets_classification_options`, and `entities_scope` is returned only when one is set.\
> \
> **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/get_edit_instance_details":
    post:
      tags:
      - Manual onboarding
      summary: Get the specified integration instance edit details
      description: |-
        Retrieve the current editable configuration of the specified integration instance, including any pending (not-yet-applied) changes. Use this endpoint before calling `POST /public_api/v1/cloud_onboarding/edit_manual_instance` to inspect the current state and identify which fields can be modified.

        The response contains two objects:

        - `fields` — the current live configuration of the instance.
        - `pending_changes` — configuration changes that have been submitted but not yet applied (for example, because the updated authentication template has not been re-deployed in the CSP).

        The `fields.scan_config` object reports the instance-level scan configuration for all four modules, and its shape differs from the `scan_config` request body. `kspm` and `registry` are returned with their capability-derived `enabled` value, `dspm` always includes `regions` and can include `data_assets_classification_options`, and `entities_scope` is returned only when one is set.

        **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetInstanceRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetEditInstanceDetailsResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      operationId: getEditInstanceDetails
components:
  schemas:
    GetInstanceRequestData:
      type: object
      properties:
        request_data:
          type: object
          required:
          - id
          properties:
            id:
              type: string
              description: The ID of the cloud instance of which you want to get the details.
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

## Get identifiers for manual integration instance provisioning

> Generate the cloud service provider identifiers and `manual_details` template needed to manually provision a cloud integration instance. This call does not persist any data — it returns a customized identifiers JSON file based on the scope, scan mode, and security capabilities you specify.\
> \
> **Manual onboarding workflow**\
> \
> 1. Call this endpoint to obtain the identifiers file.\
> 2. Create the CSP resources (IAM roles, service accounts, audit-log infrastructure). Use the values in the `identifiers` section where the resources need a Cortex value, such as the Cortex principal to trust.\
> 3. Fill in the `manual_details` section with values from your CSP environment, such as role ARNs, the SQS URL for AWS, or service account emails for GCP.\
> 4. Call `POST /public_api/v1/cloud_onboarding/create_instance` with the completed `manual_details` to finalize onboarding.\
> \
> **AWS external ID:** Cortex doesn't generate an external ID for manual onboarding, and the response doesn't include one. Create your own value (for example, a UUID), add it to the trust policy of the Cortex Platform role as an `sts:ExternalId` condition, and send the same value in `manual_details.external_id` when you call `create_instance`.\
> \
> **AWS `OutpostRoleArn`:** The role name in this value can contain `gcp` (for example, `arn:aws:iam::<account_id>:role/gcp_saas_role`). This is expected. Use the value as returned.\
> \
> **CSP support:** AWS, Azure, and GCP only. OCI and Alibaba Cloud do not support manual provisioning.\
> \
> **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

