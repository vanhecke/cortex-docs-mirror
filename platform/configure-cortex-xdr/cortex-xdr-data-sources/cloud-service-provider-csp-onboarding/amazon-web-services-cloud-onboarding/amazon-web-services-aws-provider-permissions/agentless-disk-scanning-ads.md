# Agentless Disk Scanning (ADS) permissions
> Review the Amazon Web Services (AWS) Agentless Disk Scanning (ADS) permissions that Cortex XDR requests during cloud onboarding, organized by role and policy.
Applies to: XDR
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads

A customer-managed policy that ADS attaches to the Base capability's `CortexPlatformRole`. ADS does not create a separate IAM Role.

The following table lists the roles and policies that Cortex XDR uses for Agentless Disk Scanning (ADS):

| Role or policy | Description | Created when |
|---|---|---|
| [ADS Policy (Cortex-ADS-Policy)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads/ads-policy-cortex-ads-policy.md) | A customer-managed policy that ADS attaches to the Base capability's `CortexPlatformRole`. | Agentless Disk Scanning capability enabled. |
