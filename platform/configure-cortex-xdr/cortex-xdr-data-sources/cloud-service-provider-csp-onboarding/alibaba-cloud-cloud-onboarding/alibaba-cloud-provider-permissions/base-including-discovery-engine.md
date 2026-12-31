# Base (Including Discovery Engine) permissions
> Review the Alibaba Cloud Base (Including Discovery Engine) permissions that Cortex XDR requests during cloud onboarding, organized by role and policy.
Applies to: XDR
Other versions: CLOUD-PM CLOUD-RT `../../../../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine.md`; CLOUD-PM CLOUD-RT `../../../../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine.md`; XDR `../../ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine.md`; XSIAM `../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine.md`; XSIAM `../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine.md`
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine

Base and Discovery Engine permissions represent the foundational, mandatory role and policy assignments required to successfully onboard your Alibaba Cloud account to Cortex XDR. They provide read-only inventory of Alibaba Cloud resources (Discovery) and read-only analysis of RAM identities and policies (Base).

> **Important:** The Base and Discovery Engine capabilities are mandatory. Cortex XDR deploys them automatically when you onboard an Alibaba Cloud account. This onboarding includes no other capabilities.

The following table lists the roles and policies that Cortex XDR uses for Base (Including Discovery Engine):

| Role or policy | Description | Created when |
|---|---|---|
| [Base Cortex XDR platform role (CortexPlatformRole-{suffix})](base-including-discovery-engine/base-cortex-xdr-platform-role-cortexplatformrole-suffix.md) | This custom Alibaba Cloud RAM role contains the read-only permissions needed for Cortex XDR to inventory Alibaba Cloud resources and analyze RAM users, roles, groups, and policies. | Account onboarding only. |
