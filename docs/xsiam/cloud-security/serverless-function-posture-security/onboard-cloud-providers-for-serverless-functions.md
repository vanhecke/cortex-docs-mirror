# Onboard cloud providers for serverless functions

Path: Cortex XSIAM Documentation > Cloud Security > Serverless function posture security > Onboard cloud providers for serverless functions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/cloud-security/serverless-function-posture-security/onboard-cloud-providers-for-serverless-functions
Products: cortex-xsiam
Summary: Connect cloud provider accounts to scan serverless functions for security vulnerabilities, malware, and exposed secrets in Cortex XSIAM.
Integrate Cortex XSIAM with your cloud provider accounts to enable security vulnerability, malware and exposed secret scans of your serverless functions. This enables you to efficiently analyze, prioritize, and resolve security findings specific to your serverless deployments.

> **Note:** When scanning serverless functions with layers, those layers need to be from the same cloud account.

Supported cloud providers include:

* Amazon Web Services (AWS): Refer to [Onboard Amazon Web Services](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/onboard-amazon-web-services.md) for more information about integrating Cortex XSIAM with AWS Lambda functions.
*   Google Cloud Platform (GCP): Refer to [Onboard Google Cloud Platform](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/onboard-google-cloud-platform.md) for more information about integrating Cortex XSIAM with GCP functions.

    > **Note:**
> Cortex supports Google Cloud Functions: 1st gen and 2nd gen Cloud Functions API.

* Microsoft Azure: Refer to [Microsoft Azure cloud onboarding](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding.md) for more information about integrating Cortex XSIAM with Azure functions.

> **Note:** Only functions containing zip files are supported.
