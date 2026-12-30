# Manual Onboarding

Path: Cortex XSIAM APIs > Cloud Onboarding > Manual Onboarding
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-onboarding/manual-onboarding
Part: 7 of 11
```yaml
paths:
  "/public_api/v1/cloud_onboarding/get_manual_connector_identifiers":
    post:
      tags:
      - Manual onboarding
      summary: Get identifiers for manual integration instance provisioning
      description: |-
        Generate the cloud service provider identifiers and `manual_details` template needed to manually provision a cloud integration instance. This call does not persist any data — it returns a customized identifiers JSON file based on the scope, scan mode, and security capabilities you specify.

        **Manual onboarding workflow**

        1. Call this endpoint to obtain the identifiers file.
        2. Create the CSP resources (IAM roles, service accounts, audit-log infrastructure). Use the values in the `identifiers` section where the resources need a Cortex value, such as the Cortex principal to trust.
        3. Fill in the `manual_details` section with values from your CSP environment, such as role ARNs, the SQS URL for AWS, or service account emails for GCP.
        4. Call `POST /public_api/v1/cloud_onboarding/create_instance` with the completed `manual_details` to finalize onboarding.

        **AWS external ID:** Cortex doesn't generate an external ID for manual onboarding, and the response doesn't include one. Create your own value (for example, a UUID), add it to the trust policy of the Cortex Platform role as an `sts:ExternalId` condition, and send the same value in `manual_details.external_id` when you call `create_instance`.

        **AWS `OutpostRoleArn`:** The role name in this value can contain `gcp` (for example, `arn:aws:iam::<account_id>:role/gcp_saas_role`). This is expected. Use the value as returned.

        **CSP support:** AWS, Azure, and GCP only. OCI and Alibaba Cloud do not support manual provisioning.

        **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetManualConnectorIdentifiersRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetManualConnectorIdentifiersResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      operationId: getManualConnectorIdentifiers
components:
  schemas:
    GetManualConnectorIdentifiersRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            cloud_provider:
              type: string
              enum:
              - AWS
              - AZURE
              - GCP
              description: |-
                The cloud service provider. Valid values include:

                - `AWS`
                - `AZURE`
                - `GCP`
            scope:
              type: string
              enum:
              - ACCOUNT
              - ORGANIZATION
              - ACCOUNT_GROUP
              description: |-
                Define the scope for this integration instance. Valid values include:

                - `ACCOUNT`
                - `ORGANIZATION`
                - `ACCOUNT_GROUP`
            scan_mode:
              type: string
              enum:
              - MANAGED
              - OUTPOST
              description: |-
                Define the scan mode. Valid values include:

                - `MANAGED` (cloud scan): Security scanning is performed in the Cortex cloud environment.
                - `OUTPOST` (outpost scan): Security scanning is performed on infrastructure deployed to a cloud account owned by you. When set to `OUTPOST`, `outpost_id` is required.
            outpost_id:
              type: string
              description: The ID of the outpost. Required when scan_mode is OUTPOST.
              minLength: 1
            custom_resources_tags:
              type: array
              items:
                "$ref": "#/components/schemas/CustomResourceTag"
            collection_configuration:
              allOf:
              - "$ref": "#/components/schemas/InstanceCollectionConfiguration"
              - required:
                - audit_logs
              description: 'Required. The object must include `audit_logs` with the `enabled` field. To skip audit log collection, send `{"audit_logs": {"enabled": false}}`.'
            scope_modifications:
              "$ref": "#/components/schemas/InstanceScopeModifications"
            additional_capabilities:
              allOf:
              - "$ref": "#/components/schemas/InstanceAdditionalCapabilities"
              description: Required. To use the default value for every capability, send an empty object (`{}`).
            account_details:
              allOf:
              - "$ref": "#/components/schemas/AccountDetails"
              description: 'Required for Azure only. Provide the Azure tenant ID as organization_id (for example {"organization_id": "<tenant_id>"}). The Service Principal (SP) must already exist in the tenant before calling this endpoint. Must not be sent for non-Azure providers.'
          required:
          - cloud_provider
          - scope
          - scan_mode
          - additional_capabilities
          - collection_configuration
          description: Parameters that define the identifiers to generate. Must match the `cloud_provider`, `scope`, `scan_mode`, and capability configuration you intend to use when calling `create_instance`. Only AWS, Azure, and GCP are supported.
    CustomResourceTag:
      type: object
      properties:
        key:
          type: string
          description: The key of the custom resource tag.
          minLength: 1
        value:
          type: string
          description: The value of the custom resource tag.
    InstanceCollectionConfiguration:
      type: object
      description: This field is optional when onboarding or editing Alibaba Cloud.
      properties:
        audit_logs:
          "$ref": "#/components/schemas/InstanceAuditLogsConfig"
    InstanceAuditLogsConfig:
      type: object
      description: "To maximize security coverage, include collection of logs. This may require additional cloud service provider permissions. \nFor detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding)."
      required:
      - enabled
      properties:
        enabled:
          type: boolean
          description: Whether to enable audit log collection. If this is `false`, then the other fields in this object should not be used.
        collection_method:
          enum:
          - CUSTOM
          - AUTOMATED
          description: "Indicates whether to use automated or custom log collection. \n**Note:** `collection_method` is only relevant for AWS or OCI. For OCI, the value of `collection_method` must be `CUSTOM` and you must include `custom_collectors` with the details of the existing buckets. In AWS, if `collection_method` is `CUSTOM`, you need to update the bucket information when you manually upload the template to AWS CloudFormation.\n"
        data_events:
          type: boolean
          description: The `data_events` field is only relevant when `cloud_provider` is `AWS` and `collection_method` is `AUTOMATED`. Currently supports AWS Lambda and Amazon S3.
        custom_collectors:
          type: array
          description: |-
            A list of OCI bucket configurations for collecting logs.
            **Note:** This is only relevant for OCI when `collection_method` is `CUSTOM`.
          items:
            type: object
            properties:
              region:
                type: string
                description: The geographic region where the collection bucket is located.
              bucket_name:
                type: string
                description: The name of the storage bucket where the log collection data will be collected and stored.
              compartment_ocid:
                type: string
                description: The unique OCID (Oracle Cloud Identifier) of the compartment that owns the specified bucket.
        is_control_tower_byob:
          type: boolean
          default: false
          description: |-
            When `true`, configures the cloud instance to use AWS Control Tower Bring Your Own Bucket (BYOB) for audit log collection. This allows Cortex to collect audit logs from an existing S3 bucket managed by AWS Control Tower, rather than creating a new one.

            **Requirements:**
            - Only applicable when `cloud_provider` is `AWS`.
            - Requires `collection_method` to be set to `CUSTOM`.
            - Requires the cloud instance scope to be `ORGANIZATION`.
            - The Control Tower BYOB feature must be enabled for your tenant.
    InstanceScopeModifications:
      type: object
      description: |-
        Defines which accounts, regions, and organizational groupings Cortex should include in or exclude from security scanning for this cloud instance. The fields you use depend on the cloud provider:

        - **AWS**: Use `accounts` to filter individual AWS accounts, `organizational_units` to filter AWS organizational units, and `regions` to restrict scanning to specific AWS regions.
        - **GCP**: Use `projects` to filter individual GCP projects, `folders` to filter GCP folders, and `regions` to restrict scanning to specific GCP regions.
        - **Azure**: Use `subscriptions` to filter individual Azure subscriptions, `management_groups` to filter Azure management groups, and `regions` to restrict scanning to specific Azure regions.
        - **OCI**: Use `compartments` to filter OCI compartments and `regions` to restrict scanning to specific OCI regions.
        - **Alibaba Cloud**: Use `accounts` to filter individual Alibaba Cloud accounts and `regions` to restrict scanning to specific regions.

        Only one account-level bucket (`accounts`, `projects`, `subscriptions`, or `compartments`) and one organizational-level bucket (`organizational_units`, `management_groups`, or `folders`) may be enabled at a time.

        Set `onboard_only_mode` to `true` to onboard the instance without turning on environment scanning.
      required:
      - regions
      properties:
        accounts:
          "$ref": "#/components/schemas/InstanceAccountsConfig"
          description: Filters individual AWS accounts within the cloud instance scope. Use this to include or exclude specific account IDs from security scanning. Not applicable for Azure, GCP, OCI, Alibaba Cloud, or IBM Cloud.
        projects:
          "$ref": "#/components/schemas/InstanceAccountsConfig"
          description: Filters individual GCP projects within the cloud instance scope. Use this to include or exclude specific GCP project IDs from security scanning. Not applicable for AWS, Azure, OCI, Alibaba Cloud, or IBM Cloud.
        subscriptions:
          "$ref": "#/components/schemas/InstanceAccountsConfig"
          description: Filters individual Azure subscriptions within the cloud instance scope. Use this to include or exclude specific Azure subscription IDs from security scanning. Not applicable for AWS, GCP, OCI, Alibaba Cloud, or IBM Cloud.
        compartments:
          "$ref": "#/components/schemas/InstanceAccountsConfig"
          description: Filters OCI compartments within the cloud instance scope. Use this to include or exclude specific OCI compartment IDs from security scanning. Not applicable for AWS, GCP, Azure, Alibaba Cloud, or IBM Cloud.
        organizational_units:
          "$ref": "#/components/schemas/InstanceOUConfig"
          description: Filters AWS organizational units (OUs) within the cloud instance scope. Use this to include or exclude entire OUs — and all accounts within them — from security scanning. Only valid for AWS with `ORGANIZATION` scope. Only one of `organizational_units`, `management_groups`, or `folders` may be enabled at a time.
        management_groups:
          "$ref": "#/components/schemas/InstanceOUConfig"
          description: Filters Azure management groups within the cloud instance scope. Use this to include or exclude entire management groups — and all subscriptions within them — from security scanning. Only valid for Azure with `ORGANIZATION` scope. Only one of `organizational_units`, `management_groups`, or `folders` may be enabled at a time.
        folders:
          "$ref": "#/components/schemas/InstanceOUConfig"
          description: Filters GCP folders within the cloud instance scope. Use this to include or exclude entire GCP folders — and all projects within them — from security scanning. Only valid for GCP with `ORGANIZATION` scope. Only one of `organizational_units`, `management_groups`, or `folders` may be enabled at a time.
        regions:
          "$ref": "#/components/schemas/InstanceRegionsConfig"
          description: Restricts security scanning to specific geographic regions within the cloud provider. When `enabled` is `true`, Cortex scans only the regions listed (if `type` is `INCLUDE`) or scans all regions except those listed (if `type` is `EXCLUDE`). This field is required.
        onboard_only_mode:
          type: boolean
          default: false
          description: |-
            When `true`, onboards the cloud instance without turning on environment scanning. Cortex provisions the instance, but it doesn't discover the accounts in scope, and every security capability is disabled. Use this mode to stagger scanning: onboard the instance first, and start scanning later.

            To start scanning, call `POST /public_api/v1/cloud_onboarding/edit_instance` with `onboard_only_mode` set to `false`. Cortex then enables the instance accounts, runs account discovery with the account and organizational filters in the same request, and runs a permission check.

            - Omitting the field is the same as setting it to `false`. Because `edit_instance` requires `scope_modifications`, include `"onboard_only_mode": true` in every edit of an onboard-only instance that should stay in onboard-only mode.
            - After scanning starts, you can't set `onboard_only_mode` back to `true`. The request returns an error.
            - If onboard-only mode isn't enabled for your tenant, setting it to `true` returns a validation error.
    InstanceAccountsConfig:
      type: object
      properties:
        enabled:
          type: boolean
          description: Whether to enable (`true`) or disable (`false`)  this scope modification.
        type:
          type: string
          description: |-
            Define whether the account IDs/project IDs/subscription IDs specified should be included in the scope or excluded from the scope. Valid values include:

            - `INCLUDE`
            - `EXCLUDE`
          nullable: true
        account_ids:
          type: array
          description: The list of account IDs to include or exclude (for AWS).
          nullable: true
          items:
            type: string
            minLength: 1
        project_ids:
          type: array
          description: The list of account IDs to include or exclude (for GCP).
          nullable: true
          items:
            type: string
            minLength: 1
        subscription_ids:
          type: array
          description: The list of account IDs to include or exclude (for Azure).
          nullable: true
          items:
            type: string
            minLength: 1
        compartment_ids:
          type: array
          nullable: true
          description: The list of compartment IDs to include or exclude (for OCI).
          items:
            type: string
    InstanceOUConfig:
      type: object
      description: |-
        Configuration for filtering an organizational grouping within a cloud instance scope. Organizational groupings let you include or exclude entire subtrees of your cloud hierarchy — such as all accounts under an AWS organizational unit, all subscriptions under an Azure management group, or all projects under a GCP folder — rather than listing individual account IDs.

        Provide the IDs that match your cloud provider:
        - **AWS**: Use `organizational_unit_ids`
        - **Azure**: Use `management_group_ids`
        - **GCP**: Use `folder_ids`

        Only one ID list may be populated at a time. When `enabled` is `false`, no other fields should be set.
      properties:
        enabled:
          type: boolean
          description: Whether to activate this organizational-level scope filter. When `true`, Cortex applies the `type` and the corresponding ID list to determine which organizational groupings to include or exclude. When `false`, no organizational filtering is applied and no other fields in this object should be set.
        type:
          type: string
          enum:
          - INCLUDE
          - EXCLUDE
          nullable: true
          description: |-
            Determines how the provided ID list is applied to the scope. Required when `enabled` is `true`. Valid values include:

            - `INCLUDE`: Cortex scans only the organizational groupings listed in the ID list, and all accounts, subscriptions, or projects that belong to them.
            - `EXCLUDE`: Cortex scans all organizational groupings except those listed in the ID list.
        organizational_unit_ids:
          type: array
          nullable: true
          description: A list of AWS organizational unit (OU) IDs to include in or exclude from security scanning. Each OU ID must be a non-empty string in the format `ou-xxxx-xxxxxxxx`. All AWS accounts that are members of the specified OUs are affected. Use only when the cloud provider is `AWS`.
          items:
            type: string
            minLength: 1
        management_group_ids:
          type: array
          nullable: true
          description: A list of Azure management group IDs to include in or exclude from security scanning. Each management group ID must be a non-empty string. All Azure subscriptions that belong to the specified management groups are affected. Use only when the cloud provider is `AZURE`.
          items:
            type: string
            minLength: 1
        folder_ids:
          type: array
          nullable: true
          description: A list of GCP folder IDs to include in or exclude from security scanning. Each folder ID must be a non-empty string (numeric GCP folder ID). All GCP projects that reside under the specified folders are affected. Use only when the cloud provider is `GCP`.
          items:
            type: string
            minLength: 1
      required:
      - enabled
    InstanceRegionsConfig:
      type: object
      properties:
        enabled:
          type: boolean
          description: Flag to enable or disable region configuration
        type:
          type: string
          nullable: true
          description: Type of region configuration (e.g., INCLUDE, EXCLUDE)
        regions:
          type: array
          nullable: true
          description: List of regions to include or exclude
          items:
            type: string
            minLength: 1
    InstanceAdditionalCapabilities:
      type: object
      description: |-
        Define which security capabilities you want to benefit from. All fields default to `false` and are optional. This field is optional when `cloud_provider` is `ALIBABA_CLOUD` or `IBM_CLOUD`; for all other providers it is required. IBM Cloud doesn't support additional security capabilities, so all values must be `false` or omitted.

        **Azure least-privilege deployment:** For Azure `ORGANIZATION` and `ACCOUNT_GROUP` scopes, Cortex deploys the per-subscription Azure Policy (`deployIfNotExists`), its managed identity, and the per-subscription resource group that the policy creates only when at least one of `agentless_disk_scanning`, `data_security_posture_management`, `kubernetes_security`, or `asset_discovery_key_vault` is `true`. If you select none of these, the policy, its managed identity, and the resource group aren't deployed. They are never deployed for Microsoft Entra ID-only onboarding.

        **Note:** Adding a security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding).
      properties:
        xsiam_analytics:
          type: boolean
          description: Whether to enable XSIAM analytics to analyze your endpoint data to develop a baseline and raise Analytics and Analytics BIOC alerts when anomalies and malicious behaviors are detected.
        data_security_posture_management:
          type: boolean
          description: Whether to enable data security posture management, an agentless data security scanner that discovers, classifies, protects, and governs sensitive data.
          nullable: true
        registry_scanning:
          type: boolean
          description: Whether to enable registry scanning, a container registry scanner that scans registry images for vulnerabilities, malware, and secrets.
        registry_scanning_options:
          "$ref": "#/components/schemas/RegistryScanningOptions"
        serverless_scanning:
          type: boolean
          description: Whether to enable serverless scanning to detect and remediate vulnerabilities within serverless functions during the development lifecycle. Seamless integration into CI/CD pipelines enables automated security scans for a continuously secure pre-production environment.
        agentless_disk_scanning:
          type: boolean
          description: Whether to enable agentless disk scanning to remotely detect and remediate vulnerabilities during the development lifecycle.
        upload_files_to_wildfire:
          type: boolean
          description: Whether to enable uploading files extracted from registry images to WildFire for malware analysis. If WildFire identifies a file as malicious, the associated registry image is re-evaluated and a malware finding is created.
        kubernetes_security:
          type: boolean
          default: false
          description: Whether to enable Kubernetes security.
        asset_discovery_key_vault:
          type: boolean
          default: false
          description: Azure only. Secret Security Posture and Correlation in the Cortex UI. Whether to grant Cortex read access to Azure Key Vault keys, certificates, and key rotation policies for asset discovery. For Azure `ORGANIZATION` and `ACCOUNT_GROUP` scopes, enabling this capability also deploys the per-subscription Azure Policy, its managed identity, and the per-subscription resource group. Azure cloud instances onboarded before this field was introduced keep their Key Vault access and have this field set to `true`.
        automation:
          type: boolean
          default: false
          description: Whether to enable automation.
        automation_log_level:
          description: Automation log level
          enum:
          - 'OFF'
          - Debug
          - Verbose
          nullable: true
    RegistryScanningOptions:
      type: object
      properties:
        type:
          type: string
          description: Type of registry scanning.
        last_days:
          type: integer
          description: Number of days to scan back.
          nullable: true
    AccountDetails:
      type: object
      description: "`account_details` is required for onboarding Azure and is not used for onboarding AWS or GCP."
      properties:
        organization_id:
          type: string
          description: Azure tenant ID
          minLength: 1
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
