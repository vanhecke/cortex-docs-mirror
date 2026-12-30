# Access policies

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > IBM Cloud cloud onboarding > IBM Cloud provider permissions > Base (including Discovery Engine) permissions > Access policies
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/access-policies
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/access-policies
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/access-policies
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/access-policies
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam, data-ingestion, onboarding
Summary: Review the IBM Cloud permissions that Cortex XSIAM requests for the Access policies in the Base (including Discovery Engine) capability.

The template assigns the following access policies to the service ID. Each policy assigns built-in roles, custom roles, or both, to the service ID on a specific IBM Cloud service or resource type.

| Access policy target | Roles | Purpose |
| --- | --- | --- |
| All IAM-enabled services in the account | Viewer, Reader | Read the configuration and metadata of resources across all IAM-enabled services in the account. Cortex XSIAM uses this for asset discovery and security posture assessment. The Viewer and Reader roles are read-only, and can't change any resource or read the data stored in your resources beyond configuration metadata. |
| Resource groups | Viewer | Read resource groups in the account. Cortex XSIAM uses this to map resources to their resource groups for asset inventory. |
| IAM Access Management service, custom roles | Viewer | Read the custom roles defined in the account. Cortex XSIAM uses this for asset inventory. |
| IAM Access Groups service | Viewer | Read access groups and their members and policies. Cortex XSIAM uses this for asset inventory. |
| IAM Identity service | Viewer, `CortexIamRole{SUFFIX}` | Read service IDs, trusted profiles, and API key metadata, plus the account activity reports and MFA settings that the custom role grants. Cortex XSIAM uses this for asset inventory and account configuration assessment. |
| User Management service | Viewer | Read the users in the account. Cortex XSIAM uses this for asset inventory. |
| Activity Tracker Event Routing service | Viewer | Read Activity Tracker targets and routes. Cortex XSIAM uses this to verify that audit events are routed and retained. |
| Key Protect service | `CortexKmsRole{SUFFIX}` | Read Key Protect policies and governance configuration through the custom role. |
| Secrets Manager service | `CortexSmRole{SUFFIX}` | List secrets and read secret policies through the custom role. |
| Support Center service | Viewer | Read support case metadata in the account. Cortex XSIAM uses this to complete the inventory of account-level configuration. |
| Cloud Object Storage service | `CortexCosRole{SUFFIX}` | Read bucket security configuration through the custom role. |
