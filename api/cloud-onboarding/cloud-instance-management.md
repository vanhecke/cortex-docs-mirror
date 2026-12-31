# Cloud Instance Management
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cloud-onboarding/cloud-instance-management, xdr-api/cloud-onboarding/cloud-instance-management, cortex-cloud-api/cloud-onboarding/cloud-instance-management

[only XSIAM XDR]

These APIs enable you to create a cloud instance in pending state and provide a link to download the authentication template to be executed in your CSP. You can get details on the cloud instances currently in Cortex and you can enable, disable, or delete them. You can also edit the cloud instance configuration.

[/only]

[only CLOUD]

APIs for creating, editing, enabling, disabling, and deleting cloud integration instances.

[/only]

## Create a cloud onboarding integration template

> Create a template to facilitate the seamless setup of CSP data in Cortex.\
> Define the scope and specify the scan mode. For full control of the setup, you can use the advanced settings. Based on the onboarding settings, Cortex generates an authentication template to establish trust to the CSP and grant permissions to Cortex. Cortex creates an instance in \*pending\* state.\
> The API returns a link to download the template from the Cortex tenant.\
> \
> \*\*Note:\*\* If the template execution in the CSP fails, there is currently no manual execution of the template by API. You must perform manual execution in the UI.\
> \
> For scope modifications, the parameters are CSP-specific. For AWS, Alibaba Cloud, and IBM Cloud, use \`accounts\`, for GCP, use \`projects\`, for Azure, use \`subscriptions\`, and for OCI, use \`compartments\`.\
> \
> \*\*CSP-specific requirements:\*\*\
> \
> \- \`collection\_configuration\` is required for AWS, Azure, GCP, and OCI. Don't provide it for Alibaba Cloud or IBM Cloud.\
> \- \`additional\_capabilities\` is required for AWS, Azure, GCP, and OCI, and optional for Alibaba Cloud and IBM Cloud.\
> \- \*\*IBM Cloud:\*\* Supports the \`ACCOUNT\` scope and \`MANAGED\` scan mode only, with no additional security capabilities. The IBM Cloud Terraform template doesn't send its outputs back to Cortex. After you deploy it, complete onboarding with \`POST /public\_api/v1/cloud\_onboarding/get\_custom\_template\_fields\` and \`POST /public\_api/v1/cloud\_onboarding/create\_custom\_connector\`.\
> \- \*\*GCP \`GOV\`:\*\* Supports cloud scan (\`MANAGED\`) and outpost scan (\`OUTPOST\`). For outpost scan, set \`scan\_env\_id\` to the ID of a GCP outpost created with \`cloud\_partition\` set to \`GOV\`.\
> \
> \*\*Onboard-only mode:\*\* To onboard the instance without turning on environment scanning, set \`scope\_modifications.onboard\_only\_mode\` to \`true\`. Start scanning later with \`POST /public\_api/v1/cloud\_onboarding/edit\_instance\`.\
> \
> \*\*Required license:\*\* Cortex

Server: `https://api-yourfqdn`

Tag `Cloud instance management`

**POST** `/public_api/v1/cloud_onboarding/create_instance_template` (postCreateInstanceTemplate)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `CreateInstanceTemplateRequestData`
Responses:
- 200: Successful Response
  - `CreateInstanceResponse`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

[only XSIAM XDR]

Schemas:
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
- `CreateInstanceResponse` (object)
  - `reply` (object): The main payload of the response, containing instance information data. It includes a link to download the template file from your tenant. If you use automated upload (only for AWS), the link will take you directly to AWS CloudFormation to create the stack. Otherwise, download the template and upload it in your CSP and follow the instructions to manually upload the template: - [AWS](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/deploy-the-authentication-template-in-aws) - [GCP](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/deploy-the-terraform-authentication-template-in-gcp) - [Azure](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/finalize-microsoft-azure-onboarding-by-executing-the-authentication-template)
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
- `CreateInstanceResponse` (object)
  - `reply` (object): The main payload of the response, containing instance information data. It includes a link to download the template file from your tenant. If you use automated upload (only for AWS), the link will take you directly to AWS CloudFormation to create the stack. Otherwise, download the template and upload it in your CSP and follow the instructions to manually upload the template: - [AWS](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/deploy-the-authentication-template-in-aws) - [GCP](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/deploy-the-terraform-authentication-template-in-gcp) - [Azure ARM](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/finalize-microsoft-azure-onboarding-by-executing-the-authentication-template) - [Azure CLI](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/finalize-microsoft-azure-onboarding-by-executing-the-authentication-template)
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

## Get cloud instance details

[only XSIAM]

> Get the configuration details of the specified cloud instance.\
> \
> For the \`ADS\`, \`DSPM\`, \`KUBERNETES\_SECURITY\`, and \`REGISTRY\` security capabilities, the response includes a \`disabled\_reason\` when the capability is disabled because it isn't provisioned, because the instance is in onboard-only mode, or because scanning is disabled for the module in the instance \`scan\_config\`.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

[/only]

[only XDR CLOUD]

> Get the configuration details of the specified cloud instance.\
> \
> For the \`ADS\`, \`DSPM\`, \`KUBERNETES\_SECURITY\`, and \`REGISTRY\` security capabilities, the response includes a \`disabled\_reason\` when the capability is disabled because it isn't provisioned, because the instance is in onboard-only mode, or because scanning is disabled for the module in the instance \`scan\_config\`.\
> \
> \*\*Required license:\*\* Cortex

[/only]

Server: `https://api-yourfqdn`

Tag `Cloud instance management`

**POST** `/public_api/v1/cloud_onboarding/get_instance_details` (postGetInstanceDetails)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `GetInstanceRequestData`
Responses:
- 200: Successful Response
  - `GetInstanceDetailsResponse`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `GetInstanceRequestData` (object)
  - `request_data` (object)
    - `id` (string, required): The ID of the cloud instance of which you want to get the details.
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
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message

## Get all or filtered cloud instances

> Get the configuration details of all or filtered cloud instances. You can use a filter to exclude instances in a PENDING state.\
> \
> \*\*Required license:\*\* Cortex

Server: `https://api-yourfqdn`

Tag `Cloud instance management`

**POST** `/public_api/v1/cloud_onboarding/get_instances` (postGetInstances)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `ListInstancesRequestData`
Responses:
- 200: Successful Response
  - `GetInstancesResponse`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

[only XSIAM]

Schemas:
- `ListInstancesRequestData` (object)
  - `request_data` (object): Valid values for the sort field `FIELD` the filter field `SEARCH_FIELD` include: - `STATUS` - `PROVIDER` - `INSTANCE_NAME` - `SCOPE` - `SCAN_MODE` - `CREATION_TIME` - `OUTPOST_ID` - `AUTHENTICATION_METHOD` - `ID`
    - `filter_data` (`FilterData`)
- `GetInstancesResponse` (object)
  - `reply` (object)
    - `DATA` (array of `InstanceListItem`)
    - `FILTER_COUNT` (integer)
    - `TOTAL_COUNT` (integer)
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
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
- `OrPredicate` (object)
  - `OR` (array of `FilterCriteria`): A list of filter criteria to be combined with OR logic
- `Paging` (object)
  - `from` (integer, minimum 0): The starting index for pagination.
  - `to` (integer, minimum 1): The ending index for pagination.
- `SortCriteria` (object)
  - `FIELD` (string): The field to sort by.
  - `ORDER` (string, enum: ASC, DESC): Whether to sort in ascending (`ASC`) order or descending (`DESC`) order.

[/only]

[only XDR CLOUD]

Schemas:
- `ListInstancesRequestData` (object)
  - `request_data` (object): Valid values for the sort field `FIELD` the filter field `SEARCH_FIELD` include: - `STATUS` - `PROVIDER` - `INSTANCE_NAME` - `SCOPE` - `SCAN_MODE` - `CREATION_TIME` - `OUTPOST_ID` - `AUTHENTICATION_METHOD` - `ID`
    - `filter_data` (`FilterData`)
- `GetInstancesResponse` (object)
  - `reply` (object)
    - `DATA` (array of `InstanceListItem`)
    - `FILTER_COUNT` (integer)
    - `TOTAL_COUNT` (integer)
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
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
- `OrPredicate` (object)
  - `OR` (array of `FilterCriteria`): A list of filter criteria to be combined with OR logic
- `Paging` (object)
  - `from` (integer, minimum 0): The starting index for pagination.
  - `to` (integer, minimum 1): The ending index for pagination.
- `SortCriteria` (object)
  - `FIELD` (string): The field to sort by.
  - `ORDER` (string, enum: ASC, DESC): Whether to sort in ascending (`ASC`) order or descending (`DESC`) order.

[/only]

## Edit a cloud instance

> Edit the configuration settings of the specified cloud instance. After editing, there is a notice in the UI that there are pending changes. The changes are applied after you execute the template in the CSP after editing. \
> \
> \*\*IBM Cloud API key rotation:\*\* To issue a new API key for an IBM Cloud instance, set \`edit\_api\_key\` to \`true\`. Deploy the updated Terraform template, then provide the new \`api\_key\` output with \`POST /public\_api/v1/cloud\_onboarding/get\_custom\_connector\_fields\` and \`POST /public\_api/v1/cloud\_onboarding/edit\_custom\_connector\`.\
> \
> \*\*Onboard-only mode:\*\* To start environment scanning on an instance that was created with \`scope\_modifications.onboard\_only\_mode\` set to \`true\`, set \`onboard\_only\_mode\` to \`false\`. You can't switch back to onboard-only mode afterward. To keep the instance in onboard-only mode, include \`"onboard\_only\_mode": true\` in every edit.\
> \
> \*\*Required license:\*\* Cortex

Server: `https://api-yourfqdn`

Tag `Cloud instance management`

**POST** `/public_api/v1/cloud_onboarding/edit_instance` (postEditInstance)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `EditInstanceRequestData`
Responses:
- 200: Successful Response
  - `EditInstanceResponse`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

[only XSIAM XDR]

Schemas:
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
- `EditInstanceResponse` (object)
  - `reply` (object)
    - `automated` (object)
      - `link` (string)
      - `tracking_guid` (string)
    - `manual` (object)
      - `TF/ARM` (string)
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
- `EditInstanceResponse` (object)
  - `reply` (object)
    - `automated` (object)
      - `link` (string)
      - `tracking_guid` (string)
    - `manual` (object)
      - `TF/ARM` (string)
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

## Enable or disable cloud instances

[only XSIAM]

> Enable or disable the cloud instances specified by their instance IDs. To obtain the instance IDs, use \[Get Instances]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cloud-onboarding/cloud-instance-management#post-public\_api-v1-cloud\_onboarding-get\_instances).\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

[/only]

[only XDR]

> Enable or disable the cloud instances specified by their instance IDs. To obtain the instance IDs, use \[Get Instances]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cloud-onboarding/cloud-instance-management#post-public\_api-v1-cloud\_onboarding-get\_instances).\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management

[/only]

[only CLOUD]

> Enable or disable the cloud instances specified by their instance IDs. To obtain the instance IDs, use \[Get all or filtered cloud instances]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cloud-onboarding/cloud-instance-management#post-public\_api-v1-cloud\_onboarding-get\_instances).\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management

[/only]

Server: `https://api-yourfqdn`

Tag `Cloud instance management`

**POST** `/public_api/v1/cloud_onboarding/enable_disable_instance` (postEnableDisableInstance)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `EnableDisableInstanceRequestData`
Responses:
- 200: Successful Response
  - `EnableDisableInstancesResponse`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `EnableDisableInstanceRequestData` (object)
  - `request_data` (object)
    - `enable` (boolean, required): Whether to enable the cloud instances (`true`) or disable (`false`).
    - `ids` (array of string, required): List of cloud instance IDs to enable/disable/
- `EnableDisableInstancesResponse` (object)
  - `reply` (object): The main payload of the response, containing operation-specific data.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message

## Delete the specified cloud instances

[only XSIAM]

> Delete the specified cloud instances.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

[/only]

[only XDR CLOUD]

> Delete the specified cloud instances.\
> \
> \*\*Required license:\*\* Cortex

[/only]

Server: `https://api-yourfqdn`

Tag `Cloud instance management`

**POST** `/public_api/v1/cloud_onboarding/delete_instance` (postDeleteInstance)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `DeleteInstanceRequestData`
Responses:
- 200: Successful Response
  - `BaseResponse`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `DeleteInstanceRequestData` (object)
  - `request_data` (object)
    - `ids` (array of string, required): List of cloud instance IDs to delete.
- `BaseResponse` (object)
  - `reply` (object): The main payload of the response, containing operation-specific data.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message

## Get identifier roles for cloud instance

> List all of the identifiers roles for the cloud instance. In the UI, these details are listed under \*\*Authorization details\*\* of the cloud instance.\
> \
> \*\*Required license:\*\* In Cortex Premium, Cortex Enterprise, or Cortex NG SIEM, requires the Cortex add-on. In Cortex Enterprise Plus, requires the Data Collection add-on.

Server: `https://api-yourfqdn`

Tag `Cloud instance management`

**POST** `/public_api/v1/cloud_onboarding/get_identifiers` (post-public_api-v1-cloud_onboarding-get_identifiers)
Request body (application/json, required):
- `GetIdentifiersRequestData`
- `request_data` (object): Request data wrapper
Responses:
- 200: Successful Response
  - `GetIdentifiersResponse`
- 400: Bad Request
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `GetIdentifiersRequestData` (object)
  - `cloud_provider` (string, required, enum: GCP): The cloud service provider for which you want to list the authorization details.
  - `instance_id` (string, required): The cloud instance ID for which you want to list the authorization details.
- `GetIdentifiersResponse` (object)
  - `reply` (object)
    - `cortex_discovery_role` (string): The Cortex discovery role identifier
    - `cortex_log_collection_role` (string): The Cortex log collection role identifier
    - `cortex_outpost_role` (string): The Cortex outpost role identifier
    - `cortex_scan_platform_role` (string): The Cortex scan platform role identifier
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
