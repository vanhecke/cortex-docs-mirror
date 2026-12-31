# Serverless Scan permissions
> Review the Microsoft Azure Serverless Scan permissions that Cortex XDR requests during cloud onboarding, organized by role and policy.
Applies to: XDR
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan

Conditional (opt-in). Deployed only when serverless scanning is enabled. Retrieves Function App / Web App publish profiles to download function code for scanning.

The following table lists the roles and policies that Cortex XDR uses for Serverless Scan:

| Role or policy | Description | Created when |
|---|---|---|
| [Serverless Scanning Role (serverlessScanningRole-{suffix})](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/serverless-scanning-role-serverlessscanningrole-suffix.md) | Custom Azure RBAC role granting read access to App Service and Function App configuration, and the ability to retrieve the publish profile. | Serverless Scanning capability enabled. |
| [Private serverless role (PrivateServerlessRole-{suffix})](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/private-serverless-role-privateserverlessrole-suffix.md) | Custom Azure RBAC role that lets Cortex XDR approve the private endpoint connection used to scan private serverless functions. | You opt in to private serverless function scanning. Requires serverless scanning to also be enabled. |
