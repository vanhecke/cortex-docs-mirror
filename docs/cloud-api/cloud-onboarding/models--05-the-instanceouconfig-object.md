# Models

Path: Cortex Cloud APIs > Cloud Onboarding > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/models
Part: 5 of 17
## The InstanceOUConfig object

```yaml
components:
  schemas:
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
```

## The InstanceAccountsConfig object

```yaml
components:
  schemas:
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
```

## The InstanceRegionsConfig object

```yaml
components:
  schemas:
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
```

## The InstanceAdditionalCapabilities object

```yaml
components:
  schemas:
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
```

## The RegistryScanningOptions object

```yaml
components:
  schemas:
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
```

## The CreateInstanceResponse object

```yaml
components:
  schemas:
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
```

## The EditInstanceRequestData object

