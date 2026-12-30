# Cortex XSIAM Scanner Role (CortexPlatformScannerRole)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Amazon Web Services (AWS) provider permissions > Registry Scan permissions > Cortex XSIAM Scanner Role (CortexPlatformScannerRole)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/registry-scan/cortex-xsiam-scanner-role-cortexplatformscannerrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/registry-scan/cortex-cloud-scanner-role-cortexplatformscannerrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/registry-scan/cortex-cloud-scanner-role-cortexplatformscannerrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/registry-scan/cortex-xdr-scanner-role-cortexplatformscannerrole
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/registry-scan/cortex-data-security-scanner-role-cortexplatformscannerrole
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Amazon Web Services (AWS) permissions that Cortex XSIAM requests for the Cortex XSIAM Scanner Role (CortexPlatformScannerRole) in the Registry Scan capability.

A second customer-side IAM Role (distinct from `CortexPlatformRole`) created whenever any of Registry Scanning, DSPM, or Serverless Scanning is enabled.

|  |  |
| --- | --- |
| Created when | Any of Registry Scanning, Serverless Scanning, or DSPM capabilities are enabled. |
| Trust | `sts:AssumeRole` from Cortex XSIAM scanners principal, gated by `sts:ExternalId` condition |
| Inline statements | None |
| AWS-managed policies | `ReadOnlyAccess` |
| Cortex XSIAM-managed policies | Conditional by capability:Registry Scan: `ECRAccessPolicy`Serverless Scan: `LAMBDAAccessPolicy`DSPM: `Cortex-DSPM-Scanner-Policy` |
| Assignment scope | Deployment account; at Account Group / Organization scope. Also every member account under the target organizational unit. |
