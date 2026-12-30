# Agentless Disk Scanning (ADS) permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Amazon Web Services (AWS) provider permissions > Agentless Disk Scanning (ADS) permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Amazon Web Services (AWS) Agentless Disk Scanning (ADS) permissions that Cortex XSIAM requests during cloud onboarding, organized by role and policy.

A customer-managed policy that ADS attaches to the Base capability's `CortexPlatformRole`. ADS does not create a separate IAM Role.

The following table lists the roles and policies that Cortex XSIAM uses for Agentless Disk Scanning (ADS):

| Role or policy | Description | Created when |
| --- | --- | --- |
| [ADS Policy (Cortex-ADS-Policy)](agentless-disk-scanning-ads/ads-policy-cortex-ads-policy.md) | A customer-managed policy that ADS attaches to the Base capability's `CortexPlatformRole`. | Agentless Disk Scanning capability enabled. |
