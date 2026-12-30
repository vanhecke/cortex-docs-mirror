# Base (including Discovery Engine) permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > IBM Cloud cloud onboarding > IBM Cloud provider permissions > Base (including Discovery Engine) permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam, data-ingestion, onboarding
Summary: Review the IBM Cloud Base (including Discovery Engine) permissions that Cortex XSIAM requests during cloud onboarding, organized by role and policy.

Base and Discovery Engine permissions are the mandatory access policies required to onboard your IBM Cloud account to Cortex XSIAM. They provide read-only inventory of IBM Cloud resources and account configuration.

> **Warning:** **Important:** The Base and Discovery Engine capabilities are mandatory. Cortex XSIAM deploys them automatically when you onboard an IBM Cloud account. This onboarding includes no other capabilities.

The following table lists the identity, access policies, and custom roles for Base (including Discovery Engine):

| Identity, access policy, or role | Description | Created when |
| --- | --- | --- |
| [Cortex XSIAM service ID (cortex-{suffix}-service-id)](base-including-discovery-engine/cortex-xsiam-service-id-cortex-suffix-service-id.md) | This IBM Cloud service ID is the identity that Cortex XSIAM authenticates as. | Account onboarding only. |
| [Access policies](base-including-discovery-engine/access-policies.md) | The template assigns the following access policies to the service ID. | – |
| [CortexKmsRole{SUFFIX} (Key Protect)](base-including-discovery-engine/cortexkmsrole-suffix-key-protect.md) | This custom role lets Cortex XSIAM read key management policies and governance configuration in Key Protect. | – |
| [CortexSmRole{SUFFIX} (Secrets Manager)](base-including-discovery-engine/cortexsmrole-suffix-secrets-manager.md) | This custom role lets Cortex XSIAM list secrets and read secret policies in Secrets Manager. | – |
| [CortexIamRole{SUFFIX} (IAM Identity)](base-including-discovery-engine/cortexiamrole-suffix-iam-identity.md) | This custom role lets Cortex XSIAM read account activity reports, MFA settings, and service ID details. | – |
| [CortexCosRole{SUFFIX} (Cloud Object Storage)](base-including-discovery-engine/cortexcosrole-suffix-cloud-object-storage.md) | This custom role lets Cortex XSIAM read the security configuration of Cloud Object Storage buckets. | – |

## Custom roles

The template creates the following custom roles where no built-in IBM Cloud role grants only the read access that Cortex XSIAM needs. Each custom role contains only read actions. The action set of each role is distinct, so the roles can be created in accounts that already contain read-only roles from other vendors.

In the role names, `{SUFFIX}` is the cloud instance suffix in uppercase, without hyphens or other non-alphanumeric characters.
