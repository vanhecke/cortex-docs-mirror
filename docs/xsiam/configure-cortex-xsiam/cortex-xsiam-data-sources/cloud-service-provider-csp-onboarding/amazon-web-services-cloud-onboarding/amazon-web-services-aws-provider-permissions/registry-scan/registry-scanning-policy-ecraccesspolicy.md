# Registry Scanning Policy (ECRAccessPolicy)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Amazon Web Services (AWS) provider permissions > Registry Scan permissions > Registry Scanning Policy (ECRAccessPolicy)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/registry-scan/registry-scanning-policy-ecraccesspolicy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/registry-scan/registry-scanning-policy-ecraccesspolicy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/registry-scan/registry-scanning-policy-ecraccesspolicy
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/registry-scan/registry-scanning-policy-ecraccesspolicy
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/registry-scan/registry-scanning-policy-ecraccesspolicy
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Amazon Web Services (AWS) permissions that Cortex XSIAM requests for the Registry Scanning Policy (ECRAccessPolicy) in the Registry Scan capability.

**Attached to `CortexPlatformScannerRole`**

A customer-managed policy that adds ECR pull access to the shared scanner role.

|  |  |
| --- | --- |
| Created when | Registry scanning capability enabled. |
| Attached to | `CortexPlatformScannerRole` |
| Function | ECR pull access |

**`ECRAccessPolicy` permissions:**

| Permission | Purpose |
| --- | --- |
| ecr:BatchGetImage | Retrieve detailed information for container images stored in Amazon ECR, which is required to pull the image. Cortex XSIAM uses this permission to download container images for vulnerability scanning, identifying security issues in containerized workloads. This read-only operation does not modify any images or registry configurations. |
| ecr:GetDownloadUrlForLayer | Fetches the download URL for the individual layers that make up a container image in Amazon ECR. Cortex XSIAM uses this as part of the image pull process to efficiently download each layer for vulnerability scanning and security analysis. This is a read-only operation that does not modify any registry content. |
| ecr:GetAuthorizationToken | Creates a temporary login token for authenticating with Amazon ECR. Cortex XSIAM requires this token to securely authenticate before pulling container images for vulnerability scanning. The token is short-lived and used solely for read-only image retrieval operations during registry scanning. |
