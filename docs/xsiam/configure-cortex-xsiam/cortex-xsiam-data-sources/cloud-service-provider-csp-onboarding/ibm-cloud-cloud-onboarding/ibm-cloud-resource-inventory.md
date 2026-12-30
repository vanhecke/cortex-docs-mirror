# IBM Cloud resource inventory

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > IBM Cloud cloud onboarding > IBM Cloud resource inventory
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-resource-inventory
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-resource-inventory
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-resource-inventory
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-resource-inventory
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam, data-ingestion, onboarding
Summary: Review the IBM Cloud resources that the Cortex XSIAM Terraform authentication template creates in your IBM Cloud account.

The Terraform authentication template creates the following resources in your IBM Cloud account. All resources are IAM resources. The template doesn't create any compute, storage, or network resources, and it doesn't change any of your existing resources.

In the resource names, `<suffix>` is a unique suffix that Cortex XSIAM generates for each cloud instance.

| Resource | IBM Cloud resource type (Terraform) | Name | Purpose |
| --- | --- | --- | --- |
| Service ID | `ibm_iam_service_id` | `cortex-<suffix>-service-id` | The read-only identity that Cortex XSIAM authenticates as. |
| Custom roles | `ibm_iam_custom_role` | `CortexKmsRole<SUFFIX>`, `CortexSmRole<SUFFIX>`, `CortexIamRole<SUFFIX>`, `CortexCosRole<SUFFIX>` | Read-only roles for Key Protect, Secrets Manager, IAM Identity, and Cloud Object Storage, where no built-in IBM Cloud role grants only the read access Cortex XSIAM needs. |
| Access policies | `ibm_iam_service_policy` | Not named | Assign the built-in Viewer and Reader roles and the custom roles to the service ID. For details, see [IBM Cloud provider permissions](ibm-cloud-provider-permissions.md). |
| API key | `ibm_iam_service_api_key` | `cortex-<suffix>-api-key` | The credential that Cortex XSIAM uses to authenticate as the service ID. The key doesn't expire. |
| Second API key (after rotation) | `ibm_iam_service_api_key` | `cortex-<suffix>-api-key-2` | Created the first time you rotate the API key. Rotations alternate between the two keys. For details, see [Rotate the IBM Cloud API key](rotate-the-ibm-cloud-api-key.md). |
| Tags | `ibm_resource_tag` | `managed_by:paloaltonetworks` and any tags you add | User tags attached to the service ID. |

IBM Cloud doesn't support user tags on custom roles, access policies, or API keys. Only the service ID carries the tags. This is expected IBM Cloud behavior.

> **Warning:** **Important:** Terraform writes the API key value to the Terraform state file (`terraform.tfstate`). Store the state file securely and restrict access to it, as you would for any credential. You need the state file to rotate the API key and to offboard the account with Terraform.
