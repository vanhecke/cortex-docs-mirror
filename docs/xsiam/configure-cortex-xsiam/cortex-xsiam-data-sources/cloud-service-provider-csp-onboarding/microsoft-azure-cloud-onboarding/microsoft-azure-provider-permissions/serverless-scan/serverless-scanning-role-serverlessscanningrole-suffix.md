# Serverless Scanning Role (serverlessScanningRole-{suffix})

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Serverless Scan permissions > Serverless Scanning Role (serverlessScanningRole-{suffix})
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/serverless-scanning-role-serverlessscanningrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/serverless-scanning-role-serverlessscanningrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/serverless-scanning-role-serverlessscanningrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/serverless-scanning-role-serverlessscanningrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/serverless-scanning-role-serverlessscanningrole-suffix
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure permissions that Cortex XSIAM requests for the Serverless Scanning Role (serverlessScanningRole-{suffix}) in the Serverless Scan capability.

Custom Azure RBAC role granting read access to App Service and Function App configuration, and the ability to retrieve the publish profile.

|  |  |
| --- | --- |
| Created when | Serverless Scanning capability enabled. |
| Assigned to | Cortex XSIAM Service Principal. |
| Assignment scope | Matches the onboarded scope. |
| Used by | Cortex XSIAM serverless scanner, on each scan cycle, to retrieve Function App and Web App code for analysis. |

**`serverlessScanningRole-{suffix}` permissions:**

| Permission | Description |
| --- | --- |
| Microsoft.Web/sites/config/list/action | List the non-public App Service / Function App configuration values, including app settings and connection strings. Cortex XSIAM uses this to identify the function's runtime, handler, and referenced packages so it can correctly pull and scan the deployment artifact. |
| Microsoft.Web/sites/publishxml/action | Retrieve the App Service / Function App publishing profile (the .publishsettings XML containing deployment credentials and Kudu/SCM endpoints). Cortex XSIAM uses these credentials only to download the function's deployed code package for serverless vulnerability scanning, and never modifies the site or its configuration. |
| Microsoft.Web/sites/read | Read App Service and Function App resource metadata such as name, resource group, runtime stack, and SKU. Cortex XSIAM uses this to discover the inventory of serverless workloads that should be scanned and to correlate scan findings back to each function. |
