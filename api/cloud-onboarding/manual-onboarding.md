# Manual Onboarding
Applies to: XSIAM
Other versions: CLOUD `manual-onboarding~cloud.md`; XDR `manual-onboarding~xdr.md`
src: xsiam-api/cloud-onboarding/manual-onboarding

APIs for manual onboarding, where you create the CSP resources yourself, and for manually connecting a pending cloud instance after you deploy a Cortex-generated authentication template.

## Create a manually provisioned cloud integration instance

> Create a cloud integration instance from manually provisioned CSP resources (the \`MANUAL\` provisioning method). To connect a pending cloud instance after you deploy a Cortex-generated template, use \`POST /public\_api/v1/cloud\_onboarding/create\_custom\_connector\` instead. Use this endpoint after you have:\
> \
> 1\. Called \`POST /public\_api/v1/cloud\_onboarding/get\_manual\_connector\_identifiers\` to obtain the identifiers file.\
> 2\. Created all required CSP resources (IAM roles, service accounts, audit-log infrastructure) using the values in the \`identifiers\` section.\
> 3\. Populated the \`manual\_details\` section of the identifiers file with the values retrieved from your CSP environment.\
> \
> Provide the same \`cloud\_provider\`, \`scope\`, \`scan\_mode\`, and capability configuration used when generating the identifiers, together with the completed \`manual\_details\` object.\
> \
> \*\*CSP support:\*\* AWS, Azure, and GCP only.\
> \
> \*\*Scan modes:\*\* \`MANAGED\` (recommended) or \`OUTPOST\`. When \`scan\_mode\` is \`OUTPOST\`, \`outpost\_id\` is required — retrieve the outpost ID from \`POST /public\_api/v1/cloud\_onboarding/get\_outposts\`.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

Server: `https://api-yourfqdn`

Tag `Manual onboarding`

**POST** `/public_api/v1/cloud_onboarding/create_instance` (createInstance)
Request body (application/json, required):
- `CreateInstanceRequestData`
Responses:
- 200: Successful Response
  - `CreateInstanceResponse`
- 400: Bad Request
  - `BaseError`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `CreateInstanceRequestData` (object)
  - `request_data` (object): Request body for creating a manually provisioned cloud integration instance. Provide the same `cloud_provider`, `scope`, `scan_mode`, and capability configuration used when calling `get_manual_connector_identifiers`, together with the completed `manual_details` object returned from your CSP environment.
    - `additional_capabilities` (`InstanceAdditionalCapabilities`)
    - `cloud_provider` (string, required, enum: AWS, AZURE, GCP): The cloud service provider. Valid values include: - `AWS` - `AZURE` - `GCP`
    - `collection_configuration` (`InstanceCollectionConfiguration`)
    - `custom_resources_tags` (array of `CustomResourceTag`)
    - `instance_name` (string): Optional display name for the integration instance. If omitted, Cortex auto-generates a name using the convention `<CSP>-<accountID>` or `<CSP>-<organizationID>`. Instance names are not required to be unique, but using a unique name per instance is strongly recommended.
    - `manual_details` (object, required): The manually provisioned CSP resource details collected from your cloud environment. Fill in the `manual_details` section of the identifiers JSON file downloaded from the Cortex onboarding wizard (or returned by `get_manual_connector_identifiers`) with the values retrieved from your CSP — for example, Role ARN and External ID for AWS, or tenant ID and managed identity details for Azure — then pass the completed object here.
    - `outpost_id` (string, minLength 1): The ID of the outpost to use for scanning. Required when `scan_mode` is `OUTPOST`. Retrieve available outpost IDs from `POST /public_api/v1/cloud_onboarding/get_outposts`.
    - `scan_config` (): The scan configuration for the instance. Each module block you provide sets that module's configuration; an omitted module keeps its default. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). Setting `enabled` to `false` doesn't require the capability.
      - allOf:
        - `InstanceScanConfig`
      - (): The scan configuration for the instance. Each module block you provide sets that module's configuration; an omitted module keeps its default. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). Setting `enabled` to `false` doesn't require the capability.
    - `scan_mode` (string, required, enum: MANAGED, OUTPOST): Define the scan mode. Valid values include: - `MANAGED` (cloud scan): Security scanning is performed in the Cortex cloud environment. - `OUTPOST` (outpost scan): Security scanning is performed on infrastructure deployed to a cloud account owned by you. When set to `OUTPOST`, `outpost_id` is required.
    - `scope` (string, required, enum: ACCOUNT, ORGANIZATION, ACCOUNT_GROUP): Define the scope for this integration instance. Valid values include: - `ACCOUNT` - `ORGANIZATION` - `ACCOUNT_GROUP`
    - `scope_modifications` (`InstanceScopeModifications`)
- `CreateInstanceResponse` (object)
  - `reply` (object): The main payload of the response, containing instance information data. It includes a link to download the template file from your tenant. If you use automated upload (only for AWS), the link will take you directly to AWS CloudFormation to create the stack. Otherwise, download the template and upload it in your CSP and follow the instructions to manually upload the template: - [AWS](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/deploy-the-authentication-template-in-aws) - [GCP](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/deploy-the-terraform-authentication-template-in-gcp) - [Azure](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/finalize-microsoft-azure-onboarding-by-executing-the-authentication-template)
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
- `CustomResourceTag` (object)
  - `key` (string, minLength 1): The key of the custom resource tag.
  - `value` (string): The value of the custom resource tag.
- `InstanceAccountsConfig` (object)
  - `account_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for AWS).
  - `compartment_ids` (array of string): The list of compartment IDs to include or exclude (for OCI).
  - `enabled` (boolean): Whether to enable (`true`) or disable (`false`) this scope modification.
  - `project_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for GCP).
  - `subscription_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for Azure).
  - `type` (string): Define whether the account IDs/project IDs/subscription IDs specified should be included in the scope or excluded from the scope. Valid values include: - `INCLUDE` - `EXCLUDE`
- `InstanceAdditionalCapabilities` (object): Define which security capabilities you want to benefit from. All fields default to `false` and are optional. This field is optional when `cloud_provider` is `ALIBABA_CLOUD` or `IBM_CLOUD`; for all other providers it is required. IBM Cloud doesn't support additional security capabilities, so all values must be `false` or omitted. **Azure least-privilege deployment:** For Azure `ORGANIZATION` and `ACCOUNT_GROUP` scopes, Cortex deploys the per-subscription Azure Policy (`deployIfNotExists`), its managed identity, and the per-subscription resource group that the policy creates only when at least one of `agentless_disk_scanning`, `data_security_posture_management`, `kubernetes_security`, or `asset_discovery_key_vault` is `true`. If you select none of these, the policy, its managed identity, and the resource group aren't deployed. They are never deployed for Microsoft Entra ID-only onboarding. **Note:** Adding a security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding).
  - Define which security capabilities you want to benefit from. All fields default to `false` and are optional. This field is optional when `cloud_provider` is `ALIBABA_CLOUD` or `IBM_CLOUD`; for all other providers it is required. IBM Cloud doesn't support additional security capabilities, so all values must be `false` or omitted. **Azure least-privilege deployment:** For Azure `ORGANIZATION` and `ACCOUNT_GROUP` scopes, Cortex deploys the per-subscription Azure Policy (`deployIfNotExists`), its managed identity, and the per-subscription resource group that the policy creates only when at least one of `agentless_disk_scanning`, `data_security_posture_management`, `kubernetes_security`, or `asset_discovery_key_vault` is `true`. If you select none of these, the policy, its managed identity, and the resource group aren't deployed. They are never deployed for Microsoft Entra ID-only onboarding. **Note:** Adding a security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding).
  - `agentless_disk_scanning` (boolean): Whether to enable agentless disk scanning to remotely detect and remediate vulnerabilities during the development lifecycle.
  - `asset_discovery_key_vault` (boolean, default `false`): Azure only. Secret Security Posture and Correlation in the Cortex UI. Whether to grant Cortex read access to Azure Key Vault keys, certificates, and key rotation policies for asset discovery. For Azure `ORGANIZATION` and `ACCOUNT_GROUP` scopes, enabling this capability also deploys the per-subscription Azure Policy, its managed identity, and the per-subscription resource group. Azure cloud instances onboarded before this field was introduced keep their Key Vault access and have this field set to `true`.
  - `automation` (boolean, default `false`): Whether to enable automation.
  - `automation_log_level` (enum: OFF, Debug, Verbose): Automation log level
  - `data_security_posture_management` (boolean): Whether to enable data security posture management, an agentless data security scanner that discovers, classifies, protects, and governs sensitive data.
  - `kubernetes_security` (boolean, default `false`): Whether to enable Kubernetes security.
  - `registry_scanning` (boolean): Whether to enable registry scanning, a container registry scanner that scans registry images for vulnerabilities, malware, and secrets.
  - `registry_scanning_options` (`RegistryScanningOptions`)
  - `serverless_scanning` (boolean): Whether to enable serverless scanning to detect and remediate vulnerabilities within serverless functions during the development lifecycle. Seamless integration into CI/CD pipelines enables automated security scans for a continuously secure pre-production environment.
  - `upload_files_to_wildfire` (boolean): Whether to enable uploading files extracted from registry images to WildFire for malware analysis. If WildFire identifies a file as malicious, the associated registry image is re-evaluated and a malware finding is created.
  - `xsiam_analytics` (boolean): Whether to enable XSIAM analytics to analyze your endpoint data to develop a baseline and raise Analytics and Analytics BIOC alerts when anomalies and malicious behaviors are detected.
- `InstanceAuditLogsConfig` (object): To maximize security coverage, include collection of logs. This may require additional cloud service provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding).
  - To maximize security coverage, include collection of logs. This may require additional cloud service provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding).
  - `collection_method` (enum: CUSTOM, AUTOMATED): Indicates whether to use automated or custom log collection. **Note:** `collection_method` is only relevant for AWS or OCI. For OCI, the value of `collection_method` must be `CUSTOM` and you must include `custom_collectors` with the details of the existing buckets. In AWS, if `collection_method` is `CUSTOM`, you need to update the bucket information when you manually upload the template to AWS CloudFormation.
  - `custom_collectors` (array of object): A list of OCI bucket configurations for collecting logs. **Note:** This is only relevant for OCI when `collection_method` is `CUSTOM`.
    - `bucket_name` (string): The name of the storage bucket where the log collection data will be collected and stored.
    - `compartment_ocid` (string): The unique OCID (Oracle Cloud Identifier) of the compartment that owns the specified bucket.
    - `region` (string): The geographic region where the collection bucket is located.
  - `data_events` (boolean): The `data_events` field is only relevant when `cloud_provider` is `AWS` and `collection_method` is `AUTOMATED`. Currently supports AWS Lambda and Amazon S3.
  - `enabled` (boolean, required): Whether to enable audit log collection. If this is `false`, then the other fields in this object should not be used.
  - `is_control_tower_byob` (boolean, default `false`): When `true`, configures the cloud instance to use AWS Control Tower Bring Your Own Bucket (BYOB) for audit log collection. This allows Cortex to collect audit logs from an existing S3 bucket managed by AWS Control Tower, rather than creating a new one. **Requirements:** - Only applicable when `cloud_provider` is `AWS`. - Requires `collection_method` to be set to `CUSTOM`. - Requires the cloud instance scope to be `ORGANIZATION`. - The Control Tower BYOB feature must be enabled for your tenant.
- `InstanceCollectionConfiguration` (object): This field is optional when onboarding or editing Alibaba Cloud.
  - This field is optional when onboarding or editing Alibaba Cloud.
  - `audit_logs` (`InstanceAuditLogsConfig`)
- `InstanceOUConfig` (object): Configuration for filtering an organizational grouping within a cloud instance scope. Organizational groupings let you include or exclude entire subtrees of your cloud hierarchy — such as all accounts under an AWS organizational unit, all subscriptions under an Azure management group, or all projects under a GCP folder — rather than listing individual account IDs. Provide the IDs that match your cloud provider: - **AWS**: Use `organizational_unit_ids` - **Azure**: Use `management_group_ids` - **GCP**: Use `folder_ids` Only one ID list may be populated at a time. When `enabled` is `false`, no other fields should be set.
  - Configuration for filtering an organizational grouping within a cloud instance scope. Organizational groupings let you include or exclude entire subtrees of your cloud hierarchy — such as all accounts under an AWS organizational unit, all subscriptions under an Azure management group, or all projects under a GCP folder — rather than listing individual account IDs. Provide the IDs that match your cloud provider: - **AWS**: Use `organizational_unit_ids` - **Azure**: Use `management_group_ids` - **GCP**: Use `folder_ids` Only one ID list may be populated at a time. When `enabled` is `false`, no other fields should be set.
  - `enabled` (boolean, required): Whether to activate this organizational-level scope filter. When `true`, Cortex applies the `type` and the corresponding ID list to determine which organizational groupings to include or exclude. When `false`, no organizational filtering is applied and no other fields in this object should be set.
  - `folder_ids` (array of string, items minLength 1): A list of GCP folder IDs to include in or exclude from security scanning. Each folder ID must be a non-empty string (numeric GCP folder ID). All GCP projects that reside under the specified folders are affected. Use only when the cloud provider is `GCP`.
  - `management_group_ids` (array of string, items minLength 1): A list of Azure management group IDs to include in or exclude from security scanning. Each management group ID must be a non-empty string. All Azure subscriptions that belong to the specified management groups are affected. Use only when the cloud provider is `AZURE`.
  - `organizational_unit_ids` (array of string, items minLength 1): A list of AWS organizational unit (OU) IDs to include in or exclude from security scanning. Each OU ID must be a non-empty string in the format `ou-xxxx-xxxxxxxx`. All AWS accounts that are members of the specified OUs are affected. Use only when the cloud provider is `AWS`.
  - `type` (string, enum: INCLUDE, EXCLUDE): Determines how the provided ID list is applied to the scope. Required when `enabled` is `true`. Valid values include: - `INCLUDE`: Cortex scans only the organizational groupings listed in the ID list, and all accounts, subscriptions, or projects that belong to them. - `EXCLUDE`: Cortex scans all organizational groupings except those listed in the ID list.
- `InstanceRegionsConfig` (object)
  - `enabled` (boolean): Flag to enable or disable region configuration
  - `regions` (array of string, items minLength 1): List of regions to include or exclude
  - `type` (string): Type of region configuration (e.g., INCLUDE, EXCLUDE)
- `InstanceScanConfig` (object): Instance-level scan configuration, used in request bodies. Each module block you provide replaces that module's configuration. An omitted module is left untouched. Only `ads` and `dspm` can be sent. Sending `kspm` or `registry` returns a validation error. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). The capability stored on the instance isn't checked, so if you omit `additional_capabilities`, a request that sets `enabled` to `true` is rejected even when the capability is already active on the instance. Setting `enabled` to `false` doesn't require the capability. For the shape returned by `POST /public_api/v1/cloud_onboarding/get_edit_instance_details`, see `InstanceScanConfigResponse`.
  - Instance-level scan configuration, used in request bodies. Each module block you provide replaces that module's configuration. An omitted module is left untouched. Only `ads` and `dspm` can be sent. Sending `kspm` or `registry` returns a validation error. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). The capability stored on the instance isn't checked, so if you omit `additional_capabilities`, a request that sets `enabled` to `true` is rejected even when the capability is already active on the instance. Setting `enabled` to `false` doesn't require the capability. For the shape returned by `POST /public_api/v1/cloud_onboarding/get_edit_instance_details`, see `InstanceScanConfigResponse`.
  - `ads` (object): Agentless Disk Scanning configuration for the instance.
    - `enabled` (boolean, required): Whether Agentless Disk Scanning is active.
    - `entities_scope` (): Narrows Agentless Disk Scanning to a subset of cloud entities.
      - allOf:
        - `ScanConfigEntitiesScope`
      - (): Narrows Agentless Disk Scanning to a subset of cloud entities.
    - `tags` (): Narrows which hosts Agentless Disk Scanning scans, using tag rules.
      - allOf:
        - `ScanConfigTags`
      - (): Narrows which hosts Agentless Disk Scanning scans, using tag rules.
  - `dspm` (object): Data Security Posture Management configuration for the instance.
    - `enabled` (boolean, required): Whether Data Security Posture Management scanning is active.
    - `entities_scope` (): Narrows Data Security Posture Management scanning to a subset of cloud entities.
      - allOf:
        - `ScanConfigEntitiesScope`
      - (): Narrows Data Security Posture Management scanning to a subset of cloud entities.
    - `regions` (): Narrows Data Security Posture Management scanning to a subset of regions.
      - allOf:
        - `ScanConfigRegions`
      - (): Narrows Data Security Posture Management scanning to a subset of regions.
- `InstanceScopeModifications` (object): Defines which accounts, regions, and organizational groupings Cortex should include in or exclude from security scanning for this cloud instance. The fields you use depend on the cloud provider: - **AWS**: Use `accounts` to filter individual AWS accounts, `organizational_units` to filter AWS organizational units, and `regions` to restrict scanning to specific AWS regions. - **GCP**: Use `projects` to filter individual GCP projects, `folders` to filter GCP folders, and `regions` to restrict scanning to specific GCP regions. - **Azure**: Use `subscriptions` to filter individual Azure subscriptions, `management_groups` to filter Azure management groups, and `regions` to restrict scanning to specific Azure regions. - **OCI**: Use `compartments` to filter OCI compartments and `regions` to restrict scanning to specific OCI regions. - **Alibaba Cloud**: Use `accounts` to filter individual Alibaba Cloud accounts and `regions` to restrict scanning to specific regions. Only one account-level bucket (`accounts`, `projects`, `subscriptions`, or `compartments`) and one organizational-level bucket (`organizational_units`, `management_groups`, or `folders`) may be enabled at a time. Set `onboard_only_mode` to `true` to onboard the instance without turning on environment scanning.
  - Defines which accounts, regions, and organizational groupings Cortex should include in or exclude from security scanning for this cloud instance. The fields you use depend on the cloud provider: - **AWS**: Use `accounts` to filter individual AWS accounts, `organizational_units` to filter AWS organizational units, and `regions` to restrict scanning to specific AWS regions. - **GCP**: Use `projects` to filter individual GCP projects, `folders` to filter GCP folders, and `regions` to restrict scanning to specific GCP regions. - **Azure**: Use `subscriptions` to filter individual Azure subscriptions, `management_groups` to filter Azure management groups, and `regions` to restrict scanning to specific Azure regions. - **OCI**: Use `compartments` to filter OCI compartments and `regions` to restrict scanning to specific OCI regions. - **Alibaba Cloud**: Use `accounts` to filter individual Alibaba Cloud accounts and `regions` to restrict scanning to specific regions. Only one account-level bucket (`accounts`, `projects`, `subscriptions`, or `compartments`) and one organizational-level bucket (`organizational_units`, `management_groups`, or `folders`) may be enabled at a time. Set `onboard_only_mode` to `true` to onboard the instance without turning on environment scanning.
  - `accounts` (`InstanceAccountsConfig`): Filters individual AWS accounts within the cloud instance scope. Use this to include or exclude specific account IDs from security scanning. Not applicable for Azure, GCP, OCI, Alibaba Cloud, or IBM Cloud.
  - `compartments` (`InstanceAccountsConfig`): Filters OCI compartments within the cloud instance scope. Use this to include or exclude specific OCI compartment IDs from security scanning. Not applicable for AWS, GCP, Azure, Alibaba Cloud, or IBM Cloud.
  - `folders` (`InstanceOUConfig`): Filters GCP folders within the cloud instance scope. Use this to include or exclude entire GCP folders — and all projects within them — from security scanning. Only valid for GCP with `ORGANIZATION` scope. Only one of `organizational_units`, `management_groups`, or `folders` may be enabled at a time.
  - `management_groups` (`InstanceOUConfig`): Filters Azure management groups within the cloud instance scope. Use this to include or exclude entire management groups — and all subscriptions within them — from security scanning. Only valid for Azure with `ORGANIZATION` scope. Only one of `organizational_units`, `management_groups`, or `folders` may be enabled at a time.
  - `onboard_only_mode` (boolean, default `false`): When `true`, onboards the cloud instance without turning on environment scanning. Cortex provisions the instance, but it doesn't discover the accounts in scope, and every security capability is disabled. Use this mode to stagger scanning: onboard the instance first, and start scanning later. To start scanning, call `POST /public_api/v1/cloud_onboarding/edit_instance` with `onboard_only_mode` set to `false`. Cortex then enables the instance accounts, runs account discovery with the account and organizational filters in the same request, and runs a permission check. - Omitting the field is the same as setting it to `false`. Because `edit_instance` requires `scope_modifications`, include `"onboard_only_mode": true` in every edit of an onboard-only instance that should stay in onboard-only mode. - After scanning starts, you can't set `onboard_only_mode` back to `true`. The request returns an error. - If onboard-only mode isn't enabled for your tenant, setting it to `true` returns a validation error.
  - `organizational_units` (`InstanceOUConfig`): Filters AWS organizational units (OUs) within the cloud instance scope. Use this to include or exclude entire OUs — and all accounts within them — from security scanning. Only valid for AWS with `ORGANIZATION` scope. Only one of `organizational_units`, `management_groups`, or `folders` may be enabled at a time.
  - `projects` (`InstanceAccountsConfig`): Filters individual GCP projects within the cloud instance scope. Use this to include or exclude specific GCP project IDs from security scanning. Not applicable for AWS, Azure, OCI, Alibaba Cloud, or IBM Cloud.
  - `regions` (`InstanceRegionsConfig`, required): Restricts security scanning to specific geographic regions within the cloud provider. When `enabled` is `true`, Cortex scans only the regions listed (if `type` is `INCLUDE`) or scans all regions except those listed (if `type` is `EXCLUDE`). This field is required.
  - `subscriptions` (`InstanceAccountsConfig`): Filters individual Azure subscriptions within the cloud instance scope. Use this to include or exclude specific Azure subscription IDs from security scanning. Not applicable for AWS, GCP, OCI, Alibaba Cloud, or IBM Cloud.
- `RegistryScanningOptions` (object)
  - `last_days` (integer): Number of days to scan back.
  - `type` (string): Type of registry scanning.
- `ScanConfigEntitiesScope` (object): Narrows a module to a subset of cloud entities. When `enabled` is `true`, `type` is required. Only the identifier lists valid for the instance's cloud service provider may be sent: - `AWS` — `account_ids`, `organizational_unit_ids` - `AZURE` — `subscription_ids`, `management_group_ids` - `GCP` — `project_ids`, `folder_ids` - `OCI` — `compartment_ids` - `ALIBABA_CLOUD`, `IBM_CLOUD` — None. Alibaba Cloud and IBM Cloud don't support identifier lists in `entities_scope`, and any identifier list returns a validation error.
  - Narrows a module to a subset of cloud entities. When `enabled` is `true`, `type` is required. Only the identifier lists valid for the instance's cloud service provider may be sent: - `AWS` — `account_ids`, `organizational_unit_ids` - `AZURE` — `subscription_ids`, `management_group_ids` - `GCP` — `project_ids`, `folder_ids` - `OCI` — `compartment_ids` - `ALIBABA_CLOUD`, `IBM_CLOUD` — None. Alibaba Cloud and IBM Cloud don't support identifier lists in `entities_scope`, and any identifier list returns a validation error.
  - `account_ids` (array of string, items minLength 1): Cloud account IDs. Valid for AWS only.
  - `compartment_ids` (array of string, items minLength 1): Compartment IDs. Valid for OCI.
  - `enabled` (boolean, required): Whether the entity scope is active.
  - `folder_ids` (array of string, items minLength 1): Folder IDs. Valid for GCP.
  - `management_group_ids` (array of string, items minLength 1): Management group IDs. Valid for Azure.
  - `organizational_unit_ids` (array of string, items minLength 1): Organizational unit IDs. Valid for AWS.
  - `project_ids` (array of string, items minLength 1): Project IDs. Valid for GCP.
  - `subscription_ids` (array of string, items minLength 1): Subscription IDs. Valid for Azure.
  - `type` (string, enum: INCLUDE, EXCLUDE): Whether the listed entities are included in or excluded from scanning. Required when `enabled` is `true`.
- `ScanConfigRegions` (object): A region-based scan filter. When `enabled` is `true`, `type` is required and each value must be a valid region for the cloud service provider.
  - A region-based scan filter. When `enabled` is `true`, `type` is required and each value must be a valid region for the cloud service provider.
  - `enabled` (boolean, required): Whether the region filter is active.
  - `type` (string, enum: INCLUDE, EXCLUDE): Whether the listed regions are included in or excluded from scanning. Required when `enabled` is `true`.
  - `values` (array of string, items minLength 1): The region identifiers to match. Each value is validated against the region list of the cloud service provider and partition.
- `ScanConfigTagEntry` (object): A single key/value tag used by a tag-based scan filter.
  - A single key/value tag used by a tag-based scan filter.
  - `deletable` (boolean): Whether this tag entry can be removed.
  - `key` (string, required, minLength 1): The tag key.
  - `value` (string, required): The tag value.
- `ScanConfigTags` (object): A tag-based scan filter. When `enabled` is `true`, `type` is required.
  - A tag-based scan filter. When `enabled` is `true`, `type` is required.
  - `enabled` (boolean, required): Whether the tag filter is active.
  - `type` (string, enum: INCLUDE, EXCLUDE): Whether the listed tags are included in or excluded from scanning. Required when `enabled` is `true`.
  - `values` (array of `ScanConfigTagEntry`): The tags to match.

## Delete the specified integration instance template

> Delete the specified integration instance template by its template ID. Templates are generated when you call the onboarding or edit endpoints and are used to deploy CSP resources. A single pending instance can produce multiple templates.\
> \
> Deleting a template does not delete the cloud instance itself, nor does it remove any resources already deployed in your CSP. To remove the cloud instance, use \`POST /public\_api/v1/cloud\_onboarding/delete\_instance\`.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

Server: `https://api-yourfqdn`

Tag `Manual onboarding`

**POST** `/public_api/v1/cloud_onboarding/delete_instance_template` (deleteInstanceTemplate)
Request body (application/json, required):
- `DeleteInstanceTemplateRequestData`
Responses:
- 200: Successful Response
  - `BaseResponse`
- 400: Bad Request
  - `BaseError`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `DeleteInstanceTemplateRequestData` (object)
  - `request_data` (object): Request body for deleting an integration instance template. Templates are generated when you call the onboarding or edit endpoints. Deleting a template does not delete the cloud instance or any deployed CSP resources.
    - `template_id` (string, required, minLength 1): The ID of the integration instance template to delete.
- `BaseResponse` (object)
  - `reply` (object): The main payload of the response, containing operation-specific data.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message

## Edit a manually provisioned cloud integration instance

> Edit an existing manually-onboarded cloud integration instance. Provide the connector ID together with the updated configuration and the refreshed \`manual\_details\`.\
> \
> \*\*Immutable fields:\*\* \`scope\`, \`scan\_mode\`, and \`manual\_details.account\_id\` (or equivalent root account identifier) cannot be changed after onboarding. To change these, delete the instance and create a new one.\
> \
> \*\*Mutable fields:\*\* security capabilities (\`additional\_capabilities\`), scope filters (\`scope\_modifications\`), audit log configuration (\`collection\_configuration\`), instance name, and custom resource tags.\
> \
> After editing, Cortex regenerates the authentication template. Re-deploy the updated template in your CSP to apply the changes. Until the template is re-deployed, the instance remains in a pending-update state.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

Server: `https://api-yourfqdn`

Tag `Manual onboarding`

**POST** `/public_api/v1/cloud_onboarding/edit_manual_instance` (editManualInstance)
Request body (application/json, required):
- `EditManualConnectorInstanceRequestData`
Responses:
- 200: Successful Response
  - `BaseResponse`
- 400: Bad Request
  - `BaseError`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `EditManualConnectorInstanceRequestData` (object): Request body for editing a manually-onboarded cloud integration instance. Immutable fields (`scope`, `scan_mode`, root account identifier) cannot be changed — delete and re-create the instance to change these. After editing, re-deploy the updated authentication template in your CSP to apply the changes.
  - Request body for editing a manually-onboarded cloud integration instance. Immutable fields (`scope`, `scan_mode`, root account identifier) cannot be changed — delete and re-create the instance to change these. After editing, re-deploy the updated authentication template in your CSP to apply the changes.
  - `request_data` (object)
    - `additional_capabilities` (`InstanceAdditionalCapabilities`, required)
    - `cloud_partition` (string, default `COMMERCIAL`, enum: COMMERCIAL, GOV): The cloud partition. Defaults to COMMERCIAL. `GOV` is supported for AWS, Azure, and GCP (Assured Workloads) on FedRAMP-certified tenants only.
    - `cloud_provider` (string, required, enum: AWS, AZURE, GCP): The cloud service provider. Only AWS, AZURE, and GCP are supported.
    - `collection_configuration` (`InstanceCollectionConfiguration`)
    - `custom_resources_tags` (array of `CustomResourceTag`)
    - `id` (string, required, minLength 1): The ID of the connector instance to edit.
    - `instance_name` (string): Optional display name for the integration instance.
    - `manual_details` (object, required): Updated provider-specific manual details. account_id cannot be changed and must be provided exactly as it was at creation.
    - `outpost_id` (string, minLength 1): The ID of the outpost. Required when scan_mode is OUTPOST.
    - `scan_config` (): The scan configuration for the instance. Each module block you provide replaces that module's configuration; an omitted module is left untouched. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). The capability stored on the instance isn't checked, so if you omit `additional_capabilities`, a request that sets `enabled` to `true` is rejected even when the capability is already active on the instance. Setting `enabled` to `false` doesn't require the capability.
      - allOf:
        - `InstanceScanConfig`
      - (): The scan configuration for the instance. Each module block you provide replaces that module's configuration; an omitted module is left untouched. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). The capability stored on the instance isn't checked, so if you omit `additional_capabilities`, a request that sets `enabled` to `true` is rejected even when the capability is already active on the instance. Setting `enabled` to `false` doesn't require the capability.
    - `scan_mode` (string, required, enum: MANAGED, OUTPOST): The scan mode. Cannot be changed; must match the value used at creation. When OUTPOST, outpost_id is required.
    - `scope` (string, required, enum: ACCOUNT, ORGANIZATION, ACCOUNT_GROUP): The connector scope. Cannot be changed; must match the value used at creation.
    - `scope_modifications` (`InstanceScopeModifications`)
- `BaseResponse` (object)
  - `reply` (object): The main payload of the response, containing operation-specific data.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
- `CustomResourceTag` (object)
  - `key` (string, minLength 1): The key of the custom resource tag.
  - `value` (string): The value of the custom resource tag.
- `InstanceAccountsConfig` (object)
  - `account_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for AWS).
  - `compartment_ids` (array of string): The list of compartment IDs to include or exclude (for OCI).
  - `enabled` (boolean): Whether to enable (`true`) or disable (`false`) this scope modification.
  - `project_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for GCP).
  - `subscription_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for Azure).
  - `type` (string): Define whether the account IDs/project IDs/subscription IDs specified should be included in the scope or excluded from the scope. Valid values include: - `INCLUDE` - `EXCLUDE`
- `InstanceAdditionalCapabilities` (object): Define which security capabilities you want to benefit from. All fields default to `false` and are optional. This field is optional when `cloud_provider` is `ALIBABA_CLOUD` or `IBM_CLOUD`; for all other providers it is required. IBM Cloud doesn't support additional security capabilities, so all values must be `false` or omitted. **Azure least-privilege deployment:** For Azure `ORGANIZATION` and `ACCOUNT_GROUP` scopes, Cortex deploys the per-subscription Azure Policy (`deployIfNotExists`), its managed identity, and the per-subscription resource group that the policy creates only when at least one of `agentless_disk_scanning`, `data_security_posture_management`, `kubernetes_security`, or `asset_discovery_key_vault` is `true`. If you select none of these, the policy, its managed identity, and the resource group aren't deployed. They are never deployed for Microsoft Entra ID-only onboarding. **Note:** Adding a security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding).
  - Define which security capabilities you want to benefit from. All fields default to `false` and are optional. This field is optional when `cloud_provider` is `ALIBABA_CLOUD` or `IBM_CLOUD`; for all other providers it is required. IBM Cloud doesn't support additional security capabilities, so all values must be `false` or omitted. **Azure least-privilege deployment:** For Azure `ORGANIZATION` and `ACCOUNT_GROUP` scopes, Cortex deploys the per-subscription Azure Policy (`deployIfNotExists`), its managed identity, and the per-subscription resource group that the policy creates only when at least one of `agentless_disk_scanning`, `data_security_posture_management`, `kubernetes_security`, or `asset_discovery_key_vault` is `true`. If you select none of these, the policy, its managed identity, and the resource group aren't deployed. They are never deployed for Microsoft Entra ID-only onboarding. **Note:** Adding a security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding).
  - `agentless_disk_scanning` (boolean): Whether to enable agentless disk scanning to remotely detect and remediate vulnerabilities during the development lifecycle.
  - `asset_discovery_key_vault` (boolean, default `false`): Azure only. Secret Security Posture and Correlation in the Cortex UI. Whether to grant Cortex read access to Azure Key Vault keys, certificates, and key rotation policies for asset discovery. For Azure `ORGANIZATION` and `ACCOUNT_GROUP` scopes, enabling this capability also deploys the per-subscription Azure Policy, its managed identity, and the per-subscription resource group. Azure cloud instances onboarded before this field was introduced keep their Key Vault access and have this field set to `true`.
  - `automation` (boolean, default `false`): Whether to enable automation.
  - `automation_log_level` (enum: OFF, Debug, Verbose): Automation log level
  - `data_security_posture_management` (boolean): Whether to enable data security posture management, an agentless data security scanner that discovers, classifies, protects, and governs sensitive data.
  - `kubernetes_security` (boolean, default `false`): Whether to enable Kubernetes security.
  - `registry_scanning` (boolean): Whether to enable registry scanning, a container registry scanner that scans registry images for vulnerabilities, malware, and secrets.
  - `registry_scanning_options` (`RegistryScanningOptions`)
  - `serverless_scanning` (boolean): Whether to enable serverless scanning to detect and remediate vulnerabilities within serverless functions during the development lifecycle. Seamless integration into CI/CD pipelines enables automated security scans for a continuously secure pre-production environment.
  - `upload_files_to_wildfire` (boolean): Whether to enable uploading files extracted from registry images to WildFire for malware analysis. If WildFire identifies a file as malicious, the associated registry image is re-evaluated and a malware finding is created.
  - `xsiam_analytics` (boolean): Whether to enable XSIAM analytics to analyze your endpoint data to develop a baseline and raise Analytics and Analytics BIOC alerts when anomalies and malicious behaviors are detected.
- `InstanceAuditLogsConfig` (object): To maximize security coverage, include collection of logs. This may require additional cloud service provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding).
  - To maximize security coverage, include collection of logs. This may require additional cloud service provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding).
  - `collection_method` (enum: CUSTOM, AUTOMATED): Indicates whether to use automated or custom log collection. **Note:** `collection_method` is only relevant for AWS or OCI. For OCI, the value of `collection_method` must be `CUSTOM` and you must include `custom_collectors` with the details of the existing buckets. In AWS, if `collection_method` is `CUSTOM`, you need to update the bucket information when you manually upload the template to AWS CloudFormation.
  - `custom_collectors` (array of object): A list of OCI bucket configurations for collecting logs. **Note:** This is only relevant for OCI when `collection_method` is `CUSTOM`.
    - `bucket_name` (string): The name of the storage bucket where the log collection data will be collected and stored.
    - `compartment_ocid` (string): The unique OCID (Oracle Cloud Identifier) of the compartment that owns the specified bucket.
    - `region` (string): The geographic region where the collection bucket is located.
  - `data_events` (boolean): The `data_events` field is only relevant when `cloud_provider` is `AWS` and `collection_method` is `AUTOMATED`. Currently supports AWS Lambda and Amazon S3.
  - `enabled` (boolean, required): Whether to enable audit log collection. If this is `false`, then the other fields in this object should not be used.
  - `is_control_tower_byob` (boolean, default `false`): When `true`, configures the cloud instance to use AWS Control Tower Bring Your Own Bucket (BYOB) for audit log collection. This allows Cortex to collect audit logs from an existing S3 bucket managed by AWS Control Tower, rather than creating a new one. **Requirements:** - Only applicable when `cloud_provider` is `AWS`. - Requires `collection_method` to be set to `CUSTOM`. - Requires the cloud instance scope to be `ORGANIZATION`. - The Control Tower BYOB feature must be enabled for your tenant.
- `InstanceCollectionConfiguration` (object): This field is optional when onboarding or editing Alibaba Cloud.
  - This field is optional when onboarding or editing Alibaba Cloud.
  - `audit_logs` (`InstanceAuditLogsConfig`)
- `InstanceOUConfig` (object): Configuration for filtering an organizational grouping within a cloud instance scope. Organizational groupings let you include or exclude entire subtrees of your cloud hierarchy — such as all accounts under an AWS organizational unit, all subscriptions under an Azure management group, or all projects under a GCP folder — rather than listing individual account IDs. Provide the IDs that match your cloud provider: - **AWS**: Use `organizational_unit_ids` - **Azure**: Use `management_group_ids` - **GCP**: Use `folder_ids` Only one ID list may be populated at a time. When `enabled` is `false`, no other fields should be set.
  - Configuration for filtering an organizational grouping within a cloud instance scope. Organizational groupings let you include or exclude entire subtrees of your cloud hierarchy — such as all accounts under an AWS organizational unit, all subscriptions under an Azure management group, or all projects under a GCP folder — rather than listing individual account IDs. Provide the IDs that match your cloud provider: - **AWS**: Use `organizational_unit_ids` - **Azure**: Use `management_group_ids` - **GCP**: Use `folder_ids` Only one ID list may be populated at a time. When `enabled` is `false`, no other fields should be set.
  - `enabled` (boolean, required): Whether to activate this organizational-level scope filter. When `true`, Cortex applies the `type` and the corresponding ID list to determine which organizational groupings to include or exclude. When `false`, no organizational filtering is applied and no other fields in this object should be set.
  - `folder_ids` (array of string, items minLength 1): A list of GCP folder IDs to include in or exclude from security scanning. Each folder ID must be a non-empty string (numeric GCP folder ID). All GCP projects that reside under the specified folders are affected. Use only when the cloud provider is `GCP`.
  - `management_group_ids` (array of string, items minLength 1): A list of Azure management group IDs to include in or exclude from security scanning. Each management group ID must be a non-empty string. All Azure subscriptions that belong to the specified management groups are affected. Use only when the cloud provider is `AZURE`.
  - `organizational_unit_ids` (array of string, items minLength 1): A list of AWS organizational unit (OU) IDs to include in or exclude from security scanning. Each OU ID must be a non-empty string in the format `ou-xxxx-xxxxxxxx`. All AWS accounts that are members of the specified OUs are affected. Use only when the cloud provider is `AWS`.
  - `type` (string, enum: INCLUDE, EXCLUDE): Determines how the provided ID list is applied to the scope. Required when `enabled` is `true`. Valid values include: - `INCLUDE`: Cortex scans only the organizational groupings listed in the ID list, and all accounts, subscriptions, or projects that belong to them. - `EXCLUDE`: Cortex scans all organizational groupings except those listed in the ID list.
- `InstanceRegionsConfig` (object)
  - `enabled` (boolean): Flag to enable or disable region configuration
  - `regions` (array of string, items minLength 1): List of regions to include or exclude
  - `type` (string): Type of region configuration (e.g., INCLUDE, EXCLUDE)
- `InstanceScanConfig` (object): Instance-level scan configuration, used in request bodies. Each module block you provide replaces that module's configuration. An omitted module is left untouched. Only `ads` and `dspm` can be sent. Sending `kspm` or `registry` returns a validation error. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). The capability stored on the instance isn't checked, so if you omit `additional_capabilities`, a request that sets `enabled` to `true` is rejected even when the capability is already active on the instance. Setting `enabled` to `false` doesn't require the capability. For the shape returned by `POST /public_api/v1/cloud_onboarding/get_edit_instance_details`, see `InstanceScanConfigResponse`.
  - Instance-level scan configuration, used in request bodies. Each module block you provide replaces that module's configuration. An omitted module is left untouched. Only `ads` and `dspm` can be sent. Sending `kspm` or `registry` returns a validation error. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). The capability stored on the instance isn't checked, so if you omit `additional_capabilities`, a request that sets `enabled` to `true` is rejected even when the capability is already active on the instance. Setting `enabled` to `false` doesn't require the capability. For the shape returned by `POST /public_api/v1/cloud_onboarding/get_edit_instance_details`, see `InstanceScanConfigResponse`.
  - `ads` (object): Agentless Disk Scanning configuration for the instance.
    - `enabled` (boolean, required): Whether Agentless Disk Scanning is active.
    - `entities_scope` (): Narrows Agentless Disk Scanning to a subset of cloud entities.
      - allOf:
        - `ScanConfigEntitiesScope`
      - (): Narrows Agentless Disk Scanning to a subset of cloud entities.
    - `tags` (): Narrows which hosts Agentless Disk Scanning scans, using tag rules.
      - allOf:
        - `ScanConfigTags`
      - (): Narrows which hosts Agentless Disk Scanning scans, using tag rules.
  - `dspm` (object): Data Security Posture Management configuration for the instance.
    - `enabled` (boolean, required): Whether Data Security Posture Management scanning is active.
    - `entities_scope` (): Narrows Data Security Posture Management scanning to a subset of cloud entities.
      - allOf:
        - `ScanConfigEntitiesScope`
      - (): Narrows Data Security Posture Management scanning to a subset of cloud entities.
    - `regions` (): Narrows Data Security Posture Management scanning to a subset of regions.
      - allOf:
        - `ScanConfigRegions`
      - (): Narrows Data Security Posture Management scanning to a subset of regions.
- `InstanceScopeModifications` (object): Defines which accounts, regions, and organizational groupings Cortex should include in or exclude from security scanning for this cloud instance. The fields you use depend on the cloud provider: - **AWS**: Use `accounts` to filter individual AWS accounts, `organizational_units` to filter AWS organizational units, and `regions` to restrict scanning to specific AWS regions. - **GCP**: Use `projects` to filter individual GCP projects, `folders` to filter GCP folders, and `regions` to restrict scanning to specific GCP regions. - **Azure**: Use `subscriptions` to filter individual Azure subscriptions, `management_groups` to filter Azure management groups, and `regions` to restrict scanning to specific Azure regions. - **OCI**: Use `compartments` to filter OCI compartments and `regions` to restrict scanning to specific OCI regions. - **Alibaba Cloud**: Use `accounts` to filter individual Alibaba Cloud accounts and `regions` to restrict scanning to specific regions. Only one account-level bucket (`accounts`, `projects`, `subscriptions`, or `compartments`) and one organizational-level bucket (`organizational_units`, `management_groups`, or `folders`) may be enabled at a time. Set `onboard_only_mode` to `true` to onboard the instance without turning on environment scanning.
  - Defines which accounts, regions, and organizational groupings Cortex should include in or exclude from security scanning for this cloud instance. The fields you use depend on the cloud provider: - **AWS**: Use `accounts` to filter individual AWS accounts, `organizational_units` to filter AWS organizational units, and `regions` to restrict scanning to specific AWS regions. - **GCP**: Use `projects` to filter individual GCP projects, `folders` to filter GCP folders, and `regions` to restrict scanning to specific GCP regions. - **Azure**: Use `subscriptions` to filter individual Azure subscriptions, `management_groups` to filter Azure management groups, and `regions` to restrict scanning to specific Azure regions. - **OCI**: Use `compartments` to filter OCI compartments and `regions` to restrict scanning to specific OCI regions. - **Alibaba Cloud**: Use `accounts` to filter individual Alibaba Cloud accounts and `regions` to restrict scanning to specific regions. Only one account-level bucket (`accounts`, `projects`, `subscriptions`, or `compartments`) and one organizational-level bucket (`organizational_units`, `management_groups`, or `folders`) may be enabled at a time. Set `onboard_only_mode` to `true` to onboard the instance without turning on environment scanning.
  - `accounts` (`InstanceAccountsConfig`): Filters individual AWS accounts within the cloud instance scope. Use this to include or exclude specific account IDs from security scanning. Not applicable for Azure, GCP, OCI, Alibaba Cloud, or IBM Cloud.
  - `compartments` (`InstanceAccountsConfig`): Filters OCI compartments within the cloud instance scope. Use this to include or exclude specific OCI compartment IDs from security scanning. Not applicable for AWS, GCP, Azure, Alibaba Cloud, or IBM Cloud.
  - `folders` (`InstanceOUConfig`): Filters GCP folders within the cloud instance scope. Use this to include or exclude entire GCP folders — and all projects within them — from security scanning. Only valid for GCP with `ORGANIZATION` scope. Only one of `organizational_units`, `management_groups`, or `folders` may be enabled at a time.
  - `management_groups` (`InstanceOUConfig`): Filters Azure management groups within the cloud instance scope. Use this to include or exclude entire management groups — and all subscriptions within them — from security scanning. Only valid for Azure with `ORGANIZATION` scope. Only one of `organizational_units`, `management_groups`, or `folders` may be enabled at a time.
  - `onboard_only_mode` (boolean, default `false`): When `true`, onboards the cloud instance without turning on environment scanning. Cortex provisions the instance, but it doesn't discover the accounts in scope, and every security capability is disabled. Use this mode to stagger scanning: onboard the instance first, and start scanning later. To start scanning, call `POST /public_api/v1/cloud_onboarding/edit_instance` with `onboard_only_mode` set to `false`. Cortex then enables the instance accounts, runs account discovery with the account and organizational filters in the same request, and runs a permission check. - Omitting the field is the same as setting it to `false`. Because `edit_instance` requires `scope_modifications`, include `"onboard_only_mode": true` in every edit of an onboard-only instance that should stay in onboard-only mode. - After scanning starts, you can't set `onboard_only_mode` back to `true`. The request returns an error. - If onboard-only mode isn't enabled for your tenant, setting it to `true` returns a validation error.
  - `organizational_units` (`InstanceOUConfig`): Filters AWS organizational units (OUs) within the cloud instance scope. Use this to include or exclude entire OUs — and all accounts within them — from security scanning. Only valid for AWS with `ORGANIZATION` scope. Only one of `organizational_units`, `management_groups`, or `folders` may be enabled at a time.
  - `projects` (`InstanceAccountsConfig`): Filters individual GCP projects within the cloud instance scope. Use this to include or exclude specific GCP project IDs from security scanning. Not applicable for AWS, Azure, OCI, Alibaba Cloud, or IBM Cloud.
  - `regions` (`InstanceRegionsConfig`, required): Restricts security scanning to specific geographic regions within the cloud provider. When `enabled` is `true`, Cortex scans only the regions listed (if `type` is `INCLUDE`) or scans all regions except those listed (if `type` is `EXCLUDE`). This field is required.
  - `subscriptions` (`InstanceAccountsConfig`): Filters individual Azure subscriptions within the cloud instance scope. Use this to include or exclude specific Azure subscription IDs from security scanning. Not applicable for AWS, GCP, OCI, Alibaba Cloud, or IBM Cloud.
- `RegistryScanningOptions` (object)
  - `last_days` (integer): Number of days to scan back.
  - `type` (string): Type of registry scanning.
- `ScanConfigEntitiesScope` (object): Narrows a module to a subset of cloud entities. When `enabled` is `true`, `type` is required. Only the identifier lists valid for the instance's cloud service provider may be sent: - `AWS` — `account_ids`, `organizational_unit_ids` - `AZURE` — `subscription_ids`, `management_group_ids` - `GCP` — `project_ids`, `folder_ids` - `OCI` — `compartment_ids` - `ALIBABA_CLOUD`, `IBM_CLOUD` — None. Alibaba Cloud and IBM Cloud don't support identifier lists in `entities_scope`, and any identifier list returns a validation error.
  - Narrows a module to a subset of cloud entities. When `enabled` is `true`, `type` is required. Only the identifier lists valid for the instance's cloud service provider may be sent: - `AWS` — `account_ids`, `organizational_unit_ids` - `AZURE` — `subscription_ids`, `management_group_ids` - `GCP` — `project_ids`, `folder_ids` - `OCI` — `compartment_ids` - `ALIBABA_CLOUD`, `IBM_CLOUD` — None. Alibaba Cloud and IBM Cloud don't support identifier lists in `entities_scope`, and any identifier list returns a validation error.
  - `account_ids` (array of string, items minLength 1): Cloud account IDs. Valid for AWS only.
  - `compartment_ids` (array of string, items minLength 1): Compartment IDs. Valid for OCI.
  - `enabled` (boolean, required): Whether the entity scope is active.
  - `folder_ids` (array of string, items minLength 1): Folder IDs. Valid for GCP.
  - `management_group_ids` (array of string, items minLength 1): Management group IDs. Valid for Azure.
  - `organizational_unit_ids` (array of string, items minLength 1): Organizational unit IDs. Valid for AWS.
  - `project_ids` (array of string, items minLength 1): Project IDs. Valid for GCP.
  - `subscription_ids` (array of string, items minLength 1): Subscription IDs. Valid for Azure.
  - `type` (string, enum: INCLUDE, EXCLUDE): Whether the listed entities are included in or excluded from scanning. Required when `enabled` is `true`.
- `ScanConfigRegions` (object): A region-based scan filter. When `enabled` is `true`, `type` is required and each value must be a valid region for the cloud service provider.
  - A region-based scan filter. When `enabled` is `true`, `type` is required and each value must be a valid region for the cloud service provider.
  - `enabled` (boolean, required): Whether the region filter is active.
  - `type` (string, enum: INCLUDE, EXCLUDE): Whether the listed regions are included in or excluded from scanning. Required when `enabled` is `true`.
  - `values` (array of string, items minLength 1): The region identifiers to match. Each value is validated against the region list of the cloud service provider and partition.
- `ScanConfigTagEntry` (object): A single key/value tag used by a tag-based scan filter.
  - A single key/value tag used by a tag-based scan filter.
  - `deletable` (boolean): Whether this tag entry can be removed.
  - `key` (string, required, minLength 1): The tag key.
  - `value` (string, required): The tag value.
- `ScanConfigTags` (object): A tag-based scan filter. When `enabled` is `true`, `type` is required.
  - A tag-based scan filter. When `enabled` is `true`, `type` is required.
  - `enabled` (boolean, required): Whether the tag filter is active.
  - `type` (string, enum: INCLUDE, EXCLUDE): Whether the listed tags are included in or excluded from scanning. Required when `enabled` is `true`.
  - `values` (array of `ScanConfigTagEntry`): The tags to match.

## Get the specified integration instance edit details

> Retrieve the current editable configuration of the specified integration instance, including any pending (not-yet-applied) changes. Use this endpoint before calling \`POST /public\_api/v1/cloud\_onboarding/edit\_manual\_instance\` to inspect the current state and identify which fields can be modified.\
> \
> The response contains two objects:\
> \
> \- \`fields\` — the current live configuration of the instance.\
> \- \`pending\_changes\` — configuration changes that have been submitted but not yet applied (for example, because the updated authentication template has not been re-deployed in the CSP).\
> \
> The \`fields.scan\_config\` object reports the instance-level scan configuration for all four modules, and its shape differs from the \`scan\_config\` request body. \`kspm\` and \`registry\` are returned with their capability-derived \`enabled\` value, \`dspm\` always includes \`regions\` and can include \`data\_assets\_classification\_options\`, and \`entities\_scope\` is returned only when one is set.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

Server: `https://api-yourfqdn`

Tag `Manual onboarding`

**POST** `/public_api/v1/cloud_onboarding/get_edit_instance_details` (getEditInstanceDetails)
Request body (application/json, required):
- `GetInstanceRequestData`
Responses:
- 200: Successful Response
  - `GetEditInstanceDetailsResponse`
- 400: Bad Request
  - `BaseError`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `GetInstanceRequestData` (object)
  - `request_data` (object)
    - `id` (string, required): The ID of the cloud instance of which you want to get the details.
- `GetEditInstanceDetailsResponse` (object): Response containing the current editable configuration of the integration instance and any pending (not-yet-applied) changes.
  - Response containing the current editable configuration of the integration instance and any pending (not-yet-applied) changes.
  - `reply` (object): The editable configuration of the integration instance, containing the current fields and any pending changes.
    - `fields` (object): The current editable configuration fields of the integration instance. Includes `scan_config`, the instance-level scan configuration that per-account overrides inherit from.
      - `scan_config` (): The instance-level scan configuration, reported for all four modules. This shape differs from the `scan_config` request body. See `InstanceScanConfigResponse`.
        - allOf:
          - `InstanceScanConfigResponse`
        - (): The instance-level scan configuration, reported for all four modules. This shape differs from the `scan_config` request body. See `InstanceScanConfigResponse`.
    - `pending_changes` (object): Pending (not-yet-applied) configuration changes for the integration instance.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
- `InstanceScanConfigResponse` (object): The instance-level scan configuration, as returned in `fields.scan_config` by `POST /public_api/v1/cloud_onboarding/get_edit_instance_details`. This response shape differs from the `InstanceScanConfig` request body: - All four modules (`ads`, `dspm`, `kspm`, and `registry`) are returned. `kspm` and `registry` contain only their capability-derived `enabled` value. - `dspm.regions` is always returned. When no region filter is set, it defaults to `{"type": "EXCLUDE", "values": []}` with no `enabled` key. - `dspm` can include `data_assets_classification_options`. - `entities_scope` is returned only when one is set.
  - The instance-level scan configuration, as returned in `fields.scan_config` by `POST /public_api/v1/cloud_onboarding/get_edit_instance_details`. This response shape differs from the `InstanceScanConfig` request body: - All four modules (`ads`, `dspm`, `kspm`, and `registry`) are returned. `kspm` and `registry` contain only their capability-derived `enabled` value. - `dspm.regions` is always returned. When no region filter is set, it defaults to `{"type": "EXCLUDE", "values": []}` with no `enabled` key. - `dspm` can include `data_assets_classification_options`. - `entities_scope` is returned only when one is set.
  - `ads` (object): Agentless Disk Scanning configuration for the instance.
    - `enabled` (boolean, required): Whether Agentless Disk Scanning is active.
    - `entities_scope` (): The entity scope for Agentless Disk Scanning. Returned only when one is set.
      - allOf:
        - `ScanConfigEntitiesScope`
      - (): The entity scope for Agentless Disk Scanning. Returned only when one is set.
    - `tags` (): The tag filter for Agentless Disk Scanning. Returned only when one is set.
      - allOf:
        - `ScanConfigTags`
      - (): The tag filter for Agentless Disk Scanning. Returned only when one is set.
  - `dspm` (object): Data Security Posture Management configuration for the instance.
    - `data_assets_classification_options` (): The data classification options. Returned only when classification options are set.
      - allOf:
        - `ScanConfigDataClassificationOptions`
      - (): The data classification options. Returned only when classification options are set.
    - `enabled` (boolean, required): Whether Data Security Posture Management scanning is active.
    - `entities_scope` (): The entity scope for Data Security Posture Management. Returned only when one is set.
      - allOf:
        - `ScanConfigEntitiesScope`
      - (): The entity scope for Data Security Posture Management. Returned only when one is set.
    - `regions` (`ScanConfigRegionsResponse`, required)
  - `kspm` (object): Kubernetes Security Posture Management status for the instance.
    - `enabled` (boolean, required): Whether Kubernetes Security Posture Management is active. Derived from the `kubernetes_security` capability. Read-only.
  - `registry` (object): Registry scanning status for the instance.
    - `enabled` (boolean, required): Whether registry scanning is active. Derived from the `registry_scanning` capability. Read-only.
- `ScanConfigDataClassificationOptions` (object): The effective data classification options for Data Security Posture Management, keyed by data service ID. Each entry identifies the service, whether data classification is enabled for it, and how often it's scanned. You can't set this field at the instance level. To override it for cloud accounts, send the whole map in `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`.
  - (any key: object)
    - `dependent_services` (array of string): The dependent data services that are classified together with this service.
    - `enabled` (boolean): Whether data classification is enabled for the service.
    - `interval` (integer): The scan interval for the service, in hours.
    - `name` (string): The data service name.
  - (object): The effective data classification options for Data Security Posture Management, keyed by data service ID. Each entry identifies the service, whether data classification is enabled for it, and how often it's scanned. You can't set this field at the instance level. To override it for cloud accounts, send the whole map in `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`.
- `ScanConfigEntitiesScope` (object): Narrows a module to a subset of cloud entities. When `enabled` is `true`, `type` is required. Only the identifier lists valid for the instance's cloud service provider may be sent: - `AWS` — `account_ids`, `organizational_unit_ids` - `AZURE` — `subscription_ids`, `management_group_ids` - `GCP` — `project_ids`, `folder_ids` - `OCI` — `compartment_ids` - `ALIBABA_CLOUD`, `IBM_CLOUD` — None. Alibaba Cloud and IBM Cloud don't support identifier lists in `entities_scope`, and any identifier list returns a validation error.
  - Narrows a module to a subset of cloud entities. When `enabled` is `true`, `type` is required. Only the identifier lists valid for the instance's cloud service provider may be sent: - `AWS` — `account_ids`, `organizational_unit_ids` - `AZURE` — `subscription_ids`, `management_group_ids` - `GCP` — `project_ids`, `folder_ids` - `OCI` — `compartment_ids` - `ALIBABA_CLOUD`, `IBM_CLOUD` — None. Alibaba Cloud and IBM Cloud don't support identifier lists in `entities_scope`, and any identifier list returns a validation error.
  - `account_ids` (array of string, items minLength 1): Cloud account IDs. Valid for AWS only.
  - `compartment_ids` (array of string, items minLength 1): Compartment IDs. Valid for OCI.
  - `enabled` (boolean, required): Whether the entity scope is active.
  - `folder_ids` (array of string, items minLength 1): Folder IDs. Valid for GCP.
  - `management_group_ids` (array of string, items minLength 1): Management group IDs. Valid for Azure.
  - `organizational_unit_ids` (array of string, items minLength 1): Organizational unit IDs. Valid for AWS.
  - `project_ids` (array of string, items minLength 1): Project IDs. Valid for GCP.
  - `subscription_ids` (array of string, items minLength 1): Subscription IDs. Valid for Azure.
  - `type` (string, enum: INCLUDE, EXCLUDE): Whether the listed entities are included in or excluded from scanning. Required when `enabled` is `true`.
- `ScanConfigRegionsResponse` (object): The region filter for Data Security Posture Management. This object is always returned. When no region filter is set, it defaults to `{"type": "EXCLUDE", "values": []}` with no `enabled` key, which means no regions are excluded.
  - The region filter for Data Security Posture Management. This object is always returned. When no region filter is set, it defaults to `{"type": "EXCLUDE", "values": []}` with no `enabled` key, which means no regions are excluded.
  - `enabled` (boolean): Whether the region filter is active. Omitted when no region filter is set.
  - `type` (string, enum: INCLUDE, EXCLUDE): Whether the listed regions are included in or excluded from scanning.
  - `values` (array of string): The region identifiers to match.
- `ScanConfigTagEntry` (object): A single key/value tag used by a tag-based scan filter.
  - A single key/value tag used by a tag-based scan filter.
  - `deletable` (boolean): Whether this tag entry can be removed.
  - `key` (string, required, minLength 1): The tag key.
  - `value` (string, required): The tag value.
- `ScanConfigTags` (object): A tag-based scan filter. When `enabled` is `true`, `type` is required.
  - A tag-based scan filter. When `enabled` is `true`, `type` is required.
  - `enabled` (boolean, required): Whether the tag filter is active.
  - `type` (string, enum: INCLUDE, EXCLUDE): Whether the listed tags are included in or excluded from scanning. Required when `enabled` is `true`.
  - `values` (array of `ScanConfigTagEntry`): The tags to match.

## Get identifiers for manual integration instance provisioning

> Generate the cloud service provider identifiers and \`manual\_details\` template needed to manually provision a cloud integration instance. This call does not persist any data — it returns a customized identifiers JSON file based on the scope, scan mode, and security capabilities you specify.\
> \
> \*\*Manual onboarding workflow\*\*\
> \
> 1\. Call this endpoint to obtain the identifiers file.\
> 2\. Create the CSP resources (IAM roles, service accounts, audit-log infrastructure). Use the values in the \`identifiers\` section where the resources need a Cortex value, such as the Cortex principal to trust.\
> 3\. Fill in the \`manual\_details\` section with values from your CSP environment, such as role ARNs, the SQS URL for AWS, or service account emails for GCP.\
> 4\. Call \`POST /public\_api/v1/cloud\_onboarding/create\_instance\` with the completed \`manual\_details\` to finalize onboarding.\
> \
> \*\*AWS external ID:\*\* Cortex doesn't generate an external ID for manual onboarding, and the response doesn't include one. Create your own value (for example, a UUID), add it to the trust policy of the Cortex Platform role as an \`sts:ExternalId\` condition, and send the same value in \`manual\_details.external\_id\` when you call \`create\_instance\`.\
> \
> \*\*AWS \`OutpostRoleArn\`:\*\* The role name in this value can contain \`gcp\` (for example, \`arn:aws:iam::\<account\_id>:role/gcp\_saas\_role\`). This is expected. Use the value as returned.\
> \
> \*\*CSP support:\*\* AWS, Azure, and GCP only. OCI and Alibaba Cloud do not support manual provisioning.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

Server: `https://api-yourfqdn`

Tag `Manual onboarding`

**POST** `/public_api/v1/cloud_onboarding/get_manual_connector_identifiers` (getManualConnectorIdentifiers)
Request body (application/json, required):
- `GetManualConnectorIdentifiersRequestData`
Responses:
- 200: Successful Response
  - `GetManualConnectorIdentifiersResponse`
- 400: Bad Request
  - `BaseError`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `GetManualConnectorIdentifiersRequestData` (object)
  - `request_data` (object): Parameters that define the identifiers to generate. Must match the `cloud_provider`, `scope`, `scan_mode`, and capability configuration you intend to use when calling `create_instance`. Only AWS, Azure, and GCP are supported.
    - `account_details` (): Required for Azure only. Provide the Azure tenant ID as organization_id (for example {"organization_id": "<tenant_id>"}). The Service Principal (SP) must already exist in the tenant before calling this endpoint. Must not be sent for non-Azure providers.
      - allOf:
        - `AccountDetails`
      - (): Required for Azure only. Provide the Azure tenant ID as organization_id (for example {"organization_id": "<tenant_id>"}). The Service Principal (SP) must already exist in the tenant before calling this endpoint. Must not be sent for non-Azure providers.
    - `additional_capabilities` (required): Required. To use the default value for every capability, send an empty object (`{}`).
      - allOf:
        - `InstanceAdditionalCapabilities`
      - (): Required. To use the default value for every capability, send an empty object (`{}`).
    - `cloud_provider` (string, required, enum: AWS, AZURE, GCP): The cloud service provider. Valid values include: - `AWS` - `AZURE` - `GCP`
    - `collection_configuration` (required): Required. The object must include `audit_logs` with the `enabled` field. To skip audit log collection, send `{"audit_logs": {"enabled": false}}`.
      - allOf:
        - `InstanceCollectionConfiguration`
      - (): Required. The object must include `audit_logs` with the `enabled` field. To skip audit log collection, send `{"audit_logs": {"enabled": false}}`.
    - `custom_resources_tags` (array of `CustomResourceTag`)
    - `outpost_id` (string, minLength 1): The ID of the outpost. Required when scan_mode is OUTPOST.
    - `scan_mode` (string, required, enum: MANAGED, OUTPOST): Define the scan mode. Valid values include: - `MANAGED` (cloud scan): Security scanning is performed in the Cortex cloud environment. - `OUTPOST` (outpost scan): Security scanning is performed on infrastructure deployed to a cloud account owned by you. When set to `OUTPOST`, `outpost_id` is required.
    - `scope` (string, required, enum: ACCOUNT, ORGANIZATION, ACCOUNT_GROUP): Define the scope for this integration instance. Valid values include: - `ACCOUNT` - `ORGANIZATION` - `ACCOUNT_GROUP`
    - `scope_modifications` (`InstanceScopeModifications`)
- `GetManualConnectorIdentifiersResponse` (object): Response containing the generated identifiers file. The `reply` object has two sections: - `identifiers`: Cortex-generated values to use when you create the CSP resources. The keys depend on the CSP and on the capabilities and audit log settings in the request. For AWS, `identifiers` can include: - `OutpostRoleArn`: The Cortex principal to trust in the Cortex Platform role. Always returned. - `ScannerRoleArn`: The Cortex principals to trust in the scanner role. Returned when registry scanning, serverless scanning, or data security posture management is enabled. - `OutpostAccountId` and `KmsAccountADS`: Returned when agentless disk scanning is enabled. - `MTKmsAccountDSPM`: Returned when data security posture management is enabled. - `Audience` and `CollectorServiceAccountId`: The federated audience and Cortex collector service account to use in the trust policy of the CloudTrail read role. Returned when audit logs are enabled. For GCP, `identifiers` contains the Cortex service account emails to grant roles to: `outpost_service_account_mail` (always returned), `saas_collector_service_account_mail` (when audit logs are enabled), and `dspm_scanner_service_account_email`, `registry_scanner_service_account_email`, and `serverless_scanner_service_account_email` (when the matching capability is enabled). The response doesn't include an external ID or the names of the roles and buckets to create. You choose those values. - `manual_details`: The fields to fill in and send to `create_instance`. Every value is returned as an empty string. The fields depend on the CSP, the scope, and the capabilities and audit log settings in the request: - **AWS:** `organization_id`, `account_id`, `account_name`, `role_arn`, and `external_id` are always returned. `account_group` is added for `ACCOUNT_GROUP` scope; `outpost_scanner_role_arn` when registry scanning, serverless scanning, or data security posture management is enabled; `cloudtrail_role` and `sqs_url` when audit logs are enabled; and `logging_account_id` for AWS Control Tower with your own CloudTrail bucket. - **Azure:** `tenant_id` is always returned. `subscription_id` is added for `ACCOUNT` scope and `management_group_id` for `ACCOUNT_GROUP` scope; `resource_group_name` and `resource_group_location` when agentless disk scanning or data security posture management is enabled; `ads_image_gallery_resource_id` when agentless disk scanning is enabled; and `eventhub_name`, `eventhub_resource_group_name`, `eventhub_namespace`, `azure_audit_eventhub_consumer_group_name`, `storage_account_name`, and `eventhub_audit_client_id` when audit logs are enabled. - **GCP:** `organization_id`, `account_id` (the project ID), and `service_account_email` are always returned. `account_group` is added for `ACCOUNT_GROUP` scope; `outpost_scanner_service_account_email` when registry scanning, serverless scanning, or data security posture management is enabled; and `audit_service_account_email` and `audit_pubsub_subscription_id` when audit logs are enabled.
  - Response containing the generated identifiers file. The `reply` object has two sections: - `identifiers`: Cortex-generated values to use when you create the CSP resources. The keys depend on the CSP and on the capabilities and audit log settings in the request. For AWS, `identifiers` can include: - `OutpostRoleArn`: The Cortex principal to trust in the Cortex Platform role. Always returned. - `ScannerRoleArn`: The Cortex principals to trust in the scanner role. Returned when registry scanning, serverless scanning, or data security posture management is enabled. - `OutpostAccountId` and `KmsAccountADS`: Returned when agentless disk scanning is enabled. - `MTKmsAccountDSPM`: Returned when data security posture management is enabled. - `Audience` and `CollectorServiceAccountId`: The federated audience and Cortex collector service account to use in the trust policy of the CloudTrail read role. Returned when audit logs are enabled. For GCP, `identifiers` contains the Cortex service account emails to grant roles to: `outpost_service_account_mail` (always returned), `saas_collector_service_account_mail` (when audit logs are enabled), and `dspm_scanner_service_account_email`, `registry_scanner_service_account_email`, and `serverless_scanner_service_account_email` (when the matching capability is enabled). The response doesn't include an external ID or the names of the roles and buckets to create. You choose those values. - `manual_details`: The fields to fill in and send to `create_instance`. Every value is returned as an empty string. The fields depend on the CSP, the scope, and the capabilities and audit log settings in the request: - **AWS:** `organization_id`, `account_id`, `account_name`, `role_arn`, and `external_id` are always returned. `account_group` is added for `ACCOUNT_GROUP` scope; `outpost_scanner_role_arn` when registry scanning, serverless scanning, or data security posture management is enabled; `cloudtrail_role` and `sqs_url` when audit logs are enabled; and `logging_account_id` for AWS Control Tower with your own CloudTrail bucket. - **Azure:** `tenant_id` is always returned. `subscription_id` is added for `ACCOUNT` scope and `management_group_id` for `ACCOUNT_GROUP` scope; `resource_group_name` and `resource_group_location` when agentless disk scanning or data security posture management is enabled; `ads_image_gallery_resource_id` when agentless disk scanning is enabled; and `eventhub_name`, `eventhub_resource_group_name`, `eventhub_namespace`, `azure_audit_eventhub_consumer_group_name`, `storage_account_name`, and `eventhub_audit_client_id` when audit logs are enabled. - **GCP:** `organization_id`, `account_id` (the project ID), and `service_account_email` are always returned. `account_group` is added for `ACCOUNT_GROUP` scope; `outpost_scanner_service_account_email` when registry scanning, serverless scanning, or data security posture management is enabled; and `audit_service_account_email` and `audit_pubsub_subscription_id` when audit logs are enabled.
  - `reply` (object): The generated identifiers file.
    - `identifiers` (object): Cortex-generated values to use when you create the CSP resources. The keys depend on the CSP and on the capabilities and audit log settings in the request.
    - `manual_details` (object): The fields to fill in with values from your CSP environment and send to `create_instance`. Every value is returned as an empty string.
      - (any key: string)
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
- `AccountDetails` (object): `account_details` is required for onboarding Azure and is not used for onboarding AWS or GCP.
  - `account_details` is required for onboarding Azure and is not used for onboarding AWS or GCP.
  - `organization_id` (string, minLength 1): Azure tenant ID
- `CustomResourceTag` (object)
  - `key` (string, minLength 1): The key of the custom resource tag.
  - `value` (string): The value of the custom resource tag.
- `InstanceAccountsConfig` (object)
  - `account_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for AWS).
  - `compartment_ids` (array of string): The list of compartment IDs to include or exclude (for OCI).
  - `enabled` (boolean): Whether to enable (`true`) or disable (`false`) this scope modification.
  - `project_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for GCP).
  - `subscription_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for Azure).
  - `type` (string): Define whether the account IDs/project IDs/subscription IDs specified should be included in the scope or excluded from the scope. Valid values include: - `INCLUDE` - `EXCLUDE`
- `InstanceAdditionalCapabilities` (object): Define which security capabilities you want to benefit from. All fields default to `false` and are optional. This field is optional when `cloud_provider` is `ALIBABA_CLOUD` or `IBM_CLOUD`; for all other providers it is required. IBM Cloud doesn't support additional security capabilities, so all values must be `false` or omitted. **Azure least-privilege deployment:** For Azure `ORGANIZATION` and `ACCOUNT_GROUP` scopes, Cortex deploys the per-subscription Azure Policy (`deployIfNotExists`), its managed identity, and the per-subscription resource group that the policy creates only when at least one of `agentless_disk_scanning`, `data_security_posture_management`, `kubernetes_security`, or `asset_discovery_key_vault` is `true`. If you select none of these, the policy, its managed identity, and the resource group aren't deployed. They are never deployed for Microsoft Entra ID-only onboarding. **Note:** Adding a security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding).
  - Define which security capabilities you want to benefit from. All fields default to `false` and are optional. This field is optional when `cloud_provider` is `ALIBABA_CLOUD` or `IBM_CLOUD`; for all other providers it is required. IBM Cloud doesn't support additional security capabilities, so all values must be `false` or omitted. **Azure least-privilege deployment:** For Azure `ORGANIZATION` and `ACCOUNT_GROUP` scopes, Cortex deploys the per-subscription Azure Policy (`deployIfNotExists`), its managed identity, and the per-subscription resource group that the policy creates only when at least one of `agentless_disk_scanning`, `data_security_posture_management`, `kubernetes_security`, or `asset_discovery_key_vault` is `true`. If you select none of these, the policy, its managed identity, and the resource group aren't deployed. They are never deployed for Microsoft Entra ID-only onboarding. **Note:** Adding a security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding).
  - `agentless_disk_scanning` (boolean): Whether to enable agentless disk scanning to remotely detect and remediate vulnerabilities during the development lifecycle.
  - `asset_discovery_key_vault` (boolean, default `false`): Azure only. Secret Security Posture and Correlation in the Cortex UI. Whether to grant Cortex read access to Azure Key Vault keys, certificates, and key rotation policies for asset discovery. For Azure `ORGANIZATION` and `ACCOUNT_GROUP` scopes, enabling this capability also deploys the per-subscription Azure Policy, its managed identity, and the per-subscription resource group. Azure cloud instances onboarded before this field was introduced keep their Key Vault access and have this field set to `true`.
  - `automation` (boolean, default `false`): Whether to enable automation.
  - `automation_log_level` (enum: OFF, Debug, Verbose): Automation log level
  - `data_security_posture_management` (boolean): Whether to enable data security posture management, an agentless data security scanner that discovers, classifies, protects, and governs sensitive data.
  - `kubernetes_security` (boolean, default `false`): Whether to enable Kubernetes security.
  - `registry_scanning` (boolean): Whether to enable registry scanning, a container registry scanner that scans registry images for vulnerabilities, malware, and secrets.
  - `registry_scanning_options` (`RegistryScanningOptions`)
  - `serverless_scanning` (boolean): Whether to enable serverless scanning to detect and remediate vulnerabilities within serverless functions during the development lifecycle. Seamless integration into CI/CD pipelines enables automated security scans for a continuously secure pre-production environment.
  - `upload_files_to_wildfire` (boolean): Whether to enable uploading files extracted from registry images to WildFire for malware analysis. If WildFire identifies a file as malicious, the associated registry image is re-evaluated and a malware finding is created.
  - `xsiam_analytics` (boolean): Whether to enable XSIAM analytics to analyze your endpoint data to develop a baseline and raise Analytics and Analytics BIOC alerts when anomalies and malicious behaviors are detected.
- `InstanceAuditLogsConfig` (object): To maximize security coverage, include collection of logs. This may require additional cloud service provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding).
  - To maximize security coverage, include collection of logs. This may require additional cloud service provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding).
  - `collection_method` (enum: CUSTOM, AUTOMATED): Indicates whether to use automated or custom log collection. **Note:** `collection_method` is only relevant for AWS or OCI. For OCI, the value of `collection_method` must be `CUSTOM` and you must include `custom_collectors` with the details of the existing buckets. In AWS, if `collection_method` is `CUSTOM`, you need to update the bucket information when you manually upload the template to AWS CloudFormation.
  - `custom_collectors` (array of object): A list of OCI bucket configurations for collecting logs. **Note:** This is only relevant for OCI when `collection_method` is `CUSTOM`.
    - `bucket_name` (string): The name of the storage bucket where the log collection data will be collected and stored.
    - `compartment_ocid` (string): The unique OCID (Oracle Cloud Identifier) of the compartment that owns the specified bucket.
    - `region` (string): The geographic region where the collection bucket is located.
  - `data_events` (boolean): The `data_events` field is only relevant when `cloud_provider` is `AWS` and `collection_method` is `AUTOMATED`. Currently supports AWS Lambda and Amazon S3.
  - `enabled` (boolean, required): Whether to enable audit log collection. If this is `false`, then the other fields in this object should not be used.
  - `is_control_tower_byob` (boolean, default `false`): When `true`, configures the cloud instance to use AWS Control Tower Bring Your Own Bucket (BYOB) for audit log collection. This allows Cortex to collect audit logs from an existing S3 bucket managed by AWS Control Tower, rather than creating a new one. **Requirements:** - Only applicable when `cloud_provider` is `AWS`. - Requires `collection_method` to be set to `CUSTOM`. - Requires the cloud instance scope to be `ORGANIZATION`. - The Control Tower BYOB feature must be enabled for your tenant.
- `InstanceCollectionConfiguration` (object): This field is optional when onboarding or editing Alibaba Cloud.
  - This field is optional when onboarding or editing Alibaba Cloud.
  - `audit_logs` (`InstanceAuditLogsConfig`)
- `InstanceOUConfig` (object): Configuration for filtering an organizational grouping within a cloud instance scope. Organizational groupings let you include or exclude entire subtrees of your cloud hierarchy — such as all accounts under an AWS organizational unit, all subscriptions under an Azure management group, or all projects under a GCP folder — rather than listing individual account IDs. Provide the IDs that match your cloud provider: - **AWS**: Use `organizational_unit_ids` - **Azure**: Use `management_group_ids` - **GCP**: Use `folder_ids` Only one ID list may be populated at a time. When `enabled` is `false`, no other fields should be set.
  - Configuration for filtering an organizational grouping within a cloud instance scope. Organizational groupings let you include or exclude entire subtrees of your cloud hierarchy — such as all accounts under an AWS organizational unit, all subscriptions under an Azure management group, or all projects under a GCP folder — rather than listing individual account IDs. Provide the IDs that match your cloud provider: - **AWS**: Use `organizational_unit_ids` - **Azure**: Use `management_group_ids` - **GCP**: Use `folder_ids` Only one ID list may be populated at a time. When `enabled` is `false`, no other fields should be set.
  - `enabled` (boolean, required): Whether to activate this organizational-level scope filter. When `true`, Cortex applies the `type` and the corresponding ID list to determine which organizational groupings to include or exclude. When `false`, no organizational filtering is applied and no other fields in this object should be set.
  - `folder_ids` (array of string, items minLength 1): A list of GCP folder IDs to include in or exclude from security scanning. Each folder ID must be a non-empty string (numeric GCP folder ID). All GCP projects that reside under the specified folders are affected. Use only when the cloud provider is `GCP`.
  - `management_group_ids` (array of string, items minLength 1): A list of Azure management group IDs to include in or exclude from security scanning. Each management group ID must be a non-empty string. All Azure subscriptions that belong to the specified management groups are affected. Use only when the cloud provider is `AZURE`.
  - `organizational_unit_ids` (array of string, items minLength 1): A list of AWS organizational unit (OU) IDs to include in or exclude from security scanning. Each OU ID must be a non-empty string in the format `ou-xxxx-xxxxxxxx`. All AWS accounts that are members of the specified OUs are affected. Use only when the cloud provider is `AWS`.
  - `type` (string, enum: INCLUDE, EXCLUDE): Determines how the provided ID list is applied to the scope. Required when `enabled` is `true`. Valid values include: - `INCLUDE`: Cortex scans only the organizational groupings listed in the ID list, and all accounts, subscriptions, or projects that belong to them. - `EXCLUDE`: Cortex scans all organizational groupings except those listed in the ID list.
- `InstanceRegionsConfig` (object)
  - `enabled` (boolean): Flag to enable or disable region configuration
  - `regions` (array of string, items minLength 1): List of regions to include or exclude
  - `type` (string): Type of region configuration (e.g., INCLUDE, EXCLUDE)
- `InstanceScopeModifications` (object): Defines which accounts, regions, and organizational groupings Cortex should include in or exclude from security scanning for this cloud instance. The fields you use depend on the cloud provider: - **AWS**: Use `accounts` to filter individual AWS accounts, `organizational_units` to filter AWS organizational units, and `regions` to restrict scanning to specific AWS regions. - **GCP**: Use `projects` to filter individual GCP projects, `folders` to filter GCP folders, and `regions` to restrict scanning to specific GCP regions. - **Azure**: Use `subscriptions` to filter individual Azure subscriptions, `management_groups` to filter Azure management groups, and `regions` to restrict scanning to specific Azure regions. - **OCI**: Use `compartments` to filter OCI compartments and `regions` to restrict scanning to specific OCI regions. - **Alibaba Cloud**: Use `accounts` to filter individual Alibaba Cloud accounts and `regions` to restrict scanning to specific regions. Only one account-level bucket (`accounts`, `projects`, `subscriptions`, or `compartments`) and one organizational-level bucket (`organizational_units`, `management_groups`, or `folders`) may be enabled at a time. Set `onboard_only_mode` to `true` to onboard the instance without turning on environment scanning.
  - Defines which accounts, regions, and organizational groupings Cortex should include in or exclude from security scanning for this cloud instance. The fields you use depend on the cloud provider: - **AWS**: Use `accounts` to filter individual AWS accounts, `organizational_units` to filter AWS organizational units, and `regions` to restrict scanning to specific AWS regions. - **GCP**: Use `projects` to filter individual GCP projects, `folders` to filter GCP folders, and `regions` to restrict scanning to specific GCP regions. - **Azure**: Use `subscriptions` to filter individual Azure subscriptions, `management_groups` to filter Azure management groups, and `regions` to restrict scanning to specific Azure regions. - **OCI**: Use `compartments` to filter OCI compartments and `regions` to restrict scanning to specific OCI regions. - **Alibaba Cloud**: Use `accounts` to filter individual Alibaba Cloud accounts and `regions` to restrict scanning to specific regions. Only one account-level bucket (`accounts`, `projects`, `subscriptions`, or `compartments`) and one organizational-level bucket (`organizational_units`, `management_groups`, or `folders`) may be enabled at a time. Set `onboard_only_mode` to `true` to onboard the instance without turning on environment scanning.
  - `accounts` (`InstanceAccountsConfig`): Filters individual AWS accounts within the cloud instance scope. Use this to include or exclude specific account IDs from security scanning. Not applicable for Azure, GCP, OCI, Alibaba Cloud, or IBM Cloud.
  - `compartments` (`InstanceAccountsConfig`): Filters OCI compartments within the cloud instance scope. Use this to include or exclude specific OCI compartment IDs from security scanning. Not applicable for AWS, GCP, Azure, Alibaba Cloud, or IBM Cloud.
  - `folders` (`InstanceOUConfig`): Filters GCP folders within the cloud instance scope. Use this to include or exclude entire GCP folders — and all projects within them — from security scanning. Only valid for GCP with `ORGANIZATION` scope. Only one of `organizational_units`, `management_groups`, or `folders` may be enabled at a time.
  - `management_groups` (`InstanceOUConfig`): Filters Azure management groups within the cloud instance scope. Use this to include or exclude entire management groups — and all subscriptions within them — from security scanning. Only valid for Azure with `ORGANIZATION` scope. Only one of `organizational_units`, `management_groups`, or `folders` may be enabled at a time.
  - `onboard_only_mode` (boolean, default `false`): When `true`, onboards the cloud instance without turning on environment scanning. Cortex provisions the instance, but it doesn't discover the accounts in scope, and every security capability is disabled. Use this mode to stagger scanning: onboard the instance first, and start scanning later. To start scanning, call `POST /public_api/v1/cloud_onboarding/edit_instance` with `onboard_only_mode` set to `false`. Cortex then enables the instance accounts, runs account discovery with the account and organizational filters in the same request, and runs a permission check. - Omitting the field is the same as setting it to `false`. Because `edit_instance` requires `scope_modifications`, include `"onboard_only_mode": true` in every edit of an onboard-only instance that should stay in onboard-only mode. - After scanning starts, you can't set `onboard_only_mode` back to `true`. The request returns an error. - If onboard-only mode isn't enabled for your tenant, setting it to `true` returns a validation error.
  - `organizational_units` (`InstanceOUConfig`): Filters AWS organizational units (OUs) within the cloud instance scope. Use this to include or exclude entire OUs — and all accounts within them — from security scanning. Only valid for AWS with `ORGANIZATION` scope. Only one of `organizational_units`, `management_groups`, or `folders` may be enabled at a time.
  - `projects` (`InstanceAccountsConfig`): Filters individual GCP projects within the cloud instance scope. Use this to include or exclude specific GCP project IDs from security scanning. Not applicable for AWS, Azure, OCI, Alibaba Cloud, or IBM Cloud.
  - `regions` (`InstanceRegionsConfig`, required): Restricts security scanning to specific geographic regions within the cloud provider. When `enabled` is `true`, Cortex scans only the regions listed (if `type` is `INCLUDE`) or scans all regions except those listed (if `type` is `EXCLUDE`). This field is required.
  - `subscriptions` (`InstanceAccountsConfig`): Filters individual Azure subscriptions within the cloud instance scope. Use this to include or exclude specific Azure subscription IDs from security scanning. Not applicable for AWS, GCP, OCI, Alibaba Cloud, or IBM Cloud.
- `RegistryScanningOptions` (object)
  - `last_days` (integer): Number of days to scan back.
  - `type` (string): Type of registry scanning.

## Mark a manual connector as updated/resolved

> Mark a manually-onboarded connector as updated and resolved by its connector ID. Call this endpoint after you have re-deployed the updated authentication template in your CSP following an edit operation. This signals to Cortex that the manual changes have been applied and clears the pending-update state on the connector.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

Server: `https://api-yourfqdn`

Tag `Manual onboarding`

**POST** `/public_api/v1/cloud_onboarding/manual_update_and_resolve` (manualUpdateAndResolve)
Request body (application/json, required):
- `ManualUpdateAndResolveRequestData`
Responses:
- 200: Successful Response
  - `BaseResponse`
- 400: Bad Request
  - `BaseError`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `ManualUpdateAndResolveRequestData` (object)
  - `request_data` (object): Identifies the manually-onboarded connector to mark as updated/resolved. Call this after re-deploying the updated authentication template in your CSP.
    - `instance_id` (string, required, minLength 32, maxLength 32): The connector GUID. Must be exactly 32 characters.
- `BaseResponse` (object)
  - `reply` (object): The main payload of the response, containing operation-specific data.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message

## Resolve the relevant additional security capabilities for a connector

> Resolve the additional security capabilities available for a given cloud provider, scope, and partition combination, based on your tenant's license. Use this endpoint before onboarding to determine which \`additional\_capabilities\` fields are valid for your configuration.\
> \
> The response returns two lists:\
> \
> \- \`additional\_capabilities\` — capability keys you can set to \`true\` in \`InstanceAdditionalCapabilities\` (for example \`agentless\_disk\_scanning\`, \`registry\_scanning\`).\
> \- \`collection\_configuration\` — collection-configuration keys available for the connector (for example \`audit\_logs\`).\
> \
> \*\*CSP and license constraints apply.\*\* For example, DSPM is not available for Azure in the \`GOV\` partition; OCI Standard license restricts which capabilities are allowed. See the overview for the full capability matrix.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

Server: `https://api-yourfqdn`

Tag `Manual onboarding`

**POST** `/public_api/v1/cloud_onboarding/resolve_connector_security_capabilities` (resolveConnectorSecurityCapabilities)
Request body (application/json, required):
- `GetRelevantAdditionalCapabilitiesRequestData`
Responses:
- 200: Successful Response
  - `GetRelevantAdditionalCapabilitiesResponse`
- 400: Bad Request
  - `BaseError`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `GetRelevantAdditionalCapabilitiesRequestData` (object)
  - `request_data` (object): Parameters that define the connector configuration to resolve capabilities for. The returned capability list is filtered by your tenant's license and the CSP/partition/scope combination.
    - `cloud_partition` (string, default `COMMERCIAL`, enum: COMMERCIAL, GOV): The cloud partition. Defaults to COMMERCIAL. `GOV` is supported for AWS, Azure, and GCP (Assured Workloads) on FedRAMP-certified tenants only.
    - `cloud_provider` (string, required, enum: AWS, GCP, AZURE, OCI, ALIBABA_CLOUD, IBM_CLOUD): The cloud service provider.
    - `scope` (string, required, enum: ORGANIZATION, ACCOUNT_GROUP, ACCOUNT): The connector scope.
- `GetRelevantAdditionalCapabilitiesResponse` (object)
  - `reply` (object): The available additional capabilities and collection-configuration keys for the given provider/scope, based on the tenant's license.
    - `additional_capabilities` (array of string): List of available capability keys.
    - `collection_configuration` (array of string): List of available collection-configuration keys (for example audit_logs). Omitted when none are available.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message

## Get the fields required to connect a deployed template

> Get the list of fields you must provide to \`create\_custom\_connector\` to manually connect a pending cloud instance. Use this endpoint when you deployed a Cortex-generated authentication template but its notification didn't reach Cortex, for example because your CSP environment is air-gapped or blocks outbound calls from the template.\
> \
> Manually connecting a cloud instance is part of onboarding with \`create\_instance\_template\`. It's separate from manual onboarding with the \`MANUAL\` provisioning method, where you create the CSP resources yourself.\
> \
> \*\*Workflow:\*\*\
> \
> 1\. Call \`POST /public\_api/v1/cloud\_onboarding/create\_instance\_template\` to create a pending cloud instance and download its authentication template.\
> 2\. Deploy the template in your CSP. If your environment blocks outbound calls from the template, remove the callback notification resource first.\
> 3\. Call this endpoint with the template ID to get the fields to provide.\
> 4\. Call \`POST /public\_api/v1/cloud\_onboarding/create\_custom\_connector\` with the values from the template outputs.\
> \
> The template ID is the \`id\` of the pending cloud instance. To find it, call \`POST /public\_api/v1/cloud\_onboarding/get\_instances\` and look for the instance with status \`PENDING\`.\
> \
> \*\*How to read the response:\*\*\
> \
> \- \`editable: true\` fields are required in the \`create\_custom\_connector\` request.\
> \- \`editable: false\` fields are set by Cortex. Any value you send for them is ignored.\
> \- \*\*Exceptions:\*\* \`organization\_id\`, \`resources\_data.client\_id\`, and \`resources\_data.customer\_object\_id\` are returned with \`editable: false\`, but \`create\_custom\_connector\` accepts them. If the field's \`value\` is \`null\` or empty, you must provide it. If the field has a value, Cortex uses that value and ignores the value you send.\
> \- \`scope\` shows where to place the value in the request. Fields with no \`scope\` or an empty \`scope\` go at the root of \`request\_data\`. A \`scope\` of \`credentials\` goes in the \`credentials\` object. A \`scope\` of \`resources\_data\` goes directly in the \`resources\_data\` object. A \`scope\` such as \`resources\_data.outpost\_scanner\` goes in a nested object, \`resources\_data.outpost\_scanner.\<name>\`.\
> \- The \`provisioning\_method\` field lists the allowed values for the template in \`options\`.\
> \
> The fields returned depend on the CSP, scope, and security capabilities of the template.\
> \
> \*\*CSP support:\*\* AWS, Azure, GCP, OCI, Alibaba Cloud, and IBM Cloud.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

Server: `https://api-yourfqdn`

Tag `Manual onboarding`

**POST** `/public_api/v1/cloud_onboarding/get_custom_template_fields` (getCustomTemplateFields)
Request body (application/json, required): The ID of the pending cloud instance (template) whose fields to return.:
- `GetCustomTemplateFieldsRequestData`
Responses:
- 200: Successful Response
  - `CustomFieldsResponse`
- 400: Bad Request
  - `BaseError`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `GetCustomTemplateFieldsRequestData` (object)
  - `request_data` (object, required): Identifies the pending cloud instance whose template fields to return.
    - `template_id` (string, required, minLength 32, maxLength 32): The ID of the pending cloud instance (template) created by `create_instance_template`. Must be exactly 32 characters.
- `CustomFieldsResponse` (object)
  - `reply` (object)
    - `fields` (array of `CustomField`): The fields set by the authentication template, ordered by placement in the request: `provisioning_method`, root account fields, `credentials`, and then `resources_data` modules.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
- `CustomField` (object): A field that is set by the deployed authentication template.
  - A field that is set by the deployed authentication template.
  - `editable` (boolean): `true` if you must provide the value. `false` if the value is set by Cortex; any value you send is ignored.
  - `name` (string): The key to use for the field in the request.
  - `options` (array of `CustomFieldOption`): The allowed values for the field. Returned for the `provisioning_method` field only.
  - `pretty_name` (string): The display name of the field.
  - `scope` (string): Where to place the field in the request. Omitted, or an empty string, for fields that go at the root of `request_data`. `credentials` means the `credentials` object. `resources_data` means directly in the `resources_data` object. `resources_data.<module>` means a nested object in `resources_data` that follows the dot-separated path.
  - `value` (string): The current or Cortex-defined value of the field. `null` or an empty string means you must provide the value.
- `CustomFieldOption` (object): An allowed value for the field.
  - An allowed value for the field.
  - `name` (string): The value to send in the request.
  - `pretty_name` (string): The display name of the value.

## Manually connect a cloud instance

> Manually connect a pending cloud instance after you deploy its Cortex-generated authentication template and the template's notification doesn't reach Cortex. Provide the values from the template outputs for every field that \`POST /public\_api/v1/cloud\_onboarding/get\_custom\_template\_fields\` returns with \`editable: true\`.\
> \
> \*\*Where to place each field:\*\*\
> \
> \- Fields with no \`scope\` or an empty \`scope\` (\`account\_id\`, \`organization\_id\`, \`account\_group\`, \`account\_name\`, \`csp\_org\_id\`) go at the root of \`request\_data\`.\
> \- Fields with a \`credentials\` scope go in the \`credentials\` object.\
> \- Fields with a \`resources\_data\` scope go directly in the \`resources\_data\` object. For example, a field named \`service\_account\_email\` with the scope \`resources\_data\` is sent as \`resources\_data.service\_account\_email\`.\
> \- Fields with a \`resources\_data.\<module>\` scope go in \`resources\_data\`, nested by the scope path. For example, a field named \`sqs\_url\` with the scope \`resources\_data.audit\_logs\_without\_cloud\_trail\` is sent as \`resources\_data.audit\_logs\_without\_cloud\_trail.sqs\_url\`. If you send a module field without its module key, the field is reported as missing.\
> \
> Values you send for fields that are not editable are ignored, with these exceptions: \`organization\_id\`, \`resources\_data.client\_id\`, and \`resources\_data.customer\_object\_id\`. If \`get\_custom\_template\_fields\` returns one of these fields with an empty \`value\`, you must provide it. If it returns a value, Cortex uses that value.\
> \
> \*\*Supported \`provisioning\_method\` values:\*\*\
> \
> \| CSP | Allowed values |\
> \|---|---|\
> \| AWS | \`CF\`, or \`TF\` for the \`ACCOUNT\` scope only |\
> \| Azure | \`TF\`, \`ARM\` |\
> \| GCP | \`TF\` |\
> \| OCI | \`TF\` |\
> \| Alibaba Cloud | \`TF\` |\
> \| IBM Cloud | \`TF\` |\
> \
> Use a value from the \`options\` list of the \`provisioning\_method\` field in the \`get\_custom\_template\_fields\` response. The \`MANUAL\` provisioning method isn't supported by this endpoint. For manual onboarding with your own CSP resources, use \`POST /public\_api/v1/cloud\_onboarding/create\_instance\`.\
> \
> \*\*Errors:\*\*\
> \
> \- \`400\` if a required field is missing (the error message lists the missing fields), the provisioning method isn't supported for the CSP and scope, or the provisioning method is \`MANUAL\`.\
> \- \`422\` if the request has unknown fields or invalid values, or the template ID doesn't exist.\
> \
> \*\*CSP support:\*\* AWS, Azure, GCP, OCI, Alibaba Cloud, and IBM Cloud.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

Server: `https://api-yourfqdn`

Tag `Manual onboarding`

**POST** `/public_api/v1/cloud_onboarding/create_custom_connector` (createCustomConnector)
Request body (application/json, required): The template ID, provisioning method, and the values from the deployed template outputs.:
- `CreateCustomConnectorRequestData`
Responses:
- 200: Successful Response
  - `CreateCustomConnectorResponse`
- 400: Bad Request
  - `BaseError`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `CreateCustomConnectorRequestData` (object)
  - `request_data` (object, required): The template ID, provisioning method, and the values from the deployed template outputs.
    - `account_group` (string): The ID of the account group, for example the AWS organizational unit ID. Required for the `ACCOUNT_GROUP` scope when returned as editable.
    - `account_id` (string): The CSP account ID. Required when returned as editable by `get_custom_template_fields`.
    - `account_name` (string): The display name of the account.
    - `credentials` (object): Fields with a `credentials` scope, such as `role_arn` and `external_id` for AWS, or `region_name` for OCI. If the scope has more segments, such as `credentials.<name>`, nest the field by the scope path.
    - `csp_org_id` (string): The CSP organization ID when it differs from `organization_id`. If omitted, `organization_id` is used.
    - `organization_id` (string): The CSP organization ID. Required for the `ORGANIZATION` scope when returned as editable.
    - `provisioning_method` (string, required, enum: CF, TF, ARM): The method used to deploy the template. `CF` is CloudFormation (AWS only), `TF` is Terraform, and `ARM` is Azure Resource Manager (Azure only). On AWS, `TF` is supported for the `ACCOUNT` scope only.
    - `resources_data` (object): Fields with a `resources_data` or `resources_data.<module>` scope. Place `resources_data` fields directly in this object, for example `{"service_account_email": "..."}`. Nest `resources_data.<module>` fields by the scope path, for example `{"outpost_scanner": {"outpost_scanner_role_arn": "arn:aws:iam::..."}}`.
    - `template_id` (string, required, minLength 32, maxLength 32): The ID of the pending cloud instance (template) that you deployed. Must be exactly 32 characters.
- `CreateCustomConnectorResponse` (object)
  - `reply` (object)
    - `id` (string): The ID of the new cloud instance.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message

## Get the fields required to apply a pending edit

> Get the list of fields you must provide to \`edit\_custom\_connector\` to apply a pending edit to a manually connected cloud instance.\
> \
> \*\*Workflow:\*\*\
> \
> 1\. Call \`POST /public\_api/v1/cloud\_onboarding/edit\_instance\` to change the configuration of the cloud instance. Cortex generates an updated authentication template and marks the edit as pending.\
> 2\. Deploy the updated template in your CSP. If your environment blocks outbound calls from the template, remove the callback notification resource first.\
> 3\. Call this endpoint with the cloud instance ID to get the fields to provide.\
> 4\. Call \`POST /public\_api/v1/cloud\_onboarding/edit\_custom\_connector\` with the values from the template outputs.\
> \
> The response has the same structure as \`get\_custom\_template\_fields\`. Fields that already exist on the cloud instance are returned with their current values and \`editable: false\`. Fields added by the edit, such as the outputs of a newly enabled security capability, are returned with \`editable: true\` and must be provided.\
> \
> Returns \`422\` if the cloud instance doesn't exist or has no pending edit.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

Server: `https://api-yourfqdn`

Tag `Manual onboarding`

**POST** `/public_api/v1/cloud_onboarding/get_custom_connector_fields` (getCustomConnectorFields)
Request body (application/json, required): The ID of the cloud instance whose pending edit fields to return.:
- `GetCustomConnectorFieldsRequestData`
Responses:
- 200: Successful Response
  - `CustomFieldsResponse`
- 400: Bad Request
  - `BaseError`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `GetCustomConnectorFieldsRequestData` (object)
  - `request_data` (object, required): Identifies the cloud instance whose pending edit fields to return.
    - `id` (string, required, minLength 1): The ID of the cloud instance with a pending edit.
- `CustomFieldsResponse` (object)
  - `reply` (object)
    - `fields` (array of `CustomField`): The fields set by the authentication template, ordered by placement in the request: `provisioning_method`, root account fields, `credentials`, and then `resources_data` modules.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
- `CustomField` (object): A field that is set by the deployed authentication template.
  - A field that is set by the deployed authentication template.
  - `editable` (boolean): `true` if you must provide the value. `false` if the value is set by Cortex; any value you send is ignored.
  - `name` (string): The key to use for the field in the request.
  - `options` (array of `CustomFieldOption`): The allowed values for the field. Returned for the `provisioning_method` field only.
  - `pretty_name` (string): The display name of the field.
  - `scope` (string): Where to place the field in the request. Omitted, or an empty string, for fields that go at the root of `request_data`. `credentials` means the `credentials` object. `resources_data` means directly in the `resources_data` object. `resources_data.<module>` means a nested object in `resources_data` that follows the dot-separated path.
  - `value` (string): The current or Cortex-defined value of the field. `null` or an empty string means you must provide the value.
- `CustomFieldOption` (object): An allowed value for the field.
  - An allowed value for the field.
  - `name` (string): The value to send in the request.
  - `pretty_name` (string): The display name of the value.

## Apply a pending edit to a manually connected cloud instance

> Apply a pending edit to a cloud instance after you deploy the updated authentication template, when the template's notification doesn't reach Cortex.\
> \
> Provide a value in \`resources\_data\` for every field with \`editable: true\` and a \`resources\_data\` scope returned by \`POST /public\_api/v1/cloud\_onboarding/get\_custom\_connector\_fields\`, nested by the scope path. The provisioning method, credentials, and account details of the cloud instance don't change.\
> \
> \*\*Errors:\*\*\
> \
> \- \`400\` if a required \`resources\_data\` field is missing. The error message lists the missing fields.\
> \- \`422\` if the request has unknown fields, or the cloud instance doesn't exist or has no pending edit.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

Server: `https://api-yourfqdn`

Tag `Manual onboarding`

**POST** `/public_api/v1/cloud_onboarding/edit_custom_connector` (editCustomConnector)
Request body (application/json, required): The cloud instance ID and the values from the updated template outputs.:
- `EditCustomConnectorRequestData`
Responses:
- 200: Successful Response
  - `EditCustomConnectorResponse`
- 400: Bad Request
  - `BaseError`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `EditCustomConnectorRequestData` (object)
  - `request_data` (object, required): The cloud instance ID and the values from the updated template outputs.
    - `id` (string, required, minLength 1): The ID of the cloud instance with a pending edit.
    - `resources_data` (object): Fields with `editable: true` and a `resources_data.<module>` scope, nested by the scope path.
- `EditCustomConnectorResponse` (object)
  - `reply` (object): Empty on success.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
