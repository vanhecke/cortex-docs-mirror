---
description: >-
  Connect cloud providers to Cortex Cloud Posture Management for serverless
  function security scanning.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Onboard cloud providers for serverless functions

Integrate Cortex Cloud with your cloud provider accounts to enable security vulnerability, malware and exposed secret scans of your serverless functions. This enables you to efficiently analyze, prioritize, and resolve security findings specific to your serverless deployments.

{% hint style="info" %}
### Note

When scanning serverless functions with layers, those layers need to be from the same cloud account.
{% endhint %}

Supported cloud providers include:

* Amazon Web Services (AWS): Refer to [Onboard Amazon Web Services](../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/onboard-amazon-web-services) for more information about integrating Cortex Cloud with AWS Lambda functions.
*   Google Cloud Platform (GCP): Refer to [Onboard Google Cloud Platform](../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/onboard-google-cloud-platform) for more information about integrating Cortex Cloud with GCP functions.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Important</h3><p>Cortex supports Google Cloud Functions: 1st gen and 2nd gen Cloud Functions API.</p></div>
* Microsoft Azure: Refer to [Onboard Microsoft Azure](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/onboard-microsoft-azure) for more information about integrating Cortex Cloud with Azure functions. For supported Function Apps, including private Function Apps, see [Azure Functions](../serverless-function-posture-security#azure-functions).

{% hint style="info" %}
### Note

For AWS, only functions deployed as .zip archives are supported.
{% endhint %}
