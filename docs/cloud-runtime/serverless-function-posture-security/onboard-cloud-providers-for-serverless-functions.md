# Onboard cloud providers for serverless functions

Path: Cortex Cloud Runtime Security > Serverless Function Posture Security > Onboard cloud providers for serverless functions
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/serverless-function-posture-security/onboard-cloud-providers-for-serverless-functions
Products: cortex-cloud-runtime, cortex-cloud
Summary: Onboard cloud providers to discover and assess serverless functions.
Integrate Cortex Cloud with your cloud provider accounts to enable security vulnerability, malware and exposed secret scans of your serverless functions. This enables you to efficiently analyze, prioritize, and resolve security findings specific to your serverless deployments.

> **Note:** ### Note
>
> **Note:** When scanning serverless functions with layers, those layers need to be from the same cloud account.

Supported cloud providers include:

* Amazon Web Services (AWS): Refer to [Onboard Amazon Web Services](../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/onboard-amazon-web-services.md) for more information about integrating Cortex Cloud with AWS Lambda functions.
*   Google Cloud Platform (GCP): Refer to [Onboard Google Cloud Platform](../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/onboard-google-cloud-platform.md) for more information about integrating Cortex Cloud with GCP functions.

    > **Note:**
> ImportantCortex supports Google Cloud Functions: 1st gen and 2nd gen Cloud Functions API.

* Microsoft Azure: Refer to [Onboard Microsoft Azure](../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/onboard-microsoft-azure.md) for more information about integrating Cortex Cloud with Azure functions. For supported Function Apps, including private Function Apps, see [Azure Functions](serverless-function-posture-security.md).

> **Note:** ### Note
>
> **Note:** For AWS, only functions deployed as .zip archives are supported.
