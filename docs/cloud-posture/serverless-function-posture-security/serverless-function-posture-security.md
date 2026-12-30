# About serverless function posture security

Path: Cortex Cloud Posture Management > Serverless function posture security > About serverless function posture security
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/serverless-function-posture-security/serverless-function-posture-security
Products: cortex-cloud-posture, cortex-cloud
Summary: Learn how Cortex Cloud Posture Management scans serverless functions for vulnerabilities, malware, and exposed secrets.
Cortex Cloud serverless function scanning capabilities provides comprehensive visibility into the security posture of your serverless functions across your code and CI/CD environments, without the need to install agents or disrupt your workload operations. By integrating scanning functionality directly into your serverless functions, Cortex Cloud automatically detects vulnerabilities, malware and exposed secrets early in the development process, enabling proactive risk detection and mitigation before production.

The following events trigger Cortex Cloud serverless function scans:

* Periodic scans, every 12 hours
* Settings modifications, including adding new functions for scanning
* On-demand rescans. You can rescan a serverless function from its asset page without having to wait up to 12 hours for the next scheduled scan. You can also rescan all serverless functions whose scans failed on a cloud instance.

### Supported platforms

* Supported architectures:
  * x86_64
  * ARM64
* Supported cloud providers:
  * Amazon Web Services (AWS): Lambda functions
  * Google Cloud Platform (GCP): Google Cloud Functions-1st gen and 2nd gen Cloud Functions API
  * Microsoft Azure: Azure Functions

#### Azure Functions

Cortex Cloud scans Function Apps that run from a package in Azure Blob Storage or from an Azure Files content share. Cortex Cloud determines how a Function App runs from its application settings:

| Deployment | Application setting |
| --- | --- |
| Package in Blob Storage | `WEBSITE_RUN_FROM_PACKAGE` is set to a URL. |
| Azure Files share | `WEBSITE_RUN_FROM_PACKAGE` is set to `1`, or the `WEBSITE_CONTENTSHARE` setting exists. |

To view a Function App's application settings in the Azure portal, go to **Function App** > **Settings** > **Environment variables**.

Cortex Cloud identifies the function's storage account from the `AzureWebJobsStorage` setting. If it can't determine the deployment type or the storage account, it can't connect to the function's private storage, and the scan might fail.

Cortex Cloud can also scan private Function Apps, which have public network access turned off, typically because they use virtual network (VNet) integration or private endpoints. To scan them, turn on **Allow connection to private serverless functions** when you [onboard Microsoft Azure](../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/how-to-onboard-microsoft-azure.md). Cortex Cloud then creates a temporary private endpoint to the function's storage account and downloads the function's code through it, without changing the function's network configuration. When the setting is off, Cortex Cloud discovers private Function Apps but doesn't scan them. Turning on the setting doesn't start a scan. Each private Function App is scanned the next time Cortex Cloud processes its asset, for example when discovery next reports the function.

When Cortex Cloud downloads a function's code from an Azure Files share, it skips files larger than 100 MB, `.log` files larger than 10 MB, and directories nested more than 256 levels deep.

### Use cases

* **Scan Serverless Functions**: You can set up automated security scans for all your serverless functions to regularly check for potential vulnerabilities, malware and exposed secrets. You can schedule these scans to run periodically or automatically (event-driven) whenever changes are made to your functions. The scan results allow you to assess the security risks associated with your serverless applications.
* **Visibility**: Get a single view of all vulnerabilities, malware, and exposed secrets affecting your organization's serverless functions. This allows you to easily understand the overall security posture of these assets.
* **Analyze and mitigate scan results**: Gain insights about the vulnerabilities, malware and exposed secrets detected by serverless function security scans. This enables you to understand and mitigate potential risks to improve the security of your serverless applications.
* **Monitor scan health**: Gain detailed insights into serverless function scan health and status, allowing you to track scan data, troubleshoot errors and mitigate detected vulnerabilities, malware and exposed secrets, ensuring the overall health of your serverless functions. Scanning errors provide specific, informative context, including the error type and the affected cloud account, so you can find and fix them.
