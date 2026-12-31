# Serverless Scanning Role (serverlessScanningRole-{suffix})
> Review the Microsoft Azure permissions that Cortex requests for the Serverless Scanning Role (serverlessScanningRole-{suffix}) in the Serverless Scan capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/serverless-scanning-role-serverlessscanningrole-suffix, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/serverless-scanning-role-serverlessscanningrole-suffix, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/serverless-scanning-role-serverlessscanningrole-suffix, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/serverless-scanning-role-serverlessscanningrole-suffix, data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/serverless-scanning-role-serverlessscanningrole-suffix

Custom Azure RBAC role granting read access to App Service and Function App configuration, and the ability to retrieve the publish profile.

Created when: Serverless Scanning capability enabled.
Assigned to: Cortex Service Principal.
Assignment scope: Matches the onboarded scope.
Used by: Cortex serverless scanner, on each scan cycle, to retrieve Function App and Web App code for analysis.

**`serverlessScanningRole-{suffix}` permissions:**

| Permission | Description |
|---|---|
| Microsoft.Web/sites/config/list/action | List the non-public App Service / Function App configuration values, including app settings and connection strings. Cortex uses this to identify the function's runtime, handler, and referenced packages so it can correctly pull and scan the deployment artifact. |
| Microsoft.Web/sites/publishxml/action | Retrieve the App Service / Function App publishing profile (the .publishsettings XML containing deployment credentials and Kudu/SCM endpoints). Cortex uses these credentials only to download the function's deployed code package for serverless vulnerability scanning, and never modifies the site or its configuration. |
| Microsoft.Web/sites/read | Read App Service and Function App resource metadata such as name, resource group, runtime stack, and SKU. Cortex uses this to discover the inventory of serverless workloads that should be scanned and to correlate scan findings back to each function. |
