# Models

Path: Cortex Cloud APIs > Cloud Onboarding > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/models
Part: 14 of 17
## The GetManualConnectorIdentifiersResponse object

```yaml
components:
  schemas:
    GetManualConnectorIdentifiersResponse:
      type: object
      properties:
        reply:
          type: object
          description: The generated identifiers file.
          properties:
            identifiers:
              type: object
              additionalProperties: true
              description: Cortex-generated values to use when you create the CSP resources. The keys depend on the CSP and on the capabilities and audit log settings in the request.
            manual_details:
              type: object
              additionalProperties:
                type: string
              description: The fields to fill in with values from your CSP environment and send to `create_instance`. Every value is returned as an empty string.
          additionalProperties: true
      description: |-
        Response containing the generated identifiers file. The `reply` object has two sections:

        - `identifiers`: Cortex-generated values to use when you create the CSP resources. The keys depend on the CSP and on the capabilities and audit log settings in the request. For AWS, `identifiers` can include:
          - `OutpostRoleArn`: The Cortex principal to trust in the Cortex Platform role. Always returned.
          - `ScannerRoleArn`: The Cortex principals to trust in the scanner role. Returned when registry scanning, serverless scanning, or data security posture management is enabled.
          - `OutpostAccountId` and `KmsAccountADS`: Returned when agentless disk scanning is enabled.
          - `MTKmsAccountDSPM`: Returned when data security posture management is enabled.
          - `Audience` and `CollectorServiceAccountId`: The federated audience and Cortex collector service account to use in the trust policy of the CloudTrail read role. Returned when audit logs are enabled.

          For GCP, `identifiers` contains the Cortex service account emails to grant roles to: `outpost_service_account_mail` (always returned), `saas_collector_service_account_mail` (when audit logs are enabled), and `dspm_scanner_service_account_email`, `registry_scanner_service_account_email`, and `serverless_scanner_service_account_email` (when the matching capability is enabled).

          The response doesn't include an external ID or the names of the roles and buckets to create. You choose those values.
        - `manual_details`: The fields to fill in and send to `create_instance`. Every value is returned as an empty string. The fields depend on the CSP, the scope, and the capabilities and audit log settings in the request:
          - **AWS:** `organization_id`, `account_id`, `account_name`, `role_arn`, and `external_id` are always returned. `account_group` is added for `ACCOUNT_GROUP` scope; `outpost_scanner_role_arn` when registry scanning, serverless scanning, or data security posture management is enabled; `cloudtrail_role` and `sqs_url` when audit logs are enabled; and `logging_account_id` for AWS Control Tower with your own CloudTrail bucket.
          - **Azure:** `tenant_id` is always returned. `subscription_id` is added for `ACCOUNT` scope and `management_group_id` for `ACCOUNT_GROUP` scope; `resource_group_name` and `resource_group_location` when agentless disk scanning or data security posture management is enabled; `ads_image_gallery_resource_id` when agentless disk scanning is enabled; and `eventhub_name`, `eventhub_resource_group_name`, `eventhub_namespace`, `azure_audit_eventhub_consumer_group_name`, `storage_account_name`, and `eventhub_audit_client_id` when audit logs are enabled.
          - **GCP:** `organization_id`, `account_id` (the project ID), and `service_account_email` are always returned. `account_group` is added for `ACCOUNT_GROUP` scope; `outpost_scanner_service_account_email` when registry scanning, serverless scanning, or data security posture management is enabled; and `audit_service_account_email` and `audit_pubsub_subscription_id` when audit logs are enabled.
```

## The GetRelevantAdditionalCapabilitiesRequestData object

```yaml
components:
  schemas:
    GetRelevantAdditionalCapabilitiesRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            cloud_provider:
              type: string
              enum:
              - AWS
              - GCP
              - AZURE
              - OCI
              - ALIBABA_CLOUD
              - IBM_CLOUD
              description: The cloud service provider.
            scope:
              type: string
              enum:
              - ORGANIZATION
              - ACCOUNT_GROUP
              - ACCOUNT
              description: The connector scope.
            cloud_partition:
              type: string
              enum:
              - COMMERCIAL
              - GOV
              description: The cloud partition. Defaults to COMMERCIAL. `GOV` is supported for AWS, Azure, and GCP (Assured Workloads) on FedRAMP-certified tenants only.
              default: COMMERCIAL
          required:
          - cloud_provider
          - scope
          description: Parameters that define the connector configuration to resolve capabilities for. The returned capability list is filtered by your tenant's license and the CSP/partition/scope combination.
```

## The GetRelevantAdditionalCapabilitiesResponse object

```yaml
components:
  schemas:
    GetRelevantAdditionalCapabilitiesResponse:
      type: object
      properties:
        reply:
          type: object
          description: The available additional capabilities and collection-configuration keys for the given provider/scope, based on the tenant's license.
          properties:
            additional_capabilities:
              type: array
              description: List of available capability keys.
              items:
                type: string
            collection_configuration:
              type: array
              description: List of available collection-configuration keys (for example audit_logs). Omitted when none are available.
              items:
                type: string
```

## The ManualUpdateAndResolveRequestData object

```yaml
components:
  schemas:
    ManualUpdateAndResolveRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            instance_id:
              type: string
              description: The connector GUID. Must be exactly 32 characters.
              minLength: 32
              maxLength: 32
          required:
          - instance_id
          description: Identifies the manually-onboarded connector to mark as updated/resolved. Call this after re-deploying the updated authentication template in your CSP.
```

## The ScanConfigTagEntry object

```yaml
components:
  schemas:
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
```

## The ScanConfigTags object

```yaml
components:
  schemas:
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
```

## The ScanConfigRegions object

```yaml
components:
  schemas:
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

## The ScanConfigEntitiesScope object

```yaml
components:
  schemas:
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
```

## The ScanConfigDataClassificationOptions object

```yaml
components:
  schemas:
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

## The AccountScanConfigDataClassificationOptions object

```yaml
components:
  schemas:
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

## The ScanConfigRegionsResponse object

```yaml
components:
  schemas:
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
```

