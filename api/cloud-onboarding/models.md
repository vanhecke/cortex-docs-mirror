# Models
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cloud-onboarding/models, xdr-api/cloud-onboarding/models, cortex-cloud-api/cloud-onboarding/models

## The AccountItem object

Schemas:
- `AccountItem` (object): A single cloud account in the list response.
  - A single cloud account in the list response.
  - `account_name` (string)
  - `account_type` (string, enum: ACCOUNT, ORGANIZATION, MANAGEMENT_GROUP, TENANT, WORKSPACE_DOMAIN, PROJECT, ORGANIZATIONAL_UNIT): Type of the account
  - `cloud_account_id` (string): The cloud service provider account identifier
  - `created_at` (integer int64): Account creation timestamp
  - `environment` (string, enum: NONE, DEVELOPMENT, STAGING, TESTING, PRODUCTION)
  - `status` (string, enum: ENABLED, DISABLED, DELETED)

## The GetIdentifiersRequestData object

Schemas:
- `GetIdentifiersRequestData` (object)
  - `cloud_provider` (string, required, enum: GCP): The cloud service provider for which you want to list the authorization details.
  - `instance_id` (string, required): The cloud instance ID for which you want to list the authorization details.

## The GetIdentifiersResponse object

Schemas:
- `GetIdentifiersResponse` (object)
  - `reply` (object)
    - `cortex_discovery_role` (string): The Cortex discovery role identifier
    - `cortex_log_collection_role` (string): The Cortex log collection role identifier
    - `cortex_outpost_role` (string): The Cortex outpost role identifier
    - `cortex_scan_platform_role` (string): The Cortex scan platform role identifier

## The ListCloudProviderRegionsRequestData object

Schemas:
- `ListCloudProviderRegionsRequestData` (object)
  - `request_data` (object)
    - `cloud_partition` (default `COMMERCIAL`, enum: COMMERCIAL, GOV): Whether the CSP environment is `COMMERCIAL` or `GOV`: - `COMMERCIAL`: (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure. - `GOV`: Government cloud environments: AWS GovCloud, Azure Government, and GCP Assured Workloads. Requires a FedRAMP-certified Cortex tenant. Not supported for OCI, Alibaba Cloud, or IBM Cloud. GCP Assured Workloads regions use the same names as commercial GCP regions.
    - `cloud_provider` (string, enum: AWS, AZURE, GCP, OCI, ALIBABA_CLOUD, IBM_CLOUD): The cloud service provider for which you want to list the regions.

## The ListCloudProviderRegionsResponse object

Schemas:
- `ListCloudProviderRegionsResponse` (object)
  - `reply` (array of object)
    - `name` (string): Name of the CSP region.
    - `type` (string)
    - `value` (string)

## The EnableDisableInstanceRequestData object

Schemas:
- `EnableDisableInstanceRequestData` (object)
  - `request_data` (object)
    - `enable` (boolean, required): Whether to enable the cloud instances (`true`) or disable (`false`).
    - `ids` (array of string, required): List of cloud instance IDs to enable/disable/

## The EnableDisableInstancesResponse object

Schemas:
- `EnableDisableInstancesResponse` (object)
  - `reply` (object): The main payload of the response, containing operation-specific data.

## The DeleteInstanceRequestData object

Schemas:
- `DeleteInstanceRequestData` (object)
  - `request_data` (object)
    - `ids` (array of string, required): List of cloud instance IDs to delete.

## The EditOutpostRequestData object

Schemas:
- `CustomResourceTag` (object)
  - `key` (string, minLength 1): The key of the custom resource tag.
  - `value` (string): The value of the custom resource tag.
- `EditOutpostRequestData` (object)
  - `request_data` (object, required)
    - `custom_resources_tags` (array of `CustomResourceTag`, required): The key-value tags to apply to the cloud resources that Cortex creates for the outpost. Replaces the current tags.
    - `id` (string, required, minLength 1): The outpost ID to edit.
    - `regions` (array of string, minItems 1, items minLength 1): The regions in which to deploy the outpost. Replaces the current list. If omitted, the current regions are kept. Changing the regions generates an updated outpost template that you must deploy in your CSP. Get the valid values from `POST /public_api/v1/cloud_onboarding/list_regions`.

## The BaseResponse object

Schemas:
- `BaseResponse` (object)
  - `reply` (object): The main payload of the response, containing operation-specific data.

## The CreateInstanceTemplateRequestData object

[only XSIAM XDR]

Schemas:
- `AccountDetails` (object): `account_details` is required for onboarding Azure and is not used for onboarding AWS or GCP.
  - `account_details` is required for onboarding Azure and is not used for onboarding AWS or GCP.
  - `organization_id` (string, minLength 1): Azure tenant ID
- `CreateInstanceTemplateRequestData` (object)
  - `request_data` (object)
    - `account_details` (`AccountDetails`)
    - `additional_capabilities` (`InstanceAdditionalCapabilities`)
    - `cloud_partition` (enum: COMMERCIAL, GOV): Whether the CSP environment is `COMMERCIAL` or `GOV`: - `COMMERCIAL`: (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure. - `GOV`: Government cloud environments: AWS GovCloud, Azure Government, and GCP Assured Workloads. Requires a FedRAMP-certified Cortex tenant. Not supported for OCI, Alibaba Cloud, or IBM Cloud. GCP Assured Workloads regions use the same names as commercial GCP regions.
    - `cloud_provider` (string, required, enum: AWS, AZURE, GCP, OCI, ALIBABA_CLOUD, IBM_CLOUD): The cloud service provider. Valid values include: - `AWS` - `AZURE` - `GCP` - `OCI` - `ALIBABA_CLOUD` - `IBM_CLOUD` (requires IBM Cloud to be enabled on your tenant)
    - `collection_configuration` (`InstanceCollectionConfiguration`)
    - `custom_resources_tags` (array of `CustomResourceTag`, required)
    - `gcp_workspace` (object): GCP Workspace configuration (GCP only).
      - `customer_ids` (array of string)
      - `enabled` (boolean, default `false`)
    - `instance_name` (string)
    - `scan_config` (): The scan configuration for the instance. Each module block you provide sets that module's configuration; an omitted module keeps its default. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). Setting `enabled` to `false` doesn't require the capability.
      - allOf:
        - `InstanceScanConfig`
      - (): The scan configuration for the instance. Each module block you provide sets that module's configuration; an omitted module keeps its default. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). Setting `enabled` to `false` doesn't require the capability.
    - `scan_env_id` (string, minLength 1): When the scan mode is `OUTPOST`, you must include the `scan_env_id` field with the outpost ID as the value. To obtain the outpost ID, call [Get Outposts](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cloud-onboarding/outpost-management#post-public_api-v1-cloud_onboarding-get_outposts). The value of `outpost_id` in the response is the outpost ID.
    - `scan_mode` (string, required, enum: MANAGED, OUTPOST): Define the scan mode. Valid values include: - `MANAGED` (cloud scan): (Recommended) Security scanning is performed in the Cortex cloud environment. No additional setup is needed. - `OUTPOST` (outpost scan): Security scanning is performed on an outpost deployed to a dedicated cloud account owned by you. Each cloud account can host only one outpost. **Note:** Scanning with an outpost may require additional CSP permissions and may incur additional CSP costs. OCI, Alibaba Cloud, and IBM Cloud support `MANAGED` only.
    - `scope` (string, required, enum: ORGANIZATION, ACCOUNT_GROUP, ACCOUNT): Define the scope for this cloud instance. Valid values include: - `ORGANIZATION`: Use this to indicate an AWS organization, GCP organization, or Azure tenant. - `ACCOUNT_GROUP`: Use this to indicate an AWS account group, GCP folder, or Azure management group. - `ACCOUNT`: Use this to indicate an AWS account, GCP project, or Azure subscription. OCI supports `ORGANIZATION` only. Alibaba Cloud and IBM Cloud support `ACCOUNT` only.
    - `scope_modifications` (`InstanceScopeModifications`, required)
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
  - `xsiam_analytics` (boolean): Whether to enable Cortex analytics to analyze your endpoint data to develop a baseline and raise Analytics and Analytics BIOC alerts when anomalies and malicious behaviors are detected.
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

[/only]

[only CLOUD]

Schemas:
- `AccountDetails` (object): `account_details` is required for onboarding Azure and is not used for onboarding AWS or GCP.
  - `account_details` is required for onboarding Azure and is not used for onboarding AWS or GCP.
  - `organization_id` (string, minLength 1): Azure tenant ID
- `CreateInstanceTemplateRequestData` (object)
  - `request_data` (object)
    - `account_details` (`AccountDetails`)
    - `additional_capabilities` (`InstanceAdditionalCapabilities`)
    - `cloud_partition` (enum: COMMERCIAL, GOV): Whether the CSP environment is `COMMERCIAL` or `GOV`: - `COMMERCIAL`: (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure. - `GOV`: Government cloud environments: AWS GovCloud, Azure Government, and GCP Assured Workloads. Requires a FedRAMP-certified Cortex tenant. Not supported for OCI, Alibaba Cloud, or IBM Cloud. GCP Assured Workloads regions use the same names as commercial GCP regions.
    - `cloud_provider` (string, required, enum: AWS, AZURE, GCP, OCI, ALIBABA_CLOUD, IBM_CLOUD): The cloud service provider. Valid values include: - `AWS` - `AZURE` - `GCP` - `OCI` - `ALIBABA_CLOUD` - `IBM_CLOUD` (requires IBM Cloud to be enabled on your tenant)
    - `collection_configuration` (`InstanceCollectionConfiguration`)
    - `custom_resources_tags` (array of `CustomResourceTag`, required)
    - `gcp_workspace` (object): GCP Workspace configuration (GCP only).
      - `customer_ids` (array of string)
      - `enabled` (boolean, default `false`)
    - `instance_name` (string)
    - `scan_config` (): The scan configuration for the instance. Each module block you provide sets that module's configuration; an omitted module keeps its default. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). Setting `enabled` to `false` doesn't require the capability.
      - allOf:
        - `InstanceScanConfig`
      - (): The scan configuration for the instance. Each module block you provide sets that module's configuration; an omitted module keeps its default. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). Setting `enabled` to `false` doesn't require the capability.
    - `scan_env_id` (string, minLength 1): When the scan mode is `OUTPOST`, you must include the `scan_env_id` field with the outpost ID as the value. To obtain the outpost ID, call [Get all or filtered outposts](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cloud-onboarding/outpost-management#post-public_api-v1-cloud_onboarding-get_outposts). The value of `outpost_id` in the response is the outpost ID.
    - `scan_mode` (string, required, enum: MANAGED, OUTPOST): Define the scan mode. Valid values include: - `MANAGED` (cloud scan): (Recommended) Security scanning is performed in the Cortex cloud environment. No additional setup is needed. - `OUTPOST` (outpost scan): Security scanning is performed on an outpost deployed to a dedicated cloud account owned by you. Each cloud account can host only one outpost. **Note:** Scanning with an outpost may require additional CSP permissions and may incur additional CSP costs. OCI, Alibaba Cloud, and IBM Cloud support `MANAGED` only.
    - `scope` (string, required, enum: ORGANIZATION, ACCOUNT_GROUP, ACCOUNT): Define the scope for this cloud instance. Valid values include: - `ORGANIZATION`: Use this to indicate an AWS organization, GCP organization, or Azure tenant. - `ACCOUNT_GROUP`: Use this to indicate an AWS account group, GCP folder, or Azure management group. - `ACCOUNT`: Use this to indicate an AWS account, GCP project, or Azure subscription. OCI supports `ORGANIZATION` only. Alibaba Cloud and IBM Cloud support `ACCOUNT` only.
    - `scope_modifications` (`InstanceScopeModifications`, required)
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
- `InstanceAdditionalCapabilities` (object): Define which security capabilities you want to benefit from. All fields default to `false` and are optional. This field is optional when `cloud_provider` is `ALIBABA_CLOUD` or `IBM_CLOUD`; for all other providers it is required. IBM Cloud doesn't support additional security capabilities, so all values must be `false` or omitted. **Azure least-privilege deployment:** For Azure `ORGANIZATION` and `ACCOUNT_GROUP` scopes, Cortex deploys the per-subscription Azure Policy (`deployIfNotExists`), its managed identity, and the per-subscription resource group that the policy creates only when at least one of `agentless_disk_scanning`, `data_security_posture_management`, `kubernetes_security`, or `asset_discovery_key_vault` is `true`. If you select none of these, the policy, its managed identity, and the resource group aren't deployed. They are never deployed for Microsoft Entra ID-only onboarding. **Note:** Adding a security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding).
  - Define which security capabilities you want to benefit from. All fields default to `false` and are optional. This field is optional when `cloud_provider` is `ALIBABA_CLOUD` or `IBM_CLOUD`; for all other providers it is required. IBM Cloud doesn't support additional security capabilities, so all values must be `false` or omitted. **Azure least-privilege deployment:** For Azure `ORGANIZATION` and `ACCOUNT_GROUP` scopes, Cortex deploys the per-subscription Azure Policy (`deployIfNotExists`), its managed identity, and the per-subscription resource group that the policy creates only when at least one of `agentless_disk_scanning`, `data_security_posture_management`, `kubernetes_security`, or `asset_discovery_key_vault` is `true`. If you select none of these, the policy, its managed identity, and the resource group aren't deployed. They are never deployed for Microsoft Entra ID-only onboarding. **Note:** Adding a security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding).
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
- `InstanceAuditLogsConfig` (object): To maximize security coverage, include collection of logs. This may require additional cloud service provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding).
  - To maximize security coverage, include collection of logs. This may require additional cloud service provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding).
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

[/only]

## The AccountDetails object

Schemas:
- `AccountDetails` (object): `account_details` is required for onboarding Azure and is not used for onboarding AWS or GCP.
  - `account_details` is required for onboarding Azure and is not used for onboarding AWS or GCP.
  - `organization_id` (string, minLength 1): Azure tenant ID

## The CustomResourceTag object

Schemas:
- `CustomResourceTag` (object)
  - `key` (string, minLength 1): The key of the custom resource tag.
  - `value` (string): The value of the custom resource tag.

## The InstanceCollectionConfiguration object

Schemas:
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

## The InstanceAuditLogsConfig object

Schemas:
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

## The InstanceScopeModifications object

Schemas:
- `InstanceAccountsConfig` (object)
  - `account_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for AWS).
  - `compartment_ids` (array of string): The list of compartment IDs to include or exclude (for OCI).
  - `enabled` (boolean): Whether to enable (`true`) or disable (`false`) this scope modification.
  - `project_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for GCP).
  - `subscription_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for Azure).
  - `type` (string): Define whether the account IDs/project IDs/subscription IDs specified should be included in the scope or excluded from the scope. Valid values include: - `INCLUDE` - `EXCLUDE`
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

## The InstanceOUConfig object

Schemas:
- `InstanceOUConfig` (object): Configuration for filtering an organizational grouping within a cloud instance scope. Organizational groupings let you include or exclude entire subtrees of your cloud hierarchy — such as all accounts under an AWS organizational unit, all subscriptions under an Azure management group, or all projects under a GCP folder — rather than listing individual account IDs. Provide the IDs that match your cloud provider: - **AWS**: Use `organizational_unit_ids` - **Azure**: Use `management_group_ids` - **GCP**: Use `folder_ids` Only one ID list may be populated at a time. When `enabled` is `false`, no other fields should be set.
  - Configuration for filtering an organizational grouping within a cloud instance scope. Organizational groupings let you include or exclude entire subtrees of your cloud hierarchy — such as all accounts under an AWS organizational unit, all subscriptions under an Azure management group, or all projects under a GCP folder — rather than listing individual account IDs. Provide the IDs that match your cloud provider: - **AWS**: Use `organizational_unit_ids` - **Azure**: Use `management_group_ids` - **GCP**: Use `folder_ids` Only one ID list may be populated at a time. When `enabled` is `false`, no other fields should be set.
  - `enabled` (boolean, required): Whether to activate this organizational-level scope filter. When `true`, Cortex applies the `type` and the corresponding ID list to determine which organizational groupings to include or exclude. When `false`, no organizational filtering is applied and no other fields in this object should be set.
  - `folder_ids` (array of string, items minLength 1): A list of GCP folder IDs to include in or exclude from security scanning. Each folder ID must be a non-empty string (numeric GCP folder ID). All GCP projects that reside under the specified folders are affected. Use only when the cloud provider is `GCP`.
  - `management_group_ids` (array of string, items minLength 1): A list of Azure management group IDs to include in or exclude from security scanning. Each management group ID must be a non-empty string. All Azure subscriptions that belong to the specified management groups are affected. Use only when the cloud provider is `AZURE`.
  - `organizational_unit_ids` (array of string, items minLength 1): A list of AWS organizational unit (OU) IDs to include in or exclude from security scanning. Each OU ID must be a non-empty string in the format `ou-xxxx-xxxxxxxx`. All AWS accounts that are members of the specified OUs are affected. Use only when the cloud provider is `AWS`.
  - `type` (string, enum: INCLUDE, EXCLUDE): Determines how the provided ID list is applied to the scope. Required when `enabled` is `true`. Valid values include: - `INCLUDE`: Cortex scans only the organizational groupings listed in the ID list, and all accounts, subscriptions, or projects that belong to them. - `EXCLUDE`: Cortex scans all organizational groupings except those listed in the ID list.

## The InstanceAccountsConfig object

Schemas:
- `InstanceAccountsConfig` (object)
  - `account_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for AWS).
  - `compartment_ids` (array of string): The list of compartment IDs to include or exclude (for OCI).
  - `enabled` (boolean): Whether to enable (`true`) or disable (`false`) this scope modification.
  - `project_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for GCP).
  - `subscription_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for Azure).
  - `type` (string): Define whether the account IDs/project IDs/subscription IDs specified should be included in the scope or excluded from the scope. Valid values include: - `INCLUDE` - `EXCLUDE`

## The InstanceRegionsConfig object

Schemas:
- `InstanceRegionsConfig` (object)
  - `enabled` (boolean): Flag to enable or disable region configuration
  - `regions` (array of string, items minLength 1): List of regions to include or exclude
  - `type` (string): Type of region configuration (e.g., INCLUDE, EXCLUDE)

## The InstanceAdditionalCapabilities object

Schemas:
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
  - `xsiam_analytics` (boolean): Whether to enable Cortex analytics to analyze your endpoint data to develop a baseline and raise Analytics and Analytics BIOC alerts when anomalies and malicious behaviors are detected.
- `RegistryScanningOptions` (object)
  - `last_days` (integer): Number of days to scan back.
  - `type` (string): Type of registry scanning.

## The RegistryScanningOptions object

Schemas:
- `RegistryScanningOptions` (object)
  - `last_days` (integer): Number of days to scan back.
  - `type` (string): Type of registry scanning.

## The CreateInstanceResponse object

[only XSIAM XDR]

Schemas:
- `CreateInstanceResponse` (object)
  - `reply` (object): The main payload of the response, containing instance information data. It includes a link to download the template file from your tenant. If you use automated upload (only for AWS), the link will take you directly to AWS CloudFormation to create the stack. Otherwise, download the template and upload it in your CSP and follow the instructions to manually upload the template: - [AWS](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/deploy-the-authentication-template-in-aws) - [GCP](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/deploy-the-terraform-authentication-template-in-gcp) - [Azure](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/finalize-microsoft-azure-onboarding-by-executing-the-authentication-template)

[/only]

[only CLOUD]

Schemas:
- `CreateInstanceResponse` (object)
  - `reply` (object): The main payload of the response, containing instance information data. It includes a link to download the template file from your tenant. If you use automated upload (only for AWS), the link will take you directly to AWS CloudFormation to create the stack. Otherwise, download the template and upload it in your CSP and follow the instructions to manually upload the template: - [AWS](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/deploy-the-authentication-template-in-aws) - [GCP](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/deploy-the-terraform-authentication-template-in-gcp) - [Azure ARM](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/finalize-microsoft-azure-onboarding-by-executing-the-authentication-template) - [Azure CLI](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/finalize-microsoft-azure-onboarding-by-executing-the-authentication-template)

[/only]

## The EditInstanceRequestData object

[only XSIAM XDR]

Schemas:
- `CustomResourceTag` (object)
  - `key` (string, minLength 1): The key of the custom resource tag.
  - `value` (string): The value of the custom resource tag.
- `EditInstanceRequestData` (object)
  - `request_data` (object)
    - `additional_capabilities` (`InstanceAdditionalCapabilities`)
    - `cloud_provider` (string, required, enum: AWS, AZURE, GCP, OCI, ALIBABA_CLOUD, IBM_CLOUD): The cloud service provider of the instance being edited. Must match the provider used when the instance was created. Valid values include: - `AWS` - `AZURE` - `GCP` - `OCI` - `ALIBABA_CLOUD` - `IBM_CLOUD` (requires IBM Cloud to be enabled on your tenant)
    - `collection_configuration` (`InstanceCollectionConfiguration`)
    - `custom_resources_tags` (array of `CustomResourceTag`, required): A list of key-value tags applied to the cloud resources that Cortex creates in your CSP account (such as IAM roles and CloudFormation stacks). Updating these tags requires re-executing the authentication template in the CSP.
    - `edit_api_key` (boolean): IBM Cloud only. Set to `true` to issue a new API key for the cloud instance. The new key is an output of the updated template. The previous key stays valid until the next rotation. Sending this field for any other CSP returns a validation error.
    - `gcp_workspace` (object): GCP Workspace configuration. Use this to connect a Google Workspace domain to the GCP cloud instance, enabling Cortex to collect Workspace audit logs and assess Workspace security posture. Only applicable when `cloud_provider` is `GCP`.
      - `customer_ids` (array of string): A list of Google Workspace customer IDs to associate with this GCP cloud instance.
      - `enabled` (boolean, default `false`): Whether to enable Google Workspace integration for this GCP cloud instance.
    - `id` (string, required, minLength 1): The ID of the cloud instance to edit. To obtain instance IDs, use [Get Instances](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cloud-onboarding/cloud-instance-management#post-public_api-v1-cloud_onboarding-get_instances).
    - `instance_name` (string, required): The display name of the cloud instance.
    - `scan_config` (): The scan configuration for the instance. Each module block you provide replaces that module's configuration; an omitted module is left untouched. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). The capability stored on the instance isn't checked, so if you omit `additional_capabilities`, a request that sets `enabled` to `true` is rejected even when the capability is already active on the instance. Setting `enabled` to `false` doesn't require the capability.
      - allOf:
        - `InstanceScanConfig`
      - (): The scan configuration for the instance. Each module block you provide replaces that module's configuration; an omitted module is left untouched. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). The capability stored on the instance isn't checked, so if you omit `additional_capabilities`, a request that sets `enabled` to `true` is rejected even when the capability is already active on the instance. Setting `enabled` to `false` doesn't require the capability.
    - `scan_env_id` (string, required, minLength 1): The outpost ID to use for security scanning. Required even when the scan mode is `MANAGED`. Pass the current scan environment ID of the cloud instance. An empty string returns a validation error. For the `OUTPOST` scan mode, use the `scan.outpost_id` value from `POST /public_api/v1/cloud_onboarding/get_instance_details`. For the `MANAGED` scan mode, use the `outpost_id` of the outpost with `type` set to `MANAGED` for the same `cloud_provider` and `cloud_partition`. To obtain the outpost ID, call [Get Outposts](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cloud-onboarding/outpost-management#post-public_api-v1-cloud_onboarding-get_outposts). The value of `outpost_id` in the response is the outpost ID.
    - `scope_modifications` (`InstanceScopeModifications`, required)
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
  - `xsiam_analytics` (boolean): Whether to enable Cortex analytics to analyze your endpoint data to develop a baseline and raise Analytics and Analytics BIOC alerts when anomalies and malicious behaviors are detected.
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

[/only]

[only CLOUD]

Schemas:
- `CustomResourceTag` (object)
  - `key` (string, minLength 1): The key of the custom resource tag.
  - `value` (string): The value of the custom resource tag.
- `EditInstanceRequestData` (object)
  - `request_data` (object)
    - `additional_capabilities` (`InstanceAdditionalCapabilities`)
    - `cloud_provider` (string, required, enum: AWS, AZURE, GCP, OCI, ALIBABA_CLOUD, IBM_CLOUD): The cloud service provider of the instance being edited. Must match the provider used when the instance was created. Valid values include: - `AWS` - `AZURE` - `GCP` - `OCI` - `ALIBABA_CLOUD` - `IBM_CLOUD` (requires IBM Cloud to be enabled on your tenant)
    - `collection_configuration` (`InstanceCollectionConfiguration`)
    - `custom_resources_tags` (array of `CustomResourceTag`, required): A list of key-value tags applied to the cloud resources that Cortex creates in your CSP account (such as IAM roles and CloudFormation stacks). Updating these tags requires re-executing the authentication template in the CSP.
    - `edit_api_key` (boolean): IBM Cloud only. Set to `true` to issue a new API key for the cloud instance. The new key is an output of the updated template. The previous key stays valid until the next rotation. Sending this field for any other CSP returns a validation error.
    - `gcp_workspace` (object): GCP Workspace configuration. Use this to connect a Google Workspace domain to the GCP cloud instance, enabling Cortex to collect Workspace audit logs and assess Workspace security posture. Only applicable when `cloud_provider` is `GCP`.
      - `customer_ids` (array of string): A list of Google Workspace customer IDs to associate with this GCP cloud instance.
      - `enabled` (boolean, default `false`): Whether to enable Google Workspace integration for this GCP cloud instance.
    - `id` (string, required, minLength 1): The ID of the cloud instance to edit. To obtain instance IDs, use [Get all or filtered cloud instances](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cloud-onboarding/cloud-instance-management#post-public_api-v1-cloud_onboarding-get_instances).
    - `instance_name` (string, required): The display name of the cloud instance.
    - `scan_config` (): The scan configuration for the instance. Each module block you provide replaces that module's configuration; an omitted module is left untouched. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). The capability stored on the instance isn't checked, so if you omit `additional_capabilities`, a request that sets `enabled` to `true` is rejected even when the capability is already active on the instance. Setting `enabled` to `false` doesn't require the capability.
      - allOf:
        - `InstanceScanConfig`
      - (): The scan configuration for the instance. Each module block you provide replaces that module's configuration; an omitted module is left untouched. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). The capability stored on the instance isn't checked, so if you omit `additional_capabilities`, a request that sets `enabled` to `true` is rejected even when the capability is already active on the instance. Setting `enabled` to `false` doesn't require the capability.
    - `scan_env_id` (string, required, minLength 1): The outpost ID to use for security scanning. Required even when the scan mode is `MANAGED`. Pass the current scan environment ID of the cloud instance. An empty string returns a validation error. For the `OUTPOST` scan mode, use the `scan.outpost_id` value from `POST /public_api/v1/cloud_onboarding/get_instance_details`. For the `MANAGED` scan mode, use the `outpost_id` of the outpost with `type` set to `MANAGED` for the same `cloud_provider` and `cloud_partition`. To obtain the outpost ID, call [Get all or filtered outposts](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cloud-onboarding/outpost-management#post-public_api-v1-cloud_onboarding-get_outposts). The value of `outpost_id` in the response is the outpost ID.
    - `scope_modifications` (`InstanceScopeModifications`, required)
- `InstanceAccountsConfig` (object)
  - `account_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for AWS).
  - `compartment_ids` (array of string): The list of compartment IDs to include or exclude (for OCI).
  - `enabled` (boolean): Whether to enable (`true`) or disable (`false`) this scope modification.
  - `project_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for GCP).
  - `subscription_ids` (array of string, items minLength 1): The list of account IDs to include or exclude (for Azure).
  - `type` (string): Define whether the account IDs/project IDs/subscription IDs specified should be included in the scope or excluded from the scope. Valid values include: - `INCLUDE` - `EXCLUDE`
- `InstanceAdditionalCapabilities` (object): Define which security capabilities you want to benefit from. All fields default to `false` and are optional. This field is optional when `cloud_provider` is `ALIBABA_CLOUD` or `IBM_CLOUD`; for all other providers it is required. IBM Cloud doesn't support additional security capabilities, so all values must be `false` or omitted. **Azure least-privilege deployment:** For Azure `ORGANIZATION` and `ACCOUNT_GROUP` scopes, Cortex deploys the per-subscription Azure Policy (`deployIfNotExists`), its managed identity, and the per-subscription resource group that the policy creates only when at least one of `agentless_disk_scanning`, `data_security_posture_management`, `kubernetes_security`, or `asset_discovery_key_vault` is `true`. If you select none of these, the policy, its managed identity, and the resource group aren't deployed. They are never deployed for Microsoft Entra ID-only onboarding. **Note:** Adding a security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding).
  - Define which security capabilities you want to benefit from. All fields default to `false` and are optional. This field is optional when `cloud_provider` is `ALIBABA_CLOUD` or `IBM_CLOUD`; for all other providers it is required. IBM Cloud doesn't support additional security capabilities, so all values must be `false` or omitted. **Azure least-privilege deployment:** For Azure `ORGANIZATION` and `ACCOUNT_GROUP` scopes, Cortex deploys the per-subscription Azure Policy (`deployIfNotExists`), its managed identity, and the per-subscription resource group that the policy creates only when at least one of `agentless_disk_scanning`, `data_security_posture_management`, `kubernetes_security`, or `asset_discovery_key_vault` is `true`. If you select none of these, the policy, its managed identity, and the resource group aren't deployed. They are never deployed for Microsoft Entra ID-only onboarding. **Note:** Adding a security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding).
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
- `InstanceAuditLogsConfig` (object): To maximize security coverage, include collection of logs. This may require additional cloud service provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding).
  - To maximize security coverage, include collection of logs. This may require additional cloud service provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding).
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

[/only]

## The EditInstanceResponse object

Schemas:
- `EditInstanceResponse` (object)
  - `reply` (object)
    - `automated` (object)
      - `link` (string)
      - `tracking_guid` (string)
    - `manual` (object)
      - `TF/ARM` (string)

## The EnableDisableAccountRequestData object

Schemas:
- `EnableDisableAccountRequestData` (object)
  - `request_data` (object)
    - `enable` (boolean, required): Whether to enable (`true`) or disable (`false`) to specified accounts.
    - `ids` (array of string, required): List of account IDs to enable or disable.
    - `instance_id` (string, required): The cloud instance ID where the cloud accounts should be disabled.

## The EnableDisableAccountResponse object

Schemas:
- `EnableDisableAccountResponse` (object)
  - `reply` (object)

## The GetAzureApprovedTenantsResponse object

Schemas:
- `GetAzureApprovedTenantsResponse` (object)
  - `reply` (object): The main payload of the response, containing the Azure tenant ID and whether the tenant is approved.

## The CreateOutpostTemplateRequestData object

Schemas:
- `CreateOutpostTemplateRequestData` (object)
  - `request_data` (object)
    - `app_registration_mode` (string, default `cortex_managed`, enum: cortex_managed, customer_managed): Controls whether Cortex creates and manages the Azure AD app registration used by the outpost, or whether you provide your own. Only applicable when `cloud_provider` is `AZURE`. - `cortex_managed`: (Default) Cortex automatically creates and manages the Azure AD app registration required for the outpost to authenticate with Azure. - `customer_managed`: You provide an existing Azure AD app registration. Use this when your organization's security policies require you to control app registrations. When set to `customer_managed`, you must also provide `customer_app_client_id` and `customer_sp_object_id`.
    - `cloud_partition` (string, default `COMMERCIAL`, enum: COMMERCIAL, GOV): Whether the CSP environment is `COMMERCIAL` or `GOV`: - `COMMERCIAL`: (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure. - `GOV`: Government cloud environments: AWS GovCloud, Azure Government, and GCP Assured Workloads. Requires a FedRAMP-certified Cortex tenant. Not supported for OCI, Alibaba Cloud, or IBM Cloud. GCP Assured Workloads regions use the same names as commercial GCP regions.
    - `cloud_provider` (string, required, enum: AWS, AZURE, GCP, OCI): The cloud service provider for which to create the outpost template. Valid values include: - `AWS` - `AZURE` - `GCP` - `OCI`
    - `custom_resources_tags` (array of `CustomResourceTag`, required): A list of key-value tags applied to the cloud resources that Cortex creates in your CSP account as part of the outpost deployment (such as IAM roles and storage resources). These tags help you identify and manage Cortex-managed resources in your cloud environment.
    - `customer_app_client_id` (string, default ``): The client ID (application ID) of your existing Azure AD app registration to use for the outpost. Required when `app_registration_mode` is `customer_managed`. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
    - `customer_sp_object_id` (string, default ``): The object ID of the service principal associated with your Azure AD app registration. Required when `app_registration_mode` is `customer_managed`. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
    - `customer_uami_agentless_id` (string, default ``): The resource ID of your existing Azure User-Assigned Managed Identity to use for agentless disk scanning. Required when `uami_mode` is `customer_managed` and agentless disk scanning is enabled. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
    - `customer_uami_dspm_id` (string, default ``): The resource ID of your existing Azure User-Assigned Managed Identity to use for Data Security Posture Management (DSPM) scanning. Required when `uami_mode` is `customer_managed` and DSPM is enabled. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
    - `customer_uami_proxy_id` (string, default ``): The resource ID of your existing Azure User-Assigned Managed Identity to use for the outpost proxy component, which handles secure communication between the outpost and Cortex. Required when `uami_mode` is `customer_managed`. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
    - `customer_uami_registry_id` (string, default ``): The resource ID of your existing Azure User-Assigned Managed Identity to use for container registry scanning. Required when `uami_mode` is `customer_managed` and registry scanning is enabled. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
    - `customer_uami_serverless_id` (string, default ``): The resource ID of your existing Azure User-Assigned Managed Identity to use for serverless function scanning. Required when `uami_mode` is `customer_managed` and serverless scanning is enabled. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
    - `instance_name` (string, maxLength 255, default ``): An optional display name for the outpost. If not provided, Cortex auto-generates a name based on the account details. Maximum 255 characters.
    - `regions` (array of string, minItems 1, items minLength 1): The regions in which to deploy the outpost. If omitted, the outpost is deployed in all supported regions. Get the valid values from `POST /public_api/v1/cloud_onboarding/list_regions` for the same `cloud_provider` and `cloud_partition`. An empty list, duplicate regions, or invalid regions return a validation error.
    - `uami_mode` (string, default `cortex_managed`, enum: cortex_managed, customer_managed): Controls whether Cortex creates and manages the User-Assigned Managed Identities (UAMIs) used by the outpost for each security capability, or whether you provide your own. Only applicable when `cloud_provider` is `AZURE`. - `cortex_managed`: (Default) Cortex automatically creates and manages the UAMIs required for each enabled security capability. - `customer_managed`: You provide existing UAMIs for each capability. Use this when your organization requires control over managed identity assignments. When set to `customer_managed`, provide the relevant `customer_uami_*` fields for each capability you want to enable.
- `CustomResourceTag` (object)
  - `key` (string, minLength 1): The key of the custom resource tag.
  - `value` (string): The value of the custom resource tag.

## The CreateOutpostResponse object

Schemas:
- `CreateOutpostResponse` (object)
  - `reply` (object): The main payload of the response, containing a link to download the outpost template

## The GetInstanceRequestData object

Schemas:
- `GetInstanceRequestData` (object)
  - `request_data` (object)
    - `id` (string, required): The ID of the cloud instance of which you want to get the details.

## The GetInstanceDetailsResponse object

Schemas:
- `GetInstanceDetailsResponse` (object)
  - `reply` (object)
    - `additional_capabilities` (string): JSON-encoded string of the additional capabilities enabled for this cloud instance.
    - `cloud_partition` (string, enum: COMMERCIAL, GOV)
    - `cloud_provider` (string, enum: AWS, AZURE, GCP, OCI, ALIBABA_CLOUD, IBM_CLOUD): The cloud service provider.
    - `collection_configuration` (string): JSON-encoded string of the collection configuration for this cloud instance.
    - `collector` (string)
    - `id` (string)
    - `instance_name` (string)
    - `scan` (object)
      - `outpost_id` (string): The outpost ID. Only present when `scan_method` is `OUTPOST`.
      - `scan_method` (string, enum: MANAGED, OUTPOST): The scan method used.
    - `scope` (string)
    - `security_capabilities` (array of object)
      - `description` (string)
      - `disabled_reason` (string, enum: NOT_PROVISIONED, DISCOVERY_DISABLED, MODULE_SCANNING_DISABLED): Why a scan module capability is disabled. Returned only for the `ADS`, `DSPM`, `KUBERNETES_SECURITY`, and `REGISTRY` capabilities, and only when the capability is disabled for one of these reasons. When present, `status` is `2` (DISABLED). - `NOT_PROVISIONED`: The capability isn't enabled in `additional_capabilities`. - `DISCOVERY_DISABLED`: The instance is in onboard-only mode, so environment scanning is off. - `MODULE_SCANNING_DISABLED`: The capability is provisioned, but scanning is disabled for the module in the instance `scan_config` (`enabled` is `false`).
      - `name` (string)
      - `status` (integer, enum: 0, 1, 2, 3, 4): Status of the security capability. One of: `0` (CONNECTED), `1` (WARNING), `2` (DISABLED), `3` (ERROR), `4` (NA).
    - `status` (string, enum: CONNECTED, WARNING, ERROR, DISABLED, PENDING): Overall status of the cloud instance.
    - `tags` (array of object)
      - `key` (string)
      - `value` (string)
    - `upgrade_available` (boolean)

## The InstanceListItem object

[only XSIAM]

Schemas:
- `InstanceListItem` (object): A single cloud instance in the list response.
  - A single cloud instance in the list response.
  - `account_name` (string): The display name of the primary account associated with this cloud instance. For organization and organizational unit scopes, this field may be empty if no account name association is found
  - `accounts` (integer): Count of non-deleted accounts (integer, not an object)
  - `additional_capabilities` (string): JSON-encoded string of additional capabilities
  - `cloud_partition` (string, enum: COMMERCIAL, GOV)
  - `cloud_provider` (string, enum: AWS, GCP, AZURE, OCI, ALIBABA_CLOUD, IBM_CLOUD)
  - `creation_time` (integer int64): Creation timestamp in epoch milliseconds
  - `custom_resources_tags` (string): JSON-encoded string of custom resource tags
  - `instance_id` (string): Unique identifier of the cloud instance
  - `instance_name` (string): Display name of the cloud instance
  - `is_pending_changes` (integer): 0 (no pending changes) or 1 (has pending changes)
  - `outpost_id` (string): ID of the associated outpost
  - `provisioning_method` (string, enum: TF, TF_M, CF, CF_M, GCDM, ARM, BICEP_M, MANUAL)
  - `scan_mode` (string, enum: MANAGED, OUTPOST)
  - `scope` (string, enum: ORGANIZATION, ACCOUNT_GROUP, ACCOUNT)
  - `status` (string, enum: CONNECTED, WARNING, ERROR, DISABLED, PENDING)
  - `update_status` (string, enum: UP_TO_DATE, UPDATE_AVAILABLE)

[/only]

[only XDR CLOUD]

Schemas:
- `InstanceListItem` (object): A single cloud instance in the list response.
  - A single cloud instance in the list response.
  - `account_name` (string): The display name of the primary account associated with this cloud instance. For organization and organizational unit scopes, this field may be empty if no account name association is found.
  - `accounts` (integer): Count of non-deleted accounts (integer, not an object)
  - `additional_capabilities` (string): JSON-encoded string of additional capabilities
  - `cloud_partition` (string, enum: COMMERCIAL, GOV)
  - `cloud_provider` (string, enum: AWS, GCP, AZURE, OCI, ALIBABA_CLOUD, IBM_CLOUD)
  - `creation_time` (integer int64): Creation timestamp in epoch milliseconds
  - `custom_resources_tags` (string): JSON-encoded string of custom resource tags
  - `instance_id` (string): Unique identifier of the cloud instance
  - `instance_name` (string): Display name of the cloud instance
  - `is_pending_changes` (integer): 0 (no pending changes) or 1 (has pending changes)
  - `outpost_id` (string): ID of the associated outpost
  - `provisioning_method` (string, enum: TF, TF_M, CF, CF_M, GCDM, ARM, BICEP_M, MANUAL)
  - `scan_mode` (string, enum: MANAGED, OUTPOST)
  - `scope` (string, enum: ORGANIZATION, ACCOUNT_GROUP, ACCOUNT)
  - `status` (string, enum: CONNECTED, WARNING, ERROR, DISABLED, PENDING)
  - `update_status` (string, enum: UP_TO_DATE, UPDATE_AVAILABLE)

[/only]

## The ListInstancesRequestData object

Schemas:
- `AndPredicate` (object)
  - `AND` (array of `FilterCriteria`): A list of filter criteria to be combined with AND logic
- `FilterCriteria` (object)
  - `SEARCH_FIELD` (string): Specifies the field to filter by.
  - `SEARCH_TYPE` (string): Comparison operator to use with the filter.
  - `SEARCH_VALUE` (): The value to filter by.
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to filter by.
- `FilterData` (object)
  - `filter` (): Filter criteria for the results.
    - oneOf:
      - `AndPredicate`
      - `OrPredicate`
      - (object)
    - (): Filter criteria for the results.
  - `paging` (`Paging`)
  - `sort` (array of `SortCriteria`): Sorting criteria for the results
- `ListInstancesRequestData` (object)
  - `request_data` (object): Valid values for the sort field `FIELD` the filter field `SEARCH_FIELD` include: - `STATUS` - `PROVIDER` - `INSTANCE_NAME` - `SCOPE` - `SCAN_MODE` - `CREATION_TIME` - `OUTPOST_ID` - `AUTHENTICATION_METHOD` - `ID`
    - `filter_data` (`FilterData`)
- `OrPredicate` (object)
  - `OR` (array of `FilterCriteria`): A list of filter criteria to be combined with OR logic
- `Paging` (object)
  - `from` (integer, minimum 0): The starting index for pagination.
  - `to` (integer, minimum 1): The ending index for pagination.
- `SortCriteria` (object)
  - `FIELD` (string): The field to sort by.
  - `ORDER` (string, enum: ASC, DESC): Whether to sort in ascending (`ASC`) order or descending (`DESC`) order.

## The FilterData object

Schemas:
- `AndPredicate` (object)
  - `AND` (array of `FilterCriteria`): A list of filter criteria to be combined with AND logic
- `FilterCriteria` (object)
  - `SEARCH_FIELD` (string): Specifies the field to filter by.
  - `SEARCH_TYPE` (string): Comparison operator to use with the filter.
  - `SEARCH_VALUE` (): The value to filter by.
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to filter by.
- `FilterData` (object)
  - `filter` (): Filter criteria for the results.
    - oneOf:
      - `AndPredicate`
      - `OrPredicate`
      - (object)
    - (): Filter criteria for the results.
  - `paging` (`Paging`)
  - `sort` (array of `SortCriteria`): Sorting criteria for the results
- `OrPredicate` (object)
  - `OR` (array of `FilterCriteria`): A list of filter criteria to be combined with OR logic
- `Paging` (object)
  - `from` (integer, minimum 0): The starting index for pagination.
  - `to` (integer, minimum 1): The ending index for pagination.
- `SortCriteria` (object)
  - `FIELD` (string): The field to sort by.
  - `ORDER` (string, enum: ASC, DESC): Whether to sort in ascending (`ASC`) order or descending (`DESC`) order.

## The SortCriteria object

Schemas:
- `SortCriteria` (object)
  - `FIELD` (string): The field to sort by.
  - `ORDER` (string, enum: ASC, DESC): Whether to sort in ascending (`ASC`) order or descending (`DESC`) order.

## The Paging object

Schemas:
- `Paging` (object)
  - `from` (integer, minimum 0): The starting index for pagination.
  - `to` (integer, minimum 1): The ending index for pagination.

## The AndPredicate object

Schemas:
- `AndPredicate` (object)
  - `AND` (array of `FilterCriteria`): A list of filter criteria to be combined with AND logic
- `FilterCriteria` (object)
  - `SEARCH_FIELD` (string): Specifies the field to filter by.
  - `SEARCH_TYPE` (string): Comparison operator to use with the filter.
  - `SEARCH_VALUE` (): The value to filter by.
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to filter by.

## The FilterCriteria object

Schemas:
- `FilterCriteria` (object)
  - `SEARCH_FIELD` (string): Specifies the field to filter by.
  - `SEARCH_TYPE` (string): Comparison operator to use with the filter.
  - `SEARCH_VALUE` (): The value to filter by.
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to filter by.

## The OrPredicate object

Schemas:
- `FilterCriteria` (object)
  - `SEARCH_FIELD` (string): Specifies the field to filter by.
  - `SEARCH_TYPE` (string): Comparison operator to use with the filter.
  - `SEARCH_VALUE` (): The value to filter by.
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to filter by.
- `OrPredicate` (object)
  - `OR` (array of `FilterCriteria`): A list of filter criteria to be combined with OR logic

## The GetInstancesResponse object

[only XSIAM]

Schemas:
- `GetInstancesResponse` (object)
  - `reply` (object)
    - `DATA` (array of `InstanceListItem`)
    - `FILTER_COUNT` (integer)
    - `TOTAL_COUNT` (integer)
- `InstanceListItem` (object): A single cloud instance in the list response.
  - A single cloud instance in the list response.
  - `account_name` (string): The display name of the primary account associated with this cloud instance. For organization and organizational unit scopes, this field may be empty if no account name association is found
  - `accounts` (integer): Count of non-deleted accounts (integer, not an object)
  - `additional_capabilities` (string): JSON-encoded string of additional capabilities
  - `cloud_partition` (string, enum: COMMERCIAL, GOV)
  - `cloud_provider` (string, enum: AWS, GCP, AZURE, OCI, ALIBABA_CLOUD, IBM_CLOUD)
  - `creation_time` (integer int64): Creation timestamp in epoch milliseconds
  - `custom_resources_tags` (string): JSON-encoded string of custom resource tags
  - `instance_id` (string): Unique identifier of the cloud instance
  - `instance_name` (string): Display name of the cloud instance
  - `is_pending_changes` (integer): 0 (no pending changes) or 1 (has pending changes)
  - `outpost_id` (string): ID of the associated outpost
  - `provisioning_method` (string, enum: TF, TF_M, CF, CF_M, GCDM, ARM, BICEP_M, MANUAL)
  - `scan_mode` (string, enum: MANAGED, OUTPOST)
  - `scope` (string, enum: ORGANIZATION, ACCOUNT_GROUP, ACCOUNT)
  - `status` (string, enum: CONNECTED, WARNING, ERROR, DISABLED, PENDING)
  - `update_status` (string, enum: UP_TO_DATE, UPDATE_AVAILABLE)

[/only]

[only XDR CLOUD]

Schemas:
- `GetInstancesResponse` (object)
  - `reply` (object)
    - `DATA` (array of `InstanceListItem`)
    - `FILTER_COUNT` (integer)
    - `TOTAL_COUNT` (integer)
- `InstanceListItem` (object): A single cloud instance in the list response.
  - A single cloud instance in the list response.
  - `account_name` (string): The display name of the primary account associated with this cloud instance. For organization and organizational unit scopes, this field may be empty if no account name association is found.
  - `accounts` (integer): Count of non-deleted accounts (integer, not an object)
  - `additional_capabilities` (string): JSON-encoded string of additional capabilities
  - `cloud_partition` (string, enum: COMMERCIAL, GOV)
  - `cloud_provider` (string, enum: AWS, GCP, AZURE, OCI, ALIBABA_CLOUD, IBM_CLOUD)
  - `creation_time` (integer int64): Creation timestamp in epoch milliseconds
  - `custom_resources_tags` (string): JSON-encoded string of custom resource tags
  - `instance_id` (string): Unique identifier of the cloud instance
  - `instance_name` (string): Display name of the cloud instance
  - `is_pending_changes` (integer): 0 (no pending changes) or 1 (has pending changes)
  - `outpost_id` (string): ID of the associated outpost
  - `provisioning_method` (string, enum: TF, TF_M, CF, CF_M, GCDM, ARM, BICEP_M, MANUAL)
  - `scan_mode` (string, enum: MANAGED, OUTPOST)
  - `scope` (string, enum: ORGANIZATION, ACCOUNT_GROUP, ACCOUNT)
  - `status` (string, enum: CONNECTED, WARNING, ERROR, DISABLED, PENDING)
  - `update_status` (string, enum: UP_TO_DATE, UPDATE_AVAILABLE)

[/only]

## The GetAccountsRequestData object

[only XSIAM XDR]

Schemas:
- `AndPredicate` (object)
  - `AND` (array of `FilterCriteria`): A list of filter criteria to be combined with AND logic
- `FilterCriteria` (object)
  - `SEARCH_FIELD` (string): Specifies the field to filter by.
  - `SEARCH_TYPE` (string): Comparison operator to use with the filter.
  - `SEARCH_VALUE` (): The value to filter by.
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to filter by.
- `FilterData` (object)
  - `filter` (): Filter criteria for the results.
    - oneOf:
      - `AndPredicate`
      - `OrPredicate`
      - (object)
    - (): Filter criteria for the results.
  - `paging` (`Paging`)
  - `sort` (array of `SortCriteria`): Sorting criteria for the results
- `GetAccountsRequestData` (object)
  - `request_data` (object): Valid values for the filter field `SEARCH_FIELD` include: - `STATUS` - `ACCOUNT_NAME` - `CLOUD_ACCOUNT_ID` - `ENVIRONMENT` - `TYPE` - `CREATED_AT`
    - `filter_data` (`FilterData`)
    - `instance_id` (string, required): The ID of the cloud instance for which to list accounts. To obtain instance IDs, use [Get Instances](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cloud-onboarding/cloud-instance-management#post-public_api-v1-cloud_onboarding-get_instances).
- `OrPredicate` (object)
  - `OR` (array of `FilterCriteria`): A list of filter criteria to be combined with OR logic
- `Paging` (object)
  - `from` (integer, minimum 0): The starting index for pagination.
  - `to` (integer, minimum 1): The ending index for pagination.
- `SortCriteria` (object)
  - `FIELD` (string): The field to sort by.
  - `ORDER` (string, enum: ASC, DESC): Whether to sort in ascending (`ASC`) order or descending (`DESC`) order.

[/only]

[only CLOUD]

Schemas:
- `AndPredicate` (object)
  - `AND` (array of `FilterCriteria`): A list of filter criteria to be combined with AND logic
- `FilterCriteria` (object)
  - `SEARCH_FIELD` (string): Specifies the field to filter by.
  - `SEARCH_TYPE` (string): Comparison operator to use with the filter.
  - `SEARCH_VALUE` (): The value to filter by.
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to filter by.
- `FilterData` (object)
  - `filter` (): Filter criteria for the results.
    - oneOf:
      - `AndPredicate`
      - `OrPredicate`
      - (object)
    - (): Filter criteria for the results.
  - `paging` (`Paging`)
  - `sort` (array of `SortCriteria`): Sorting criteria for the results
- `GetAccountsRequestData` (object)
  - `request_data` (object): Valid values for the filter field `SEARCH_FIELD` include: - `STATUS` - `ACCOUNT_NAME` - `CLOUD_ACCOUNT_ID` - `ENVIRONMENT` - `TYPE` - `CREATED_AT`
    - `filter_data` (`FilterData`)
    - `instance_id` (string, required): The ID of the cloud instance for which to list accounts. To obtain instance IDs, use [Get all or filtered cloud instances](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cloud-onboarding/cloud-instance-management#post-public_api-v1-cloud_onboarding-get_instances).
- `OrPredicate` (object)
  - `OR` (array of `FilterCriteria`): A list of filter criteria to be combined with OR logic
- `Paging` (object)
  - `from` (integer, minimum 0): The starting index for pagination.
  - `to` (integer, minimum 1): The ending index for pagination.
- `SortCriteria` (object)
  - `FIELD` (string): The field to sort by.
  - `ORDER` (string, enum: ASC, DESC): Whether to sort in ascending (`ASC`) order or descending (`DESC`) order.

[/only]

## The GetAccountsResponse object

Schemas:
- `AccountItem` (object): A single cloud account in the list response.
  - A single cloud account in the list response.
  - `account_name` (string)
  - `account_type` (string, enum: ACCOUNT, ORGANIZATION, MANAGEMENT_GROUP, TENANT, WORKSPACE_DOMAIN, PROJECT, ORGANIZATIONAL_UNIT): Type of the account
  - `cloud_account_id` (string): The cloud service provider account identifier
  - `created_at` (integer int64): Account creation timestamp
  - `environment` (string, enum: NONE, DEVELOPMENT, STAGING, TESTING, PRODUCTION)
  - `status` (string, enum: ENABLED, DISABLED, DELETED)
- `GetAccountsResponse` (object)
  - `reply` (object)
    - `DATA` (array of `AccountItem`)
    - `FILTER_COUNT` (integer)
    - `TOTAL_COUNT` (integer)

## The BaseError object

Schemas:
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message

## The EditOutpostResponse object

Schemas:
- `EditOutpostResponse` (object)
  - `reply` (object)
    - `automated` (object)
      - `link` (string)
      - `tracking_guid` (string)
    - `manual` (object)
      - `TF/ARM` (string)

## The CreateInstanceRequestData object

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
  - `xsiam_analytics` (boolean): Whether to enable Cortex analytics to analyze your endpoint data to develop a baseline and raise Analytics and Analytics BIOC alerts when anomalies and malicious behaviors are detected.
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

## The DeleteInstanceTemplateRequestData object

Schemas:
- `DeleteInstanceTemplateRequestData` (object)
  - `request_data` (object): Request body for deleting an integration instance template. Templates are generated when you call the onboarding or edit endpoints. Deleting a template does not delete the cloud instance or any deployed CSP resources.
    - `template_id` (string, required, minLength 1): The ID of the integration instance template to delete.

## The EditManualConnectorInstanceRequestData object

Schemas:
- `CustomResourceTag` (object)
  - `key` (string, minLength 1): The key of the custom resource tag.
  - `value` (string): The value of the custom resource tag.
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
  - `xsiam_analytics` (boolean): Whether to enable Cortex analytics to analyze your endpoint data to develop a baseline and raise Analytics and Analytics BIOC alerts when anomalies and malicious behaviors are detected.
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

## The GetAccountScanConfigRequestData object

Schemas:
- `GetAccountScanConfigRequestData` (object)
  - `request_data` (object): Identifies the cloud account whose scan configuration should be retrieved. Both `account_id` and `instance_id` are required.
    - `account_id` (string, required, minLength 1): The cloud account ID whose scan configuration should be retrieved.
    - `instance_id` (string, required, minLength 1): The integration instance ID that owns the account.

## The GetAccountScanConfigResponse object

Schemas:
- `AccountScanConfigResponse` (object): The effective scan configuration of a cloud account, as returned by `POST /public_api/v1/cloud_onboarding/get_account_scan_config`. This response shape differs from the `AccountScanConfig` request body: - All four modules (`ads`, `dspm`, `kspm`, and `registry`) are always returned. - Every module includes its effective `enabled` value, including `kspm` and `registry`. For `kspm` and `registry`, `enabled` is derived from the instance capability and is read-only. - `dspm` can include `data_assets_classification_options`. - The top-level `is_overridden` flag is always returned.
  - The effective scan configuration of a cloud account, as returned by `POST /public_api/v1/cloud_onboarding/get_account_scan_config`. This response shape differs from the `AccountScanConfig` request body: - All four modules (`ads`, `dspm`, `kspm`, and `registry`) are always returned. - Every module includes its effective `enabled` value, including `kspm` and `registry`. For `kspm` and `registry`, `enabled` is derived from the instance capability and is read-only. - `dspm` can include `data_assets_classification_options`. - The top-level `is_overridden` flag is always returned.
  - `ads` (object, required): The effective Agentless Disk Scanning configuration for the account.
    - `enabled` (boolean, required): Whether Agentless Disk Scanning is active for this account.
    - `tags` (): The effective tag filter for Agentless Disk Scanning. Returned only when a tag filter is set.
      - allOf:
        - `ScanConfigTags`
      - (): The effective tag filter for Agentless Disk Scanning. Returned only when a tag filter is set.
  - `dspm` (object, required): The effective Data Security Posture Management configuration for the account.
    - `data_assets_classification_options` (): The effective data classification options. Returned only when classification options are set.
      - allOf:
        - `ScanConfigDataClassificationOptions`
      - (): The effective data classification options. Returned only when classification options are set.
    - `enabled` (boolean, required): Whether Data Security Posture Management scanning is active for this account.
  - `is_overridden` (boolean, required): `true` if the account has an override for at least one module. `false` if the account inherits the instance configuration for every module.
  - `kspm` (object, required): The effective Kubernetes Security Posture Management configuration for the account.
    - `enabled` (boolean, required): Whether Kubernetes Security Posture Management is active for this account. Derived from the instance capability. Read-only.
    - `tags` (): The effective tag filter for Kubernetes Security Posture Management. Returned only when a tag filter is set.
      - allOf:
        - `ScanConfigTags`
      - (): The effective tag filter for Kubernetes Security Posture Management. Returned only when a tag filter is set.
  - `registry` (object, required): The effective registry scanning configuration for the account.
    - `enabled` (boolean, required): Whether registry scanning is active for this account. Derived from the instance capability. Read-only.
    - `scope` (object): The effective registry scope filter. Returned only when a registry scope is set.
- `GetAccountScanConfigResponse` (object): Response containing the account's environment and its effective scan configuration.
  - Response containing the account's environment and its effective scan configuration.
  - `reply` (object): The account's environment and its effective scan configuration.
    - `environment` (string, enum: NONE, DEVELOPMENT, STAGING, TESTING, PRODUCTION): The environment type assigned to the cloud account.
    - `scan_config` (): The effective scan configuration for the account: its own per-module overrides merged over the instance configuration. All four modules are always returned, together with the top-level `is_overridden` flag.
      - allOf:
        - `AccountScanConfigResponse`
      - (): The effective scan configuration for the account: its own per-module overrides merged over the instance configuration. All four modules are always returned, together with the top-level `is_overridden` flag.
- `ScanConfigDataClassificationOptions` (object): The effective data classification options for Data Security Posture Management, keyed by data service ID. Each entry identifies the service, whether data classification is enabled for it, and how often it's scanned. You can't set this field at the instance level. To override it for cloud accounts, send the whole map in `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`.
  - (any key: object)
    - `dependent_services` (array of string): The dependent data services that are classified together with this service.
    - `enabled` (boolean): Whether data classification is enabled for the service.
    - `interval` (integer): The scan interval for the service, in hours.
    - `name` (string): The data service name.
  - (object): The effective data classification options for Data Security Posture Management, keyed by data service ID. Each entry identifies the service, whether data classification is enabled for it, and how often it's scanned. You can't set this field at the instance level. To override it for cloud accounts, send the whole map in `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`.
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

## The GetEditInstanceDetailsResponse object

Schemas:
- `GetEditInstanceDetailsResponse` (object): Response containing the current editable configuration of the integration instance and any pending (not-yet-applied) changes.
  - Response containing the current editable configuration of the integration instance and any pending (not-yet-applied) changes.
  - `reply` (object): The editable configuration of the integration instance, containing the current fields and any pending changes.
    - `fields` (object): The current editable configuration fields of the integration instance. Includes `scan_config`, the instance-level scan configuration that per-account overrides inherit from.
      - `scan_config` (): The instance-level scan configuration, reported for all four modules. This shape differs from the `scan_config` request body. See `InstanceScanConfigResponse`.
        - allOf:
          - `InstanceScanConfigResponse`
        - (): The instance-level scan configuration, reported for all four modules. This shape differs from the `scan_config` request body. See `InstanceScanConfigResponse`.
    - `pending_changes` (object): Pending (not-yet-applied) configuration changes for the integration instance.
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

## The GetManualConnectorIdentifiersRequestData object

Schemas:
- `AccountDetails` (object): `account_details` is required for onboarding Azure and is not used for onboarding AWS or GCP.
  - `account_details` is required for onboarding Azure and is not used for onboarding AWS or GCP.
  - `organization_id` (string, minLength 1): Azure tenant ID
- `CustomResourceTag` (object)
  - `key` (string, minLength 1): The key of the custom resource tag.
  - `value` (string): The value of the custom resource tag.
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
  - `xsiam_analytics` (boolean): Whether to enable Cortex analytics to analyze your endpoint data to develop a baseline and raise Analytics and Analytics BIOC alerts when anomalies and malicious behaviors are detected.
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

## The GetManualConnectorIdentifiersResponse object

Schemas:
- `GetManualConnectorIdentifiersResponse` (object): Response containing the generated identifiers file. The `reply` object has two sections: - `identifiers`: Cortex-generated values to use when you create the CSP resources. The keys depend on the CSP and on the capabilities and audit log settings in the request. For AWS, `identifiers` can include: - `OutpostRoleArn`: The Cortex principal to trust in the Cortex Platform role. Always returned. - `ScannerRoleArn`: The Cortex principals to trust in the scanner role. Returned when registry scanning, serverless scanning, or data security posture management is enabled. - `OutpostAccountId` and `KmsAccountADS`: Returned when agentless disk scanning is enabled. - `MTKmsAccountDSPM`: Returned when data security posture management is enabled. - `Audience` and `CollectorServiceAccountId`: The federated audience and Cortex collector service account to use in the trust policy of the CloudTrail read role. Returned when audit logs are enabled. For GCP, `identifiers` contains the Cortex service account emails to grant roles to: `outpost_service_account_mail` (always returned), `saas_collector_service_account_mail` (when audit logs are enabled), and `dspm_scanner_service_account_email`, `registry_scanner_service_account_email`, and `serverless_scanner_service_account_email` (when the matching capability is enabled). The response doesn't include an external ID or the names of the roles and buckets to create. You choose those values. - `manual_details`: The fields to fill in and send to `create_instance`. Every value is returned as an empty string. The fields depend on the CSP, the scope, and the capabilities and audit log settings in the request: - **AWS:** `organization_id`, `account_id`, `account_name`, `role_arn`, and `external_id` are always returned. `account_group` is added for `ACCOUNT_GROUP` scope; `outpost_scanner_role_arn` when registry scanning, serverless scanning, or data security posture management is enabled; `cloudtrail_role` and `sqs_url` when audit logs are enabled; and `logging_account_id` for AWS Control Tower with your own CloudTrail bucket. - **Azure:** `tenant_id` is always returned. `subscription_id` is added for `ACCOUNT` scope and `management_group_id` for `ACCOUNT_GROUP` scope; `resource_group_name` and `resource_group_location` when agentless disk scanning or data security posture management is enabled; `ads_image_gallery_resource_id` when agentless disk scanning is enabled; and `eventhub_name`, `eventhub_resource_group_name`, `eventhub_namespace`, `azure_audit_eventhub_consumer_group_name`, `storage_account_name`, and `eventhub_audit_client_id` when audit logs are enabled. - **GCP:** `organization_id`, `account_id` (the project ID), and `service_account_email` are always returned. `account_group` is added for `ACCOUNT_GROUP` scope; `outpost_scanner_service_account_email` when registry scanning, serverless scanning, or data security posture management is enabled; and `audit_service_account_email` and `audit_pubsub_subscription_id` when audit logs are enabled.
  - Response containing the generated identifiers file. The `reply` object has two sections: - `identifiers`: Cortex-generated values to use when you create the CSP resources. The keys depend on the CSP and on the capabilities and audit log settings in the request. For AWS, `identifiers` can include: - `OutpostRoleArn`: The Cortex principal to trust in the Cortex Platform role. Always returned. - `ScannerRoleArn`: The Cortex principals to trust in the scanner role. Returned when registry scanning, serverless scanning, or data security posture management is enabled. - `OutpostAccountId` and `KmsAccountADS`: Returned when agentless disk scanning is enabled. - `MTKmsAccountDSPM`: Returned when data security posture management is enabled. - `Audience` and `CollectorServiceAccountId`: The federated audience and Cortex collector service account to use in the trust policy of the CloudTrail read role. Returned when audit logs are enabled. For GCP, `identifiers` contains the Cortex service account emails to grant roles to: `outpost_service_account_mail` (always returned), `saas_collector_service_account_mail` (when audit logs are enabled), and `dspm_scanner_service_account_email`, `registry_scanner_service_account_email`, and `serverless_scanner_service_account_email` (when the matching capability is enabled). The response doesn't include an external ID or the names of the roles and buckets to create. You choose those values. - `manual_details`: The fields to fill in and send to `create_instance`. Every value is returned as an empty string. The fields depend on the CSP, the scope, and the capabilities and audit log settings in the request: - **AWS:** `organization_id`, `account_id`, `account_name`, `role_arn`, and `external_id` are always returned. `account_group` is added for `ACCOUNT_GROUP` scope; `outpost_scanner_role_arn` when registry scanning, serverless scanning, or data security posture management is enabled; `cloudtrail_role` and `sqs_url` when audit logs are enabled; and `logging_account_id` for AWS Control Tower with your own CloudTrail bucket. - **Azure:** `tenant_id` is always returned. `subscription_id` is added for `ACCOUNT` scope and `management_group_id` for `ACCOUNT_GROUP` scope; `resource_group_name` and `resource_group_location` when agentless disk scanning or data security posture management is enabled; `ads_image_gallery_resource_id` when agentless disk scanning is enabled; and `eventhub_name`, `eventhub_resource_group_name`, `eventhub_namespace`, `azure_audit_eventhub_consumer_group_name`, `storage_account_name`, and `eventhub_audit_client_id` when audit logs are enabled. - **GCP:** `organization_id`, `account_id` (the project ID), and `service_account_email` are always returned. `account_group` is added for `ACCOUNT_GROUP` scope; `outpost_scanner_service_account_email` when registry scanning, serverless scanning, or data security posture management is enabled; and `audit_service_account_email` and `audit_pubsub_subscription_id` when audit logs are enabled.
  - `reply` (object): The generated identifiers file.
    - `identifiers` (object): Cortex-generated values to use when you create the CSP resources. The keys depend on the CSP and on the capabilities and audit log settings in the request.
    - `manual_details` (object): The fields to fill in with values from your CSP environment and send to `create_instance`. Every value is returned as an empty string.
      - (any key: string)

## The GetRelevantAdditionalCapabilitiesRequestData object

Schemas:
- `GetRelevantAdditionalCapabilitiesRequestData` (object)
  - `request_data` (object): Parameters that define the connector configuration to resolve capabilities for. The returned capability list is filtered by your tenant's license and the CSP/partition/scope combination.
    - `cloud_partition` (string, default `COMMERCIAL`, enum: COMMERCIAL, GOV): The cloud partition. Defaults to COMMERCIAL. `GOV` is supported for AWS, Azure, and GCP (Assured Workloads) on FedRAMP-certified tenants only.
    - `cloud_provider` (string, required, enum: AWS, GCP, AZURE, OCI, ALIBABA_CLOUD, IBM_CLOUD): The cloud service provider.
    - `scope` (string, required, enum: ORGANIZATION, ACCOUNT_GROUP, ACCOUNT): The connector scope.

## The GetRelevantAdditionalCapabilitiesResponse object

Schemas:
- `GetRelevantAdditionalCapabilitiesResponse` (object)
  - `reply` (object): The available additional capabilities and collection-configuration keys for the given provider/scope, based on the tenant's license.
    - `additional_capabilities` (array of string): List of available capability keys.
    - `collection_configuration` (array of string): List of available collection-configuration keys (for example audit_logs). Omitted when none are available.

## The ManualUpdateAndResolveRequestData object

Schemas:
- `ManualUpdateAndResolveRequestData` (object)
  - `request_data` (object): Identifies the manually-onboarded connector to mark as updated/resolved. Call this after re-deploying the updated authentication template in your CSP.
    - `instance_id` (string, required, minLength 32, maxLength 32): The connector GUID. Must be exactly 32 characters.

## The ScanConfigTagEntry object

Schemas:
- `ScanConfigTagEntry` (object): A single key/value tag used by a tag-based scan filter.
  - A single key/value tag used by a tag-based scan filter.
  - `deletable` (boolean): Whether this tag entry can be removed.
  - `key` (string, required, minLength 1): The tag key.
  - `value` (string, required): The tag value.

## The ScanConfigTags object

Schemas:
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

## The ScanConfigRegions object

Schemas:
- `ScanConfigRegions` (object): A region-based scan filter. When `enabled` is `true`, `type` is required and each value must be a valid region for the cloud service provider.
  - A region-based scan filter. When `enabled` is `true`, `type` is required and each value must be a valid region for the cloud service provider.
  - `enabled` (boolean, required): Whether the region filter is active.
  - `type` (string, enum: INCLUDE, EXCLUDE): Whether the listed regions are included in or excluded from scanning. Required when `enabled` is `true`.
  - `values` (array of string, items minLength 1): The region identifiers to match. Each value is validated against the region list of the cloud service provider and partition.

## The ScanConfigEntitiesScope object

Schemas:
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

## The ScanConfigDataClassificationOptions object

Schemas:
- `ScanConfigDataClassificationOptions` (object): The effective data classification options for Data Security Posture Management, keyed by data service ID. Each entry identifies the service, whether data classification is enabled for it, and how often it's scanned. You can't set this field at the instance level. To override it for cloud accounts, send the whole map in `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`.
  - (any key: object)
    - `dependent_services` (array of string): The dependent data services that are classified together with this service.
    - `enabled` (boolean): Whether data classification is enabled for the service.
    - `interval` (integer): The scan interval for the service, in hours.
    - `name` (string): The data service name.
  - (object): The effective data classification options for Data Security Posture Management, keyed by data service ID. Each entry identifies the service, whether data classification is enabled for it, and how often it's scanned. You can't set this field at the instance level. To override it for cloud accounts, send the whole map in `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`.

## The AccountScanConfigDataClassificationOptions object

Schemas:
- `AccountScanConfigDataClassificationOptions` (object): The Data Security Posture Management data classification options to apply to a cloud account, keyed by data service ID. Service IDs vary by cloud provider and instance. The whole map is replaced. Follow these rules: - List exactly the data services in the instance default. A missing or extra service returns HTTP 400. - Give each service the same `name` as in the instance default. - If the instance has no default classification map, this field is rejected with HTTP 400. To build the map, call `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, take `scan_config.dspm.data_assets_classification_options` as is, change only the values you need, and send the whole map back. The example is for an instance whose default map has only `MYSQL` and `S3_BUCKET`.
  - (any key: object)
    - `dependent_services` (array of string): Optional. The dependent data services to classify together with this service. Each value must come from this service's `dependent_services` list in the instance default.
    - `enabled` (boolean, required): Whether data classification is enabled for the service.
    - `interval` (integer, required, minimum 1): The scan interval for the service, in hours.
    - `name` (string, required): The data service name. Must match the name of this service in the instance default.
  - (object): The Data Security Posture Management data classification options to apply to a cloud account, keyed by data service ID. Service IDs vary by cloud provider and instance. The whole map is replaced. Follow these rules: - List exactly the data services in the instance default. A missing or extra service returns HTTP 400. - Give each service the same `name` as in the instance default. - If the instance has no default classification map, this field is rejected with HTTP 400. To build the map, call `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, take `scan_config.dspm.data_assets_classification_options` as is, change only the values you need, and send the whole map back. The example is for an instance whose default map has only `MYSQL` and `S3_BUCKET`.

## The ScanConfigRegionsResponse object

Schemas:
- `ScanConfigRegionsResponse` (object): The region filter for Data Security Posture Management. This object is always returned. When no region filter is set, it defaults to `{"type": "EXCLUDE", "values": []}` with no `enabled` key, which means no regions are excluded.
  - The region filter for Data Security Posture Management. This object is always returned. When no region filter is set, it defaults to `{"type": "EXCLUDE", "values": []}` with no `enabled` key, which means no regions are excluded.
  - `enabled` (boolean): Whether the region filter is active. Omitted when no region filter is set.
  - `type` (string, enum: INCLUDE, EXCLUDE): Whether the listed regions are included in or excluded from scanning.
  - `values` (array of string): The region identifiers to match.

## The InstanceScanConfig object

Schemas:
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

## The InstanceScanConfigResponse object

Schemas:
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

## The AccountScanConfig object

Schemas:
- `AccountScanConfig` (object): Per-account scan configuration. Each module block you provide fully replaces that account's override for that module; an omitted module is left untouched. Only `ads` and `dspm` accept an `enabled` flag. The `kspm` and `registry` modules carry no `enabled` flag — their activation is derived from the instance capability. The `entities_scope` and `regions` dimensions are instance-level only and cannot be set per account. An account value is stored as an override only when it differs from the instance configuration. Sending the same `enabled`, `tags`, or `scope` value as the instance leaves the account inheriting from the instance. Setting `enabled` to `false` excludes an account that the instance includes, but setting `enabled` to `true` doesn't include an account that the instance `entities_scope` excludes. The `dspm.data_assets_classification_options` map is stored as an account override only when it differs from the instance default. If it matches the instance default, or differs only in `dependent_services`, the account keeps inheriting the instance map. This schema describes the request body. For the shape returned by `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, see `AccountScanConfigResponse`.
  - Per-account scan configuration. Each module block you provide fully replaces that account's override for that module; an omitted module is left untouched. Only `ads` and `dspm` accept an `enabled` flag. The `kspm` and `registry` modules carry no `enabled` flag — their activation is derived from the instance capability. The `entities_scope` and `regions` dimensions are instance-level only and cannot be set per account. An account value is stored as an override only when it differs from the instance configuration. Sending the same `enabled`, `tags`, or `scope` value as the instance leaves the account inheriting from the instance. Setting `enabled` to `false` excludes an account that the instance includes, but setting `enabled` to `true` doesn't include an account that the instance `entities_scope` excludes. The `dspm.data_assets_classification_options` map is stored as an account override only when it differs from the instance default. If it matches the instance default, or differs only in `dependent_services`, the account keeps inheriting the instance map. This schema describes the request body. For the shape returned by `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, see `AccountScanConfigResponse`.
  - `ads` (object): Agentless Disk Scanning configuration for the account.
    - `enabled` (boolean, required): Whether Agentless Disk Scanning is active for this account. Required when the `ads` block is provided. Enabling requires the `agentless_disk_scanning` capability to be active on the instance.
    - `tags` (): Narrows which hosts Agentless Disk Scanning scans for this account, using tag rules.
      - allOf:
        - `ScanConfigTags`
      - (): Narrows which hosts Agentless Disk Scanning scans for this account, using tag rules.
  - `dspm` (object): Data Security Posture Management configuration for the account.
    - `data_assets_classification_options` (): Enables or disables data classification per data service for this account. Replaces the account's whole classification map. If you send the `dspm` block without this field, the account inherits the instance default classification map.
      - allOf:
        - `AccountScanConfigDataClassificationOptions`
      - (): Enables or disables data classification per data service for this account. Replaces the account's whole classification map. If you send the `dspm` block without this field, the account inherits the instance default classification map.
    - `enabled` (boolean, required): Whether Data Security Posture Management scanning is active for this account. Required when the `dspm` block is provided. Enabling requires the `data_security_posture_management` capability to be active on the instance.
  - `kspm` (object): Kubernetes Security Posture Management configuration for the account. Activation is derived from the instance capability, so this module carries no `enabled` flag.
    - `tags` (): Narrows which resources Kubernetes Security Posture Management scans for this account, using tag rules.
      - allOf:
        - `ScanConfigTags`
      - (): Narrows which resources Kubernetes Security Posture Management scans for this account, using tag rules.
  - `registry` (object): Registry scanning configuration for the account. Activation is derived from the instance capability, so this module carries no `enabled` flag.
    - `scope` (object): Narrows which registries are scanned for this account.
      - `enabled` (boolean, required): Whether the registry scope filter is active.
      - `filter_data` (array of object): The registry filter definitions to apply.
- `AccountScanConfigDataClassificationOptions` (object): The Data Security Posture Management data classification options to apply to a cloud account, keyed by data service ID. Service IDs vary by cloud provider and instance. The whole map is replaced. Follow these rules: - List exactly the data services in the instance default. A missing or extra service returns HTTP 400. - Give each service the same `name` as in the instance default. - If the instance has no default classification map, this field is rejected with HTTP 400. To build the map, call `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, take `scan_config.dspm.data_assets_classification_options` as is, change only the values you need, and send the whole map back. The example is for an instance whose default map has only `MYSQL` and `S3_BUCKET`.
  - (any key: object)
    - `dependent_services` (array of string): Optional. The dependent data services to classify together with this service. Each value must come from this service's `dependent_services` list in the instance default.
    - `enabled` (boolean, required): Whether data classification is enabled for the service.
    - `interval` (integer, required, minimum 1): The scan interval for the service, in hours.
    - `name` (string, required): The data service name. Must match the name of this service in the instance default.
  - (object): The Data Security Posture Management data classification options to apply to a cloud account, keyed by data service ID. Service IDs vary by cloud provider and instance. The whole map is replaced. Follow these rules: - List exactly the data services in the instance default. A missing or extra service returns HTTP 400. - Give each service the same `name` as in the instance default. - If the instance has no default classification map, this field is rejected with HTTP 400. To build the map, call `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, take `scan_config.dspm.data_assets_classification_options` as is, change only the values you need, and send the whole map back. The example is for an instance whose default map has only `MYSQL` and `S3_BUCKET`.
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

## The AccountScanConfigResponse object

Schemas:
- `AccountScanConfigResponse` (object): The effective scan configuration of a cloud account, as returned by `POST /public_api/v1/cloud_onboarding/get_account_scan_config`. This response shape differs from the `AccountScanConfig` request body: - All four modules (`ads`, `dspm`, `kspm`, and `registry`) are always returned. - Every module includes its effective `enabled` value, including `kspm` and `registry`. For `kspm` and `registry`, `enabled` is derived from the instance capability and is read-only. - `dspm` can include `data_assets_classification_options`. - The top-level `is_overridden` flag is always returned.
  - The effective scan configuration of a cloud account, as returned by `POST /public_api/v1/cloud_onboarding/get_account_scan_config`. This response shape differs from the `AccountScanConfig` request body: - All four modules (`ads`, `dspm`, `kspm`, and `registry`) are always returned. - Every module includes its effective `enabled` value, including `kspm` and `registry`. For `kspm` and `registry`, `enabled` is derived from the instance capability and is read-only. - `dspm` can include `data_assets_classification_options`. - The top-level `is_overridden` flag is always returned.
  - `ads` (object, required): The effective Agentless Disk Scanning configuration for the account.
    - `enabled` (boolean, required): Whether Agentless Disk Scanning is active for this account.
    - `tags` (): The effective tag filter for Agentless Disk Scanning. Returned only when a tag filter is set.
      - allOf:
        - `ScanConfigTags`
      - (): The effective tag filter for Agentless Disk Scanning. Returned only when a tag filter is set.
  - `dspm` (object, required): The effective Data Security Posture Management configuration for the account.
    - `data_assets_classification_options` (): The effective data classification options. Returned only when classification options are set.
      - allOf:
        - `ScanConfigDataClassificationOptions`
      - (): The effective data classification options. Returned only when classification options are set.
    - `enabled` (boolean, required): Whether Data Security Posture Management scanning is active for this account.
  - `is_overridden` (boolean, required): `true` if the account has an override for at least one module. `false` if the account inherits the instance configuration for every module.
  - `kspm` (object, required): The effective Kubernetes Security Posture Management configuration for the account.
    - `enabled` (boolean, required): Whether Kubernetes Security Posture Management is active for this account. Derived from the instance capability. Read-only.
    - `tags` (): The effective tag filter for Kubernetes Security Posture Management. Returned only when a tag filter is set.
      - allOf:
        - `ScanConfigTags`
      - (): The effective tag filter for Kubernetes Security Posture Management. Returned only when a tag filter is set.
  - `registry` (object, required): The effective registry scanning configuration for the account.
    - `enabled` (boolean, required): Whether registry scanning is active for this account. Derived from the instance capability. Read-only.
    - `scope` (object): The effective registry scope filter. Returned only when a registry scope is set.
- `ScanConfigDataClassificationOptions` (object): The effective data classification options for Data Security Posture Management, keyed by data service ID. Each entry identifies the service, whether data classification is enabled for it, and how often it's scanned. You can't set this field at the instance level. To override it for cloud accounts, send the whole map in `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`.
  - (any key: object)
    - `dependent_services` (array of string): The dependent data services that are classified together with this service.
    - `enabled` (boolean): Whether data classification is enabled for the service.
    - `interval` (integer): The scan interval for the service, in hours.
    - `name` (string): The data service name.
  - (object): The effective data classification options for Data Security Posture Management, keyed by data service ID. Each entry identifies the service, whether data classification is enabled for it, and how often it's scanned. You can't set this field at the instance level. To override it for cloud accounts, send the whole map in `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config`.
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

## The BulkSetAccountScanConfigRequestData object

Schemas:
- `AccountScanConfig` (object): Per-account scan configuration. Each module block you provide fully replaces that account's override for that module; an omitted module is left untouched. Only `ads` and `dspm` accept an `enabled` flag. The `kspm` and `registry` modules carry no `enabled` flag — their activation is derived from the instance capability. The `entities_scope` and `regions` dimensions are instance-level only and cannot be set per account. An account value is stored as an override only when it differs from the instance configuration. Sending the same `enabled`, `tags`, or `scope` value as the instance leaves the account inheriting from the instance. Setting `enabled` to `false` excludes an account that the instance includes, but setting `enabled` to `true` doesn't include an account that the instance `entities_scope` excludes. The `dspm.data_assets_classification_options` map is stored as an account override only when it differs from the instance default. If it matches the instance default, or differs only in `dependent_services`, the account keeps inheriting the instance map. This schema describes the request body. For the shape returned by `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, see `AccountScanConfigResponse`.
  - Per-account scan configuration. Each module block you provide fully replaces that account's override for that module; an omitted module is left untouched. Only `ads` and `dspm` accept an `enabled` flag. The `kspm` and `registry` modules carry no `enabled` flag — their activation is derived from the instance capability. The `entities_scope` and `regions` dimensions are instance-level only and cannot be set per account. An account value is stored as an override only when it differs from the instance configuration. Sending the same `enabled`, `tags`, or `scope` value as the instance leaves the account inheriting from the instance. Setting `enabled` to `false` excludes an account that the instance includes, but setting `enabled` to `true` doesn't include an account that the instance `entities_scope` excludes. The `dspm.data_assets_classification_options` map is stored as an account override only when it differs from the instance default. If it matches the instance default, or differs only in `dependent_services`, the account keeps inheriting the instance map. This schema describes the request body. For the shape returned by `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, see `AccountScanConfigResponse`.
  - `ads` (object): Agentless Disk Scanning configuration for the account.
    - `enabled` (boolean, required): Whether Agentless Disk Scanning is active for this account. Required when the `ads` block is provided. Enabling requires the `agentless_disk_scanning` capability to be active on the instance.
    - `tags` (): Narrows which hosts Agentless Disk Scanning scans for this account, using tag rules.
      - allOf:
        - `ScanConfigTags`
      - (): Narrows which hosts Agentless Disk Scanning scans for this account, using tag rules.
  - `dspm` (object): Data Security Posture Management configuration for the account.
    - `data_assets_classification_options` (): Enables or disables data classification per data service for this account. Replaces the account's whole classification map. If you send the `dspm` block without this field, the account inherits the instance default classification map.
      - allOf:
        - `AccountScanConfigDataClassificationOptions`
      - (): Enables or disables data classification per data service for this account. Replaces the account's whole classification map. If you send the `dspm` block without this field, the account inherits the instance default classification map.
    - `enabled` (boolean, required): Whether Data Security Posture Management scanning is active for this account. Required when the `dspm` block is provided. Enabling requires the `data_security_posture_management` capability to be active on the instance.
  - `kspm` (object): Kubernetes Security Posture Management configuration for the account. Activation is derived from the instance capability, so this module carries no `enabled` flag.
    - `tags` (): Narrows which resources Kubernetes Security Posture Management scans for this account, using tag rules.
      - allOf:
        - `ScanConfigTags`
      - (): Narrows which resources Kubernetes Security Posture Management scans for this account, using tag rules.
  - `registry` (object): Registry scanning configuration for the account. Activation is derived from the instance capability, so this module carries no `enabled` flag.
    - `scope` (object): Narrows which registries are scanned for this account.
      - `enabled` (boolean, required): Whether the registry scope filter is active.
      - `filter_data` (array of object): The registry filter definitions to apply.
- `AccountScanConfigDataClassificationOptions` (object): The Data Security Posture Management data classification options to apply to a cloud account, keyed by data service ID. Service IDs vary by cloud provider and instance. The whole map is replaced. Follow these rules: - List exactly the data services in the instance default. A missing or extra service returns HTTP 400. - Give each service the same `name` as in the instance default. - If the instance has no default classification map, this field is rejected with HTTP 400. To build the map, call `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, take `scan_config.dspm.data_assets_classification_options` as is, change only the values you need, and send the whole map back. The example is for an instance whose default map has only `MYSQL` and `S3_BUCKET`.
  - (any key: object)
    - `dependent_services` (array of string): Optional. The dependent data services to classify together with this service. Each value must come from this service's `dependent_services` list in the instance default.
    - `enabled` (boolean, required): Whether data classification is enabled for the service.
    - `interval` (integer, required, minimum 1): The scan interval for the service, in hours.
    - `name` (string, required): The data service name. Must match the name of this service in the instance default.
  - (object): The Data Security Posture Management data classification options to apply to a cloud account, keyed by data service ID. Service IDs vary by cloud provider and instance. The whole map is replaced. Follow these rules: - List exactly the data services in the instance default. A missing or extra service returns HTTP 400. - Give each service the same `name` as in the instance default. - If the instance has no default classification map, this field is rejected with HTTP 400. To build the map, call `POST /public_api/v1/cloud_onboarding/get_account_scan_config`, take `scan_config.dspm.data_assets_classification_options` as is, change only the values you need, and send the whole map back. The example is for an instance whose default map has only `MYSQL` and `S3_BUCKET`.
- `BulkSetAccountScanConfigRequestData` (object)
  - `request_data` (object): The accounts to update and the scan configuration to apply to all of them. The operation is all-or-nothing.
    - `account_ids` (array of string, required, minItems 1, maxItems 500, items minLength 1, items pattern `\S`): The cloud account IDs to update. Must be non-empty and contain at most 500 IDs. Duplicates are removed before processing. Blank or whitespace-only IDs are rejected.
    - `instance_id` (string, required, minLength 1): The integration instance ID that owns the accounts.
    - `scan_config` (required): The scan configuration to apply to every listed account.
      - allOf:
        - `AccountScanConfig`
      - (): The scan configuration to apply to every listed account.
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

## The BulkClearAccountScanConfigRequestData object

Schemas:
- `BulkClearAccountScanConfigRequestData` (object)
  - `request_data` (object): The accounts whose scan configuration overrides should be cleared so that they inherit the instance default. The operation is all-or-nothing.
    - `account_ids` (array of string, required, minItems 1, maxItems 500, items minLength 1, items pattern `\S`): The cloud account IDs to clear. Must be non-empty and contain at most 500 IDs. Duplicates are removed before processing. Blank or whitespace-only IDs are rejected.
    - `instance_id` (string, required, minLength 1): The integration instance ID that owns the accounts.

## The BulkAccountScanConfigResponse object

Schemas:
- `BulkAccountScanConfigResponse` (object): Response returned when the bulk scan configuration operation succeeds for every listed account.
  - Response returned when the bulk scan configuration operation succeeds for every listed account.
  - `reply` (object): The main payload of the response, containing operation-specific data.

## The GetCustomTemplateFieldsRequestData object

Schemas:
- `GetCustomTemplateFieldsRequestData` (object)
  - `request_data` (object, required): Identifies the pending cloud instance whose template fields to return.
    - `template_id` (string, required, minLength 32, maxLength 32): The ID of the pending cloud instance (template) created by `create_instance_template`. Must be exactly 32 characters.

## The CustomFieldOption object

Schemas:
- `CustomFieldOption` (object): An allowed value for the field.
  - An allowed value for the field.
  - `name` (string): The value to send in the request.
  - `pretty_name` (string): The display name of the value.

## The CustomField object

Schemas:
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

## The CustomFieldsResponse object

Schemas:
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
- `CustomFieldsResponse` (object)
  - `reply` (object)
    - `fields` (array of `CustomField`): The fields set by the authentication template, ordered by placement in the request: `provisioning_method`, root account fields, `credentials`, and then `resources_data` modules.

## The CreateCustomConnectorRequestData object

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

## The CreateCustomConnectorResponse object

Schemas:
- `CreateCustomConnectorResponse` (object)
  - `reply` (object)
    - `id` (string): The ID of the new cloud instance.

## The GetCustomConnectorFieldsRequestData object

Schemas:
- `GetCustomConnectorFieldsRequestData` (object)
  - `request_data` (object, required): Identifies the cloud instance whose pending edit fields to return.
    - `id` (string, required, minLength 1): The ID of the cloud instance with a pending edit.

## The EditCustomConnectorRequestData object

Schemas:
- `EditCustomConnectorRequestData` (object)
  - `request_data` (object, required): The cloud instance ID and the values from the updated template outputs.
    - `id` (string, required, minLength 1): The ID of the cloud instance with a pending edit.
    - `resources_data` (object): Fields with `editable: true` and a `resources_data.<module>` scope, nested by the scope path.

## The EditCustomConnectorResponse object

Schemas:
- `EditCustomConnectorResponse` (object)
  - `reply` (object): Empty on success.
