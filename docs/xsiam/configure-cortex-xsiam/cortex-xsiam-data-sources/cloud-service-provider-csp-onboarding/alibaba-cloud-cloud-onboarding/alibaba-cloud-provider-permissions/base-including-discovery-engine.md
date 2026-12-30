# Base (Including Discovery Engine) permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Alibaba Cloud cloud onboarding > Alibaba Cloud provider permissions > Base (Including Discovery Engine) permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Summary: Review the Alibaba Cloud Base (Including Discovery Engine) permissions that Cortex XSIAM requests during cloud onboarding, organized by role and policy.

Base and Discovery Engine permissions represent the foundational, mandatory role and policy assignments required to successfully onboard your Alibaba Cloud account to Cortex XSIAM. They provide read-only inventory of Alibaba Cloud resources (Discovery) and read-only analysis of RAM identities and policies (Base).

> **Important:** The Base and Discovery Engine capabilities are mandatory. Cortex XSIAM deploys them automatically when you onboard an Alibaba Cloud account. This onboarding includes no other capabilities.

The following table lists the roles and policies that Cortex XSIAM uses for Base (Including Discovery Engine):

| Role or policy | Description | Created when |
| --- | --- | --- |
| [Base Cortex XSIAM platform role (CortexPlatformRole-{suffix})](base-including-discovery-engine/base-cortex-xsiam-platform-role-cortexplatformrole-suffix.md) | This custom Alibaba Cloud RAM role contains the read-only permissions needed for Cortex XSIAM to inventory Alibaba Cloud resources and analyze RAM users, roles, groups, and policies. | Account onboarding only. |
