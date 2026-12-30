# Base (Including Discovery Engine) permissions

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Alibaba Cloud cloud onboarding > Alibaba Cloud provider permissions > Base (Including Discovery Engine) permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine
Products: cortex-cloud, cortex-cloud-runtime
Summary: Review the Alibaba Cloud Base (Including Discovery Engine) permissions that Cortex Cloud requests during cloud onboarding, organized by role and policy.
Base and Discovery Engine permissions represent the foundational, mandatory role and policy assignments required to successfully onboard your Alibaba Cloud account to Cortex Cloud. They provide read-only inventory of Alibaba Cloud resources (Discovery) and read-only analysis of RAM identities and policies (Base).

> **Warning:** **Important:** The Base and Discovery Engine capabilities are mandatory. Cortex Cloud deploys them automatically when you onboard an Alibaba Cloud account.

The following table lists the roles and policies that Cortex Cloud uses for Base (Including Discovery Engine):

| Role or policy | Description | Created when |
| --- | --- | --- |
| [Base Cortex Cloud platform role (CortexPlatformRole-{suffix})](base-including-discovery-engine/base-cortex-cloud-platform-role-cortexplatformrole-suffix.md) | This custom Alibaba Cloud RAM role contains the read-only permissions needed for Cortex Cloud to inventory Alibaba Cloud resources and analyze RAM users, roles, groups, and policies. | Account onboarding only. |
