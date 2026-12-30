# Serverless Scanning Policy (LAMBDAAccessPolicy)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Amazon Web Services (AWS) provider permissions > Serverless Scan permissions > Serverless Scanning Policy (LAMBDAAccessPolicy)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/serverless-scan/serverless-scanning-policy-lambdaaccesspolicy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/serverless-scan/serverless-scanning-policy-lambdaaccesspolicy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/serverless-scan/serverless-scanning-policy-lambdaaccesspolicy
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/serverless-scan/serverless-scanning-policy-lambdaaccesspolicy
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/serverless-scan/serverless-scanning-policy-lambdaaccesspolicy
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Amazon Web Services (AWS) permissions that Cortex XSIAM requests for the Serverless Scanning Policy (LAMBDAAccessPolicy) in the Serverless Scan capability.

A customer-managed policy that Serverless Scanning attaches to the shared `CortexPlatformScannerRole`.

|  |  |
| --- | --- |
| Created when | Serverless Scanning capability enabled. |
| Attached to | `CortexPlatformScannerRole` |
| Read/write profile | Read-only access to Lambda function code, configuration, and layer versions. No invoke, update, or delete. |

**`LAMBDAAccessPolicy` permissions:**

| Permission | Purpose |
| --- | --- |
| lambda:GetFunction | Retrieve a Lambda function's configuration along with a presigned URL to download its deployment package (code zip or container image manifest). Cortex XSIAM uses this presigned URL to pull the function's code into the scanner so it can be statically analyzed for vulnerabilities, malware, and embedded secrets. |
| lambda:GetFunctionConfiguration | Retrieve a Lambda function's configuration metadata (runtime, handler, environment variables, layers, execution role, VPC settings, and timeout) without returning the code download URL. Cortex XSIAM uses these settings to determine how to interpret the function (runtime/handler), which layers must also be fetched, and to flag risky configuration such as plaintext secrets in environment variables. |
| lambda:GetLayerVersion | Retrieve a specific version of a Lambda layer, including a presigned URL to download the layer's content. Cortex XSIAM uses this to download every layer referenced by a scanned function so the layer code is included in the same vulnerability, malware, and secrets analysis applied to the function itself. |
