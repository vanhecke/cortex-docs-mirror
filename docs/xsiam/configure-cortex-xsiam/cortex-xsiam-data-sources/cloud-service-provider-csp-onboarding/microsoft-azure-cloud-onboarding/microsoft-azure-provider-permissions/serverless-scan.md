# Serverless Scan permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Serverless Scan permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure Serverless Scan permissions that Cortex XSIAM requests during cloud onboarding, organized by role and policy.

Conditional (opt-in). Deployed only when serverless scanning is enabled. Retrieves Function App / Web App publish profiles to download function code for scanning.

The following table lists the roles and policies that Cortex XSIAM uses for Serverless Scan:

| Role or policy | Description | Created when |
| --- | --- | --- |
| [Serverless Scanning Role (serverlessScanningRole-{suffix})](serverless-scan/serverless-scanning-role-serverlessscanningrole-suffix.md) | Custom Azure RBAC role granting read access to App Service and Function App configuration, and the ability to retrieve the publish profile. | Serverless Scanning capability enabled. |
| [Private serverless role (PrivateServerlessRole-{suffix})](serverless-scan/private-serverless-role-privateserverlessrole-suffix.md) | Custom Azure RBAC role that lets Cortex XSIAM approve the private endpoint connection used to scan private serverless functions. | You opt in to private serverless function scanning. Requires serverless scanning to also be enabled. |
