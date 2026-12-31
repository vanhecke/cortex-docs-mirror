# Base (Including Discovery Engine) permissions
> Review the Alibaba Cloud Base (Including Discovery Engine) permissions that Cortex requests during cloud onboarding, organized by role and policy.
Applies to: CLOUD-PM CLOUD-RT
Other versions: CLOUD-PM CLOUD-RT `../../ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine.md`; XDR `../../../../../configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine.md`; XDR `../../../../../configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine.md`; XSIAM `../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine.md`; XSIAM `../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine.md`
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine

Base and Discovery Engine permissions represent the foundational, mandatory role and policy assignments required to successfully onboard your Alibaba Cloud account to Cortex. They provide read-only inventory of Alibaba Cloud resources (Discovery) and read-only analysis of RAM identities and policies (Base).

[only CLOUD-PM]

> **Important:** The Base and Discovery Engine capabilities are mandatory. Cortex Cloud deploys them automatically when you onboard an Alibaba Cloud account. This onboarding includes no other capabilities.

[/only]

[only CLOUD-RT]

**Warning:**
**Important:** The Base and Discovery Engine capabilities are mandatory. Cortex Cloud deploys them automatically when you onboard an Alibaba Cloud account.

[/only]

The following table lists the roles and policies that Cortex uses for Base (Including Discovery Engine):

| Role or policy | Description | Created when |
|---|---|---|
| [Base Cortex platform role (CortexPlatformRole-{suffix})](base-including-discovery-engine/base-cortex-cloud-platform-role-cortexplatformrole-suffix.md) | This custom Alibaba Cloud RAM role contains the read-only permissions needed for Cortex to inventory Alibaba Cloud resources and analyze RAM users, roles, groups, and policies. | Account onboarding only. |
