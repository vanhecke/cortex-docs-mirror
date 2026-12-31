# Base (including Discovery Engine) permissions
> Review the IBM Cloud Base (including Discovery Engine) permissions that Cortex requests during cloud onboarding, organized by role and policy.
Applies to: CLOUD-PM CLOUD-RT
Other versions: CLOUD-PM CLOUD-RT `../../alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine.md`; XDR `../../../../../configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine.md`; XDR `../../../../../configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine.md`; XSIAM `../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine.md`; XSIAM `../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine.md`
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine

Base and Discovery Engine permissions are the mandatory access policies required to onboard your IBM Cloud account to Cortex. They provide read-only inventory of IBM Cloud resources and account configuration.

**Warning:**
**Important:** The Base and Discovery Engine capabilities are mandatory. Cortex deploys them automatically when you onboard an IBM Cloud account. This onboarding includes no other capabilities.

The following table lists the identity, access policies, and custom roles for Base (including Discovery Engine):

| Identity, access policy, or role | Description | Created when |
|---|---|---|
| [Cortex service ID (cortex-{suffix}-service-id)](base-including-discovery-engine/cortex-cloud-service-id-cortex-suffix-service-id.md) | This IBM Cloud service ID is the identity that Cortex authenticates as. | Account onboarding only. |
| [Access policies](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/access-policies.md) | The template assigns the following access policies to the service ID. | – |
| [CortexKmsRole{SUFFIX} (Key Protect)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexkmsrole-suffix-key-protect.md) | This custom role lets Cortex read key management policies and governance configuration in Key Protect. | – |
| [CortexSmRole{SUFFIX} (Secrets Manager)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexsmrole-suffix-secrets-manager.md) | This custom role lets Cortex list secrets and read secret policies in Secrets Manager. | – |
| [CortexIamRole{SUFFIX} (IAM Identity)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexiamrole-suffix-iam-identity.md) | This custom role lets Cortex read account activity reports, MFA settings, and service ID details. | – |
| [CortexCosRole{SUFFIX} (Cloud Object Storage)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexcosrole-suffix-cloud-object-storage.md) | This custom role lets Cortex read the security configuration of Cloud Object Storage buckets. | – |

## Custom roles

The template creates the following custom roles where no built-in IBM Cloud role grants only the read access that Cortex needs. Each custom role contains only read actions. The action set of each role is distinct, so the roles can be created in accounts that already contain read-only roles from other vendors.

In the role names, `{SUFFIX}` is the cloud instance suffix in uppercase, without hyphens or other non-alphanumeric characters.
