# Onboard cloud providers for serverless functions
> Connect cloud provider accounts to scan serverless functions for security vulnerabilities, malware, and exposed secrets in Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/cloud-security/serverless-function-posture-security/onboard-cloud-providers-for-serverless-functions, cortex-cloud-posture-management/serverless-function-posture-security/onboard-cloud-providers-for-serverless-functions, cortex-cloud-runtime-security/serverless-function-posture-security/onboard-cloud-providers-for-serverless-functions

Integrate Cortex with your cloud provider accounts to enable security vulnerability, malware and exposed secret scans of your serverless functions. This enables you to efficiently analyze, prioritize, and resolve security findings specific to your serverless deployments.

**Note:**
When scanning serverless functions with layers, those layers need to be from the same cloud account.

Supported cloud providers include:

* Amazon Web Services (AWS): Refer to [Onboard Amazon Web Services](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/onboard-amazon-web-services.md) for more information about integrating Cortex with AWS Lambda functions.
*   Google Cloud Platform (GCP): Refer to [Onboard Google Cloud Platform](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/onboard-google-cloud-platform.md) for more information about integrating Cortex with GCP functions.

[only XSIAM]

    Cortex supports Google Cloud Functions: 1st gen and 2nd gen Cloud Functions API.

* Microsoft Azure: Refer to [Microsoft Azure cloud onboarding](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding.md) for more information about integrating Cortex XSIAM with Azure functions.

**Note:**
Only functions containing zip files are supported.

[/only]

[only CLOUD-PM CLOUD-RT]

### Important
Cortex supports Google Cloud Functions: 1st gen and 2nd gen Cloud Functions API.

* Microsoft Azure: Refer to [Onboard Microsoft Azure](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/onboard-microsoft-azure.md) for more information about integrating Cortex with Azure functions. For supported Function Apps, including private Function Apps, see Azure Functions.

**Note:**
For AWS, only functions deployed as .zip archives are supported.

[/only]
