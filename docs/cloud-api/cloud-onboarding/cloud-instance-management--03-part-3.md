# Cloud Instance Management

Path: Cortex Cloud APIs > Cloud Onboarding > Cloud Instance Management
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/cloud-instance-management
Part: 3 of 6
```yaml
paths:
  "/public_api/v1/cloud_onboarding/create_instance_template":
    post:
      summary: Create a cloud onboarding integration template
      operationId: postCreateInstanceTemplate
      description: |-
        Create a template to facilitate the seamless setup of CSP data in Cortex.
        Define the scope and specify the scan mode. For full control of the setup, you can use the advanced settings. Based on the onboarding settings, Cortex generates an authentication template to establish trust to the CSP and grant permissions to Cortex. Cortex Cloud creates an instance in *pending* state.
        The API returns a link to download the template from the Cortex tenant.

        **Note:** If the template execution in the CSP fails, there is currently no manual execution of the template by API. You must perform manual execution in the UI.

        For scope modifications, the parameters are CSP-specific. For AWS, Alibaba Cloud, and IBM Cloud, use `accounts`, for GCP, use `projects`, for Azure, use `subscriptions`, and for OCI, use `compartments`.

        **CSP-specific requirements:**

        - `collection_configuration` is required for AWS, Azure, GCP, and OCI. Don't provide it for Alibaba Cloud or IBM Cloud.
        - `additional_capabilities` is required for AWS, Azure, GCP, and OCI, and optional for Alibaba Cloud and IBM Cloud.
        - **IBM Cloud:** Supports the `ACCOUNT` scope and `MANAGED` scan mode only, with no additional security capabilities. The IBM Cloud Terraform template doesn't send its outputs back to Cortex. After you deploy it, complete onboarding with `POST /public_api/v1/cloud_onboarding/get_custom_template_fields` and `POST /public_api/v1/cloud_onboarding/create_custom_connector`.
        - **GCP `GOV`:** Supports cloud scan (`MANAGED`) and outpost scan (`OUTPOST`). For outpost scan, set `scan_env_id` to the ID of a GCP outpost created with `cloud_partition` set to `GOV`.

        **Onboard-only mode:** To onboard the instance without turning on environment scanning, set `scope_modifications.onboard_only_mode` to `true`. Start scanning later with `POST /public_api/v1/cloud_onboarding/edit_instance`.

        **Required license:** Cortex Cloud Posture Management
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/CreateInstanceTemplateRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/CreateInstanceResponse"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      tags:
      - Cloud instance management
components:
  schemas:
    CreateInstanceTemplateRequestData:
      type: object
      properties:
        request_data:
          type: object
          required:
          - scope
          - scan_mode
          - cloud_provider
          - custom_resources_tags
          - scope_modifications
          properties:
            scope:
              type: string
              enum:
              - ORGANIZATION
              - ACCOUNT_GROUP
              - ACCOUNT
              description: |-
                Define the scope for this cloud instance. Valid values include:

                - `ORGANIZATION`: Use this to indicate an AWS organization, GCP organization, or Azure tenant.
                - `ACCOUNT_GROUP`: Use this to indicate an AWS account group, GCP folder, or Azure management group.
                - `ACCOUNT`: Use this to indicate an AWS account, GCP project, or Azure subscription.

                OCI supports `ORGANIZATION` only. Alibaba Cloud and IBM Cloud support `ACCOUNT` only.
            scan_mode:
              type: string
              enum:
              - MANAGED
              - OUTPOST
              description: |-
                Define the scan mode. Valid values include:

                - `MANAGED` (cloud scan): (Recommended) Security scanning is performed in the Cortex cloud environment. No additional setup is needed.
                - `OUTPOST` (outpost scan): Security scanning is performed on an outpost deployed to a dedicated cloud account owned by you. Each cloud account can host only one outpost.

                **Note:** Scanning with an outpost may require additional CSP permissions and may incur additional CSP costs.

                OCI, Alibaba Cloud, and IBM Cloud support `MANAGED` only.
            scan_env_id:
              type: string
              minLength: 1
              description: |-
                When the scan mode is `OUTPOST`, you must include the `scan_env_id` field with the outpost ID as the value.
                To obtain the outpost ID, call [Get all or filtered outposts](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cloud-onboarding/outpost-management#post-public_api-v1-cloud_onboarding-get_outposts). The value of `outpost_id` in the response is the outpost ID.
            account_details:
              "$ref": "#/components/schemas/AccountDetails"
            instance_name:
              type: string
            cloud_provider:
              type: string
              enum:
              - AWS
              - AZURE
              - GCP
              - OCI
              - ALIBABA_CLOUD
              - IBM_CLOUD
              description: |-
                The cloud service provider. Valid values include:

                - `AWS`
                - `AZURE`
                - `GCP`
                - `OCI`
                - `ALIBABA_CLOUD`
                - `IBM_CLOUD` (requires IBM Cloud to be enabled on your tenant)
            custom_resources_tags:
              type: array
              items:
                "$ref": "#/components/schemas/CustomResourceTag"
            collection_configuration:
              "$ref": "#/components/schemas/InstanceCollectionConfiguration"
            scope_modifications:
              "$ref": "#/components/schemas/InstanceScopeModifications"
            additional_capabilities:
              "$ref": "#/components/schemas/InstanceAdditionalCapabilities"
            scan_config:
              allOf:
              - "$ref": "#/components/schemas/InstanceScanConfig"
              description: The scan configuration for the instance. Each module block you provide sets that module's configuration; an omitted module keeps its default. Enabling `ads` or `dspm` requires the matching capability to be `true` in `additional_capabilities` in the same request (`agentless_disk_scanning` for `ads`, `data_security_posture_management` for `dspm`). Setting `enabled` to `false` doesn't require the capability.
            cloud_partition:
              description: |-
                Whether the CSP environment is `COMMERCIAL` or `GOV`:
                - `COMMERCIAL`: (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure.
                - `GOV`: Government cloud environments: AWS GovCloud, Azure Government, and GCP Assured Workloads. Requires a FedRAMP-certified Cortex tenant. Not supported for OCI, Alibaba Cloud, or IBM Cloud. GCP Assured Workloads regions use the same names as commercial GCP regions.
              enum:
              - COMMERCIAL
              - GOV
            gcp_workspace:
              type: object
              description: GCP Workspace configuration (GCP only).
              properties:
                customer_ids:
                  type: array
                  items:
                    type: string
                  nullable: true
                enabled:
                  type: boolean
                  default: false
    AccountDetails:
      type: object
      description: "`account_details` is required for onboarding Azure and is not used for onboarding AWS or GCP."
      properties:
        organization_id:
          type: string
          description: Azure tenant ID
          minLength: 1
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
      description: "To maximize security coverage, include collection of logs. This may require additional cloud service provider permissions. \nFor detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding)."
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

        **Note:** Adding a security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see the provider permissions page for your cloud service provider, linked from [Cloud service provider (CSP) onboarding](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding).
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
    CreateInstanceResponse:
      type: object
      properties:
        reply:
          type: object
          description: |-
            The main payload of the response, containing instance information data. It includes a link to download the template file from your tenant.
            If you use automated upload (only for AWS), the link will take you directly to AWS CloudFormation to create the stack.
            Otherwise, download the template and upload it in your CSP and follow the instructions to manually upload the template:
            - [AWS](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/deploy-the-authentication-template-in-aws)
            - [GCP](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/deploy-the-terraform-authentication-template-in-gcp)
            - [Azure ARM](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/finalize-microsoft-azure-onboarding-by-executing-the-authentication-template)
            - [Azure CLI](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/finalize-microsoft-azure-onboarding-by-executing-the-authentication-template)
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
